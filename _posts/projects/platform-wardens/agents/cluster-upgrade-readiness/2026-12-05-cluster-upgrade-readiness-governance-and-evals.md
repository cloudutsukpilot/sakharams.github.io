---
layout: post
title: "Cluster Upgrade Readiness: Governance and evals"
date: 2026-12-05 02:29:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Cluster Upgrade Readiness, Governance, Evals]
description: "Three registry entries and one approval, no eval cases or harness yet, the gate evidence it has and lacks, shared alerts, a short runbook and a 5-cent run budget."
project: platform-wardens
project_agent: cluster-upgrade-readiness
agent_page: 5
agent_page_title: "Governance and evals"
image:
  path: /assets/img/projects/platform-wardens/agents/cluster-upgrade-readiness/cluster-upgrade-readiness-governance-and-evals.webp
  alt: "Cluster Upgrade Readiness: Governance and evals - Projects hero image"
---

Cluster Upgrade Readiness is deployed and in `shadow`, but its governance record is thinner than its code. There's one
approval in the registry, no eval case, no harness, and a runbook nobody has tested on the cluster. This page lays out
what exists and what's missing, without dressing it up.

<!-- more -->

{% include project-agent-nav.html %}

## Registry entries and approvals

`wardens-deploy` holds three versions: 0.1.0 (from the monorepo), 0.2.0 (its own repository) and 0.3.0 (the worker).
Only 0.3.0 needed a press in the console
([From an agent change to an approved registry entry](/posts/projects/platform-wardens/from-agent-change-to-approved-registry-entry/#what-raises-risk)):

| Version | Approved | Risk rule | Why |
|---|---|---|---|
| 0.3.0 | 2026-11-20 | `credential_widened` | `identity.provider` changed from "short-lived tokens per cluster, not built" to the worker's own 15-minute service account token on `wardens` |

It's a self-approval: I requested it and approved it, and the signed record says so. The entry's hash and the previous
version's are in it, signed with the platform's approval key
([ADR-0048](/posts/projects/platform-wardens/architecture-decision-records/#adr-0048)).

The registry entry stays at 0.3.0 while the running image has moved on: CI rebuilt it for the openssl base image and
library bumps and promoted the new digest to the gitops app, with no manifest change. Two entries are coming:

- **0.4.0 (open PR):** `mcp_server_added` will fire twice, for `kubernetes` and `web_search`. It needs my approval.
- **0.3.1 (draft):** another identity change for the second token on the other clusters, if that route survives.

## Evals

This is the weakest part. From the evaluation doc and the manifest:

- **`caseCount: 0`.** `evals/scenarios/` holds only its README.
- **No harness.** `wardens eval run . --model test --gate` reports that and passes, which is exactly the hole the
  dataset rule is there to show (`check-agent`'s `eval-dataset` rule reports it as a warning).
- **No accepted report**, no labels, no owner-confirmed cases.

The thresholds are already set, and they're the right ones:

| Measure | Floor | Why |
|---|---|---|
| `blockerRecall` | 1.0 | A missed blocker is the failure that matters: a wrong "ready" leads to a failed upgrade |
| `falseBlockerRate` | 0.05 | Some noise is tolerable; a person reads every report |
| `planOrderCorrect` | 1.0 | Skipping a minor in an in-place plan is in `neverDoes` |

No judge or rubric: the outputs are structured (checks with ids, ordered steps), so exact comparison against labels
is enough.

What exists instead are unit tests (`tests/unit/test_readiness.py`, `test_workflow.py`): each rule, the plan order and
the artifacts on hand-built facts with a fake `Kube`. Useful, but they don't measure recall on real clusters.

**What the first cases need** (task 012): a harness that runs recorded cluster facts through the workflow; five real
cases, each a recorded fleet with the blockers and plan I agree with, the 2 November fleet first; one prompt-injection
case (an instruction in a label, annotation or webhook name, synthetic is fine); and one no-action case, say `core`
alone on 2 November. Promotion needs 30.

## Gates

([Requirements: acceptance criteria](/posts/projects/platform-wardens/02-requirements-gathering/#acceptance-criteria))

| Gate | Evidence | Missing |
|---|---|---|
| G0 Qualify | `why-an-agent.md`, with the honest answer that it's a workflow | A baseline for the ROI measures |
| G1 Specify | Manifest validates, threat model filled in | 30 eval cases; the threat model's review |
| G2 Build | Unit tests, run records written by the worker, kill switch checked first in code | Evals at their floors; the kill switch pulled on the cluster |
| G3 Shadow | Deployed in shadow since 20 November | Live runs scored by a person |
| G4 Promote | Not applicable yet | It's L0 with no action, so there's no higher level on offer |

It's in `shadow` without passing G2's eval bar. For a read-only L0 report with no model, I think that was a reasonable
risk to take, but it means the agent has never been measured, only tested. The threat model and evaluation docs still
say the stage is `build`; they need to catch up.

## Telemetry, dashboards and alerts

It has no alerts of its own. The fleet-wide wardens alerts apply with `agent="cluster-upgrade-readiness"`: run
failures, worker down (`WardensWorkerNoPollers`, `WardensTelemetryMissing`), kill switch engaged, run records not
stored. There's no model, so the model and cost alerts can't fire in practice.

The worker writes a run record per run to `wardens-state-db` and spans through `wardens.telemetry`; the shared Agent
detail and Correlation dashboards show it like any other agent. The Slack digest per run is the output people actually
read. [Operations and observability](/posts/projects/platform-wardens/14-operations-and-observability/#metrics-and-dashboards)
has the fleet dashboards.

An alert I'd add: "the weekly run didn't happen". A schedule that silently stops is the failure mode a weekly
read-only agent is most exposed to, and today nothing would notice.

## Runbook

Short, because there's little to do:

- **Run by hand:** a console sample, or the CLI on the homelab PC with `--all-k3d`.
- **"Not read":** `/version` failed; check the context and access.
- **"Not checked: …":** one read failed; grant the read or read the error. That check wasn't evaluated, and the report
  says so.
- **"No version source":** not k3s, or the channel fetch failed; give `--target`.
- **"No Velero on this cluster":** expected on `mon` and `wardens`; a warning, not a blocker.
- **Rollback:** revert the digest commit in the gitops app; Argo CD rolls the worker back.
- **Replay:** run again. Results reflect the clusters now, not then.
- **Hold and resume, demote:** not applicable at L0.

## Cost and budget

| Limit | Value |
|---|---|
| Per run | 0.05 USD |
| Per day | 1 USD, `onReach: degrade-to-alert` |
| Run timeout | 900 seconds |
| Per cluster read | 180 seconds (about ten reads, 30 seconds each at most) |
| Channels fetch | 60 seconds |

With no model, it spends nothing on tokens; the ceilings exist because every agent must declare them
([How cost and budget limits work](/posts/projects/platform-wardens/how-cost-and-budget-limits-work-in-wardens/)). The
pod asks for 10m CPU and 128 MiB, with a 384 MiB memory limit.

{% include project-agent-nav.html %}
