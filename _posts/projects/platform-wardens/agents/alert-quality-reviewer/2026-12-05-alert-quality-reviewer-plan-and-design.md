---
layout: post
title: "Alert Quality Reviewer: Plan and design"
date: 2026-12-05 02:42:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Alert Quality Reviewer]
description: "The planned weekly report on noisy, flapping and never-actioned alerts, with threshold or routing changes for a person to approve."
project: platform-wardens
project_agent: alert-quality-reviewer
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/alert-quality-reviewer/alert-quality-reviewer-plan-and-design.webp
  alt: "Alert Quality Reviewer: Plan and design - Projects hero image"
---

An alert that fires every night and is never acted on is worse than no alert: it teaches people to ignore the
channel. The Alert Quality Reviewer is meant to find those alerts each week and propose what to change. It's a
repository and five playbooks today; the design below is planned.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

From the manifest: it reports noisy, flapping and never-actioned alerts each week, with proposed threshold or
routing changes for a person to approve.

It's in the SRE domain, and its readers are the people who own the alert rules and carry the pager. The trigger is
a schedule. This used to be part of the plan for incident triage, and the planned-agents review on 2026-11-03 split
it out: one agent per capability.

## The skills it starts with

Five playbooks from a shared SRE skills library, drawn from Google's SRE books
([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)), and an on-call handoff
template:

- **alert-noise-reduction**: symptom against cause, actionability, flapping and fan-in.
- **pager-hygiene**: what deserves a page, runbook links, ownership and severity.
- **alerting-on-slos**: multi-window burn-rate alerts as the replacement for threshold spam.
- **on-call-excellence**: on-call load and healthy rotations.
- **operational-overload**: spotting a team that's drowning in interrupts.

None is loaded by code; a stage that uses one cites it in a reviewed change.

## Intended design

Planned, not built.

- **Input:** a week and a scope (a cluster, a team, a rule group). The schema today is the template's `subject`.
- **Output:** a weekly report: each problem alert with how often it fired, how long it stayed, whether anyone acted,
  and a proposed change to its threshold, duration or route.
- **MCP tools:** missing. Alert history is in Alertmanager and Mimir, which no reviewed MCP server reads. The rule
  definitions live in the GitOps repository, which the GitHub server can read. "Never actioned" needs a signal of
  action: incident records, Slack threads or tickets (the Jira server reads issues).
- **Autonomy:** the project goal puts it at L1 from the start and as the target: the change is a typed proposal,
  never an edit to the rule.
- **Handoffs:** none planned. It might call SLO Reporter to suggest which threshold alerts a burn-rate alert could
  replace.

## Where it is today

Created on 2026-12-04 from the agent template (wardens 0.13.0), at the `qualify` stage. The repository has the
manifest with its purpose and one capability, `alerts.review`, the template's placeholder workflow (read the input,
emit one `inconclusive` finding), two synthetic eval cases, the doc skeletons and the `skills/` folder with the
on-call handoff template.

Decision 0057 planned no registry entry for a skills-only repository, and the README says it has none; the registry
holds an approved 0.1.0 entry for it, made from the template's manifest. Nothing is deployed.

Roadmap: [Phase 4, step 4b](/posts/projects/platform-wardens/03-product-planning/#phase-4-steps), placed there on 2026-12-05 with the other
catalog agents that expand a domain.

## What has to happen before it's built

1. **Its order among the ten.** Its phase is set (Phase 4 step 4b).
2. **G0:** the why-an-agent case. A query that counts firings is a function; the agent's value has to be in the
   judgement about actionability and the proposed change.
3. **G1:** its own specification, threat model, eval set and identity.
4. **An Alertmanager and Mimir route** through MCP, likely the same Grafana-side route Metrics Analysis needs.
5. **G2:** eval thresholds on historical weeks, kill switch tested, cost measured; 30 real cases before shadow.

> **TODO:** What is the signal that an alert was "actioned": a Slack reply, an incident, a silence, or a ticket?
{: .prompt-warning }

{% include project-agent-nav.html %}
