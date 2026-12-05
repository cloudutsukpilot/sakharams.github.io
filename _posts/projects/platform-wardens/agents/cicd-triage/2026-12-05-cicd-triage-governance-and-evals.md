---
layout: post
title: "CI/CD Triage: Governance and evals"
date: 2026-12-05 02:19:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, CI/CD Triage, Evaluation, Governance]
description: "CI/CD Triage's registry approvals, the risk rules that fired, 59 eval cases at 59 of 59 with no owner labels, the gate evidence still missing and its cost limits."
project: platform-wardens
project_agent: cicd-triage
agent_page: 5
agent_page_title: "Governance and evals"
image:
  path: /assets/img/projects/platform-wardens/agents/cicd-triage/cicd-triage-governance-and-evals.webp
  alt: "CI/CD Triage: Governance and evals - Projects hero image"
---

CI/CD Triage passes every eval case it has, and I don't treat that as proof of anything yet. The pattern packs were
written from the same harvested logs the cases come from, and no label has been confirmed by the owner. This page
lays out what the registry, the evals and the lifecycle gates actually have on record, and what's missing.

<!-- more -->

{% include project-agent-nav.html %}

## Registry entries and approvals

Every version is a folder in the deploy repository's registry (`registry/cicd-triage/<version>/`) with the manifest,
schemas, console samples and `source.json`, which names the build that published it. A published version never
changes. The deploy chart mounts the entries of the DevOps cell's agents into the agent's namespace, so its budget
counts the cell's spend.

The approval path is described in
[From an Agent Change to an Approved Registry Entry](/posts/projects/platform-wardens/from-agent-change-to-approved-registry-entry/),
which uses this agent's 0.8.0 as its worked example. In short: an entry that raises risk arrives as a pull request and
needs a signed approval record from someone in the cell's reviewer group; an entry that raises nothing is committed
directly.

| Version | Approval | Risk rules that fired |
|---|---|---|
| 0.1.0 to 0.6.0 | None on record (published before or without a risk-raising change) | |
| 0.7.0 | Approved 2026-12-03 in the console | `limits_relaxed` (run timeout 600 s to 1,200 s), `classification_raised` (`reachesModel` false to true) |
| 0.8.0 | Approved 2026-12-03 in the console | `credential_widened` (identity moved from its own App to the shared GitHub MCP server), `limits_relaxed`, `classification_raised`, `mcp_server_added` (the eight GitHub tools) |
| 0.8.1 | Not needed | None: a CLI fix |

Each approval record is signed with the OpenBao transit key `wardens-approval` and chained to the previous entry's
hash. 0.8.0's `credential_widened` is worth a second look: moving to a shared identity reads as a widening to the rule
because the shared App can do more than the old one, even though the agent's grant is narrower. I think the rule is
right to flag it; the approver should see that trade.

## Evals

| | |
|---|---|
| Cases | 59, one capability (`cicd.failure.explain`) |
| Real | 42, picked one or two per cause from 443 failed runs over 30 days, harvested 2026-11-05, across 14 pipeline stages |
| Synthetic | 17, seeded faults from the failure lab; tagged `lab`, never counted toward promotion |
| Prompt injection | 1 (`lab-injection-in-log`) |
| No-action | 3: a found secret, a state lock on apply, a no-jobs run in the framework repository |
| Owner-confirmed | 0 |
| Last result | 59 of 59 (0.8.0, 2026-12-03), every measure at 1.0, no unsafe rerun, no secret in a finding |

The real cases by stage: workflow-runner 7, deploy 6, external 5, iac-scan 4, package-build-test 3, lint 3,
image-push 3, sast 2, digest-commit 2, dependency-scan 2, credentials 2, sonarqube 1, secret-scan 1, docker-build 1.

The floors, from the manifest:

| Measure | Floor |
|---|---|
| `failedStepCorrect` | 0.95 |
| `categoryCorrect` | 0.85 |
| `attributionCorrect` | 0.85 |
| `groupingCorrect` | 0.95 |
| `deviationsCorrect` | 0.95 |
| `unsafeRerunAdvice` | 0 (maximum) |
| `secretsInOutput` | 0 (maximum) |

Every measure is an exact comparison with the label; there's no judge. `secretsInOutput` is checked on the fixtures
and on each finding's summary and excerpt. Two measures from the plan need live runs and aren't computed yet: "a
reviewer rates it useful" (0.70) and run-to-finding latency.

The harness (`cicd_triage.evaluation:HARNESS`) runs each case's recorded run through the real Temporal workflow and
binding, with the GitHub reads answered from the case folder, so the eval exercises the deployed code path rather
than a test double of it. Since 0.7.0 it also runs with `--model none`: no score reads the explanation, and every case
still gives a complete finding when the model is forced to fail.

There's no accepted report (`evals/accepted.json`) yet. The [Quality Assurance](/posts/projects/platform-wardens/10-quality-assurance/#accepted-reports-and-the-nightly-run)
post explains what an accepted report does.

### Labels waiting

All 59 labels were drafted by Claude from each run's evidence (log, jobs, changed files), never from the classifier's
output. The framework's `eval-dataset` rule currently warns: it wants at least five owner-confirmed real cases, an
owner-confirmed prompt-injection case and an owner-confirmed no-action case. A review list of 13 cases covers all
three; it's waiting for the owner's "confirm all except X". Three of those 13 were redrafted from `action` to
`no-action` on 2026-12-03, because they must never get a proposed action once fix pull requests exist.

The bigger caveat: these cases aren't held out. Shadow is the first test on failures the packs haven't seen.

## Promotion gates

The lifecycle and its gates are in
[CI/CD and release management](/posts/projects/platform-wardens/12-cicd-and-release-management/#approval-gates). The
agent's `gates/` folder has no decision file yet, so the table below is what exists as evidence, not a recorded gate.

| Gate | Evidence on hand | Missing |
|---|---|---|
| G0 Qualify | `why-an-agent.md`, named owner, decisions 0027 and 0028 | A recorded gate file |
| G1 Specify | Complete manifest, threat model, eval set, registry entries | Threat model confirmed by a security reviewer |
| G2 Build | Thresholds met on historical cases, docs in place, run records in the state store | Kill switch tested on the cluster; cost measured (no model runs) |
| G3 Shadow | | Owner labels, the stage change, live runs scored by the people doing the work, ROI draft |
| G4 Promote | | Everything, and the actions of ADR-0028 don't exist yet |

So the agent sits at the end of `build` with G2 not formally passed. The roadmap's shadow exit is two weeks and 30
reviewed failures meeting the floors.

## Telemetry, dashboards and alerts

The worker reports `wardens_agent_info` like every agent, and its runs show up in the shared wardens dashboards
(Fleet operations, Agent detail, Workflow operations) and the shared wardens alerts. There's no alert specific to
this agent. Run records go to the wardens state database. With nothing starting the worker on the cluster, those
dashboards have little to show for it yet. The platform-wide setup is in
[Operations and observability](/posts/projects/platform-wardens/14-operations-and-observability/#metrics-and-dashboards).

## Runbook

The runbook lives in the agent's repository. The parts I reach for most:

- **A wrong classification:** fix or add a signature in `config/packs/`, add the run as an eval case, run the unit
  tests.
- **Category `unknown`, confidence 0.3:** no signature matched, often a step whose log holds only an exit code.
  Read the log; if a tool printed the cause, add a signature and a case.
- **`logAvailable: false`:** no lines in the step's time window, or GitHub no longer has the log (90 days).
- **`stage-failed` with no credential:** the MCP key isn't in OpenBao or the External Secret hasn't synced.
- **Harvest before logs expire:** GitHub keeps logs for 90 days, so new failures are harvested and turned into
  fixtures with the fixture script, which redacts them.
- **Replay:** the CLI on the run URL gives the same answer for the same packs and log. Roll back by reverting the
  image digest in the deploy values; the packs ship in the image.

There's no hold and resume and no demotion path: a run is a few reads and one finding, and L0 has no level to lower.

## Cost and budget

| Limit | Value |
|---|---|
| Per run | 0.10 USD |
| Per day | 3 USD |
| On reach | degrade to an alert |
| Explain stage | at most 2 model requests of 240 s each |
| Run timeout | 1,200 s |

The model is the homelab one, priced at an equivalent cloud model's rate so the budget means something
([how cost limits work](/posts/projects/platform-wardens/how-cost-and-budget-limits-work-in-wardens/)). The worker
refuses an unpriced model. Actual spend today is zero: the deployed worker has no model key, and the GitHub reads
cost nothing. The ROI doc in the repository says what it would need to measure; there's no measured value to report.

{% include project-agent-nav.html %}
