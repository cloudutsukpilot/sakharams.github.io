---
layout: post
title: "Personal Assistant: Lessons Learned"
date: 2026-12-11 00:40:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, Lessons Learned, Troubleshooting]
description: "What went wrong while building Personal Assistant: masked answers that read badly, multi-hop questions, triggers in D1, migrations and flaky paging."
project: personal-assistant
project_lessons: true
image:
  path: /assets/img/projects/personal-assistant/lessons-learned.webp
  alt: "Personal Assistant: Lessons Learned - Projects hero image"
---

Most of what cost time on Personal Assistant so far wasn't infrastructure. It was the assistant answering correctly
and still reading badly once values were masked, questions that needed a hop no tool could take, and a handful of
small traps in the source apps' exports. Each entry here records one of them as it was fixed (or, once, as it was
found), so it costs nothing the second time.

<!-- more -->

{% include project-nav.html %}

## How this log works
{: #how-this-log-works }

- One entry per problem that took real time or would bite again: what was **seen**, the actual **cause**, the
  **fix** that went in, and the **lesson** to apply next time.
- Entries are added during the build, in the same change as the fix, and never rewritten later. The newest is
  first. Where a lesson touched a decision, it links to the matching
  [architecture decision record](/posts/projects/personal-assistant/architecture-decision-records/).
- The step names match the [roadmap](/posts/projects/personal-assistant/03-product-planning/#product-roadmap), so
  you can see where in the build each one happened. Every example uses the invented demo family; nothing here
  comes from real personal data.
- The before and after numbers of the assistant's evaluations are collected in one place:
  [Metrics, before and after](/posts/projects/personal-assistant/10-quality-assurance/#metrics).

## Log
{: #log }

{% include project-lessons-log.html project="personal-assistant" %}

{% include project-nav.html %}
