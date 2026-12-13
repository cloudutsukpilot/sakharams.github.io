---
layout: post
title: "Identity Access Reviewer: Plan and design"
date: 2026-12-13 10:00:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Identity Access Reviewer]
description: "The security agent that reviews who holds privileged access across the identity providers, clouds, Kubernetes and GitHub each month and recommends what to remove or narrow: its skills, design and where it is today."
project: platform-wardens
project_agent: identity-access-reviewer
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/identity-access-reviewer/identity-access-reviewer-plan-and-design.webp
  alt: "Identity Access Reviewer: Plan and design - Projects hero image"
---

Privileged access piles up quietly. A role granted for one migration stays, a deploy key outlives its repository's
use, a person moves on and keeps an assignment in a system the leaver process never touched. The Identity Access
Reviewer reads who holds privileged access everywhere the platform grants it, once a month, and writes one review per
owner with the change it recommends. It is built on recorded answers and hasn't read a live system yet.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

It reads role assignments and memberships from Entra, Azure, GCP, Kubernetes RBAC, GitHub and OpenBao (AWS once its
reads are reviewed), normalises them to one shape (principal, role, scope, when granted, when last used) and matches
each principal to its Entra identity. Then fixed rules flag five things, in this order:

- **leaver**: the identity is disabled but still holds the role;
- **stale**: not used for 90 days (180 for a deploy key);
- **excessive**: the provider says a narrower role would do, or the role is broader than the scope needs;
- **weak**: console access without MFA, or an account without two-factor authentication;
- **privileged**: a standing privileged role that could be eligible (just-in-time) instead.

Each flag comes with a recommendation (`remove`, `make-eligible`, `narrow-to` or `confirm-with-owner`) and an owner.
It also checks one assignment at once when Security Signal Triage hands it a new privileged assignment event.

It's one of five read-only security agents in a new security cell ([ADR-0063](/posts/projects/platform-wardens/architecture-decision-records/#adr-0063)). Each starts at L0: it reads metadata and
reports, never changes a role, a credential, an image, a workflow or a cloud setting, and never reads a secret's value.

## The skills it starts with

Three playbooks from the shared SRE skills library, drawn from Google's SRE books ([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)):

- **security-reliability-design**: least privilege, and why standing access is a risk even when nobody misuses it.
- **configuration-design**: access as declared intent the review compares with what is actually granted.
- **platform-engineering-sre**: the paved path (eligible roles, short-lived access) the recommendations point to.

They're reference only until a stage cites one, and that citation is a reviewed change.

## Intended design

The design below is built and passes its evals on recorded answers; it hasn't run against a live system.

- **Input:** a monthly schedule (one review per owner, optionally narrowed to providers or owners from the console), or one assignment handed over by Security Signal Triage.
- **Output:** one finding per flagged assignment and one report per owner, ranked by severity and then by how long the access has gone unused. A source it couldn't read is a gap in the report, never a clean result.
- **MCP tools:** bounded reads from mcp-entra (directory roles, sign-in activity, consents, user and service principal lookup), the Azure Resource Graph through mcp-azure-extras (one fixed query), mcp-github-extras (members, outside collaborators, repository admins, deploy keys), the shared Kubernetes server (role bindings only), mcp-openbao (auth roles and policies) and mcp-gcp. Every call goes through the model gateway's MCP endpoint and the guard in front of each
  server, which checks the agent, the tool and its arguments. The agent holds no credential of its own.
- **Autonomy:** L0. The check, severity and recommendation come from code and reviewed YAML. The homelab model only writes a short note per flag and a summary per owner, and it sees pseudonyms, never a real name, email or user principal name. Its text is validated against its input, and any failure falls back to a fixed template.
- **Accepted risks:** an entry in the reviewed accepted-risk list in the deploy config drops a finding until its expiry date; after that it is a finding again. A break-glass account is an accepted risk, not an exception in code.
- **Handoffs:** it requests none. It accepts one, `security.access.check`, from Security Signal Triage only. Its findings are planned to feed Security Posture's weekly ranking, so an owner sees one list.

Removing a stale assignment after its owner approves is planned as a later L2 action, through the same
approve-then-act workflow as drift's merges. It isn't granted.

## Where it is today

0.2.0, built on 2026-12-13 on recorded MCP answers, with 16 synthetic eval cases. It is at the `build` stage: it has
no registry entry or deployment yet, so nothing starts it.

Roadmap: [Phase 4, step 6a](/posts/projects/platform-wardens/03-product-planning/#phase-4-steps).

## What has to happen before it's built

It's built on recordings; these are the steps before it runs on live reads:

1. The remaining provider reads reviewed and granted, and read consent for the identity reads.
2. The accepted-risk list and the shared ownership map in the deploy config, so each finding reaches the right owner.
3. Real, owner-confirmed eval cases, a registry approval, then a shadow deployment whose first review I check by hand.

{% include project-agent-nav.html %}
