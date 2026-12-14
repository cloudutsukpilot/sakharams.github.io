---
layout: post
title: "RAG Platform: Operations and Observability"
date: 2026-12-11 00:14:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, Operations, Observability]
description: "How the RAG engine is watched: Prometheus metrics for every fallback, OpenInference spans and a debug output for ops only, and nothing at all from the personal space."
project: rag-platform
project_step: 14
image:
  path: /assets/img/projects/rag-platform/14-operations-and-observability.webp
  alt: "RAG Platform: Operations and Observability - Projects hero image"
---

Observability here has a split personality on purpose. For `ops`, I want to see everything: which side of the hybrid
search found a chunk, what the reranker did to it, whether the cache answered, and the whole trace in Phoenix. For
`personal`, the engine must be nearly blind: a count, an outcome, a health light, and never a word of what was asked.

<!-- more -->

{% include project-nav.html %}

## Application and infrastructure monitoring
{: #application-and-infrastructure-monitoring }

Both services expose `/metrics`, scraped by a ServiceMonitor into Mimir in the `mon` cluster. The models report
through vLLM's own metrics on the platform's AI dashboards; Qdrant and Redis through their exporters and the
generic Kubernetes views. The engine's own signals:

| Metric | Labels | Tells me |
|---|---|---|
| `rag_api_queries_total` | space, outcome | Traffic and refusals per space |
| `rag_api_query_seconds` | space | Latency; the reranker gate reads its p95 |
| `rag_api_retrieval_total` | space, retrieval, fallback | How often hybrid fell back to dense, or rerank to fused |
| `rag_api_cache_total` | result | Hits, misses, stores and Redis errors |
| `rag_api_personal_passages_dropped_total` | | Points the second check removed; must stay 0 |

`rag_api_trace_exports_total` counts span exports, so a broken collector shows up without touching a query.

## Logging and log retention
{: #logging-and-log-retention }

One line per query (space, client, mode, passage count, cache result), one per index run, warnings for every
fallback with the reason by type, never the text. uvicorn's access log is off because it would be the only line per
request the code doesn't control. Logs go to Loki through the platform's collectors.

> **TODO:** Loki's retention for the `rag` namespace, and whether it's enough to investigate a quality drop a week
> later.
{: .prompt-warning }

## Metrics and dashboards
{: #metrics-and-dashboards }

The engine has its own Grafana dashboard since 2026-12-12 (AI / RAG engine, written as JSON in the platform's
GitOps repository like every other). Top to bottom: queries per second by space and outcome; p50 and p95 latency
per space; searches by mode and fallback (`dense`, `fused`); the `ops` answer cache's hits, misses and stores; the
p50 and p95 of each stage of an `ops` query (cache lookups, embedding, Qdrant, rerank, the answer), which rag-api
now times on every query, not only when tracing is on; the nightly eval: when it last ran, recall@5, MRR@10 and
faithfulness per mode beside the committed baseline (dashed), a per-tag table and the run's facts (index version,
judge model); and each source's age since its last successful index run. The console's Evaluation view shows the
same latest run with the question numbers it missed. The console's Live view is the operator's version of the
rest, for the last few minutes. Every 5 s it reads rag-api's and rag-ingest's own metrics inside the cluster, not
Mimir, because a scrape and a remote query would trail a question by half a minute. It keeps 15 minutes in memory
and lets only `ops` series through.

The nightly eval is a CronJob in the `ai` cluster at 21:30 UTC, between two index runs. It asks the 52 golden
questions in every retrieval mode, past the answer cache, with its own service identity; then asks each once more
for an answer, and the local chat model, through the gateway with the job's own key that reaches no other model,
splits each answer into statements and checks each against the passages (the Ragas method, written in about a
hundred lines rather than installing the library). It pushes its scores once, as gauges, through the cluster's
OTLP collector, and writes the result for the console. No question or answer text goes into a label, the result
or the log: missed questions are named by their number in the set.

## Distributed tracing
{: #distributed-tracing }

For `ops` only: one trace per query in Phoenix's project `rag`, with spans `rag.query`, `rag.cache.exact`,
`rag.cache.similar`, `rag.embed`, `rag.retrieve`, `rag.rerank` and `rag.generate`, as OpenInference over OTLP/HTTP
to the cluster's collector. `ops` passage text is in the spans, cut at 4,000 characters, because `ops` sources are
public or internal. The client is our own on httpx. Live since 2026-12-14.

The trace id is picked before the query runs, so the response carries it and the console's Playground and the portal
chat can offer "View trace" (the portal only to the groups Phoenix lets in). The chat model's request carries a
`traceparent` naming `rag.generate`, so the gateway's own spans of the answer land under it: one trace from question
to model. A `personal` query never reads the tracer and gets no trace id, and a test proves no personal text reaches
the collector even next to `ops` traffic.

The `"debug": true` output is the same record returned in the response: each stage's candidates (named by point id,
path, chunk index and title, never by text), ranks, scores and milliseconds.

## Health checks
{: #health-checks }

`/healthz` is liveness: the process answers. `/readyz` is readiness and lists the spaces the pod serves (`ops`, and
`personal` only when configured). Neither calls Qdrant, Redis or the models: the pod starts and serves 503s rather
than crash-looping or going unready when Qdrant is down, because a crash loop would hide which dependency failed and
a store outage is better reported per query. The reranker and models have no health check from the engine's side: a cold or failing model
shows up as a counted fallback.

## Alerting and escalation
{: #alerting-and-escalation }

The platform's generic alerts (pod not ready, crash looping) and, since 2026-12-12, the engine's own, all to the
homelab alerts channel in Slack:

| Alert | Fires when | Status |
|---|---|---|
| `RagEvalRegression` | The night's recall@5 or MRR@10 of a mode is 0.05 or more under the committed baseline, or faithfulness 0.10 under it, over the whole set or its keyword or semantic questions | Live |
| `RagEvalStale` | No eval result for 36 hours | Live |
| `RagSourceStale` | A source has had no successful index run for 13 hours (two six-hour cycles and an hour) | Live |
| Fallback rate | A sustained share of `hybrid_rerank` queries end `fused` | Suggested, not planned |
| Personal drop | `rag_api_personal_passages_dropped_total` above 0, ever | Planned |

Topic tags (a handful of questions each) don't alert: one question moves them by a third. A drill job, kept
suspended, narrows every query to a source that doesn't exist so every score drops to zero; it's how the
regression alert was shown to fire, and the next normal run clears it.

Escalation is to me; there's no rota.

## Availability and performance targets
{: #availability-and-performance-targets }

The only target written down is the reranker's gate: warm p95 of `POST /query` without an answer under 1.5 s
(measured 0.17 s). There's no availability SLO yet.

> **TODO:** An SLO for `rag-api` once the portal chat and agents depend on it, for example 99% of `ops` queries
> answered (fallbacks count as answered) under 2 s over 28 days.
{: .prompt-warning }

## Operational runbooks
{: #operational-runbooks }

| Situation | Do |
|---|---|
| Queries 401 | `smoke.sh`; check the caller's client and audience in Keycloak |
| Queries slow, `retrieval: hybrid` returned | The reranker is cold or down; check `vllm-rerank` scaled up in `gpu` |
| A new post isn't found | `GET /v1/ops/runs/latest`; then `POST /v1/ops/reindex` with the `rag-reindex` caller |
| Answers stale after a re-index | Shouldn't happen (new scope); check `rag-api` sees the new state point (30 s cache) |
| Gateway key problem | `configure.sh --check`; `--rotate` if a key is lost |
| Qdrant wiped | Re-index; about 12 minutes for the blog |

## Incident and problem management
{: #incident-and-problem-management }

Every problem that cost real time becomes a lesson in the [Lessons Learned](/posts/projects/rag-platform/lessons-learned/)
log, in the same change as its fix, and a recurring one becomes a task in the plan. The open one today is the cold
reranker ([L006](/posts/projects/rag-platform/lessons-learned/#lesson-l006)).

## Capacity and cost monitoring
{: #capacity-and-cost-monitoring }

Capacity to watch: Qdrant's volume and memory as `ops` grows beyond the blog, Redis's memory against its 1 GB cap,
and the Spark's unified memory when the reranker, embedding and chat models are loaded together. The model arbiter
admits a model only when it fits above a free-memory floor; the reranker's reservation is an estimate until measured.
Cost is electricity, which nobody meters per service.

## Checklist
{: #checklist }

- [x] Metrics for every fallback and the cache
- [x] Spans and debug output for `ops`, nothing for `personal`, tested
- [x] Runbook table for the common failures
- [ ] Engine dashboard in Grafana
- [ ] Quality and staleness alerts (task 100)
- [ ] An SLO once consumers exist

{% include project-nav.html %}
