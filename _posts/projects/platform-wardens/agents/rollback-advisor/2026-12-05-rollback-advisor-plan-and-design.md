---
layout: post
title: "Rollback Advisor: Plan and design"
date: 2026-12-05 02:41:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Rollback Advisor]
description: "The planned agent that, when a release lines up with a regression, recommends whether to roll it back with the evidence, for a person to decide."
project: platform-wardens
project_agent: rollback-advisor
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/rollback-advisor/rollback-advisor-plan-and-design.webp
  alt: "Rollback Advisor: Plan and design - Projects hero image"
---

Rolling back is cheap until it isn't: a schema migration, a config that other services already read, a release
that wasn't the cause. The Rollback Advisor is meant to put the evidence for and against in front of the person
deciding. It's a repository with playbooks today; the design below is planned.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

From the manifest: when a release correlates with a regression, it recommends whether to roll it back, with the
evidence, for a person to decide.

It's in the SRE domain and serves whoever owns the release or is handling the incident. The trigger is a regression
that lines up in time with a release, which in practice means incident triage or a person has already seen both.

## The skills it starts with

Three playbooks from a shared SRE skills library, drawn from Google's SRE books
([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)):

- **canarying-releases**: canary metrics, blast radius and abort criteria.
- **release-engineering**: repeatable builds and release roles, for knowing what a rollback actually restores.
- **emergency-response**: what to do when paged and how to make a safe emergency change.

They're reference; using one in a stage is a reviewed change.

## Intended design

Planned, not built.

- **Input:** the release (an image digest or a GitOps commit) and the regression it's suspected of. The schema today
  is the template's `subject`.
- **Output:** a recommendation, roll back or don't, with the evidence on both sides and what a rollback would and
  wouldn't undo.
- **MCP tools:** partly there. Releases on the homelab are commits that pin image digests, and the GitHub MCP server
  reads commits, pull requests and releases. The Kubernetes server shows which revision is running. The regression
  side is metrics, which no MCP server serves yet, so it depends on the same route as Metrics Analysis.
- **Autonomy:** the project goal starts it at L1 (a typed recommendation) and targets L2: a rollback that runs after
  a named approver sees the parameters. The L2 design for SRE's actions is still open.
- **Handoffs:** it would ask the Change Correlator what else changed in the window and Metrics Analysis for the
  regression itself. Incident triage or the Kubernetes Troubleshooter would be its likely callers.

## Where it is today

Created on 2026-12-04 from the agent template (wardens 0.13.0), at the `qualify` stage. The repository has the
manifest with its purpose and one capability, `release.rollback_advice`, the template's placeholder workflow (read
the input, emit one `inconclusive` finding), two synthetic eval cases, the doc skeletons and the `skills/` folder.

Decision 0057 planned no registry entry for a skills-only repository, and the README says it has none; the registry
holds an approved 0.1.0 entry for it, made from the template's manifest. Nothing is deployed.

Roadmap: [Phase 4, step 4d](/posts/projects/platform-wardens/03-product-planning/#phase-4-steps), placed there on 2026-12-05 with the other
catalog agents that expand a domain.

## What has to happen before it's built

1. **Its order among the ten skills-only agents** (its phase is set). It depends on Metrics Analysis and the Change
   Correlator, so it can't usefully come before the first.
2. **G0:** the why-an-agent statement and a business measure.
3. **G1:** its own specification, threat model, eval set and identity.
4. **The L2 design for SRE,** before the rollback itself could ever be an action.
5. **G2:** eval thresholds on historical cases, kill switch tested, cost measured; 30 real cases before shadow.

> **TODO:** What counts as "a release" for this agent: an image digest change in GitOps, an Argo CD sync, or both?
{: .prompt-warning }

{% include project-agent-nav.html %}
