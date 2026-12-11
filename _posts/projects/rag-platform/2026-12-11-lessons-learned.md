---
layout: post
title: "RAG Platform: Lessons Learned"
date: 2026-12-11 00:40:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, Lessons Learned, Troubleshooting]
description: "What went wrong while building the RAG engine: cold starts that looked like hangs, keys that couldn't be read back, a reranker the serving build couldn't run, and more."
project: rag-platform
project_lessons: true
image:
  path: /assets/img/projects/rag-platform/lessons-learned.webp
  alt: "RAG Platform: Lessons Learned - Projects hero image"
---

The engine went live in a day and got hybrid search, a cache and a reranker the next, and most of the time that
went into it went into the things below: a CronJob the cluster refused, gateway keys stranded by an expired token, a
smoke test that looked hung because a model was asleep. Each entry records one such problem as it was fixed, so it
costs nothing the second time.

<!-- more -->

{% include project-nav.html %}

## How this log works
{: #how-this-log-works }

- One entry per problem that took real time or would bite again: what was **seen**, the actual **cause**, the
  **fix** that went in, and the **lesson** to apply next time.
- Entries are added during the build, in the same change as the fix, and never rewritten later. The newest is
  first. Where a lesson touched a decision, it names the platform ADR, published in the
  [Cloudutsuk Platform ADR post](/posts/projects/cloudutsuk-platform/architecture-decision-records/).
- The step names match the [roadmap](/posts/projects/rag-platform/03-product-planning/#phase-0-steps), so you can
  see where in the build each one happened.
- Open problems stay open here until they're fixed; L006 is one.

## Log
{: #log }

{% include project-lessons-log.html project="rag-platform" %}

{% include project-nav.html %}
