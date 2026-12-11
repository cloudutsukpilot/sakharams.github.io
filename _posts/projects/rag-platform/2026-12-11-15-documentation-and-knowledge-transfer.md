---
layout: post
title: "RAG Platform: Documentation and Knowledge Transfer"
date: 2026-12-11 00:15:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, Documentation]
description: "Where the RAG engine's knowledge lives: the engine contract, service READMEs, ADRs in the platform log, the plan, this playbook, and the engine indexing its own docs."
project: rag-platform
project_step: 15
image:
  path: /assets/img/projects/rag-platform/15-documentation-and-knowledge-transfer.webp
  alt: "RAG Platform: Documentation and Knowledge Transfer - Projects hero image"
---

There's a pleasing loop in this project: the engine's first source is this blog, so once this playbook is
published, the engine can answer questions about itself. That only works if the docs are accurate, which is why they
change in the same pull request as the code, and why this playbook is kept current phase by phase.

<!-- more -->

{% include project-nav.html %}

## Product documentation
{: #product-documentation }

| Document | Audience | Holds |
|---|---|---|
| This playbook | Readers, future me | Why, how, status, metrics, lessons |
| The engine contract (`docs/rag-engine.md`) | Developers, callers | Spaces, collections, payloads, search modes, cache, debug output, who may call, the hub contract |
| Service READMEs | Developers | Settings, response shapes, the golden set |
| Argo CD app READMEs | Operators | What the first sync creates, what must exist first, how to check |
| The plan (epic) | Me | Phases, tasks, checklists, dated comments |
| Platform ADRs | Everyone | The decisions and their alternatives |

## User guides
{: #user-guides }

The engine's users are callers, so the user guide is "how to ask": get a token for audience `rag-api` with role
`rag-ops-query`, `POST /query` with `space: ops`, optionally `answer`, `retrieval`, `top_k`, `sources`, `debug`,
`no_cache`. The portal chat and the agents' tool will hide all of that; their help text should say what the engine
knows (the blog today, platform docs later) and how fresh it is (within six hours).

## API documentation
{: #api-documentation }

FastAPI's request models define the API, and unknown fields are refused, so the docs can't drift far from the code
without a test failing. The response and debug shapes are written in the `rag-api` README. Error codes are stable
strings (`invalid_request`, `rerank_not_configured`, `debug_not_available`, `personal_space_disabled`,
`store_unavailable`, `forbidden`).

> **TODO:** Should the OpenAPI document be published to the portal's API catalogue once the portal chat calls
> `rag-api`?
{: .prompt-warning }

## Architecture documentation
{: #architecture-documentation }

[Technical Architecture](/posts/projects/rag-platform/05-technical-architecture/) holds the system diagram and the
ADR table; the ADRs themselves are in the platform's log, published in the
[Cloudutsuk Platform ADR post](/posts/projects/cloudutsuk-platform/architecture-decision-records/), so there is one
copy of each decision. The engine contract is the detailed design. The diagrams in this playbook are data files,
so they're reviewed like code.

## Deployment instructions
{: #deployment-instructions }

The order that matters (secrets, gateway keys, Keycloak callers, sync, first run, smoke test) is in
[Deployment and Go-Live](/posts/projects/rag-platform/13-deployment-and-go-live/#deployment-runbook) and in the app
READMEs, each with the exact commands and which machine they run on.

## Operations runbooks
{: #operations-runbooks }

The short runbook table is in
[Operations and Observability](/posts/projects/rag-platform/14-operations-and-observability/#operational-runbooks).
The platform's runbooks aren't indexed yet: once they are (task 090), the engine can answer "how do I re-index?"
from its own runbook, which is the point.

## Troubleshooting guides
{: #troubleshooting-guides }

The [Lessons Learned](/posts/projects/rag-platform/lessons-learned/) log is the troubleshooting guide in practice:
each entry has the symptom as it was seen (a CronJob refused with "unknown time zone", a smoke test that looked hung,
a query that took 10 s), the cause, and what to check first next time.

## Support procedures
{: #support-procedures }

There's no support desk. A problem with the engine is a task in the plan with what was seen, or a lesson once fixed.
For the `personal` space, a family member's problem reaches me through the Personal Assistant, never through the
engine's logs, which hold nothing personal to look at.

## Onboarding documentation
{: #onboarding-documentation }

For someone new (or me after a month away): read the repository README (what's where, how to run the tests), the
engine contract, then ADR 0143 and 0144. The epic's open tasks say what's next. The tests are the fastest way to see
the rules: `test_tenancy.py` is the `personal` filter in executable form.

## Training materials
{: #training-materials }

The [interview questions](/posts/projects/rag-platform/interview-questions/) post walks through the system from four
roles, which doubles as training. The predecessor lab, [RAG on Cloud](/tags/rag-on-cloud/), explains the same
pipeline on managed services and is a gentler start for someone new to RAG.

## Checklist
{: #checklist }

- [x] One contract document, changed with the code
- [x] ADRs in one log, linked, not copied
- [x] Lessons logged as they happen
- [ ] Platform runbooks indexed so the engine can answer about itself (task 090)
- [ ] Decision on publishing the OpenAPI document

{% include project-nav.html %}
