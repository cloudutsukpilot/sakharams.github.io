---
layout: post
title: "Terraform Plan Reviewer: Plan and design"
date: 2026-12-05 02:40:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Terraform Plan Reviewer]
description: "The planned agent that reads a pull request's Terraform plan for destroys, replacements, blast radius and policy issues and summarises it for the reviewer."
project: platform-wardens
project_agent: terraform-plan-reviewer
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/terraform-plan-reviewer/terraform-plan-reviewer-plan-and-design.webp
  alt: "Terraform Plan Reviewer: Plan and design - Projects hero image"
---

A Terraform plan with forty changes and one forced replacement of a database looks, at a glance, like forty
changes. The Terraform Plan Reviewer is meant to find that one line and put it at the top of the review. It's a
repository and three playbooks today; the design below is planned.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

From the manifest: it reviews the Terraform plan on a pull request (destroys and replacements, blast radius, policy
issues) and summarises it for the human reviewer.

It's in the DevOps domain, and its reader is whoever reviews an infrastructure pull request. The trigger is the plan
itself: the CI already plans every stack on a pull request, so the natural start is "a plan was produced for this
PR".

## The skills it starts with

Three playbooks from a shared SRE skills library, drawn from Google's SRE books
([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)):

- **configuration-design**: validation, dangerous defaults and config rollout, since a plan is a config change.
- **designing-for-resilience**: failure domains and defence in depth, for judging blast radius.
- **security-reliability-design**: least privilege and where security and reliability trade off, for the policy side.

Reference only until a stage cites one.

## Intended design

Planned, not built.

- **Input:** a pull request and the plan file for each stack it touches. The schema today is the template's
  `subject`.
- **Output:** one summary per pull request: what's destroyed or replaced, what else depends on it, and which policy
  checks it trips, ordered by risk.
- **MCP tools:** most of what it needs exists. The Zot MCP server reads the CI's plan files (Terraform Drift and the
  Stack Author already read them there); its blob read is granted only by exact name, because a plan carries
  sensitive values in clear, and the agent has to redact them before any model call. The GitHub MCP server reads
  pull requests and can add a review comment.
- **Autonomy:** L0 to start, L1 as the target in the project goal. Posting a comment on a pull request is an act,
  so whether the summary goes to the PR or only to the console is a decision the spec has to make.
- **Handoffs:** a replacement it flags could be passed to the Change Correlator to show who last changed that
  resource. Terraform Drift is the neighbour: drift looks at what's live against the code, this agent at what the
  code is about to do.

## Where it is today

Created on 2026-12-04 from the agent template (wardens 0.13.0), at the `qualify` stage. The repository has the
manifest with its purpose and one capability, `terraform.plan_review`, the template's placeholder workflow (read
the input, emit one `inconclusive` finding), two synthetic eval cases, the doc skeletons and the `skills/` folder.

Decision 0057 planned no registry entry for a skills-only repository, and the README says it has none; the registry
holds an approved 0.1.0 entry for it, made from the template's manifest. Nothing is deployed.

Roadmap: [Phase 4, step 4e](/posts/projects/platform-wardens/03-product-planning/#phase-4-steps), placed there on 2026-12-05 with the other
catalog agents that expand a domain.

## What has to happen before it's built

1. **Its order among the ten.** Its phase is set (Phase 4 step 4e); it could come early, since the plan files and
   the pull-request tools are already reviewed.
2. **G0:** the why-an-agent statement and a business measure.
3. **G1:** its own specification, threat model (plan files are sensitive), eval set and identity. Past pull
   requests and their plans give real cases.
4. **G2:** eval thresholds on historical cases, kill switch tested, cost measured; 30 real cases before shadow.

> **TODO:** Does the summary go onto the pull request as a comment, or only to the console and the reviewer?
{: .prompt-warning }

{% include project-agent-nav.html %}
