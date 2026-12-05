---
layout: post
title: "Change Correlator: Plan and status"
date: 2026-12-05 02:05:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Change Correlator, Roadmap]
description: "Where the Change Correlator stands: an L0 shadow agent that names who changed a resource on Azure, GitHub and AWS, what's done and what's next."
project: platform-wardens
project_agent: change-correlator
agent_page: 1
agent_page_title: "Plan and status"
image:
  path: /assets/img/projects/platform-wardens/agents/change-correlator/change-correlator-plan-and-status.webp
  alt: "Change Correlator: Plan and status - Projects hero image"
---

The Change Correlator answers one question for other agents and for people: who changed or deleted this cloud
resource, when, with which client, and which ticket asked for it. It reads the provider's own audit trail, reports
the recorded change that matches, and is careful never to call that the cause. It writes nothing anywhere. This page
covers what it's for, what's built on which provider, and what's next.

<!-- more -->

{% include project-agent-nav.html %}

## What it's for and who it serves

Its first and only automatic caller is [Terraform Drift](/posts/projects/platform-wardens/terraform-drift-plan-and-status/).
When drift finds a tag changed in the portal or a resource group deleted, "who did it, and was there a ticket" is
what decides between writing the change into code and putting it back, and between removing a deleted resource from
code and restoring it. Drift doesn't answer that itself. It hands the resource ids to the correlator, which owns the
audit-log identities ([ADR-0016](/posts/projects/platform-wardens/architecture-decision-records/#adr-0016)).

The people it serves are the DevOps engineers reading the drift incident: the "Who · when" and "Ticket" rows of the
incident message are its answers. It's a shared agent in the common cell, though, and accepts the handoff from any
agent that asks for it in its own manifest, so the next consumer won't need a change here.

Why it's an agent and not a library function in drift: the attribution logic is identical for every consumer, the
credentials it needs (Reader on every subscription, CloudTrail, a Jira user) shouldn't live in every agent that wants
an answer, and its data class is higher than drift's.

## Stage and autonomy level

| | Today |
|---|---|
| Lifecycle stage | `shadow`: routable, so drift can hand off to it; people read every answer |
| Autonomy level | L0, and it stays there: `actionCatalog` is empty |
| Deployed version | 0.3.1, image rebuilt on 2026-12-04 on wardens 0.14.0 |
| Providers live | Azure (Activity Log, Resource Graph, existence checks), GitHub (events feed and the recorded webhook log), AWS (CloudTrail event history), Jira tickets |
| Providers not built | GCP, Cloudflare |

"Promotion" means something different for an agent that will never act: it leaves shadow when its answers are proven
right often enough to be trusted without a person checking each one.

## Version history

| Version | When | What changed |
|---|---|---|
| 0.1.0 | to 2026-11-18 | Built in the monorepo: Azure Activity Log and Resource Graph with a parent cascade for deletions, planned-create existence checks, GitHub's events feed and recorded webhook log, AWS CloudTrail (built, not yet switched on), Jira tickets ranked by a model, the Temporal worker and the handoff from drift |
| 0.2.0 | 2026-11-19 | Its own repository from the agent template, CI through `agent-ci`. No behaviour change |
| 0.3.0 | 2026-11-21 | GitHub's organization objects (teams, team members, org members, property definitions, org rulesets) and two sets (a repository's collaborators, the org's property definitions) |
| 0.3.1 | 2026-11-24 | A Jira ticket the ranking judges unrelated adds nothing to the answer |
| Unreleased | 2026-11-29 to 12-04 | AWS switched on with its own role; infra-aws's CI user recognised as a pipeline; base image refresh; wardens 0.14.0 |

AWS went live without a new version because the code was already in 0.1.0; what changed was the role in the
cluster and drift sending AWS ids.

## The plan in `epic/`

Six phases. Status as of 2026-12-04:

| Phase | Status | What's left |
|---|---|---|
| Explain an Azure change, with its Jira ticket | Done | Eval cases for planned creates and a change with an expected ticket |
| Worker, handoff and the wardens library | Done | |
| GitHub change evidence | In progress | Task 019: the GitHub App's four new events (an owner step), drift sending the new ids, a live check on a team change. Task 020: GitHub reads through `wardens.mcp` |
| AWS, GCP and Cloudflare change evidence | In progress | Task 014: the AWS eval case (the live check passed); tasks 015 and 016: GCP and Cloudflare sources |
| Evals and the agent doc set | In progress | Task 017: owner-confirmed labels, coverage cases, 30 real cases |
| Own repository, CI and the registry | In progress | Task 018: `registry: true` in CI, so a `main` build publishes its registry entry without a manual step |

One stale line: the epic's status note still says AWS "waits on its identity". It doesn't; the role and the live
check were done on 2026-11-29.

## Roadmap rows it maps to

From [product planning](/posts/projects/platform-wardens/03-product-planning/#phase-1-steps):

- Phase 1 step 4: the correlator itself, done 2026-11-02.
- Step 4a: GitHub on the Free plan ([ADR-0034](/posts/projects/platform-wardens/architecture-decision-records/#adr-0034)),
  done 2026-11-11, organisation events added 2026-11-22.
- Step 4b: AWS through CloudTrail ([ADR-0035](/posts/projects/platform-wardens/architecture-decision-records/#adr-0035)),
  done 2026-11-29.
- Step 4c: Jira tickets as evidence ([ADR-0036](/posts/projects/platform-wardens/architecture-decision-records/#adr-0036)),
  done 2026-11-15, amended 2026-11-24.
- Step 4d: GCP and Cloudflare, each with its own decision. Planned.
- [Phase 2 step 7](/posts/projects/platform-wardens/03-product-planning/#phase-2-steps): take the correlator past G3
  while it stays L0. Not started.
- [Phase 0 step 10b](/posts/projects/platform-wardens/03-product-planning/#phase-0-steps): every external call
  through MCP, which for this agent is all of them.

## What's next

1. **Move to MCP in one release.** The events feed goes to `repository_events` on our `mcp-github-extras`, stack
   commits to `list_commits` and `search_pull_requests` on the shared `github` server, Jira to our `mcp-jira`, and
   CloudTrail to a bounded `cloudtrail_lookup` on `mcp-aws`. The servers exist; I'm waiting until all of them are
   ready so the agent is released once, with one registry approval, instead of four. The Azure reads (Activity Log,
   Resource Graph, existence checks) have no task for the move yet, which is a gap in the plan.
2. **An AWS eval case.** The live event stays in CloudTrail's history until about the end of February, but the
   harvest script and the harness have no AWS fixture yet.
3. **GCP and Cloudflare**, each needing a decision on which audit source to trust.
4. **Labels**: the two real cases need my confirmation, and the set needs 28 more real ones.

## What waits on me

| What | Where |
|---|---|
| Tick the `Organization`, `Team add`, `Branch protection configuration` and `Security and analysis` events on the GitHub App (no permission change) | The App's settings page; until then team and org-member changes can't be named |
| Confirm the labels of the two real eval cases | `evals/scenarios/`, `label.ownerConfirmed` |
| Approve the registry entry for the MCP release | It adds MCP servers, which raises a risk item |

The other pages: [how it works](/posts/projects/platform-wardens/change-correlator-how-it-works/),
[authentication and access](/posts/projects/platform-wardens/change-correlator-authentication-and-access/),
[security and guardrails](/posts/projects/platform-wardens/change-correlator-security-and-guardrails/) and
[governance and evals](/posts/projects/platform-wardens/change-correlator-governance-and-evals/).

{% include project-agent-nav.html %}
