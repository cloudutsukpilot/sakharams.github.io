---
layout: post
title: "RAG Platform: Vision and Business Context"
date: 2026-12-11 00:01:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, Vision, Strategy]
description: "Why the homelab platform builds one RAG engine for two very different readers, the platform's agents and a family assistant, and how it measures success."
project: rag-platform
project_step: 1
image:
  path: /assets/img/projects/rag-platform/01-vision-and-business-context.webp
  alt: "RAG Platform: Vision and Business Context - Projects hero image"
---

Three things on the platform wanted to "ask the docs" at the same time: the portal chat, the wardens agents that
write incident reports, and the Personal Assistant that a family will use for its own records. Building three
retrieval stacks would have tripled the work and split every improvement three ways. RAG Platform is the answer I
chose: one engine, built once, with two spaces that are never allowed to meet.

<!-- more -->

{% include project-nav.html %}

## Business problem and opportunity
{: #business-problem-and-opportunity }

The Cloudutsuk Platform has well over a thousand published posts, a long ADR log and a growing pile of runbooks and
incident reports. Finding "why did we pick Zot over Harbor" or "what fixed the k3d DNS worker limit" means
remembering which post it was in. The agents have it worse: they can't remember anything at all, so every root-cause
report starts from zero.

At the same time the Personal Assistant needs the same pipeline (chunk, embed, index, retrieve, cite) for text that
is financial, medical and partly about children. That data must never sit next to platform documents, never reach
a model outside the homelab and never land in a cache or trace.

The opportunity is that retrieval is the same job in both places. If the boundary between the two kinds of data is
built into the engine (separate stores, separate keys, separate token realms, a filter only the server writes), one
codebase can serve both, and every quality gain (hybrid search, a reranker, evaluations) is paid for once.

The earlier [RAG on Cloud](/tags/rag-on-cloud/) lab built the same idea on managed Azure services. This project is
its self-hosted successor: local models, local stores, and numbers measured on the homelab's own hardware.

## Goals, objectives, and expected outcomes
{: #goals-objectives-and-expected-outcomes }

| Goal | Objective | How I'll know |
|---|---|---|
| One engine for every reader | `rag-ingest` and `rag-api` serve the portal, the agents and the Personal Assistant | Each consumer calls `rag-api`; no second retrieval stack exists |
| Measured quality | No retrieval change ships without golden-set numbers | recall@5 and MRR@10 committed with every change, nightly after (task 099) |
| Two spaces that never meet | `ops` and `personal` apart in store, key, token, cache and traces | Tests prove a `personal` query leaves nothing in Redis, logs or spans |
| Private by construction | Models only local, secrets only in OpenBao | No external model endpoint in any config |
| Cheap to run | Models scale to zero when idle | GPU memory is free when nobody asks |

The expected outcome for the platform is that an operator or an agent gets an answer with numbered citations in
well under two seconds, and that the Personal Assistant can switch on its own space without touching a line of the
engine.

## Stakeholders, sponsors, and decision-makers
{: #stakeholders-sponsors-and-decision-makers }

This is a one-person project: I'm the owner, the architect and the only engineer, so "stakeholders" are really
the systems that depend on the engine and the people behind them.

| Stakeholder | Interest | Decides |
|---|---|---|
| Me, as platform owner | A retrieval engine I can trust and debug | Every ADR, model choice and gate |
| Operators (also me) | Answers with sources about the platform | What goes into `ops` |
| Wardens agents | A read-only knowledge tool over `ops` | Nothing; they get a grant or not |
| Personal Assistant users (a family, later others) | Their records searched only for them | Nothing in the engine; the hub decides who reads what |
| Readers of this blog | The blog is the first `ops` source | Nothing |

Model choices (ADR 0010) and anything that adds load to the DGX Spark are owner decisions, recorded in the
platform's ADR log. Serving the reranker was one: I chose Qwen3-Reranker-0.6B on 2026-12-11.

## Target users and personas
{: #target-users-and-personas }

- **The operator.** Knows the platform, forgets details. Asks "how do idle models scale to zero?" and wants the
  post, the paragraph and the answer, with a link. Reads through the portal chat or the console.
- **The agent.** A wardens agent writing a root-cause report. Calls `rag-api` through an MCP tool, never sees a
  browser, treats every passage as untrusted input. Needs stable, citable chunks.
- **The family member.** Uses the Personal Assistant, never sees this engine. Their question reaches `rag-api`
  only through the hub's API, with their own token, inside one workspace.
- **The engine's operator (me, again).** Wants to see why a query returned what it did: which side found it,
  what the reranker did, whether the cache answered. That's the debug output and the future console.

> **TODO:** Who besides the owner's family will use the Personal Assistant, and when? That sets when the
> `personal` space's second Qdrant needs real capacity planning.
{: .prompt-warning }

## Success metrics and business KPIs
{: #success-metrics-and-business-kpis }

The metrics I actually track are retrieval metrics, because they're the ones I can measure today:

| Metric | Baseline | Now (2026-12-11) | Target |
|---|---|---|---|
| recall@5, live, 52 questions | 0.942 (hybrid) | 0.981 (hybrid + reranker) | Never below the accepted baseline |
| MRR@10, live, 52 questions | 0.848 (hybrid) | 0.933 (hybrid + reranker) | At least hybrid's |
| Warm p95 of `POST /query`, no answer | 0.07 s (hybrid) | 0.17 s (with reranker) | Under 1.5 s |
| Cache hit on a paraphrase | none (no cache) | hit at 0.94 to 0.96 similarity | Hit without serving a wrong answer |

The full history, offline and live, is in [Quality Assurance](/posts/projects/rag-platform/10-quality-assurance/#metrics-before-and-after).

Business KPIs in the classic sense (adoption, time saved) only make sense once there are consumers.

> **TODO:** What usage would count as success once the portal chat and `mcp-rag` exist: queries a week, the share
> of wardens RCAs that cite a runbook, or something else?
{: .prompt-warning }

## Scope, assumptions, constraints, and dependencies
{: #scope-assumptions-constraints-and-dependencies }

**In scope:** ingestion of Markdown sources (the blog first), hybrid retrieval with a reranker, citations, an
optional answer for `ops`, the answer cache, the `personal` space's push API and tenant filter, a debug output, an
operator console, nightly evaluations, and the consumers (portal chat, `mcp-rag`, Hermes).

**Out of scope for now:** PDFs and Office files (a Docling job waits for the first such source, task 104),
restricted `ops` sources with per-role filtering (task 105), streaming answers, and any model outside the homelab.

**Assumptions:** every `ops` source is public or internal; the hub computes the user's scope correctly; one
person's time, in weeks, not sprints.

**Constraints:** the DGX Spark's 128 GB of unified memory is shared by chat, embeddings, image and video models,
so the reranker had to fit a 0.06 GPU-memory slice and scale to zero. GitHub Free means no environment approvals.

**Dependencies:** the `ai` and `gpu` clusters, LiteLLM, Keycloak, OpenBao, Zot, Argo CD and the ARC runners, all
shared with the rest of the [Cloudutsuk Platform](/tags/cloudutsuk-platform/).

## Checklist
{: #checklist }

- [x] Problem stated: three consumers, one retrieval job, two kinds of data
- [x] Goals tied to measurable retrieval metrics
- [x] Two-space boundary written down as a goal, not an implementation detail
- [x] Predecessor ([RAG on Cloud](/tags/rag-on-cloud/)) linked and its lessons reused
- [ ] Usage KPIs agreed for when consumers exist
- [ ] Personal Assistant user base and timeline confirmed
- [x] Engine choice settled (custom engine kept, ADR 0149, 2026-12-13)

{% include project-nav.html %}
