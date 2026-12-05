---
layout: post
title: "Terraform Drift: Plan and status"
date: 2026-12-05 02:00:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Terraform Drift, Roadmap]
description: "Where Terraform Drift stands: shadow at L1, level 2 on development stacks under a waiver, 0.6.0 deployed, and what's open before promotion."
project: platform-wardens
project_agent: terraform-drift
agent_page: 1
agent_page_title: "Plan and status"
image:
  path: /assets/img/projects/platform-wardens/agents/terraform-drift/terraform-drift-plan-and-status.webp
  alt: "Terraform Drift: Plan and status - Projects hero image"
---

Terraform Drift is the agent the whole framework was first built around. When a drift scan in one of the six
`infra-*` repositories finds that a cloud resource no longer matches its `resources.yaml`, it explains each drifted
attribute, asks the Change Correlator who made the change, and proposes a fix as a draft pull request a person
reviews. On development stacks it can also merge its own pull request, or run a revert's apply, once someone presses
Approve in Slack. This page is the status report: what's built, what's open, and what's waiting on me.

<!-- more -->

{% include project-agent-nav.html %}

## What it's for and who it serves

Drift is the most ordinary DevOps chore there is. Someone changes a tag in the portal during an incident, a scan
flags it the next morning, and a person has to work out whether the change was intended, who made it, and whether to
write it into code or put it back. The agent does the reading and the paperwork; the person still decides.

It serves the DevOps cell. Findings land as one message per incident in the cell's Slack channel, draft pull requests
land in the IaC repository for the stack's CODEOWNERS, and the same people can ask follow-up questions in the
incident's thread. The manifest's capability says what it's for and, just as usefully, what it isn't: drift in
registered Terraform stacks, never failed plans, pipeline errors or resources outside a registered stack.

Why this needed an agent and not a script is mostly the classification step: telling an intended change from an
unauthorised one means reading commit messages, pull request titles and ticket text next to the drifted values. Every
other step is deterministic code, which the [How it works](/posts/projects/platform-wardens/terraform-drift-how-it-works/)
page walks through.

## Stage and autonomy level

| | Today |
|---|---|
| Lifecycle stage | `shadow`: people check every run |
| Highest autonomy level | L2, only under an owner waiver; L1 everywhere else |
| Level 2 actions | `merge_drift_pr` and `apply_stack_revert`, on stacks whose environment is development or qa, from 2026-11-21 to 2026-12-20 or 30 approved runs |
| Level 1 actions | Draft PRs (codify, import, remove, restore), a revert recommendation, and a rescan started by a person from Slack |
| Deployed version | 0.6.0, rolled out 2026-12-04 |

The L2 waiver is the unusual part. [ADR-0007](/posts/projects/platform-wardens/architecture-decision-records/#adr-0007)
says an action earns a level with evidence. [ADR-0047](/posts/projects/platform-wardens/architecture-decision-records/#adr-0047)
is me waiving that evidence for two actions on development and qa stacks, for 30 days, so the approval workflow got
built against a real agent instead of a mock. When the window closes those actions go back to L1 unless the gate
evidence is in by then. No stack has a qa environment yet, so in practice level 2 has only run on development stacks.

## Version history

The registry in `wardens-deploy` holds every published version, and a published version never changes
([ADR-0042](/posts/projects/platform-wardens/architecture-decision-records/#adr-0042)). The ones that matter:

| Version | When | What changed |
|---|---|---|
| 0.1.0 | to 2026-11-18 | Built in the platform-wardens monorepo: explain, classify, codify draft PRs, imports, deletion decisions, the correlator handoff, team chat's `ask` |
| 0.2.0 to 0.2.3 | 2026-11-19 to 11-21 | Its own repository from the agent template; clean scans leave a run chat can read; plans read from Zot |
| 0.3.0 | 2026-11-22 (approved) | Level 2: merge or apply after a Slack approval |
| 0.3.1 to 0.3.5 | 2026-11-23 to 11-26 | Waits for a slow scan to finish, a second classify try when the model was asleep, block-map tag patches, job names after the pipeline move |
| 0.4.0, 0.4.1 | 2026-11-29 | CI jobs found by id from the runs' records in Zot ([ADR-0050](/posts/projects/platform-wardens/architecture-decision-records/#adr-0050)) |
| 0.5.0 | 2026-12-03 (approved) | `terraform.drift.rescan`: a person's own drift scan from Slack, run with their GitHub token |
| 0.6.0 | 2026-12-04 (approved) | Zot plans and run records through `mcp-zot`; the worker no longer holds a Zot account |

## The plan in `epic/`

The agent's repository tracks its work as eight phases. Status as of 2026-12-04:

| Phase | Status | What's left |
|---|---|---|
| Explain drift and propose a codify, import or deletion fix | In progress | Task 020: link a person's pull request that already removes a deleted entry, instead of proposing a second one |
| Who changed it, through the Change Correlator | Done | Azure, GitHub and AWS stacks get an answer |
| The incident message and team chat | In progress | Task 021: org-preference findings in the Slack message (they're only in the run's artifacts today) |
| Every provider, its inputs and event triggers | Done | All six `infra-*` repositories in scope, webhook-only starts |
| Guardrails, budgets and observability | In progress | Task 030: every external call through `wardens.mcp`. Zot is done; GitHub reads, the acts and the shared module read are not |
| Evals, the agent doc set and the shadow gate | In progress | Task 023: owner-confirmed labels (2 of 30) and judge calibration; task 024: a timed kill-switch test and the gate record |
| Own repository and deploy from it | Done | |
| Merge or revert after an approval (level 2) | Done | |

## Roadmap rows it maps to

On the [product planning](/posts/projects/platform-wardens/03-product-planning/#phase-steps) page, drift shows up in
more rows than any other agent:

- [Phase 1 steps](/posts/projects/platform-wardens/03-product-planning/#phase-1-steps) 1 (explain drift, in shadow),
  2 (started by the signed webhook), 2a (CI jobs by id, still in progress: the own-PR rule's live check and removing
  the job-name bridge), 3 (draft PRs), 3a (deletion decisions), 4 and 4c (the correlator handoff and Jira tickets)
  and 4e (eval cases from AWS and GCP).
- [Phase 2 steps](/posts/projects/platform-wardens/03-product-planning/#phase-2-steps) 7 (promote drift to L1:
  not started), 8 (team chat) and 8a (`/wardens run`, where drift's rescan is the first act; the end-to-end act from
  Slack isn't recorded yet).
- [Phase 5 steps](/posts/projects/platform-wardens/03-product-planning/#phase-5-steps) 3: the first L2 actions. A
  revert was applied on 2026-11-22 and a codify PR merged on 2026-11-23, both after an approval.
- [Phase 0 steps](/posts/projects/platform-wardens/03-product-planning/#phase-0-steps) 10b: MCP as the only way out,
  which is task 030 above.

## What's next

In order:

1. **Finish task 030.** GitHub reads, the draft-PR writer and the two level 2 acts move to the shared GitHub MCP
   server, with branches under `terraform-drift/` so `mcp-guard` can attribute them, and the shared module is read
   file by file at the scan's commit instead of a `git clone`. Then `check-agent` can report "no direct clients".
   It's a large change to the riskiest code in the agent, so it gets its own release and its own approval.
2. **Labels.** The eval set has 30 real cases and only two are owner-confirmed. Promotion to L1 out of shadow
   ([Phase 2 step 7](/posts/projects/platform-wardens/03-product-planning/#phase-2-steps)) needs all 30.
3. **The shadow gate record**: a timed kill-switch test on the cluster, then `gates/03-shadow-<date>.md`.
4. **The waiver ends on 2026-12-20.** I'll decide before then whether the level 2 evidence is good enough to ask
   for a real Promote gate, or let both actions drop back to L1.
5. Tasks 020 and 021, which are small and mostly about the message reading right.

## What waits on me

| What | Why it's mine |
|---|---|
| Confirm eval labels (`ownerConfirmed: true`) on the 28 unconfirmed real cases, and calibrate the judge on the console's Calibration tab | Only the owner's confirmation counts toward promotion; the library checks that, not the agent |
| Count the approved level 2 runs against the 30-run limit | Nothing counts them in code; the approvals are in the console's audit and the window closes on the date regardless |
| Approve the registry entry for the GitHub-on-MCP release | It adds an MCP act tool, which raises a risk item ([registry flow](/posts/projects/platform-wardens/from-agent-change-to-approved-registry-entry/#what-raises-risk)) |

One stale line to own up to: the epic's status note still says 0.5.0 is waiting for my registry approval. I approved
it on 2026-12-03, and 0.6.0 the next day.

The other pages for this agent: [authentication and access](/posts/projects/platform-wardens/terraform-drift-authentication-and-access/),
[security and guardrails](/posts/projects/platform-wardens/terraform-drift-security-and-guardrails/) and
[governance and evals](/posts/projects/platform-wardens/terraform-drift-governance-and-evals/).

{% include project-agent-nav.html %}
