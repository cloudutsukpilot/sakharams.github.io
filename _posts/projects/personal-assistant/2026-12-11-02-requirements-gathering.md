---
layout: post
title: "Personal Assistant: Requirements Gathering"
date: 2026-12-11 00:02:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, Requirements, Analysis]
description: "What Personal Assistant must do and must never do: exact answers with citations, isolation between families, masking by default, local models."
project: personal-assistant
project_step: 2
image:
  path: /assets/img/projects/personal-assistant/02-requirements-gathering.webp
  alt: "Personal Assistant: Requirements Gathering - Projects hero image"
---

The functional list for Personal Assistant is short; the list of things it must never do is longer. Most of the
requirements below are negative ones: never return another family's row, never show a value the person hasn't
unlocked, never state a number the tools didn't return, never send real data to a model outside the homelab.
They're written as testable sentences because every one of them has a test today.

<!-- more -->

{% include project-nav.html %}

## Functional requirements
{: #functional-requirements }

Grouped by the part of the system that owns them:

| Area | Requirement | State (2026-12-11) |
|---|---|---|
| Collect | Pull each source app's export by cursor, validate every page against the contract, upsert idempotently, apply tombstones | Built (collector) |
| Collect | "Sync now" for one of my own sources | Built as a request row the collector runs |
| Store | Keep the raw record and typed views per domain (finance, jobs, tasks, meetings, calendar) | Built |
| Graph | Link people, companies, accounts, places and projects named by records | Built from structured records |
| Ask | Answer a question from my own data with exact figures and citations, streamed | Built (library and API), not deployed |
| Browse | Timeline with filters, a family view, an entity page | API built; screens built behind a flag that is off |
| Mask | Mask personal and financial values everywhere; reveal one value after a passkey step-up | Server built; Keycloak step-up not configured |
| Family | Workspaces, members, invites, consent, forget, export, retention | Built in the database and API |
| Later | Mail, chat, health and planning trackers, weekly insights, links from free text | Planned phases |

## Non-functional requirements
{: #non-functional-requirements }

| Quality | Requirement | How it's checked |
|---|---|---|
| Isolation | A query as one user never returns another workspace's rows | Database tests as every member of two families |
| Privacy | With redaction on, no API response holds a real value | Leak tests over every tool, every route and the assistant |
| Grounding | Every number, date and time in an answer occurs in this turn's tool results | The grounding check in the assistant; golden runs |
| Model locality | Only allowlisted local models are called, and an answer from any other model is dropped | Allowlist checked before the call and on the reply |
| Idempotency | Running a sync twice writes nothing | Collector tests |
| Graph speed | A 2-hop walk under 200 ms at p95 on a million links | Benchmark, met on 2026-12-10 |
| Bounded cost | At most six model calls per question, time budgets, a per-user rate limit | Unit tests with a scripted model |
| Telemetry | No personal value in logs, traces, audit events or the answer cache | Tests over log lines and audit rows |

> **TODO:** What availability is acceptable for the family once deployed? The homelab has no second site, and the
> assistant shares one GPU host with everything else. A stated target would set the alerting in area 14.
{: .prompt-warning }

## User journeys and use cases
{: #user-journeys-and-use-cases }

Four journeys cover most of the design. They're written with the demo family because that's what the tests use.

1. **Ask a money question.** Asha asks "How much did we spend on groceries last month?" The assistant calls the
   spending tool, the answer shows `₹•••` with a citation chip, and the eye reveals the figure after a passkey
   prompt. It hides again after 30 seconds.
2. **Follow a thread across apps.** Asha asks what her interview trip cost. The answer walks from the company in
   her application to the meetings and the three payments of the trip, and cites each record.
3. **Look at the family.** Ravi opens the family view: shared spending, the calendar and Mira's progress. His own
   private records aren't there, and neither are Asha's.
4. **Forget.** Asha withdraws a source. Its rows, graph links and queued vector deletes go in one transaction, and
   a later sync doesn't bring them back.

There's a deliberate fifth: **the surprise**. Ravi buys Mira's birthday gift and shares the payment with Asha only.
It's in the demo data to prove that "shared with named members" holds inside one family.

## Acceptance criteria
{: #acceptance-criteria }

Each task in the plan has a *Done when* list, and the ones that are ticked are backed by a test. A few that define
the project:

- [x] A query as one user never returns another workspace's rows (tested).
- [x] Running a sync twice changes nothing.
- [x] No API response holds a real value with redaction on (tested over every route).
- [x] "Everything about a company" returns the application, the meetings and the payments.
- [x] A 2-hop graph query runs under 200 ms on one million edges.
- [ ] Argo CD shows the hub's apps Synced and Healthy, and Kyverno admits every pod without exceptions.
- [ ] An answer streams with citations on the phone.
- [ ] A revealed value masks again after 30 s on the real screens.
- [ ] The leak check runs over the real screens in CI and fails on a planted leak.

The unticked ones are all waiting on the deployment; see [Product Planning](/posts/projects/personal-assistant/03-product-planning/#product-roadmap).

## Business rules
{: #business-rules }

The rules that the database or the server enforce, not the UI:

- A row is visible to a member of its workspace when they own it; when its owner is a **child** of that workspace and
  they're its owner or an adult; when it's shared with the workspace; or when they're named on it.
- **A child can never be an owner**, and can't consent for themself: an adult of the workspace gives the child's
  consent. A trigger refuses the owner role for a child in any workspace.
- **No collection without consent:** the collector skips a source whose member has no active `collect` consent.
- **Work data is always private**, never in the family view or insights.
- **Money is never a decimal:** minor units (paise) plus an ISO 4217 currency.
- **Unclassified means hidden:** a field without a privacy class is masked until revealed.
- **The model never chooses whose data it reads:** no tool takes a user, a workspace or SQL.

## Reporting and analytics requirements
{: #reporting-and-analytics-requirements }

Two kinds of reporting, kept apart on purpose:

- **For the person:** answers, the timeline, the family view and, later, a weekly summary with sources (phase 80).
  Comparisons of hidden totals come back as a rank and an "unusual" flag, never a figure, so the screen can say
  "September was unusual" without revealing an amount.
- **For the operator:** counts, codes and durations only. A sync ends as one audit event and one log line with
  record counts per entity and a status; the assistant writes one audit event per question with tool names and
  counts. Neither holds a value from a record.

> **TODO:** Which operator metrics go on a dashboard first (sync age per source, golden scores, questions per day)?
> Task 014 plans them; nothing is exported to the metrics stack yet.
{: .prompt-warning }

## Accessibility and localization requirements
{: #accessibility-and-localization-requirements }

The front end lives in flashy, which is a phone-first installed web app, so the hub's screens inherit its layout.
The masking design has an accessibility angle that's easy to miss: a masked value must still be readable as
"hidden amount" by a screen reader, and the eye button must say what it reveals.

Localization is narrow by design. Money is shown in rupees from minor units, dates in the hub's time zone
(+05:30), and the assistant answers in English. Per-user time zones are on the list of what's left.

> **TODO:** Is any family member likely to need a language other than English in answers, or larger text by
> default on the hub's screens?
{: .prompt-warning }

## Regulatory, legal, and compliance requirements
{: #regulatory-legal-and-compliance-requirements }

The architecture names **India's DPDP Act 2023** as the law that applies, and the design follows it:

| DPDP requirement | Where it lands |
|---|---|
| Consent per purpose | `consents` rows per user, purpose and source; collection checks it every run |
| Verifiable parental consent for a child | An adult of the workspace gives the child's consent; a child can't |
| Deletion on request | `POST /v1/forget` and retention per app; deletes propagate to the graph and vectors |
| Breach notification | Not designed yet |

Two outside rules matter later: Gmail's read scopes need Google's verification and a yearly security assessment
past 100 users, and WhatsApp has no official API for personal chats, so each user accepts the bridge's risk before
pairing.

> **TODO:** The data-handling policy (task 003) is in progress. What's the breach-notification step and who gets
> notified? That belongs in the policy before any outside family joins.
{: .prompt-warning }

## Prioritization and release scope
{: #prioritization-and-release-scope }

The owner set the first slice on 2026-12-09: **the owner's own data with Ask and redaction**, on a multi-tenant
schema from day one but with only the owner signed in. It's built as a thin line end to end, then widened:

1. One source end to end: contract, store, demo family, collector, one export, tools and assistant, sign-in, Ask,
   masking and the eye.
2. Text and safety: minimal RAG, deploy and CI, the hidden-instruction guard, masked answers, the leak check, the
   golden set, metrics.
3. Widen: the realm, workspaces, tokens in OpenBao, calendars, forget, the other exports.

Then the family, then other families (after the policy, capacity and encryption tasks), then mail and chat, then
the graph from text. The detailed order is in [Product Planning](/posts/projects/personal-assistant/03-product-planning/#mvp-definition).

## Checklist
{: #checklist }

- [x] Every functional requirement maps to a task in the plan
- [x] The negative requirements (isolation, privacy, grounding) each have a test
- [x] Business rules live in the database or server, not in the UI
- [ ] An availability target is agreed for the deployed hub
- [ ] The data-handling policy includes breach notification
- [ ] Operator metrics are chosen and exported
- [ ] Screen-reader labels for masked values are checked on the real screens

{% include project-nav.html %}
