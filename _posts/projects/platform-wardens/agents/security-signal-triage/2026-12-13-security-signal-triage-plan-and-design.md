---
layout: post
title: "Security Signal Triage: Plan and design"
date: 2026-12-13 10:04:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Security Signal Triage]
description: "The security agent that decides whether a security event is expected, needs review or is urgent, and names the containment step a person takes: its skills, design and where it is today."
project: platform-wardens
project_agent: security-signal-triage
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/security-signal-triage/security-signal-triage-plan-and-design.webp
  alt: "Security Signal Triage: Plan and design - Projects hero image"
---

A new admin role, a root sign-in, a deploy key added to a public repository: each of these is either a planned change
by the right person or something a person should look at now. Security Signal Triage answers that for one event at a
time, with the evidence and the containment step, and pages only when it's urgent. It is built on recorded answers and
hasn't triaged a live event yet.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

For each security event (from the GitHub organisation, the clouds' audit logs or a risky sign-in) it works out who
did it and what privilege they hold, whether a merged pull request or a Terraform apply by the same person explains
it, and what else happened to the same asset in the previous 24 hours. Then fixed rules give one of three verdicts:

- **expected**: a planned change by the same actor for the same resource; a ticket alone never counts;
- **needs review**: no rule decides it and nothing planned explains it, or it is the kind of event that always gets a look (a deploy key on a public repository, a push-protection bypass, a shell in a production workload, an unplanned privileged assignment);
- **urgent**: for example a root sign-in, a new top-level admin with no planned change, audit logging turned off, or a high-risk sign-in by a privileged account.

An urgent verdict pages SRE on call; the rest go to the security channel. Every verdict carries the containment step a
person takes; the agent takes none itself.

It's one of five read-only security agents in a new security cell ([ADR-0063](/posts/projects/platform-wardens/architecture-decision-records/#adr-0063)). Each starts at L0: it reads metadata and
reports, never changes a role, a credential, an image, a workflow or a cloud setting, and never reads a secret's value.

## The skills it starts with

Three playbooks from the shared SRE skills library, drawn from Google's SRE books ([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)):

- **security-incident-response**: contain, communicate and preserve evidence, coordinated with the incident process.
- **incident-management**: severity and roles, so an urgent verdict reaches the right person once.
- **effective-troubleshooting**: a problem statement and evidence for each verdict, so a person can act on it.

They're reference only until a stage cites one, and that citation is a reviewed change.

## Intended design

The design below is built and passes its evals on recorded answers; it hasn't run against a live system.

- **Input:** every security event routing sends it (each event type goes to one agent, so nothing is paged twice), or a person in the console or Slack naming an event.
- **Output:** one finding per event: the verdict, the rule that decided it, the severity, the containment step and the evidence. A read that failed is a gap in the finding, never a reason to call the event expected.
- **MCP tools:** the actor's user and directory roles from mcp-entra and their organisation role from mcp-github-extras; the asset's recent events from mcp-aws's audit trail and the repository's events. The log servers are added once they're reviewed. Reads are bounded to the event's actor and asset, 24 hours and 50 events. Every call goes through the model gateway's MCP endpoint and the guard in front of each
  server, which checks the agent, the tool and its arguments. The agent holds no credential of its own.
- **Autonomy:** L0. Every verdict a rule can decide is decided by a rule. The homelab model writes the summary, and may only **raise** a verdict, with a reason and the facts it rests on; it can never lower one. Event content is treated as data, never as instructions. Any failure falls back to a fixed template and the rule's verdict.
- **Handoffs:** it asks Change Correlator what changed and who changed it, the Identity Access Reviewer to check a privileged assignment, and Secrets Hygiene to handle a leaked secret. It accepts none: events come from routing and people.

## Where it is today

0.2.1, built on 2026-12-13 on recorded MCP answers, with 19 synthetic eval cases. It is at the `build` stage: it has
no registry entry, deployment or routing yet, so nothing starts it.

Roadmap: [Phase 4, step 6e](/posts/projects/platform-wardens/03-product-planning/#phase-4-steps).

## What has to happen before it's built

It's built on recordings; these are the steps before it runs on live reads:

1. The security event sources (the organisation webhook and the cloud alert rules) wired into ingress, and the routing rules that send each event type to one agent.
2. The log servers reviewed and granted, and the agents it hands to deployed and consenting.
3. Real, owner-confirmed eval cases, a registry approval and a shadow deployment.

{% include project-agent-nav.html %}
