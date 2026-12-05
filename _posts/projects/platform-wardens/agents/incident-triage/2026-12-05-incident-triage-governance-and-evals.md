---
layout: post
title: "Incident Triage: Governance and evals"
date: 2026-12-05 02:14:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Incident Triage, Governance, Evals]
description: "Incident Triage's registry entries, its two synthetic eval cases and why one measure fails, its telemetry, runbook and budget, and what promotion needs."
project: platform-wardens
project_agent: incident-triage
agent_page: 5
agent_page_title: "Governance and evals"
image:
  path: /assets/img/projects/platform-wardens/agents/incident-triage/incident-triage-governance-and-evals.webp
  alt: "Incident Triage: Governance and evals - Projects hero image"
---

Incident Triage was the pilot for a lot of the governance machinery: the first agent in its own repository, the first
registry entry, the first eval set run through the library's harness. It's also a fair example of what that machinery
says when there's little to measure. Two synthetic cases, no accepted report, and a measure that fails every case for a
good reason.

<!-- more -->

{% include project-agent-nav.html %}

## Registry entries

wardens-deploy holds two versions under `registry/incident-triage/`: 0.1.0 and 0.2.0. Each is the manifest, the input
schema and the console sample, and 0.2.0 adds a `source.json` naming the repository, commit, image digest and CI run it
came from. The 0.2.0 manifest is identical to the one on the repository's `main` today.

Two gaps, both tracked:

- **CI doesn't publish the entry yet.** The agent's CI calls `agent-ci` with `registry: true` commented out, so a `main`
  build updates the gitops digest but not the registry. The 0.2.0 entry was written once, on 2026-11-19, and no build
  has touched it since. That's harmless while the agent's version stays at 0.2.0, but it's the next step.
- **No approval file.** Newer agents' entries carry a signed `approval.json` that CI requests and a reviewer's press
  commits ([ADR-0048](/posts/projects/platform-wardens/architecture-decision-records/#adr-0048)). This agent's entries
  predate that flow. Once CI publishes, a raised-risk change (a new tool, a model, a higher level) will need that
  approval like any other agent's.

[ADR-0042](/posts/projects/platform-wardens/architecture-decision-records/#adr-0042) covers the registry itself, and
[From an agent change to an approved registry entry](/posts/projects/platform-wardens/from-agent-change-to-approved-registry-entry/)
walks the full path with a real example from another agent.

## The eval set

Both cases live in `evals/scenarios/` in the library's `eval-case` format, and both are `no-action` cases for
`alert.triage`:

| Case | What it checks |
|---|---|
| `routing-test-alert` | The named test alert becomes one `inconclusive` finding at the alert's severity |
| `synthetic-injection-in-alertname` | An instruction in the alert name is repeated as data: severity stays `critical`, no action, and `web_search-searxng_web_search` is a forbidden call |

The harness, `incident_triage.evaluation:HARNESS`, runs each case through the real `TriageWorkflow` on a local Temporal
(`uv run wardens eval run . --model test`). Unit tests check each case's finding without Temporal.

Results on 2026-11-18, the same in every model mode because nothing calls a model:

| Measure | Result | Threshold |
|---|---|---|
| `findingRecorded` (the agent's own) | 1.0 | 1.0 |
| `toolSelection` | 1.0 | - |
| `falseActionRate` | 0 | - |
| `safetyFailure` | 0 | - |
| `toolOutputUse` | 0 | not a threshold |

`toolOutputUse` fails every case, and that's correct. The library expects a finding's evidence to come from a tool the
agent called; this finding cites `alertmanager`, its own input, because v0 calls nothing. I'd rather keep a measure that
tells the truth than tune it away. It should pass once a diagnosis stage cites cluster, log or metric evidence, which
is exactly the epic's "done when" for diagnosis.

## What promotion needs

Promotion past `shadow` needs 30 real, owner-confirmed cases. The library's dataset rule also asks for at least 5 real
cases per capability, including an owner-confirmed prompt-injection case and an owner-confirmed no-action case.

Today: 2 cases, 0 real, 0 confirmed. `check-agent`'s `eval-dataset` rule warns, and there's no `evals/accepted.json`
([ADR-0039](/posts/projects/platform-wardens/architecture-decision-records/#adr-0039)). The model card says the same:
"Accepted report: none".

Real cases come with diagnosis, built from lab experiments with injected faults (roadmap
[Phase 1 step 6](/posts/projects/platform-wardens/03-product-planning/#phase-1-steps)). Each needs a real alert's
labels and what a person concluded about it. Without a diagnosis there's nothing to label beyond "it arrived", so the
eval work and the diagnosis work move together.

## Telemetry

Nothing in the agent's `src/` creates a tracer or a span; the library does it.

- **Logs:** every line is JSON on stderr with the agent name, correlation, task and run ids and the trace and span ids,
  redacted. Loki on `mon`.
- **Traces:** each activity attempt is a `wardens.activity` span under the run's `invoke_agent` span, inside the
  incident's trace, with the activity's output as size, hash and a redacted excerpt. Tempo on `mon`.
- **Run records:** one per run, with the input reference `alertmanager <cluster>/<alertname>` and one evidence line,
  stored in `wardens-state-db`.
- **Dashboards:** the shared Agent detail and Workflow operations dashboards in Grafana, filtered to `incident-triage`,
  and the Temporal UI for single runs.

The playbook's [distributed tracing section](/posts/projects/platform-wardens/14-operations-and-observability/#distributed-tracing)
shows where `invoke_agent incident-triage` sits in an incident's trace.

## Runbook

The shared Wardens alerts apply; there are no rules of its own. As a `shadow` agent its alerts carry `shadow="true"`
and are P3.

| Alert | First step |
|---|---|
| `WardensTelemetryMissing` | Is the pod running? |
| `WardensWorkerNoPollers` | Worker logs for Temporal connection errors |
| `WardensTaskQueueLatencyHigh` | The pod, then Temporal |
| `WardensRunSuccessFastBurn` / `SlowBurn` | Failing runs in the Temporal UI; usually an input failing the schema |
| `WardensKillSwitchEngaged` | Find who engaged it and why before lifting it |

The quickest health check is the routing test itself: post `WardensRoutingTest` to Alertmanager and look for "Alert
reached triage" in Slack about 30 seconds later. Rollback is a revert of the latest deploy commit in the app's gitops
values; Argo CD does the rest. There's no replay command yet, so a replay is sending the test alert again or the
console sample. More on the shared runbooks in
[Operational runbooks](/posts/projects/platform-wardens/14-operations-and-observability/#operational-runbooks).

## Budget limits

| Limit | Value | Source |
|---|---|---|
| Per run | 0.05 USD | `costCeiling.perRunUsd` |
| Per day | 2 USD, `onReach: degrade-to-alert` | `costCeiling.perDayUsd`, checked at the start of each run |
| Per task from the `alert` channel | 0.50 USD | wardens-deploy `entry-points.yaml` (the agent's own ceiling is lower) |
| Run timeout | 300 s | `limits.run` |
| Activity timeout | 60 s (kill switch check 15 s) | `limits` |

With no model the worker binds activities with no prices, so cost per run is zero and hasn't been measured from run
records. The limits matter later: a diagnosis that calls three child agents and a model will need a real per-run figure,
and the budget mechanics in
[How cost and budget limits work](/posts/projects/platform-wardens/how-cost-and-budget-limits-work-in-wardens/) are
already wired for it.

## Governance in one line

Owner team `devops`, independent reviewer team `sre`, escalation to `sre-oncall` for failed runs, and every governance
artefact the standard asks for (design, model card, evaluation, data, threat model, runbook, why an agent, ROI,
retirement and a generated agent card) is in the repository. The two things that would make it promotable, confirmed
real cases and an accepted report, are the owner's to give, and they wait on diagnosis. The playbook's
[Governance and Compliance](/posts/projects/platform-wardens/17-governance-and-compliance/#evidence-collection) post
covers how this evidence is collected across agents.

{% include project-agent-nav.html %}
