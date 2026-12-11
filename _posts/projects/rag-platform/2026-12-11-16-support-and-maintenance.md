---
layout: post
title: "RAG Platform: Support and Maintenance"
date: 2026-12-11 00:16:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, Support, Maintenance]
description: "Keeping the RAG engine healthy after go-live: who owns it, what gets patched and how, and why rebuilding the index is the backup plan."
project: rag-platform
project_step: 16
image:
  path: /assets/img/projects/rag-platform/16-support-and-maintenance.webp
  alt: "RAG Platform: Support and Maintenance - Projects hero image"
---

Maintenance for this engine is mostly about keeping three moving targets in step: the models on the DGX Spark, the
libraries in one lock file, and the index versions written into every point. Get one out of step and the symptom is
quiet: answers get slightly worse, and only the golden set notices.

<!-- more -->

{% include project-nav.html %}

## Support model and ownership
{: #support-model-and-ownership }

| Part | Owner | Notes |
|---|---|---|
| `rag-ingest`, `rag-api`, later `rag-console` | This project (me) | Code, plan, apps, infrastructure in its three repositories |
| Qdrant, Redis | This project, deployed from the platform's GitOps repository until the move | Rebuildable, not backed up |
| Models, LiteLLM, Phoenix, clusters | The platform (also me) | Shared with every other service |
| The `personal` space's data | The Personal Assistant | The engine holds a derived copy |

## Service-level objectives
{: #service-level-objectives }

None agreed yet; see [Operations](/posts/projects/rag-platform/14-operations-and-observability/#availability-and-performance-targets)
for a proposal. What exists is a quality floor (the golden set's accepted baseline) and a latency gate (warm p95
under 1.5 s), which are the two numbers I'd turn into SLOs first.

## Incident response
{: #incident-response }

Contain, then diagnose. For `ops`: switch the mode back (`hybrid`, or `dense`) or skip the cache per query; for a
suspected `personal` leak: rotate the keys, disable the caller's client, purge and replay from the hub. Diagnose
with the debug output and Phoenix for `ops`; for `personal` there's only counts and outcomes, so diagnosis is done by
reproducing with synthetic records. Every incident ends as a lesson.

## Bug triage
{: #bug-triage }

A bug becomes a task in the plan with its component (ingest, retrieval API, models, quality, deploy) and priority.
Anything touching the `personal` filter, tokens or what reaches logs, cache or spans is high priority by default.
A quality complaint ("it didn't find X") becomes a golden question first, so the fix is measured.

## Patch and upgrade management
{: #patch-and-upgrade-management }

| Thing | How it's patched |
|---|---|
| Base images | Pinned by digest; Renovate proposes; `APT_REFRESH` re-runs the Debian upgrade when Trivy asks |
| Python packages | `uv.lock`, Renovate, through Nexus |
| Qdrant, Redis | Image digests in the apps; Qdrant 1.19 is the floor for the in-place vector slot |
| vLLM image | Shared by every model server; an upgrade is a platform decision (it's why bge-reranker-v2-m3 isn't served, [L005](/posts/projects/rag-platform/lessons-learned/#lesson-l005)) |
| Models | A new embedding model means a full re-embed and a new golden-set run first |

## Dependency updates
{: #dependency-updates }

Renovate opens pull requests; CI runs the tests and the image gate. The dependency list is short (FastAPI, Pydantic,
httpx, qdrant-client, PyJWT, redis-py, prometheus-client), which is one of the arguments in the coming
Haystack comparison: a framework would bring many more transitive packages and their breaking releases.

## Security remediation
{: #security-remediation }

The image gate blocks a fixed HIGH or CRITICAL; the remedy is usually a base-image or `APT_REFRESH` bump. Credential
exposure is handled by rotation (`configure.sh --rotate` for gateway keys; Keycloak client secrets regenerated and
set back by the realm script).

## Performance optimization
{: #performance-optimization }

The engine itself spends milliseconds; the models spend the rest. The levers, in the order I'd pull them: the cache
(a hit skips everything), keeping models warm while there's traffic (KEDA's 15-minute cooldown), fewer rerank
candidates (20 today), and a smaller `top_k`. None is needed at today's 0.17 s warm p95. The cold path is the real
problem, and its fix is a shorter wait for a cold reranker, not a faster model.

## Backup verification
{: #backup-verification }

Nothing to verify for the engine's stores, by design. What's verified instead is that a rebuild works: the first run
built the whole index in 694 seconds, and the sparse migration showed an in-place rewrite. Sources, secrets and
configuration are backed up by the platform (Git, OpenBao).

## Disaster recovery testing
{: #disaster-recovery-testing }

> **TODO:** A timed drill: wipe a scratch Qdrant, re-index the blog with hybrid, run the golden set, and compare the
> scores and the time with today's. That's the engine's whole DR story, and it hasn't been rehearsed since hybrid.
{: .prompt-warning }

## Technical debt management
{: #technical-debt-management }

The debt list lives in [Implementation](/posts/projects/rag-platform/09-implementation/#technical-debt-tracking),
each item with the task that pays it. I review it at the end of each phase. Two items are older than the rest and
cheap: the cold-reranker fallback and the arbiter's estimated reservation.

## Checklist
{: #checklist }

- [x] Ownership split between project and platform written down
- [x] Patch path for every moving part
- [x] Quality complaints become golden questions
- [ ] SLOs agreed
- [ ] DR drill timed and recorded
- [ ] Cold-reranker fallback fixed

{% include project-nav.html %}
