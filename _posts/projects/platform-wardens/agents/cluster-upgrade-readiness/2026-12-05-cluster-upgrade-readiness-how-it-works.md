---
layout: post
title: "Cluster Upgrade Readiness: How it works"
date: 2026-12-05 02:26:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Cluster Upgrade Readiness, Kubernetes, Temporal]
description: "A deterministic workflow: read each cluster in parallel, fetch the k3s channels, run the checks, plan one minor at a time, and emit a finding per blocker."
project: platform-wardens
project_agent: cluster-upgrade-readiness
agent_page: 2
agent_page_title: "How it works"
mermaid: true
image:
  path: /assets/img/projects/platform-wardens/agents/cluster-upgrade-readiness/cluster-upgrade-readiness-how-it-works.webp
  alt: "Cluster Upgrade Readiness: How it works - Projects hero image"
---

There's no model anywhere in Cluster Upgrade Readiness, and that's on purpose. Whether an API is removed in the
target, whether a kubelet is too far behind, whether a webhook has a backend: these are rule lookups against published
policy, so a rule answers them exactly, and a missed blocker can be traced to a line of code. This page walks through
one run.

<!-- more -->

{% include project-agent-nav.html %}

## Triggers

| Trigger | How | Clusters |
|---|---|---|
| Weekly schedule | `schedules.weekly` in the manifest, Monday 06:00 IST, synced when the worker starts; overlap skipped, 5 minutes' jitter | `k3d-wardens` (the only context the pod has) |
| A person in the console | The router's incident workflow sends the request here, because the agent is in `shadow` and routable; two samples (one cluster, or a given minor) | Any context the pod has; others come back under "Not read" |
| The local CLI | `cluster-upgrade-readiness --all-k3d` on the homelab PC, with the operator's kubeconfig | Every `k3d-*` context |

The input is small: one to 50 kubeconfig contexts, an optional `target` such as `v1.36`, and the trigger. No handoffs
in either direction. A blocker it finds, such as a failed backup, is for a person to fix.

## The workflow

This is the whole workflow, from `workflow.py`. It's short because the stages behind `emit` are plain functions:

```python
async def run(task: TaskContext, acts: Activities) -> RunOutcome:
    clusters = task.inputs.clusters
    if await acts.kill_switch_engaged():
        return RunOutcome(clusters=clusters, stopped="kill switch engaged")
    reads = tuple(await asyncio.gather(*(acts.read_cluster(c) for c in clusters)))
    k3s = any(r.facts is not None and "+k3s" in r.facts.server_version for r in reads)
    channels = await acts.get_k3s_channels() if k3s else ChannelsRead()
    errors = tuple(r.error for r in reads if r.error) + ((channels.error,) if channels.error else ())
    if all(r.facts is None for r in reads):
        return RunOutcome(clusters=clusters, errors=errors, stopped="no cluster could be read")
    artifacts = await acts.emit(EmitRequest(reads=reads, channels=channels, target=task.inputs.target, ...))
    return RunOutcome(clusters=clusters, artifacts=tuple(artifacts), errors=errors)
```

## The stages

| Stage | What it produces |
|---|---|
| `collect` | `ClusterFacts`: server and kubelet versions, the deprecated APIs clients really request, PDBs, single-replica Deployments and StatefulSets, bare pods, fail-closed webhooks and whether their service has a ready endpoint, Velero backups. A failed read is listed; only a failed `/version` stops the cluster |
| k3s adapter | `{channel: latest version}` from the public k3s release channels, fetched once per run and only when some cluster runs k3s |
| `target_version` | The requested target (a minor like `v1.36` resolves to its latest patch), else `stable` when it's newer, else the current minor's latest patch |
| `run_checks` | One `Check` per failing rule, with a severity and a `blocker` flag |
| `plan` | The ordered steps |
| `summarise` | A headline per cluster and the text digest |
| `to_artifacts` | One `finding` per failed check and one `report` per cluster, ids derived from content |

All deterministic, all in code. `emit` runs the stages and returns artifacts the library's binding validates against
the contracts ([The contracts in Wardens](/posts/projects/platform-wardens/the-contracts-in-wardens/)).

## The checks

| Check | From | Blocks when |
|---|---|---|
| Deprecated APIs in use | `apiserver_requested_deprecated_apis` on `/metrics`, so what clients really request, with `removed_release` | The API is removed in or before the target |
| Version skew | `/version` and each node's kubelet | A kubelet is newer than the control plane, or would be more than 3 minors behind the target |
| Fail-closed webhooks | Admission webhooks with `failurePolicy: Fail`, and their EndpointSlices | No ready endpoint: every write would fail |
| Backup (k3d only) | Velero backups | The newest isn't `Completed`, or is older than 26 hours |
| Drain blockers, single replicas, bare pods (in place only) | PDBs, Deployments, StatefulSets, running pods | Warnings: the upgrade waits, or a workload goes down |

The 26 hours is the nightly backup schedule plus slack. The backup check is a blocker only for k3d, and that's the
most homelab-specific thing in the agent.

## Why k3d gets a different plan

**k3d clusters are recreated, not upgraded in place.** A new image means a new cluster, restored from backup. So the
plan for a k3d cluster has three steps: back up, recreate on the target image, check again. The drain checks don't
apply. In-place clusters (k3s, and managed ones later) get the latest patch of the current minor first, then one minor
at a time to the target, with a re-check after each. Skipping a minor in an in-place plan is in the manifest's
`neverDoes` list.

## Outputs

- **A `finding` per cluster and failed check**: outcome `issue-found`, confidence 1.0, evidence from the read.
- **A `report` per cluster**: the plan, the checks and the text.
- **One Slack digest per run** to the devops audience: the findings, each cluster's plan, and what couldn't be read.
- **The run record** in `wardens-state-db`, visible in the console.
- From the CLI, a text digest or `--json` on stdout.

No proposed actions: the action catalog is empty.

## Tools

| Tool | What it does |
|---|---|
| `kubectl_get_raw` | `kubectl get --raw` with the cluster's read-only context, only under `/version`, `/metrics`, `/api` and `/apis`, no shell, 60 seconds per request |
| `get_k3s_channels` | One public HTTPS GET of the k3s release channels, no credentials |

Neither is an MCP tool today. Both go through the library's clients (`wardens.clients.kube` and `wardens.clients.http`),
which add a circuit breaker, a size cap and a client span. The open 0.4.0 PR replaces them with the shared Kubernetes
MCP server's `resources_list` and web search's `web_url_read`, which is what my MCP-only rule of 3 December asks for.

## One real run

The run I have results for is the local CLI on the homelab PC on 2 November, across the five clusters it could reach
then. The diagram follows that run; the worker on `wardens` takes the same path with one context.

```mermaid
sequenceDiagram
    actor O as Operator (homelab PC)
    participant C as CLI (--all-k3d)
    participant K as k3d API servers (core, platform, mon, ai, wardens)
    participant U as k3s release channels
    O->>C: cluster-upgrade-readiness --all-k3d
    par each cluster
        C->>K: get --raw /version, /api/v1/nodes, /metrics
        C->>K: PDBs, deployments, statefulsets, pods, webhooks, endpointslices, velero backups
    end
    K-->>C: all on v1.35.5+k3s1
    C->>U: GET channels (once: clusters run k3s)
    U-->>C: stable v1.36.5+k3s1
    C->>C: target_version, run_checks, plan
    C-->>O: platform, ai: BLOCKED (newest backup PartiallyFailed)
    C-->>O: core: ready
    C-->>O: mon, wardens: no Velero (warning)
```

On the worker, a weekly run producing a report per cluster without an operator isn't recorded yet; that's the open
box on phase 10.

{% include project-agent-nav.html %}
