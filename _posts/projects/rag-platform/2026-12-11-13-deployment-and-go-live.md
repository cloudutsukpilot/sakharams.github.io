---
layout: post
title: "RAG Platform: Deployment and Go-Live"
date: 2026-12-11 00:13:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, Deployment, Go-Live]
description: "How the RAG engine went live in the ai cluster on 2026-12-10, what had to exist first, and how the reranker went live the next day behind a measured gate."
project: rag-platform
project_step: 13
image:
  path: /assets/img/projects/rag-platform/13-deployment-and-go-live.webp
  alt: "RAG Platform: Deployment and Go-Live - Projects hero image"
---

The `ops` space went live on 2026-12-10 and the first index run wrote 11,160 chunks in 694 seconds. Getting there
wasn't the deploy itself (Argo CD synced in a minute) but the things that had to exist before the pods could do
anything: three secrets, two Keycloak audiences with their roles and callers, and gateway keys that couldn't be
read back once lost. This is the go-live as it happened, and the checklist for the next ones.

<!-- more -->

{% include project-nav.html %}

## Production readiness review
{: #production-readiness-review }

For a one-person homelab, readiness is a list I check against, not a meeting:

| Question | Answer at go-live |
|---|---|
| Does it start without its dependencies? | Yes: `rag-api` answers 503 `store_unavailable` until the first run; no Qdrant version check at start |
| Can it be called only by whom it should? | 401 for everyone until the Keycloak callers exist; `smoke.sh` proves the rest |
| Is `personal` off? | No `RAG_PERSONAL_*` set; a `personal` query answers 503 |
| Is it observable? | `/metrics` scraped by a ServiceMonitor; logs in Loki |
| Can it be rolled back? | A digest revert; a mode switch for retrieval stages |
| What does it cost? | Two small pods; models scale to zero |

## Go-live checklist
{: #go-live-checklist }

- [x] Qdrant API key in OpenBao (since Qdrant was deployed)
- [x] Redis password in OpenBao (since Redis was deployed)
- [x] Gateway keys made and stored: `configure.sh && configure.sh --check`
- [x] Keycloak audiences, roles and callers: `configure-realm.sh`, then `smoke.sh`
- [x] Images built with digests in the apps; Kyverno refuses a pod without one
- [x] First index run completes and a query answers with citations
- [ ] Homarr tile for `rag-api` (its `/healthz`, since it has no UI)

> **TODO:** Confirm the Homarr tile for `rag-api` exists and is green; the app README asks for it once live.
{: .prompt-warning }

## Deployment runbook
{: #deployment-runbook }

```bash
# On the homelab PC, as yourself, no sudo, from the local-infrastructure repository
cd infra-local
host/rag/configure.sh && host/rag/configure.sh --check        # gateway keys into OpenBao
host/rag/configure-realm.sh                                   # audiences, roles, callers
# Argo CD syncs apps/rag-ingest and apps/rag-api in ai; then:
kubectl --context k3d-ai -n rag get pods
kubectl --context k3d-ai -n rag create job --from=cronjob/rag-ingest-index first-run   # or wait for minute 17
host/rag/smoke.sh                                             # 200, 401, 401
```

The first run needs the embedding model awake; from zero it takes about a minute before the first chunk is embedded.

## Data migration plan
{: #data-migration-plan }

There was nothing to migrate at go-live: the index is built from the blog. The two later migrations had plans of
their own: hybrid (a sparse slot added in place, vectors written by the next run, no re-embedding) and the move of
the workloads to the project's apps repository (adopt without touching, stateless first, Qdrant last, because a
Qdrant restart costs a full re-index).

## Smoke tests
{: #smoke-tests }

`smoke.sh` runs four checks with real tokens: `rag-reindex-caller` reads the latest run (200), `rag-ops-query-caller`
asks a question without an answer (200), each caller's token at the other service (401, wrong audience), and no
token at both (401). It prints pass or fail with the HTTP status and nothing of a secret, token or answer. The first
time, the query step sat silent for about a minute: it was waiting for the embedding model's cold start, not hung
([L003](/posts/projects/rag-platform/lessons-learned/#lesson-l003)).

Since the console went live (2026-12-12), `smoke.sh` also checks the console's own caller: it gets a token, reads
the sources and health views and asks an `ops` question (all 200), and `rag-ingest` refuses the re-index caller at
those read views (403). Thirteen checks, all passing on the first full run.

The console's go-live check was a person, not a script: on 2026-12-12 I signed in over Tailscale, followed one
`ops` query through every stage (`hybrid_rerank`, no fallback, five passages, answered) and started a re-index,
which succeeded and skipped every source as unchanged. I did it from my phone, which is how the sideways overflow
was found; the fix (Phase 7 step 5) is now checked at phone width on every view.

## Monitoring and alert validation
{: #monitoring-and-alert-validation }

At go-live the engine exposed Prometheus metrics (queries, query seconds, retrievals by mode and fallback, cache
results, personal passages dropped) scraped into Mimir. There are no engine-specific alerts yet; the platform's
generic ones cover a pod that isn't ready or is crash-looping. Quality and staleness alerts are Phase 8.

> **TODO:** Which alerts must exist before a consumer depends on `rag-api` (pod not ready is covered; what about
> fallback rate and a stale source)?
{: .prompt-warning }

## Support team readiness
{: #support-team-readiness }

The support team is me. Readiness means the READMEs say what the first sync creates, what must exist first and the
commands to check each, and that the lessons from go-live are written down while they're fresh (three of them came
from this day).

## User and stakeholder communications
{: #user-and-stakeholder-communications }

The platform's roadmap marked Phase 5 steps 3 and 4 as live, this playbook records the dates, and the plan's tasks
carry dated comments. There were no outside users to tell. When consumers arrive, the portal chat and the agents'
tool descriptions will say what the engine knows (which sources, how fresh).

## Cutover and rollback plan
{: #cutover-and-rollback-plan }

Go-live had no cutover: nothing was replaced. The reranker's go-live on 2026-12-11 is the better example of the
pattern: deploy `vllm-rerank`, widen the `rag-api` gateway key to it (`configure.sh --models`, no new Secret, no
restart), measure the gate through the live gateway, then switch `RAG_OPS_RETRIEVAL` to `hybrid_rerank`. Rollback
is the same line set back to `hybrid`.

## Launch decision and sign-off
{: #launch-decision-and-sign-off }

The owner signs off each stage on its numbers. The reranker launched on: MRR@10 0.933 against hybrid's 0.848 on 52
live questions, warm p95 0.17 s against a 1.5 s gate. A default query then answered `hybrid_rerank` and its repeat
was a cache hit. Two gaps were accepted as follow-ups rather than blockers: the cold-model fallback waits the full
10 s timeout and reports `fallback: null` ([L006](/posts/projects/rag-platform/lessons-learned/#lesson-l006)), and
the model arbiter's size for the reranker is still an estimate.

## Checklist
{: #checklist }

- [x] Prerequisites listed in the order they must exist
- [x] Smoke test with real tokens
- [x] Each stage launched on measured numbers
- [ ] Engine alerts before the first consumer
- [ ] Homarr tile confirmed
- [ ] Workloads moved to the project's apps repository without a restart

{% include project-nav.html %}
