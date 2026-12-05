---
layout: post
title: "Backup and Restore Assurance: Plan and design"
date: 2026-12-05 02:39:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Backup and Restore Assurance]
description: "The planned DBA agent that investigates backup gaps and failed restore tests and recommends a fix with evidence, once a plain check has failed."
project: platform-wardens
project_agent: backup-restore-assurance
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/backup-restore-assurance/backup-restore-assurance-plan-and-design.webp
  alt: "Backup and Restore Assurance: Plan and design - Projects hero image"
---

"Did last night's backup succeed?" isn't a job for an agent; a scheduled check answers it. "Why has this database had
no usable backup since Tuesday, and what do we do?" is. Backup and Restore Assurance is meant for the second question.
It's a repository and two playbooks today; the design below is planned.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

From the manifest: it investigates backup gaps and failed restore tests, and recommends a fix with the evidence.

It's the DBA domain's agent. The project goal is explicit that detection is a function: the agent only starts when a
check has already failed. So the trigger is that failed check, or a failed restore test, and the reader is the DBA
who owns the database.

## The skills it starts with

Two playbooks from a shared SRE skills library, drawn from Google's SRE books
([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)):

- **data-integrity**: RPO, RTO, backups against snapshots and restore testing ("what you read is what you wrote").
- **disaster-planning**: DR tests, roles and scenario playbooks, for judging what a gap means if it happens on the
  wrong day.

They're reference. A stage that follows one will say so in a reviewed change.

## Intended design

Planned, not built.

- **Input:** the failed check or restore test, and the database or backup set it's about. The schema today is the
  template's `subject`.
- **Output:** findings that explain the gap (when the last good backup was, what failed, what the exposure is against
  the RPO) and a recommended fix.
- **MCP tools:** partly there. The shared Kubernetes MCP server can read Velero backup objects on the homelab
  clusters, which covers cluster backups, and the Azure server reads storage accounts. Database backup history,
  job history and restore-test results have no MCP route yet. A database MCP server would be our own, under
  decision 0051.
- **Autonomy:** L0 to start, L1 as the target in the project goal: a recommendation a DBA applies, never a restore
  run by the agent.
- **Handoffs:** it could ask the Log analysis agent for the job or error-log lines around a failure. A non-production
  data refresh is a separate, later DBA workflow and not this agent's job.

## Where it is today

Created on 2026-12-04 from the agent template (wardens 0.13.0), at the `qualify` stage. The repository has the
manifest with its purpose and one capability, `backup.assure`, the template's placeholder workflow (read the input,
emit one `inconclusive` finding), two synthetic eval cases, the doc skeletons and the `skills/` folder.

Decision 0057 planned no registry entry for a skills-only repository, and the README says it has none; the registry
holds an approved 0.1.0 entry for it, made from the template's manifest. Nothing is deployed.

Roadmap: [Phase 4, step 3](/posts/projects/platform-wardens/03-product-planning/#phase-4-steps), backup and
restore. Planned, not built.

## What has to happen before it's built

1. **The check it follows:** a function that detects a missing backup or a failed restore test has to exist first,
   because the agent starts only when that check fails.
2. **G0:** the why-an-agent statement, a business measure and an intake entry.
3. **G1:** its own phase and specification, threat model, eval set and identity.
4. **MCP routes:** database backup and restore history, plus the Velero reads it can already use.
5. **G2:** eval thresholds on historical cases, kill switch tested, cost measured; 30 real cases before shadow.

> **TODO:** Which databases are in scope first: the homelab's Postgres instances, or SQL Server for the DBA domain?
{: .prompt-warning }

{% include project-agent-nav.html %}
