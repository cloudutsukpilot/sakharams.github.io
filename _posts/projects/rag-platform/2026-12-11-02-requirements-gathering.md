---
layout: post
title: "RAG Platform: Requirements Gathering"
date: 2026-12-11 00:02:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, Requirements]
description: "What the RAG engine must do for ops and personal callers, the latency and privacy rules it must keep, and the gates every retrieval change has to pass."
project: rag-platform
project_step: 2
image:
  path: /assets/img/projects/rag-platform/02-requirements-gathering.webp
  alt: "RAG Platform: Requirements Gathering - Projects hero image"
---

The hardest requirement in this project isn't "answer questions well". It's "answer questions well for the
platform, and never let one word of a family's records reach the platform's side". Most of the requirements below
are written to make that second sentence testable.

<!-- more -->

{% include project-nav.html %}

## Functional requirements
{: #functional-requirements }

| ID | Requirement | Space | Status (2026-12-11) |
|---|---|---|---|
| F1 | Index pull sources (Markdown in git) incrementally, every six hours and on demand | `ops` | Live |
| F2 | Accept records pushed by the hub's collector: upsert, delete, purge, idempotent | `personal` | Built, off in the deployment |
| F3 | Return the top `k` passages with title, URL, heading and score | both | Live |
| F4 | Write an answer with numbered citations when asked | `ops` only | Live |
| F5 | Search hybrid (dense plus BM25) and rerank | `ops` | Live, reranker default since 2026-12-11 |
| F6 | Cache whole `ops` responses, exact and similar | `ops` | Live |
| F7 | Explain a query: each stage's candidates, ranks, scores, timings | `ops` | Built, deployed with the app move |
| F8 | Let an operator follow a query and start a re-index from a UI | `ops` | Planned (console) |
| F9 | Serve agents through a read-only MCP tool | `ops` | Planned (`mcp-rag`) |

## Non-functional requirements
{: #non-functional-requirements }

- **Latency.** A warm `POST /query` without an answer has a p95 under 1.5 s with the reranker on (ADR 0145's gate).
  Measured: 0.17 s. A cold reranker must never hold the passages back for long: after a failure it is
  skipped for a cooldown, so one query waits the rerank timeout and the next ones answer at once ([lesson L006](/posts/projects/rag-platform/lessons-learned/#lesson-l006)).
  A cold embedding model still holds a query for about 75 s (task 115).
- **Quality.** MRR@10 with the reranker at least as good as hybrid alone; any change measured on the golden set.
- **Privacy.** `personal` text never in a log line, a span, a metric label or a cache entry; local models only.
- **Isolation.** A `personal` query is refused without a complete scope; a platform token is nobody on the
  `personal` side.
- **Cost.** Models scale to zero when idle; the engine's pods ask for 20m CPU and 128 MiB.
- **Rebuildability.** Qdrant and Redis aren't backed up (ADR 0011): a full re-index must be possible and cheap.

> **TODO:** What availability should `rag-api` promise once the portal chat and agents depend on it? There's one
> pod today and no SLO.
{: .prompt-warning }

## User journeys and use cases
{: #user-journeys-and-use-cases }

1. **An operator asks the blog.** "How do I scale idle vLLM model servers to zero?" The portal (later) calls
   `rag-api` with its service token. Hybrid search, rerank, top 5 passages, an answer with `[1]` to `[5]`, links to
   the posts. The second time anyone asks something close, the cache answers without a search.
2. **An agent looks up a runbook.** A wardens agent writing an RCA calls `mcp-rag`, which calls `rag-api` for `ops`
   only. Passages come back as untrusted input; the agent cites them.
3. **A new post appears.** The six-hour run sees a new commit, loads only changed files, embeds only new chunks,
   and the next query's cache scope changes so no stale answer is served.
4. **A family member asks their assistant.** The hub API calls `rag-api` with its own token, the user's token and
   the scope it computed under row-level security. `rag-api` builds the filter, searches one workspace, checks
   every result again, and returns passages only.
5. **I debug a bad answer.** `"debug": true` shows which side found each chunk and what the reranker did.

## Acceptance criteria
{: #acceptance-criteria }

Written as checks, the way the epic's tasks write them:

- Given a question from the golden set, when it's asked through the gateway, then the expected post is in the top 5
  for at least as many questions as the accepted baseline.
- Given a warm reranker, when 40 queries are sent without an answer, then p95 is under 1.5 s.
- Given the same question twice, when the second arrives, then the response says the cache hit and no embedding
  call was made.
- Given a `personal` query without `workspace_id`, then it's refused before anything is searched.
- Given a `personal` query with `debug`, then it's a 400 `debug_not_available`.
- Given the reranker at zero replicas, when a query asks for `hybrid_rerank`, then the fused order answers and the
  fallback is counted. (Still open: it waits the full timeout and reports `fallback: null`.)

## Business rules
{: #business-rules }

- No index and no query spans two spaces.
- Pull sources write to `ops` only; `personal` is filled only by its push API, only by named collector clients.
- The `personal` filter is built by the server from the token's subject and the hub's scope, never taken from the
  request; an unknown scope field is refused, not ignored.
- Only `ops` gets an answer written by the chat model; `personal` returns passages and the hub's assistant writes.
- A response that fell back, failed or came back empty is never cached.
- A new index run is a new cache scope.

## Reporting and analytics requirements
{: #reporting-and-analytics-requirements }

The engine reports through Prometheus metrics today: queries by space and outcome, query seconds, retrievals by
mode and fallback, cache results, and `rag_api_personal_passages_dropped_total`, which must stay at 0. Golden-set
runs write a report (date, blog commit, chunk count, models, per-mode and per-tag scores, missed questions).

Planned: a nightly eval job that sends recall@5, MRR@10 and Ragas faithfulness to Mimir (task 099), alerts on a drop
and on a stale source (task 100), and a live-traffic view in the console (task 108).

## Accessibility and localization requirements
{: #accessibility-and-localization-requirements }

The engine itself has no UI, so accessibility lands on the console and the portal chat: keyboard reachable, labelled
controls, contrast in both themes, citations as real links. The console isn't built yet, so these are requirements
for task 096.

Localization: the sparse side's stop words and plural stripping are English-only, and every golden question is in
English. A Marathi or Hindi question would still get dense results, but BM25 would treat it naively.

> **TODO:** Will the Personal Assistant index text in languages other than English? If so, `personal` stays dense
> anyway, but the embedding model's multilingual quality should be measured.
{: .prompt-warning }

## Regulatory, legal, and compliance requirements
{: #regulatory-legal-and-compliance-requirements }

There's no regulator for a homelab, but the `personal` space carries data that would be regulated anywhere else:
financial, health and children's records of several families. I treat it as if it were: data minimisation (only
the text, its key and its visibility), purge by person or workspace, local processing only, no copies in caches or
traces. The hub owns consent and retention; the engine has to honour deletes and purges at once.

> **TODO:** Which data-protection regime does the Personal Assistant aim to respect (India's DPDP Act, GDPR-like
> rules for family abroad)? That decides retention defaults and how a purge is evidenced.
{: .prompt-warning }

## Prioritization and release scope
{: #prioritization-and-release-scope }

The order comes from one rule: **measure first, then add one stage at a time, and keep it only if the golden set
says it helps.** That gave: baseline and hybrid and cache, then the reranker, then the debug output, then the engine
choice (custom or Haystack) before anything is built on top, then the console, evals and consumers. The detailed
steps live in [Product Planning](/posts/projects/rag-platform/03-product-planning/#product-roadmap).

## Checklist
{: #checklist }

- [x] Functional requirements listed per space
- [x] Latency and quality gates written as numbers
- [x] Two-space rules written as testable business rules
- [x] Acceptance criteria phrased as checks
- [ ] Availability target and SLO agreed
- [ ] Multilingual needs of the `personal` space confirmed
- [ ] Data-protection regime for the Personal Assistant named
- [ ] Console accessibility requirements carried into task 096

{% include project-nav.html %}
