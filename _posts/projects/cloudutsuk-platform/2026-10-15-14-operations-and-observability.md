---
layout: post
title: "Cloudutsuk Platform: Operations and Observability"
date: 2026-10-15 00:14:00 +0530
categories: [projects, cloudutsuk-platform]
tags: [Projects, Cloudutsuk Platform, Observability, Operations]
description: "Monitoring, logs, traces, alerts and the targets the service is held to for Cloudutsuk Platform."
project: cloudutsuk-platform
project_step: 14
image:
  path: /assets/img/projects/cloudutsuk-platform/14-operations-and-observability.webp
  alt: "Cloudutsuk Platform: Operations and Observability - Projects hero image"
---

Every cluster on the DGX, a short-lived lab included, sends its metrics, logs and traces to one place,
the `mon` cluster, and every alert reaches the same Slack channel. That was Phase 2's promise, and it's
how the platform runs now (2026-10-15): one Grafana with 32 dashboards, 195 rules, 15 days of
everything. The decision that shaped it was to collect with OpenTelemetry but keep Prometheus names
([ADR 0026](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0026)), so the
community's dashboards and alert rules work unchanged instead of being rewritten.

<!-- more -->

{% include project-nav.html %}

## Application and infrastructure monitoring
{: #application-and-infrastructure-monitoring }

There are three layers, and each has its own collector:

| Layer | What collects it | What it covers |
|---|---|---|
| **The DGX host** | Host containers from the infrastructure repo, on the homelab bridge | node-exporter (CPU, memory, temperatures, disks, network), DCGM (the GB10 GPU), Docker cAdvisor (memory per container, so per k3d cluster), process-exporter (memory and CPU per process name), blackbox (probes) |
| **Each cluster** | The *monitoring pack*, installed by an Argo CD ApplicationSet on every cluster, labs included | An OpenTelemetry agent per node (kubelet and cAdvisor, pod logs, apps' OTLP), a cluster collector with a target allocator (kube-state-metrics, the API server, every ServiceMonitor and PodMonitor), Kubernetes events as logs |
| **`mon`** | An OTLP gateway behind `otlp.mon.home.cloudutsuk.com` | Accepts each cluster's data with that cluster's bearer token (labs share one), then writes to Mimir (metrics), Loki (logs) and Tempo (traces) |

k3d nodes are containers, so a cluster can't see the host's real memory or the GPU. That's why the host
has its own exporters, labelled `cluster="dgx"`. Everything else carries the cluster's name, so one
dashboard covers every cluster with a drop-down
([ADR 0042](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0042)).

**Platform components report through their charts' own metrics endpoints:** Argo CD, External Secrets,
cert-manager, Kyverno, Traefik, Velero and the collectors themselves. Turning on a chart's
`serviceMonitor` is all it takes; the target allocator finds it.

**Everything is scraped every 60 seconds.** It was 30 at first; halving it halved what Mimir ingests on a
DGX that was running warm, and no alert or dashboard here needs finer resolution
([ADR 0053](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0053)). The catch is
in the queries: `rate()` needs two samples in its range, and the upstream mixins and dashboards are full
of `[1m]` ranges written for a 15-second scrape. At 60 seconds those return nothing, and an alert built on
one goes quietly silent. So every query range is at least four scrapes (4 minutes), set when the vendored
content is rendered rather than by editing it: the Mimir, Loki and Tempo mixins are told the interval, and
the import script widens any shorter range it finds.

**Labs get the same pack** under lab contract v2: `make up` registers the lab with Argo CD, which installs
the pack. The lab's signals show up in `mon` without the platform knowing anything about the lab.

![The eBPF lab's own dashboard in mon's Grafana: request rates, latency and traces captured by eBPF, with no code changes](/assets/img/projects/cloudutsuk-platform/14-lab-ebpf-dashboard.webp){: .shadow }
_The eBPF lab's dashboard in `mon`: OBI measures requests and traces with eBPF, the lab's collector forwards them, and `lab.sh` loaded the dashboard into the Labs folder when the lab registered._

## Logging and log retention
{: #logging-and-log-retention }

- **Pod logs:** the agent collector on each node tails `/var/log/pods`, adds the pod's labels, and ships them
  to Loki. Nothing in an app has to change; anything written to stdout is collected.
- **Kubernetes events** go to Loki too, from the cluster collector, so "why did this pod restart" has an
  answer after the event has expired from the API.
- **Labels:** every stream has `k8s_cluster_name`, `k8s_namespace_name`, `k8s_pod_name` and `service_name`.
  Queries filter on the cluster first, because Loki holds every cluster's logs.
- **Retention: 15 days**, enforced by Loki's compactor, on a host folder that outlives the cluster. That's
  enough to look back over a sprint of work. Anything that needs to live longer belongs in a ticket or a
  lesson, not in logs.

> Loki uses `k8s_cluster_name` for the cluster label, while Mimir uses `cluster`. That's the
> OpenTelemetry-to-Loki translation, not a choice. Dashboards and lab checks use each store's own name.
{: .prompt-info }

## Metrics and dashboards
{: #metrics-and-dashboards }

Metrics live in Mimir for **15 days**. Dashboards are code: vendored, version-pinned JSON in the GitOps
repo, loaded by Grafana's sidecar, and read-only in the UI
([ADR 0027](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0027)). Every one has a
data source and a cluster variable.

| Folder | Dashboards | Source |
|---|---|---|
| Fleet | DGX Spark host; node-exporter Nodes and USE method | Written here; node-mixin |
| Kubernetes | 16: compute resources (multi-cluster, cluster, namespace, node, pod, workload), networking, kubelet, API server, persistent volumes | kubernetes-mixin |
| Platform | Argo CD, External Secrets, Kyverno, Traefik, cert-manager, Velero backups, OpenTelemetry collectors, GitHub Actions runners | Upstream, plus three written here |
| AI | GPU (DCGM), vLLM, LiteLLM gateway | Upstream; LiteLLM fills in Phase 5 |
| Labs | One per running lab, loaded when the lab registers and removed when it leaves | Each lab's repo |

![The DGX Spark host dashboard: overview stats, CPU by mode and per core](/assets/img/projects/cloudutsuk-platform/14-dgx-spark-host.webp){: .shadow }
_Fleet / DGX Spark host: the one machine everything runs on. Memory per k3d cluster, the top processes, temperatures and the GPU are further down._

![Kubernetes multi-cluster compute resources: CPU and memory per cluster](/assets/img/projects/cloudutsuk-platform/14-kubernetes-multi-cluster.webp){: .shadow }
_Kubernetes / Compute Resources / Multi-Cluster: every cluster on one page, from the mixin, unchanged._

**Empty panels are checked, not ignored.** A script runs every panel's query for every cluster and lists
the ones with no data. The ones that are empty by design (no CPU limits are set anywhere, LiteLLM isn't
deployed yet) are listed with the reason, so a newly empty panel stands out.

## Distributed tracing
{: #distributed-tracing }

Apps send OTLP to the agent collector in their own cluster, which forwards to Tempo through the gateway.
Traces are kept for **15 days**.

What sends traces today:

- **The labs.** The OpenTelemetry lab instruments a static site end to end, browser to backend. The eBPF
  lab gets traces with no instrumentation at all: OBI watches the app's network calls with eBPF and
  builds spans from them.
- **Not yet:** the platform's own services (the portal, the lab runner, the inventory) don't emit traces.
  That comes with their OTel SDK setup.
- **LLM traces in Phoenix** (Phase 5): the OTLP gateway copies every span that describes a model call or an
  agent step (OpenTelemetry GenAI or OpenInference attributes) to Arize Phoenix, and drops the rest there;
  Tempo keeps everything, under the same trace ids. The LiteLLM gateway traces every model call this way,
  and the agents' runs arrive as they are. Callers whose prompts hold personal data are masked: Phoenix
  shows their model, tokens and latency, not their text. The RAG pipeline joins when it's built
  ([ADR 0021](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0021)).

> **TODO:** Trace the portal and the lab runner (OTel SDK), so a slow lab deploy can be followed from the
> click to the `make` run. Planned with Phase 3a's quality baseline.
{: .prompt-warning }

## Health checks
{: #health-checks }

Health is checked at four levels, each catching what the one before can't:

| Level | How | Catches |
|---|---|---|
| Container | Readiness and liveness probes on every workload (Kyverno requires the security settings, the charts bring the probes) | A process that's up but not serving |
| Deployment | PostSync smoke tests: a Job Argo CD runs after every sync (hello-world, the portal) | A rollout that's "Healthy" but broken |
| Endpoint | The blackbox exporter probes 7 URLs every minute: the public blog, Grafana, Argo CD, Keycloak, OpenBao, the registry and the Velero UI. It also tracks certificate expiry | A service that's down from the outside, or a certificate about to lapse |
| Cluster | Popeye scans every cluster read-only and grades it (all five scored B, 82–87, on 2026-10-15); the homelab link page checks every link's status code and certificate | Misconfiguration and drift that no alert covers |

The smoke tests matter most. A pod can pass its probes while the app is serving the wrong config. The
portal's test checks the frontend carries the homelab's settings and the API answers 401 without a token.

## Alerting and escalation
{: #alerting-and-escalation }

Rules live in Mimir's ruler, as code next to the dashboards: **195 rules, 118 of them alerts**. They come
from the kubernetes-mixin and node-mixin, the cert-manager mixin, and rules written here for the GPU,
vLLM, the blackbox probes, the platform components and a Watchdog.

```text
Mimir ruler ──> Alertmanager (in mon) ──┬── warning, critical ──> Slack
                                        ├── Watchdog, every minute ──> healthchecks.io
                                        └── none, info ──> nowhere
```

- **Routing:** warnings and critical alerts go to Slack, grouped, with a 4-hour repeat. Severity `none`
  and `info` go nowhere; they exist for dashboards.
- **Dead man's switch:** the Watchdog alert always fires and pings healthchecks.io every minute. If the
  pings stop, because Mimir, Alertmanager or the whole DGX is down, healthchecks.io emails. It's the one
  alert that works when nothing else does.
- **Where to look:** Grafana's Alerting pages need the **Alertmanager** data source picked; Grafana's own
  built-in Alertmanager is unused and shows no contact points. A small Job loads the config into Mimir's
  Alertmanager through its API after every sync and hourly, so Grafana can show it. The config lives in Git
  and the secret store, so an edit made in Grafana's UI is overwritten within the hour.
- **Label the subject, not the tool:** an alert raised from a central controller's metrics, such as
  Argo CD's per-app alerts, carries the cluster the controller runs in unless the rule says otherwise. The
  Argo CD rules join each app's destination to Argo CD's own cluster-info metric, so the alert carries the
  app's cluster and namespace, and its text names the app. Without that, a person or an agent reading the
  alert looks in the wrong cluster.
- **Escalation:** there's one person on call, so escalation is "Slack, then email from healthchecks.io".
  In Phase 6 an SRE agent joins the same webhook to draft a root-cause analysis for each alert.

**Proved at the Phase 2 exit (2026-10-15):** a test pod on `ai` that crash-loops on purpose raised
`KubePodNotReady` once its 15-minute `for:` had passed, then `KubePodCrashLooping` five minutes later, both
routed to Slack. Deleting the pod cleared both within six minutes.

![Alert rules in Grafana: blackbox, cert-manager and GPU rules, all normal](/assets/img/projects/cloudutsuk-platform/14-alert-rules.webp){: .shadow }
_Grafana's alert rule list reads Mimir's ruler: every rule, its file and its state._

## Availability and performance targets
{: #availability-and-performance-targets }

The targets are proposed, not yet held
([ADR 0020](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0020)):

| Target | Initial value |
|---|---|
| Portal availability | 99% per month |
| Chat, time to first token | under 3 s at p95 |
| Alert to root-cause analysis | under 5 minutes (Phase 6) |

They stay proposed until Phase 3a's first load baseline shows what the hardware actually does. A target
set before the first measurement is a guess, and an SLO built on a guess pages for the wrong things.

> **TODO:** Set the SLO targets from the Phase 3a baseline, add burn-rate alerts, and accept ADR 0020.
{: .prompt-warning }

## Operational runbooks
{: #operational-runbooks }

- **Alerts link to runbooks.** 63 of the alerts (the mixins' and cert-manager's) carry a `runbook_url` to
  their upstream runbook. The rules written here describe the fix in their description.
- **Procedures live next to the code.** Each repo's README has the operational steps for what it owns:
  restarting a k3d node without losing its host aliases, unsealing OpenBao, re-registering a lab,
  rotating a token, rescanning a cluster. The boot unit is the runbook for a reboot, as code.
- **A new image that won't start, behind an old pod that still serves.** A Deployment keeps its old pod
  while the new one crash-loops, so the page still loads and only Argo CD's Degraded and the crash-loop
  alerts say something is wrong. The steps, written up after the load-test image broke in December:
  1. List the app's ReplicaSets with their images: the one that wants a pod but has none ready is the new
     image.
  2. Read the crashed container's logs with `kubectl logs <pod> -c <container> --previous` (drop
     `--previous` when the older container is already gone). A traceback at start-up means the image, not
     the cluster. When its last lines are all inside installed libraries (`site-packages/`, not the app's
     own code) and the error is an `ImportError`, `ModuleNotFoundError` or `AttributeError`, two libraries
     disagree on versions: the failing line names the library that calls, the message names the one it
     calls. Those are the two packages to compare in step 5, rather than debugging the app.
  3. Check the scheduled Jobs that use the same image: one error under every scenario confirms it.
  4. Find the commit behind the image: every build writes `deploy sha256:<digest> from <repo>@<commit>`
     into its GitOps commit.
  5. Diff the lock file between the last good and the broken commit, transitive packages included: a lock
     refresh moves packages that no `pyproject.toml` names. An image built with `uv sync --frozen` holds
     exactly the lock's versions, so the lock tells you what is inside without pulling the image. Then read
     the release notes of the package that moved: a deprecation, rename or removal of the module in the
     traceback confirms the clash. If the calling library already has a release that follows the change,
     upgrade it; if not, cap the moved package below the breaking version.
  6. Roll forward: pin or cap the package, add a test that fails without the fix, merge. The build commits
     the new digest and Argo CD rolls the app; check the pod is ready and the next scheduled run passes.
- **An Argo CD app is Degraded or unhealthy.** Argo CD runs in `platform` but deploys to every cluster, so
  the app's name alone doesn't say where to look. The steps, written up after a Degraded app in December
  sent the first triage to the wrong cluster:
  1. Find the app and where it deploys: its Application in `platform` names the destination cluster and
     namespace (`kubectl --context k3d-platform -n argocd get application <app> -o jsonpath='{.spec.destination}'`).
     The per-app alerts carry that cluster and namespace as labels, and their text names the app.
  2. Find the resource that isn't Healthy: the Argo CD UI's resource tree marks it. Argo CD 3.x no longer
     keeps each resource's health in the Application object (only the app's overall health), so without the UI,
     list the namespace's workloads on the destination cluster and look for the failing one.
  3. A CronJob is Degraded when its last run didn't succeed (its last successful time is older than its last
     schedule time, and nothing is running), and one Degraded resource makes the whole app
     Degraded, even when every Deployment serves. List the namespace's Jobs on the destination cluster
     (`kubectl --context <cluster> -n <namespace> get jobs`) and read the failed Job's pod logs
     (`kubectl --context <cluster> -n <namespace> logs job/<job>`); its conditions say why it stopped, for
     example `BackoffLimitExceeded` after every retry failed.
  4. Fix the cause, usually code or config, through Git like any other change.
  5. Re-run the Job (`kubectl --context <cluster> -n <namespace> create job <name> --from=cronjob/<cronjob>`)
     or wait for the next schedule. Once the last Job succeeds, Argo CD shows the app Healthy again and
     the alert clears; delete the failed Job once you no longer need its logs.
- **The lessons log is the runbook for the unexpected.** Every problem that cost real time is written up
  with symptom, cause, fix and lesson
  ([Lessons Learned](/posts/projects/cloudutsuk-platform/lessons-learned/)).

> **TODO:** Runbook pages for the rules written here (GPU, vLLM, platform), linked from each alert's
> `runbook_url`.
{: .prompt-warning }

## Incident and problem management
{: #incident-and-problem-management }

An incident here is "an alert fired, or something visibly broke". The flow is short because the team is
one person:

1. **Detect:** Slack, healthchecks.io, or a red tile on the homelab link page.
2. **Mitigate:** restore service first. The fix is a commit (GitOps) wherever possible, so it's reviewed
   and reversible.
3. **Learn:** if it cost real time, a lesson with the root cause. Two from this phase:
   - Mimir was OOM-killed in a loop after a routine restart: the ingester's catch-up after downtime needs
     far more memory than steady state (L053).
   - DNS over UDP filled `core`'s k3d load balancer and took Keycloak, OpenBao and the registry down with
     it (L068; written up as
     [a separate post](/posts/homelab/k3d-loadbalancer-udp-dns-worker-connections/)).

Problem management is the lessons log plus the roadmap: a lesson whose fix is bigger than a commit
becomes a step in a phase.

## Capacity and cost monitoring
{: #capacity-and-cost-monitoring }

Memory is the constraint on a single DGX with 128 GB of unified memory: the GPU shares it.

- **Per cluster:** Docker cAdvisor's working set per k3d node container is the cluster's real memory use.
  The DGX dashboard shows it stacked, next to the top processes on the host.
- **Admission control:** the lab runner refuses a lab deploy that would leave less than 25 GB free
  (`MemAvailable`, because GPU memory isn't charged to containers)
  ([ADR 0017](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0017)).
- **Pressure, not just usage:** Linux pressure stall information for CPU, memory and I/O is on the
  dashboard. Swap is too: the first look at the new dashboard showed it nearly full, a warning no
  usage graph had given.
- **The monitoring itself:** `mon` was one of the busiest clusters on the host, with Mimir its busiest
  process. Scraping every 60 seconds instead of 30 halves its ingest (see
  [monitoring](#application-and-infrastructure-monitoring)).
- **Energy:** DCGM reports the GPU's energy; the dashboard shows kWh per hour and per day. The DGX
  doesn't expose the whole system's power to Linux.

> **TODO:** Cost. Phase 4 adds OpenCost on every cluster with DGX prices, and cloud costs per lab, in the
> portal.
{: .prompt-warning }

## Checklist
{: #checklist }

- [x] Every cluster, labs included, sends metrics, logs and traces to `mon` with its cluster label
- [x] The DGX host's own metrics: CPU, memory, temperatures, GPU, network, disks, processes
- [x] Dashboards as code, version-pinned, with a cluster variable; empty panels explained
- [x] Alert rules as code; warnings and critical alerts reach Slack; the Watchdog reaches healthchecks.io
- [x] A pod that crash-loops on purpose fires an alert, and it clears when the pod goes
- [x] 15 days of metrics, logs and traces, on storage that outlives the clusters
- [ ] SLO targets set from a measured baseline, with burn-rate alerts (Phase 3a)
- [ ] Traces from the platform's own services (portal, lab runner)
- [ ] Runbook pages for the alert rules written here
- [ ] Cost per cluster and per lab (Phase 4)

{% include project-nav.html %}
