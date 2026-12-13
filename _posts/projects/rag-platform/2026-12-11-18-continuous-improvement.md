---
layout: post
title: "RAG Platform: Continuous Improvement"
date: 2026-12-11 00:18:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, Continuous Improvement]
description: "How the RAG engine keeps getting better: one measured stage at a time, a golden set that grows with every complaint, and a Haystack comparison before anything more is built."
project: rag-platform
project_step: 18
image:
  path: /assets/img/projects/rag-platform/18-continuous-improvement.webp
  alt: "RAG Platform: Continuous Improvement - Projects hero image"
---

The engine's whole improvement loop fits in one sentence: add a stage, measure it on the golden set, keep it only if
it helps. In its first two days that loop moved MRR@10 on the blog questions from 0.768 to 0.982 offline, and from
0.848 to 0.933 on the live set. The next improvements are harder to measure, which is why the next big step is a
measurement, not a feature.

<!-- more -->

{% include project-nav.html %}

## Product analytics
{: #product-analytics }

Today the analytics are the engine's metrics: queries by space, modes and fallbacks, cache hit rate. What I'd add
once there are consumers: which sources answer most often, questions with no good passage (a low top score), and
answers with no citation. Those three point at missing docs, not at the engine.

## User feedback
{: #user-feedback }

The best feedback channel is "it didn't find X". Each such report becomes a golden question first (the question, the
post it must come from, its tags), then a fix that moves the score. The portal chat should have a thumbs-down that
files exactly that.

> **TODO:** Should the portal chat collect thumbs-up/down and store them (without the question text) for the
> golden set's next questions?
{: .prompt-warning }

## Retrospectives
{: #retrospectives }

Short and written: what the lessons log says after each phase. The first two days gave eight entries; the patterns
worth remembering:

- Cold starts look like hangs ([L003](/posts/projects/rag-platform/lessons-learned/#lesson-l003)) and like slow
  queries ([L006](/posts/projects/rag-platform/lessons-learned/#lesson-l006)). Scale to zero has a user-visible price.
- Scripts that touch secrets must read before they write ([L002](/posts/projects/rag-platform/lessons-learned/#lesson-l002)).
- The pinned vLLM build decides which models are possible, not the leaderboard
  ([L005](/posts/projects/rag-platform/lessons-learned/#lesson-l005)).
- Index design choices are privacy choices too: where IDF is counted decided which space gets sparse vectors
  ([L004](/posts/projects/rag-platform/lessons-learned/#lesson-l004)).

## Reliability reviews
{: #reliability-reviews }

What I'd review each phase: the fallback rates (how often rerank fell back, how often hybrid did), the cache's error
count, how long since each source last finished a run, and any non-zero `personal` drop count. The first review's
finding is already known: a cold reranker cost every query 10 seconds and was reported wrongly; the fix (a cooldown
and the fallback in the response) makes it one query, checked live on 2026-12-12 (the second cold query answered in 0.06 s). The next one: a query
after the embedding model scaled to zero still waits about 75 s.

## Cost optimization
{: #cost-optimization }

Money isn't the constraint; memory on the Spark is. The reranker took a 0.06 slice and scales to zero, and the
choice of a 0.6B model over larger rerankers kept it small. The cache is the biggest saver: a hit skips the
embedding model, Qdrant, the reranker and the chat model.

> **TODO:** Measure the cache hit rate once real traffic exists; that number decides whether the 24-hour TTL and the
> 0.92 threshold are right.
{: .prompt-warning }

## Security reviews
{: #security-reviews }

Before the `personal` space goes live: a review of the filter and token code by someone other than its author, a
STRIDE pass on the console, and a check that no grant, network path or log line breaks the two-space rule. After
that, at every new consumer.

## Architecture reviews
{: #architecture-reviews }

The last one was the engine choice (2026-12-13): Haystack rebuilt on the same Qdrant, models and golden set, both engines
scored on quality, latency, ingest, code owned, dependencies, upgrade effort, operations, the two-space rules and
privacy. The rule was agreed before measuring: move only if Haystack is at least as good on quality and latency,
passes every two-space and privacy check, and owns clearly less code for full parity (about a third less), with
acceptable dependencies. Whatever wins must keep the `personal` push API, the server-built tenant filter and the
two-Qdrant split, with the same tests. That's not a criterion; it's a requirement. Haystack matched quality and
latency but owned only 9% less code and kept no personal-space rule itself, so I kept the custom engine (ADR 0149).

## Roadmap refinement
{: #roadmap-refinement }

With the engine choice made, the order is console, evals, consumers. I'd revisit it if a consumer turns up sooner (the
wardens agents' RCAs would gain most from runbooks being indexed, task 090, which is blocked on a read path for a
private repository). The backlog's triggers (a PDF source, a restricted source) can jump the queue when they happen.
Every change lands in the [roadmap](/posts/projects/rag-platform/03-product-planning/#product-roadmap) first.

## Decommissioning and end-of-life planning
{: #decommissioning-and-end-of-life-planning }

Haystack didn't win (ADR 0149), so the custom engine stays and there is no migration to plan. If the platform itself
ends, the `personal` space's purge API is the last call: every record removed by workspace, then the second Qdrant's
volume deleted. Nothing in the engine is a source of truth, so ending it loses nothing that can't be rebuilt.

## Checklist
{: #checklist }

- [x] Every stage kept or dropped on numbers
- [x] Lessons logged and reviewed per phase
- [x] The engine choice has a written rule before measurement
- [ ] Feedback from consumers feeds the golden set
- [ ] Cache hit rate measured on real traffic
- [ ] Independent review of the `personal` code before go-live

{% include project-nav.html %}
