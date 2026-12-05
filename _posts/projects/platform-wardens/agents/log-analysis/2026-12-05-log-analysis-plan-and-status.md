---
layout: post
title: "Log Analysis: Plan and status"
date: 2026-12-05 02:30:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Log Analysis, Roadmap]
description: "The Log Analysis agent at 0.1.0: a deterministic pipeline on recorded logs for four sources, its registry entry approved, and the MCP routes, evals and shadow still ahead."
project: platform-wardens
project_agent: log-analysis
agent_page: 1
agent_page_title: "Plan and status"
image:
  path: /assets/img/projects/platform-wardens/agents/log-analysis/log-analysis-plan-and-status.webp
  alt: "Log Analysis: Plan and status - Projects hero image"
---

"What's going wrong in these logs, since when, and where's the evidence?" is a question all three teams ask, in four
different consoles. The Log Analysis agent is meant to answer it the same way for Azure Log Analytics, CloudWatch
Logs, Cloud Logging and GitHub Actions. It's two days old: the decision is from 2026-12-03, the code from 2026-12-04,
and it has only ever read recorded logs.

<!-- more -->

{% include project-agent-nav.html %}

## What it's for

For one source scope and a window of at most 24 hours, it returns the error patterns as templates, ranked, each
with:

- its count in the window and in a baseline (by default the same length just before), and the spike factor;
- its first occurrence over the last 7 days;
- up to three redacted example lines;
- a link that opens the same query in the source's own console (the Azure portal's Logs blade, CloudWatch Logs
  Insights, Logs Explorer, or the GitHub job log at the line).

It also says what it couldn't check, and when it's worth asking the Change Correlator what changed shortly before the
first occurrence.

It never changes anything, and that's not a phase: L0 is the target, not the starting point. A fix belongs to the
agent that owns the resource. It also isn't for "why did this one CI run fail" (that's
[CI/CD Triage](/posts/projects/platform-wardens/cicd-triage-plan-and-status/)), metrics (the planned metrics agent) or
"what changed" (the Change Correlator).

The decisions are [ADR-0055](/posts/projects/platform-wardens/architecture-decision-records/#adr-0055) (one common
agent, deterministic first, one data-plane MCP route and identity per source, the model never writes a query) and
[ADR-0056](/posts/projects/platform-wardens/architecture-decision-records/#adr-0056) (logs and metrics are separate
agents, and incident triage calls both).

## Who it serves

It's the first **common** agent in the catalog: owned by SRE, reviewed by DevOps, used by DevOps, SRE and DBA. Most of
its callers will be other agents through a child task (incident triage first, CI/CD Triage later, the SQL agents after
that), not people typing a request. A person can still start it from the console once it's in `shadow`; there's a
sample request for the AWS test log group.

## Where it stands

| | |
|---|---|
| Version | 0.1.0, on `wardens` 0.13.0 |
| Lifecycle stage | `build`, not routable |
| Autonomy | L0, empty action catalog, and staying there |
| Registry | 0.1.0 approved 2026-12-04 |
| Deployed | No: there's no deploy target for it on the `wardens` cluster yet |
| Live sources | None. The GitHub grant exists; the three cloud routes don't |
| Model | Declared (explain stage on the homelab model), not built |
| Eval set | 5 synthetic cases, passing; none owner-labelled |

The repository was created through the GitHub-as-code repository on 2026-12-04, and the first push plus one CI fix
(Checkov had to skip a planted fake AWS key in a test fixture) made `main` green the same day. The registry entry
was published by that build and approved in the console that evening.

One note for anyone reading the repository's own plan: its `epic/EPIC.md` still says the repository is waiting on
the owner's merge. That line is stale; the framework's phase file and the task's comments have the current state.

## Version history

| Version | Date | What |
|---|---|---|
| 0.1.0 | 2026-12-04 | From the agent template; source adapters for four sources with fixed query templates; redact, cluster, rank and first occurrence; `log-analysis run --recorded`; a log generator; five eval cases; the SRE skills as reference material |

The changelog's entries are still under "Unreleased", although 0.1.0 is the version the manifest and the registry
carry.

## The plan

The work is split between the agent's own repository and the framework's phase 75 (`epic/75-log-analysis-agent/`),
because the MCP routes, test log sources and identities aren't the agent's code.

| Task | What | Status |
|---|---|---|
| 059 | The decision and the agent's specification | Done (2026-12-03) |
| 065 | The repository and its deterministic pipeline, CLI on recordings | Done (2026-12-04) |
| 060 | Test log sources in Azure, AWS and GCP, written by the generator | To do |
| 061 | Azure Log Analytics through a second Azure MCP instance | To do |
| 062 | `mcp-aws-logs`: CloudWatch Logs Insights reads | To do |
| 063 | `mcp-gcp-logs`: Cloud Logging reads | To do |
| 064 | GitHub Actions logs through the existing GitHub MCP server (checked live) | To do |
| 066 | The explain stage and the eval set (30 owner-labelled cases a source) | To do |
| 067 | Deploy, shadow and child tasks from incident triage and CI/CD Triage | To do |
| 068 | Docs, call map and the public roadmap line | To do |

Inside the agent's repository the same work is five phases: the deterministic pipeline (done), live routes (to do),
explain and evals (to do), deploy and shadow (to do), and its own repository and CI (done in practice, still marked in
progress there).

## How it maps to the roadmap

It's [Phase 1 step 7](/posts/projects/platform-wardens/03-product-planning/#phase-1-steps) on the public roadmap: a
shared evidence agent that domain agents call through child tasks. That row is in progress, with "a spec that follows
the framework, then a shadow run on `wardens` with handoffs from other agents" as its exit. The spec part is done;
the shadow part hasn't started. Step 7a, the separate metrics agent, follows the same contract shape.

## What waits on the owner

- **The data-plane approvals.** Each log tool on a cloud route needs the console approval `mcp_data_plane_added`
  when its grant lands (tasks 061 to 063). The GitHub grant was already approved with 0.1.0.
- **Eval labels.** The 30 cases a source the specification asks for need the owner's labels (task 066).
- **Cloud spend.** The owner set a cap of 3 USD a month across Azure, AWS and GCP for the test sources and the query
  scans together. Task 060 has to fit inside it.

The owner's other answers are already in: the explain stage uses the local homelab model so log text never leaves the
homelab, the first targets are the test sources plus the one existing Azure workspace (from the RAG-on-cloud project),
and any other target is a registry review.

## What's next

Task 060 comes first, because there's nothing to read otherwise: in AWS and GCP the only infrastructure today is a
hello-world VPC, and Azure has one workspace. Then the routes, one at a time, each with a live request through the
agent. Then the explain stage, and only with real cases on every source does it make sense to deploy it in shadow and
let incident triage call it.

{% include project-agent-nav.html %}
