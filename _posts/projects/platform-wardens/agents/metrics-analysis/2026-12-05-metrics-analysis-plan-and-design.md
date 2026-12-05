---
layout: post
title: "Metrics Analysis: Plan and design"
date: 2026-12-05 02:35:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Metrics Analysis]
description: "The planned metrics agent: anomalies, saturation and change points for one source and window, the skills it starts with, and what blocks its build."
project: platform-wardens
project_agent: metrics-analysis
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/metrics-analysis/metrics-analysis-plan-and-design.webp
  alt: "Metrics Analysis: Plan and design - Projects hero image"
---

Metrics Analysis is the metrics half of what used to be one planned "Evidence Investigator". When an alert fires,
the first questions are what moved, when it started moving and whether it's near a limit, and this agent is meant to
answer exactly that and nothing more. Today it's a repository with a template and a set of playbooks; none of the
design below is built.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

Its purpose, as the manifest states it: for one metrics source, a time window and an optional symptom, it finds
anomalies, saturation and change points and returns ranked findings with links to the evidence.

The main caller isn't a person. [ADR-0056](/posts/projects/platform-wardens/architecture-decision-records/#adr-0056)
split logs and metrics into two common agents and made incident triage the one that calls both as child tasks, along
with the Change Correlator. So the usual trigger will be an incident: triage asks the log agent and this one the same
question for the same window, then lines up a metric's change point with a log pattern's first occurrence. An SRE
could also ask it directly from the console with a scope and a window. It's in the SRE domain.

## The skills it starts with

The repository carries three playbooks from a shared SRE skills library, drawn from Google's SRE books
([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)):

- **anomaly-detection**: baselines, seasonality and error-rate intuition, for deciding what counts as "unusual".
- **monitoring-observability**: the four golden signals and what's worth measuring, for picking the series to look at.
- **availability-math**: nines, downtime budgets and error-budget arithmetic, for putting a finding in budget terms.

They're reference only. No code loads them, and using one in a stage prompt will be a reviewed, evaluated change.

## Intended design

This is the plan, not the build.

- **Input:** the same contract shape as the Log analysis agent: a scope, a time window, an optional baseline and
  symptom, and a correlation id. Today the input schema holds only the template's `subject` field.
- **Output:** ranked findings, each with a link to the query or panel that shows it. No actions.
- **Sources:** Azure Monitor metrics, CloudWatch metrics, Cloud Monitoring and the homelab's Mimir.
- **MCP tools:** none of the reviewed MCP servers serves metrics yet. The Azure server reads the activity log and
  resource health, not metric series; the AWS and GCP servers read resources and audit trails. Every source needs its
  own MCP route and identity, and that's an open item in the backlog task.
- **Autonomy:** L0 at start and L0 as the target. It reads and reports; it never changes anything.
- **Handoffs:** called by incident triage. ADR-0056 says neither analysis agent calls the other, so it won't hand
  off to the log agent; triage owns the correlation.

## Where it is today

The repository was created on 2026-12-04 from the agent template (wardens 0.13.0) and sits at the `qualify` stage.
It holds the manifest with its purpose and one capability, `metrics.analyse`, the template's placeholder workflow
(read the input, emit one `inconclusive` finding), two synthetic eval cases, the doc skeletons and the `skills/`
folder.

Decision 0057 planned no registry entry for a skills-only repository, and the README still says it has none. The
registry does hold an approved 0.1.0 entry for it, made from the template's manifest. Nothing is deployed.

On the roadmap it's [Phase 1, step 7a](/posts/projects/platform-wardens/03-product-planning/#phase-1-steps):
planned, and waiting in the backlog until the Log analysis agent reaches shadow.

## What has to happen before it's built

1. **G0, out of qualify:** a real why-an-agent statement (the doc is still the template's questions), a business
   measure and an intake entry.
2. **G1, out of specify:** its own phase and a specification modelled on the Log analysis agent's, reusing that
   agent's contract shape, redaction and eval method. The threat model confirmed, the eval set defined, and its
   identity requested.
3. **The metrics MCP routes:** one per source, each with its own identity. I'd start with Mimir, since every homelab
   cluster already sends its telemetry there and it's the source I can test against without a cloud bill.
4. **G2, out of build:** eval thresholds met on historical cases, the kill switch tested, cost measured. Before
   shadow it needs at least 30 real, owner-confirmed cases; it has two synthetic ones.
5. **Incident triage wiring:** triage calls it and the log agent as child tasks and combines what they find.

> **TODO:** Which metrics source goes first after Mimir, and does the agent read raw series or only a fixed set of
> recording rules?
{: .prompt-warning }

{% include project-agent-nav.html %}
