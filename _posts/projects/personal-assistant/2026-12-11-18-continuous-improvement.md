---
layout: post
title: "Personal Assistant: Continuous Improvement"
date: 2026-12-11 00:18:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, Improvement, Retrospective]
description: "How Personal Assistant gets better: golden runs with a held-out set nobody tunes on, lessons logged as they happen, and a roadmap refined phase by phase."
project: personal-assistant
project_step: 18
image:
  path: /assets/img/projects/personal-assistant/18-continuous-improvement.webp
  alt: "Personal Assistant: Continuous Improvement - Projects hero image"
---

The improvement loop on Personal Assistant is already running, even though nothing is deployed: ask the golden
questions, read the transcripts of the tuned set, fix the general cause (a missing tool, a filter, a prompt rule),
ask again, and only then ask the held-out set once. That loop took the masked multi-hop held-out score from 2 of 9 to
8 of 9 without anyone ever reading a held-out transcript.

<!-- more -->

{% include project-nav.html %}

## Product analytics
{: #product-analytics }

Today's analytics are evaluation results, not usage: the dated scores in
[Metrics](/posts/projects/personal-assistant/10-quality-assurance/#metrics). Once deployed, I'd add a small set of
usage signals, all counts with no content: questions per week, the share answered "not found", the share with a
citation opened, and reveals per answer. "Not found" rising is the earliest sign that a source has gone stale or a
question type has no tool.

## User feedback
{: #user-feedback }

The feedback channel built into the design is the entity page's *Wrong link* and *Split*: a person correcting the
graph, recorded as a row that the tools read. Both are built (2026-12-13): a wrong link is a mark of one person's
that hides the link for them, removes the links their own notes gave and keeps the nightly extraction from making them
again, with tests that one person's mark never hides another person's links. Other feedback is the family telling
me, and each real complaint becomes a golden question so it's measured from then on.

> **TODO:** Should answers get a thumbs up or down? It's cheap to add, but a rating stored next to a question is
> personal data too, and the question text must not be kept.
{: .prompt-warning }

## Retrospectives
{: #retrospectives }

The retrospective is the [lessons log](/posts/projects/personal-assistant/lessons-learned/), written as things happen.
Three themes from the first three days, and one from document intake (2026-12-17):

- **Masked answers need their own measure.** Right after the reveal isn't enough; "reads poorly" caught 17 answers
  that would have looked broken on screen ([L001](/posts/projects/personal-assistant/lessons-learned/#lesson-l001)).
- **Missing hops are missing tools.** Multi-hop questions improved when the tools matched the hop, not when the
  prompt got longer ([L002](/posts/projects/personal-assistant/lessons-learned/#lesson-l002)).
- **Small integration traps are worth writing down**: a semicolon splitter, a duplicate migration timestamp, a test
  fixture that assumed a schema didn't exist, an ordering tie
  ([L003](/posts/projects/personal-assistant/lessons-learned/#lesson-l003) to
  [L006](/posts/projects/personal-assistant/lessons-learned/#lesson-l006)).
- **Check what the model was given before tuning the prompt.** In document intake, a field name that read as an
  instruction (`total_minor`), OCR that joined words at a low resolution and a photo's slant that split a label from
  its value were all fixed outside the model, in the request or the text it read
  ([L038](/posts/projects/personal-assistant/lessons-learned/#lesson-l038) to
  [L040](/posts/projects/personal-assistant/lessons-learned/#lesson-l040)).

## Reliability reviews
{: #reliability-reviews }

Once the hub runs, a monthly look at sync outcomes per source, the outbox, the assistant's errors and latency, and
the golden set's trend. The question each review answers: is anything quietly getting worse? A source that fails
one night is noise; one that fails every Tuesday is a bug in its export.

## Cost optimization
{: #cost-optimization }

Cost is GPU time. The levers, in the order I'd pull them: fewer model rounds per question (the tools that answer a
hop directly cut rounds), a faster model where quality allows (the golden set decides: the faster model lost nine
questions), and a per-user rate limit and queue so one person can't starve the others. There's deliberately no
answer cache on personal data.

## Security reviews
{: #security-reviews }

Each new tool, route or screen gets the same review before merge: does it take a user, a workspace or SQL from the
caller (it must not); does its result go through the masker; is it covered by the leak tests; does it log anything
but counts? A planned outside review point is before the first outside family: encryption at rest, the data policy,
the untrusted-content guard and the Playwright leak check over the screens.

## Architecture reviews
{: #architecture-reviews }

Architecture is reviewed when a decision is challenged by evidence, and the outcome is a new ADR. Examples so far:
ADR 0012 (exact keys, merges as rows, one thing per reader) came out of building the graph, and the phase 15 fold
moved the RAG explorer to the RAG Platform plan when it became clear it served the platform more than the hub. The
next review I expect is the storage of conversation history, which changes what personal data the hub keeps.

## Roadmap refinement
{: #roadmap-refinement }

Phases are refined when they start: the step tables in
[Product Planning](/posts/projects/personal-assistant/03-product-planning/#product-roadmap) show today's plan, and a
step keeps its number when it's split. On 2026-12-11 the next unblocked work is the embeddings into the `personal`
space (after the deployment), the corrections table for *Wrong link* and *Split*, the golden set on a schedule, and
the calendar source once the owner's decisions are made.

## Decommissioning and end-of-life planning
{: #decommissioning-and-end-of-life-planning }

Ending the hub should leave nothing behind, and the forget design already does most of it: every person can export
their data and forget it, and forgets propagate to the graph and the vectors. End of life would be: give each family
their export, forget every workspace, delete the database, the `personal` Qdrant, the backups on the Spark and the
OpenBao paths, remove the Keycloak realm, and switch off each app's export (they answer 404 without their settings).
The source apps keep working on their own; the hub never owned their data.

## Checklist
{: #checklist }

- [x] The golden loop runs with a tuned set and a held-out set reported as counts only
- [x] Lessons are logged as they happen
- [x] Decisions changed by evidence become ADRs
- [ ] Usage signals (counts only) after the deployment
- [x] *Wrong link* and *Split* as the feedback channel (built; the phone check is left)
- [ ] A monthly reliability review once deployed
- [ ] A decommissioning runbook

{% include project-nav.html %}
