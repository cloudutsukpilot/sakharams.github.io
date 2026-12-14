---
layout: post
title: "RAG Platform: Infrastructure and Environments"
date: 2026-12-11 00:11:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, Infrastructure, Environments]
description: "Where the RAG engine runs: the ai k3d cluster on the homelab PC for services and stores, the gpu cluster on the DGX Spark for models, all from Git."
project: rag-platform
project_step: 11
image:
  path: /assets/img/projects/rag-platform/11-infrastructure-and-environments.webp
  alt: "RAG Platform: Infrastructure and Environments - Projects hero image"
---

The engine spans two machines without either one being special to it: the services and stores run in the `ai` k3d
cluster on the homelab PC, and the three models run in the `gpu` cluster on the DGX Spark, reached through LiteLLM.
There's one environment, which is a deliberate choice for a homelab, and the tests carry the weight a staging
environment would elsewhere.

<!-- more -->

{% include project-nav.html %}

## Development environment
{: #development-environment }

Development happens on the two homelab machines, and tests run with `uv` on either. No cluster is needed for the unit and end-to-end tests (fakes and an in-memory Qdrant). For
the golden set with real weights, a scratch Qdrant 1.19.1 server and the embedding model run locally on the Spark.
Python environments are per machine, never on the shared folder.

## Test or QA environment
{: #test-or-qa-environment }

There's no separate QA cluster. The QA environment is CI on the homelab's ARC runners (pytest from `uv.lock`,
offline) plus the image gate. Golden-set runs read the live index read-only through the gateway, which is safe
because a query changes nothing but the cache, and the cache is scoped by index version.

## Staging environment
{: #staging-environment }

None, and I'd keep it that way for now. A staging copy would need a second Qdrant with a full index, a second
Redis and room on the Spark for models that are already shared. The engine reduces the need: every stage is behind
a setting, a query can ask for another mode (`"retrieval": "hybrid"`) without a deploy, and a bad stage goes back to
the previous mode in one line of the Deployment.

> **TODO:** Should the `personal` space get a staging copy with synthetic family records before it goes live? Its
> mistakes are the expensive kind.
{: .prompt-warning }

## Production environment
{: #production-environment }

| Piece | Where | Size |
|---|---|---|
| `rag-api` | `ai`, namespace `rag`, 1 pod | 20m CPU, 128 MiB request; 1 CPU, 384 MiB limit |
| `rag-ingest` | `ai`, namespace `rag`, 1 pod plus a CronJob at `17 */6 * * *` | 128 MiB request; 512 MiB limit; a run gets an hour at most |
| Qdrant 1.19.1 | `ai` | 20 GiB volume, 2 GiB memory limit |
| Redis 8.10.2 | `ai` (`redis-cache`) | 1 GB `maxmemory`, `allkeys-lru` |
| Reranker (vLLM, Qwen3-Reranker-0.6B) | `gpu` on the DGX Spark | 0.06 of GPU memory (about 7 GB), 0 to 1 replicas |
| Embeddings, chat | `gpu` | Shared with the rest of the platform, scaled to zero |

Every pod runs as uid 10001 with a read-only root filesystem, images pinned by digest, as Kyverno requires.

## Infrastructure as code
{: #infrastructure-as-code }

The clusters come from Terragrunt stacks in the platform's local-infrastructure repository; the workloads are
Kustomize apps synced by Argo CD from Git. Host-side setup that isn't a stack yet is scripts that are safe to re-run:
`configure.sh` (gateway keys), `configure-realm.sh` (Keycloak callers) and `smoke.sh`. The project's own
infrastructure repository will hold its OpenBao objects as Terragrunt stacks, named `rag-platform-*`; none exist yet,
and the RAG secrets are still hand-stored values read through the `ai` cluster's External Secrets policy.

## Networking and DNS
{: #networking-and-dns }

Names follow the platform's pattern `<app>.<cluster>.home.cloudutsuk.com` in the internal zone:
`rag-api.ai.home.cloudutsuk.com` and `rag-ingest.ai.home.cloudutsuk.com` through Traefik with cert-manager
certificates, tailnet only; the gateway at `llm.ai.home.cloudutsuk.com`. Inside the cluster, Qdrant (6333) and
Redis (6379) are Services reached by cluster DNS, with network policies admitting only the `rag` namespace. The
models in `gpu` sit on their own Docker network and are reached through the models ingress.

## Compute, storage, and databases
{: #compute-storage-and-databases }

Compute is tiny for the services and large for the models. The DGX Spark's 128 GB of unified memory holds chat,
embeddings, image and video models in turn; the reranker had to fit in a 0.06 slice and scale to zero after 15 idle
minutes. On its first start it loaded 1.12 GiB of weights and a 5.17 GiB KV cache. Since 2026-12-14 the embedding model and the
reranker get a fixed KV cache (8 GiB and 5 GiB), like the chat model: vLLM otherwise sizes it from the machine's
free memory at start, and on unified memory a neighbour loading at the same moment is counted against it. Storage is Qdrant's 20 GiB volume
and Redis's memory; neither is backed up, both are rebuildable.

## Configuration and secret management
{: #configuration-and-secret-management }

Configuration is environment variables in the Deployments, reviewed in Git. Secrets are OpenBao paths under the
`ai` cluster, synced by External Secrets into Secrets mounted as files: the Qdrant key, each service's gateway key,
the Redis password, and the image pull secret. Callers' client secrets sit with the other Keycloak secrets and are
copied to a consumer's own path when it's built.

## Environment parity
{: #environment-parity }

Parity is about the index more than the cluster: a golden-set run is only comparable with another if it used the same
models and a known blog commit, so each report records both. Between CI and production the gap is real: CI never
talks to a real model or a real Qdrant server. The opt-in tests close part of it.

## Capacity and quota planning
{: #capacity-and-quota-planning }

| Resource | Today | Headroom |
|---|---|---|
| Qdrant points | About 11,000 chunks for the blog | 20 GiB volume; platform docs and RCAs will add more |
| Redis | Cached responses for 24 hours | 1 GB cap with LRU eviction |
| GPU memory | Reranker about 7 GB when loaded | The model arbiter admits it; an idle model unloads early if needed |

The model arbiter reserves 10 GB for the reranker today, an estimate scaled from the embedding model.

> **TODO:** The reranker's real memory drop on the Spark, to correct the arbiter's reservation (task 093).
{: .prompt-warning }

## Checklist
{: #checklist }

- [x] Every component placed with its size
- [x] Secrets only in OpenBao, synced by External Secrets
- [x] One environment, with modes switchable per query
- [ ] Reranker's arbiter reservation measured
- [ ] Project OpenBao objects as Terragrunt stacks
- [ ] Decision on a staging copy for `personal`

{% include project-nav.html %}
