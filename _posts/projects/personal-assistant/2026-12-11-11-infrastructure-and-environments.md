---
layout: post
title: "Personal Assistant: Infrastructure and Environments"
date: 2026-12-11 00:11:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, Infrastructure, Environments]
description: "Where Personal Assistant runs: the homelab's ai cluster next to the local models, its own Postgres and Qdrant, a default-deny namespace and a Cloudflare tunnel."
project: personal-assistant
project_step: 11
image:
  path: /assets/img/projects/personal-assistant/11-infrastructure-and-environments.webp
  alt: "Personal Assistant: Infrastructure and Environments - Projects hero image"
---

Personal Assistant runs where the models are: on the homelab's `ai` cluster, beside the model gateway and Qdrant,
in a namespace of its own with its own database server. The infrastructure is written, merged and, since 2026-12-12,
running. It took a while, and the reason is a good one: the owner chose to wait for the platform's proper way of
deploying project repos rather than hand-wire one, and to recreate the `ai` cluster once, on purpose, for the
database's folder.

<!-- more -->

{% include project-nav.html %}

## Development environment
{: #development-environment }

Development is a laptop-free affair: the repos live on the DGX Spark and are shared with the homelab PC, and each
machine keeps its own Python virtual environment. A developer needs no cluster: `make test-db` starts a private
Postgres 17 from pinned binaries, `make seed-demo` generates the demo family and can load it into a local hub, and
`python -m personal_hub.demo serve` serves the demo exports over HTTP on 127.0.0.1 for the collector to pull.

The assistant can be tried against the real local models with the development CLI, which skips the token check and
is refused unless the environment says `development`:

```bash
PERSONAL_HUB_ENVIRONMENT=development uv run python -m personal_hub.assistant ask --dev \
  --as-user usr_demo_asha --today 2026-12-01 "How much did we spend on groceries last month?"
```

## Test or QA environment
{: #test-or-qa-environment }

CI is the test environment: each run starts a throwaway Postgres 17 on the homelab runner, creates its own databases
and roles, loads the demo family and drops everything afterwards. The golden runs with a real model use the same
setup plus the homelab's model gateway, and are run by hand (CI never sends anything to a model).

## Staging environment
{: #staging-environment }

There's no separate staging cluster, and I don't plan one: the homelab has one `ai` cluster. The first deployment
plays the role of staging instead: it loads **only the demo family**, the runbook's checks run against it, and real
data comes only after the backups (task 058) exist.

> **TODO:** Should the deployed hub keep a demo workspace alongside the real ones permanently (for the leak check
> and demos), or is the demo family loaded only into a throwaway hub?
{: .prompt-warning }

## Production environment
{: #production-environment }

| Part | Where |
|---|---|
| personal-db (Postgres 17, database `personal`) | `ai` cluster, namespace `personal-hub`, data in its own host folder |
| Hub API, collector CronJobs, migration Job | The same namespace, one image |
| Keycloak realm for hub users | Keycloak on the `core` cluster (a realm of its own) |
| Secrets | OpenBao on `core`, through External Secrets |
| Qdrant for the `personal` space | `ai`, an instance of its own (deployed 2026-12-12: Qdrant 1.19.1 on a 10 GiB volume inside the node, no backup, rebuilt by re-ingest; only the two RAG services hold its key) |
| Models | The homelab's model gateway; chat and embedding models on the DGX Spark |
| Two source apps' data | Cloudflare D1 (ADR 0009) |

## Infrastructure as code
{: #infrastructure-as-code }

Everything is code in two places:

- **The deployment repo** holds two kustomize apps for `ai` (personal-db and the hub), placed where the platform's
  pattern for project repos puts them (an app per folder, its wrapper chart and values). The tooling that renders
  their Argo CD applications (platform-as-code tasks 088 and 089) isn't built yet, so no application points at them.
- **The homelab's host scripts** create the database and redaction secrets in OpenBao, the Keycloak realm, and
  (with the owner's decision D2) the host folder.

The image digest in the deployment repo is a placeholder of 64 zeros on purpose: the repo's own check fails
`--deployable` until the image job writes a real digest, and fails if any application points at an app that still
has the placeholder. Kyverno would refuse the pods anyway, since every image on the cluster must be pinned by digest.

## Networking and DNS
{: #networking-and-dns }

As built (the public hostname, task 027, is built and goes live once its scripts run; [ADR 0015](/posts/projects/personal-assistant/architecture-decision-records/#adr-0015)):

{% include flow-anim.html id="projects/personal-assistant/network-path" %}

- The API's internal name is on the `ai` cluster's ingress, reachable on the tailnet only.
- The public path is a Cloudflare tunnel with Access in front, using a service token held by flashy's server-side
  functions, so no port is open on the home network. Only the API's `/v1` routes and `/healthz` go through; the
  user's Keycloak token is still checked on every `/v1` route.
- Inside, the namespace's network policies start from deny: the hub's three processes to personal-db, the API to
  the model gateway, the collector to its sources; nothing from the agents' cluster.

## Compute, storage, and databases
{: #compute-storage-and-databases }

The hub is small: one API pod, two CronJobs, one migration Job and one Postgres pod. Its database lives in a host
folder like the platform's other databases, which is decision D2: mounting a new folder changes the `ai` cluster's
k3d configuration, which **recreates the cluster** (the model gateway, its database, Qdrant and the cache go down and
come back from Argo CD with their data on the host). The owner chose that (2026-12-09), at a quiet hour after a
Velero backup of `ai`, and to add the `personal` Qdrant's folder in the same change so there's only one outage.

## Configuration and secret management
{: #configuration-and-secret-management }

Configuration is environment variables in the manifests; secrets come from OpenBao through one ExternalSecret per
process, so the API's pod has only the API's database password and the collector's only the collector's. Each
source's token is added to OpenBao by the owner when that source goes live, and the collector's ExternalSecret is
added then too: one that can't sync would hold the whole app's sync.

> **TODO:** The `ai` cluster's secret store can read every path under the `ai` prefix in OpenBao, so any
> ExternalSecret on the cluster could read the hub's. The runbook suggests a store of the namespace's own with its
> own OpenBao role later. When?
{: .prompt-warning }

## Environment parity
{: #environment-parity }

Parity is mostly about the database, and it's good: CI, development and the cluster all run Postgres 17 with the
same migrations applied by the same runner, and every privacy test runs on a real server. The gaps are the model
(CI uses a scripted model; only the hand-run golden set uses the real one) and identity (tests sign tokens with a
key made for the run; the cluster will use Keycloak).

## Capacity and quota planning
{: #capacity-and-quota-planning }

The hub's own pods are light. The constraint is the GPU host shared by every model and every user, and the
platform's nodes already run close to their memory caps. The plan's answer is a per-user rate limit and a queue in
the assistant, a capacity check before inviting families (task 056), and a users-per-GPU test (task 046).

> **TODO:** What memory and CPU requests do the hub's pods need? The manifests have requests and limits (Kyverno
> requires them), but they haven't been checked under load.
{: .prompt-warning }

## Checklist
{: #checklist }

- [x] The deployment is code, merged, and can't deploy by accident (placeholder digest, no application)
- [x] Each process gets only its own secret
- [x] The namespace's network starts from deny
- [ ] Platform-as-code tasks 088 and 089 done, then the first application
- [ ] personal-db's host folder and the `personal` Qdrant's, in one planned recreation of `ai`
- [ ] The public hostname behind Cloudflare Access (task 027)
- [ ] A secret store of the namespace's own
- [ ] Resource requests checked under load

{% include project-nav.html %}
