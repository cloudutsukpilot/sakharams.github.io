---
layout: post
title: "Security Posture: Plan and design"
date: 2026-12-05 02:38:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Security Posture]
description: "The planned agent that summarises vulnerability, policy and patch findings by owner and proposes a fix order, and the sources it still needs."
project: platform-wardens
project_agent: security-posture
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/security-posture/security-posture-plan-and-design.webp
  alt: "Security Posture: Plan and design - Projects hero image"
---

Scanners are good at producing findings and bad at telling you which three to fix this week. Security Posture is
meant to take image CVEs, policy results and patch levels, group them by who owns them and propose an order. It's a
repository with playbooks today, and the design below is planned work.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

From the manifest: it summarises vulnerability, policy and patch findings by owner and proposes the order to fix them.

Each domain has its version of this. DevOps has image CVEs and cloud policy, SRE has cluster versions and add-ons,
DBA has database patch levels, logins and permissions. The agent is in the DevOps domain and would serve the owners of
those findings. I'd expect it to start as a scheduled summary, with a person able to ask about one owner's backlog.

## The skills it starts with

Two playbooks from a shared SRE skills library, drawn from Google's SRE books
([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)):

- **security-reliability-design**: least privilege, resilience to attack and where security and reliability
  trade off, for judging which finding matters.
- **security-incident-response**: contain, preserve evidence, recover, for recognising when a finding is no longer a
  backlog item but an incident.

Reference only: no code loads them.

## Intended design

Planned, not built.

- **Input:** an owner, a team or a scope. The schema today is the template's `subject`.
- **Output:** findings grouped by owner, with a proposed fix order and the reason for each place in it.
- **MCP tools:** this is the agent with the least to read today. None of the reviewed MCP servers serves vulnerability
  reports, policy reports or patch levels. The GitHub server has no code-scanning or Dependabot tools in its reviewed
  list, the Kubernetes server's read set doesn't include policy reports, and the Azure server doesn't read Azure
  Policy compliance. Each source needs a tool, and decision 0051 says a missing tool goes into one of our own MCP
  servers, never a direct call.
- **Autonomy:** L0 to start, L1 as the target in the project goal: a proposed order, never a patch.
- **Handoffs:** if a finding looks like an active compromise, the right move is incident triage, not a lower place
  in a list. Whether it hands off or only escalates to a person is open.

## Where it is today

Created on 2026-12-04 from the agent template (wardens 0.13.0), at the `qualify` stage. The repository has the
manifest with its purpose and one capability, `security.posture`, the template's placeholder workflow (read the
input, emit one `inconclusive` finding), two synthetic eval cases, the doc skeletons and the `skills/` folder.

Decision 0057 planned no registry entry for a skills-only repository, and the README says it has none; the registry
holds an approved 0.1.0 entry for it, made from the template's manifest. Nothing is deployed.

Roadmap: [Phase 4, step 2](/posts/projects/platform-wardens/03-product-planning/#phase-4-steps), security finding
triage. Planned, not built.

## What has to happen before it's built

1. **G0:** the why-an-agent statement and a business measure. Mean time to fix for the top findings is the obvious
   candidate, but it isn't measured today.
2. **G1:** its own phase and specification, a threat model (this agent reads the most sensitive data in the
   catalogue), an eval set and its identity.
3. **The sources:** decide which scanners and policy engines it reads, and build or extend MCP servers for them.
4. **G2:** eval thresholds on historical cases, kill switch tested, cost measured; 30 real cases before shadow.

> **TODO:** Which finding source comes first: image CVEs from the registry, cluster policy reports, or cloud policy?
{: .prompt-warning }

{% include project-agent-nav.html %}
