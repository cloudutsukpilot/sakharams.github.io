---
layout: post
title: "Postmortem Drafter: Plan and design"
date: 2026-12-05 02:44:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Postmortem Drafter]
description: "The planned agent that drafts blameless postmortems, on-call handovers and weekly ops reports from run records and tickets, for a person to edit."
project: platform-wardens
project_agent: postmortem-drafter
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/postmortem-drafter/postmortem-drafter-plan-and-design.webp
  alt: "Postmortem Drafter: Plan and design - Projects hero image"
---

The timeline is the slow part of a postmortem, and by the time someone writes it, half of it is in run records and
tickets already. The Postmortem Drafter is meant to assemble that first draft so the person spends their time on the
"why" and the actions. It's a repository and five playbooks today; the design below is planned.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

From the manifest: it drafts blameless postmortems, on-call handovers and weekly ops reports from run records and
tickets, for a person to edit and publish.

It's a common agent in the SRE domain. Its readers are the incident owner, the next person on call and whoever runs
the weekly review. Three triggers: an incident closing (postmortem), a shift ending (handover) and a schedule
(weekly report). In the project goal's picture of how the agents work together, incident triage feeds it.

## The skills it starts with

Five playbooks from a shared SRE skills library, drawn from Google's SRE books
([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)), with a postmortem template
and an on-call handoff template:

- **learning-from-incidents**: blameless postmortems and action items that fix systems, not people.
- **outage-tracking**: an outage taxonomy and budget impact.
- **safety-engineering-stpa-cast**: control loops and feedback gaps, for incidents a linear root cause doesn't explain.
- **production-meetings**: the agenda of a weekly production review.
- **sre-communication**: stakeholder updates that are clear to people outside the team.

Reference only; a stage that follows one, or fills its template, is a reviewed change.

## Intended design

Planned, not built.

- **Input:** an incident or a correlation id, a shift, or a week. The schema today is the template's `subject`.
- **Output:** a draft document, never a published one. A person edits it and publishes it.
- **MCP tools:** partly there. The wardens' own run records are the main source, and every agent writes them, so
  reading them is internal rather than an external call. The Jira MCP server reads issues. Slack threads, where much
  of an incident's discussion happens, have no reviewed read route.
- **Autonomy:** L1 from the start and as the target in the project goal: the draft is a typed artifact a person acts
  on.
- **Handoffs:** called by incident triage when an incident closes. It would read the findings of the agents that
  worked the incident through their run records rather than call them again.

## Where it is today

Created on 2026-12-04 from the agent template (wardens 0.13.0), at the `qualify` stage. The repository has the
manifest with its purpose and one capability, `postmortem.draft`, the template's placeholder workflow (read the
input, emit one `inconclusive` finding), two synthetic eval cases, the doc skeletons and the `skills/` folder with
its two templates.

Decision 0057 planned no registry entry for a skills-only repository, and the README says it has none; the registry
holds an approved 0.1.0 entry for it, made from the template's manifest. Nothing is deployed.

Roadmap: [Phase 4, step 4c](/posts/projects/platform-wardens/03-product-planning/#phase-4-steps), placed there on 2026-12-05 with the other
catalog agents that expand a domain.

## What has to happen before it's built

1. **Its order among the ten** (its phase, Phase 4 step 4c, is set).
2. **G0:** the why-an-agent statement and a business measure. Time from incident close to a published postmortem
   is the candidate, but it isn't measured today.
3. **G1:** its own specification, threat model, eval set and identity. Blameless is a testable property here: an
   eval case should fail a draft that names a person as the cause.
4. **Sources:** decide whether Slack threads are in scope and, if so, build a read route for them.
5. **G2:** eval thresholds on past incidents, kill switch tested, cost measured; 30 real cases before shadow.

> **TODO:** Which of the three drafts comes first: postmortems, on-call handovers or the weekly report?
{: .prompt-warning }

{% include project-agent-nav.html %}
