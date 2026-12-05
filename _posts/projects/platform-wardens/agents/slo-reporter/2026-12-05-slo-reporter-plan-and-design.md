---
layout: post
title: "SLO Reporter: Plan and design"
date: 2026-12-05 02:43:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, SLO Reporter]
description: "The planned agent that explains a service's SLO burn, links it to incidents and changes, and flags services at risk of exhausting their error budget."
project: platform-wardens
project_agent: slo-reporter
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/slo-reporter/slo-reporter-plan-and-design.webp
  alt: "SLO Reporter: Plan and design - Projects hero image"
---

A burn-rate panel tells you a budget is going; it doesn't tell you it went on Tuesday's deploy and Thursday's node
failure. SLO Reporter is meant to tell that story for each service and say which ones are close to the edge. It has
the largest set of playbooks of the ten skills-only agents, and nothing built yet.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

From the manifest: it explains SLO burn for a service, links it to incidents and changes, and flags services at risk
of exhausting their error budget.

It's in the SRE domain, for service owners and whoever runs the weekly production review. A schedule is the natural
trigger for the "at risk" list, and a person could ask about one service from the console.

## The skills it starts with

Six playbooks from a shared SRE skills library, drawn from Google's SRE books
([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)), plus an SLO document
template and an error-budget policy template:

- **sli-slo-design**: SLIs from critical user journeys, good and total events, and SLO documents.
- **error-budget-policy**: what happens when a budget runs out: freezes and postmortem triggers.
- **composing-slos**: serial and parallel dependencies, for a service whose budget depends on others.
- **alerting-on-slos**: multi-window burn-rate alerts.
- **availability-math**: nines, downtime budgets and the arithmetic behind "at risk".
- **outage-tracking**: an outage taxonomy and budget impact, for linking burn to incidents.

Reference only: no code loads them.

## Intended design

Planned, not built.

- **Input:** a service and a window, or "all services" for the weekly list. The schema today is the template's
  `subject`.
- **Output:** per service, the budget spent and left, the incidents and changes that spent it, and a flag when the
  current burn would exhaust it before the window ends.
- **MCP tools:** missing for the core of it. SLO burn comes from Mimir, which no reviewed MCP server serves. Changes
  would come through the Change Correlator, and incidents from run records or tickets (the Jira server reads issues).
- **Autonomy:** L0 to start, L1 as the target in the project goal.
- **Handoffs:** it would ask the Change Correlator what changed in a burn window and Metrics Analysis for the series
  behind it. Its report would feed the Postmortem Drafter's weekly ops report.

## Where it is today

Created on 2026-12-04 from the agent template (wardens 0.13.0), at the `qualify` stage. The repository has the
manifest with its purpose and one capability, `slo.report`, the template's placeholder workflow (read the input,
emit one `inconclusive` finding), two synthetic eval cases, the doc skeletons and the `skills/` folder with its two
templates.

Decision 0057 planned no registry entry for a skills-only repository, and the README still says it has none. The
registry does hold an approved 0.1.0 entry for it (added 2026-12-05), made from the template's manifest. Nothing is
deployed.

Roadmap: [Phase 4, step 4a](/posts/projects/platform-wardens/03-product-planning/#phase-4-steps), placed there on 2026-12-05 with the other
catalog agents that expand a domain.

## What has to happen before it's built

1. **SLOs to report on.** An agent that explains burn needs services with written SLOs and recorded SLIs first.
   That's platform work, not agent work.
2. **Its order among the ten** (its phase, Phase 4 step 4a, is set).
3. **G0:** the why-an-agent statement and a business measure.
4. **G1:** its own specification, threat model, eval set and identity.
5. **The Mimir route** through MCP, shared with Metrics Analysis.
6. **G2:** eval thresholds on historical windows, kill switch tested, cost measured; 30 real cases before shadow.

> **TODO:** Which homelab services have written SLOs today, and is the first report about the platform or about the
> wardens fleet itself?
{: .prompt-warning }

{% include project-agent-nav.html %}
