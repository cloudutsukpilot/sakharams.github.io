---
layout: post
title: "Personal Assistant: Vision and Business Context"
date: 2026-12-11 00:01:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, Vision, Business]
description: "Why a family's own data needs one private place and an assistant that answers about it with citations, on local models only."
project: personal-assistant
project_step: 1
image:
  path: /assets/img/projects/personal-assistant/01-vision-and-business-context.webp
  alt: "Personal Assistant: Vision and Business Context - Projects hero image"
---

"How much did we spend on groceries last month?" sounds like a simple question until you notice the answer is
spread across a bank alert in mail, an expense app, a shared calendar and a chat thread, and that the person asking
has a partner and a child whose data is in the same apps. Personal Assistant is my attempt to answer that kind of
question properly: from the family's own records, with the exact figure, a citation for every claim, and nothing
ever sent to a model outside the homelab.

<!-- more -->

{% include project-nav.html %}

## Business problem and opportunity
{: #business-problem-and-opportunity }

The problem is fragmentation. I already run a handful of small apps for my own life: an expense tracker fed by bank
alerts, a task board with meeting notes, a job-search agent, a child's learning app, a calendar reader and a
flashcards app. Each one is good at its job, and none of them can answer a question that crosses two of them:
"which company did I interview with in October, and what did the trip cost?"

The opportunity is that I control every one of those apps, so I can make each one export its data in one shape
instead of scraping it. That turns the hard part (integration) into a contract, and leaves the interesting parts:

- **A structured store** where "how much" is a SQL sum, not a guess from similar-looking text.
- **A knowledge graph** that knows the recruiter in a meeting, the company in an application and the merchant on a
  cab receipt are linked.
- **An assistant** that uses those as tools and is not allowed to say a number it wasn't shown.

The non-obvious part is privacy. The minute a second person's data is in the system, "it's only me" stops being a
security model. So the project starts multi-tenant and masked, even while only one person uses it.

## Goals, objectives, and expected outcomes
{: #goals-objectives-and-expected-outcomes }

These are the plan's goals, as written in the project's epic, with what "done" looks like for each:

| Goal | What it means in practice |
|---|---|
| Answer any question about a user's own data, with exact numbers and citations, using local models only | Every number in an answer is found in a tool result; every claim cites a record; the gateway key only reaches local models |
| One RAG engine shared with the platform, with the `personal` space never reachable by platform agents | Text search uses the shared engine's `personal` space; the ops agents can't get a grant to it |
| A knowledge graph that links records across every source | "Everything about a company" returns the application, the meetings and the payments |
| Families share what they choose; private stays private; forget works everywhere | Row-level security in the database decides; a forget removes rows, graph items and vectors |
| Safe to demo: masked by default, revealed one value at a time | Every screen and answer is masked until the person unlocks one value with a passkey |

The outcome I care about most is trust: an answer you can check in one click, or an honest "I couldn't find that
in your data".

## Stakeholders, sponsors, and decision-makers
{: #stakeholders-sponsors-and-decision-makers }

This is a personal project, so the org chart is short, but the roles still matter because the users aren't all the
same person:

| Role | Who | Decides |
|---|---|---|
| Owner and sponsor | Me | Scope, every ADR, the order of phases, anything that needs money or a secret |
| Builder | Me | Code, tests, docs; nothing merges without passing CI |
| Family members | The adults and the child in a workspace | What they share; adults consent for the child |
| Other families | Invited later | Only their own workspace; they never see anyone else's |
| The platform | The homelab's shared services (identity, secrets, models, GitOps) | Their own rules apply (Kyverno, OpenBao, Argo CD) |

Decisions are recorded with a date and "owner" in the plan and as ADRs: for example, the owner's 2026-12-11 call
that the strict citation rule stays and that the held-out evaluation set is reported as counts only.

## Target users and personas
{: #target-users-and-personas }

The project has its own invented family for everything that needs a person: tests, evaluations, screenshots and
this playbook. They're the personas too.

| Persona | Role | What they want from it |
|---|---|---|
| **Asha Demo** | Adult, the workspace's owner; job-hunting, works at an invented company | "What did my interview trip cost?", "What's due next week?", without her work records ever showing to anyone else |
| **Ravi Demo** | Adult; runs the house move and most household payments | "How does September compare with a normal month?" (it was the move), "Who do we pay rent to?" |
| **Mira Demo** | Child; school and swimming | Her lessons and tasks; she sees only what the family shares, and her own data is visible to the two adults |

Everything about them is fake and made to look fake: "Sample Grocers", phone numbers from a reserved drama range,
account numbers that start with `DEMO`. A fourth persona matters too: **the outside family**, who'll be invited
only after the encryption and capacity decisions are made.

## Success metrics and business KPIs
{: #success-metrics-and-business-kpis }

The project is measured mostly by the assistant's answers on a fixed question set over the demo family, because
that's the part that can be wrong in a convincing way. The scoring is strict on purpose: every expected number must
be stated exactly, and **a single cited record outside the answer's supporting records fails the answer**.

| KPI | Latest (2026-12-10) | Where it's tracked |
|---|---|---|
| Tuned questions right, masking off | 57 / 57 | [Metrics](/posts/projects/personal-assistant/10-quality-assurance/#metrics) |
| Tuned questions right after reveal, masking on | 55 / 57 | Same |
| Held-out questions (never tuned on), first twelve | 12 / 12, masking off and on | Same |
| Held-out multi-hop questions | 7 / 9 masking off, 8 / 9 masking on (from 5 / 9 and 2 / 9) | Same |
| Sensitive values in any answer before a reveal | None found by the leak tests | [Security testing](/posts/projects/personal-assistant/06-security-and-privacy/#security-testing-and-incident-response) |

> **TODO:** Which usage KPIs count once the hub is deployed for the family: questions asked per week, the share of
> answers with a citation clicked, or reveals per answer? None is measured yet because nothing is deployed.
{: .prompt-warning }

## Scope, assumptions, constraints, and dependencies
{: #scope-assumptions-constraints-and-dependencies }

**In scope (v1 plan):** every source for every user (expenses, jobs, tasks, meetings, calendars, mail, chat, a
child's learning, health and planning trackers, work data in a private space), answers plus weekly insights, a
knowledge graph, server-side redaction, family workspaces and invited families.

**Constraints that shape everything:**

- **Local models only** for personal data (ADR 0001). The homelab has one GPU host for chat models, so capacity is
  a real limit and there's a capacity check before any family is invited.
- **Homelab hosting.** The hub runs on the homelab's `ai` cluster; two of the source apps keep their data in
  Cloudflare D1 (ADR 0009), so answers do pass through a cloud in transit.
- **India's DPDP Act 2023** applies: consent per purpose, verifiable parental consent for a child, deletion on
  request, breach notification.

**Dependencies:** the shared RAG engine (its own <a href="/tags/rag-platform/" data-proofer-ignore>RAG Platform playbook</a>),
the homelab's Keycloak, OpenBao and model gateway, and the platform-as-code tooling that creates Argo CD
applications for project repos, which the deployment is waiting for.

**Assumptions:** each source app can be changed to export its data (all of them are mine), and the family accepts
that the homelab's operator can technically read the database until encryption at rest is decided.

## Checklist
{: #checklist }

- [x] The goals and their "done" signals are written in the plan
- [x] Personas exist as an invented demo family, and every test and evaluation uses them
- [x] The evaluation KPIs have a baseline and a dated latest value
- [ ] Usage KPIs are chosen for after the deployment
- [ ] The capacity limit (users per GPU) is measured before inviting a family
- [ ] Encryption at rest is decided before the first outside family joins
- [ ] The data-handling policy page is published to the family

{% include project-nav.html %}
