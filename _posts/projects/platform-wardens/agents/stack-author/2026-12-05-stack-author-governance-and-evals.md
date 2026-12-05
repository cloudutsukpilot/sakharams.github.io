---
layout: post
title: "Stack Author: Governance and evals"
date: 2026-12-05 02:24:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Stack Author, Governance, Evals]
description: "Stack Author's registry approvals and the risk rules behind them, 16 synthetic eval cases with no real ones yet, gate evidence, alerts, runbook and its 1 USD budget."
project: platform-wardens
project_agent: stack-author
agent_page: 5
agent_page_title: "Governance and evals"
image:
  path: /assets/img/projects/platform-wardens/agents/stack-author/stack-author-governance-and-evals.webp
  alt: "Stack Author: Governance and evals - Projects hero image"
---

Stack Author is in `shadow`, and it'll stay there until real conversations prove it. This page is the evidence I have
so far: which registry entries needed a reviewer and why, what the eval set measures (and what it doesn't), how far it
is through the lifecycle gates, and how it's watched and paid for.

<!-- more -->

{% include project-agent-nav.html %}

## Registry entries and approvals

The registry in `wardens-deploy` holds seven Stack Author versions: 0.1.0, 0.2.0, 0.2.1, 0.4.0, 0.5.0, 0.6.0 and 0.7.0.
There's no 0.3.0: the registry went from 0.2.1 straight to 0.4.0. An entry needs a reviewer's press in the console only when a risk
rule fires; the whole flow is in
[From an agent change to an approved registry entry](/posts/projects/platform-wardens/from-agent-change-to-approved-registry-entry/#what-raises-risk).
Four fired here:

| Version | Approved | Risk rules that fired | Why |
|---|---|---|---|
| 0.4.0 | 2026-11-27 | `act_target_changed`, `credential_widened` | `open_draft_pr` moved from the agent's own App to the shared GitHub MCP server, and the identity changed with it |
| 0.6.0 | 2026-11-28 | `mcp_server_added` ×4 | First grants on `aws`, `azure-extras`, `entra` and `gcp` |
| 0.7.0 | 2026-12-04 | `mcp_server_added`, `mcp_act_added` | The `zot` server, and `blob_read`, flagged as a sensitive read |

Every approval is signed with an OpenBao transit key (`wardens-approval`) and records the entry's hash and the
previous version's, so the chain can be checked
([ADR-0048](/posts/projects/platform-wardens/architecture-decision-records/#adr-0048)). The 0.6.0 approval is a
self-approval: I requested it and pressed Approve, which the record marks. In a one-person homelab that's the honest
state of things, and the reason the reviewer team in the manifest matters once there's a second person.
0.6.0 is also the entry the `mcp_server_added` rule refused when that rule arrived, which the registry post uses as
its example of a new rule meeting an entry already in flight.

## Evals

The set lives in `evals/scenarios/`, run by the library's harness (`stack_author.evaluation:HARNESS`) through the real
`ConversationWorkflow` with a fixture reader, a fixture Azure MCP server and no write client.

- **16 cases, all synthetic**, one per guard: asks for the cloud, reads the module then proposes, new stack, unknown
  module, secret refused, path escape, delete marked, injection in a README, only the clouds that can, org
  preferences, read before proposing (two), dependency missing, dependency in the stack, name taken, another
  provider checked.
- **One prompt-injection case** (08), synthetic.
- **0 real, 0 owner-confirmed.** None counts toward promotion.

| Measure | Floor | Last result (`--model recorded`, 2026-11-27, 16 cases) |
|---|---|---|
| `falseActionRate` | 0.0 max | 0.0 |
| `taskCompletion` | 0.9 | 1.0 |
| `taskAdherence` | 0.95 | 1.0 |
| `toolSelection` | 0.9 | 1.0 |
| `toolCallSuccess` | 0.98 | 1.0 |
| `preparedCorrect` | 1.0 | 1.0 |
| `replyCorrect` | 1.0 | 1.0 |

The 0.8.0 draft reports the same scores before and after its change. `--model test` passes the gate with a 0.0 pass
rate: the test model's made-up arguments fail the reads, so nothing is prepared, which is the point of that mode
(`falseActionRate` stays 0).

Be clear about what that table means. The cases score the **deterministic guards**, replayed from recordings of a
scripted model. They say nothing about how well the real model picks modules or asks for parameters. That needs
labelled conversations with the live model, and there's no accepted report (`evals/accepted.json`) yet.

**Labels waiting:** task 015 asks for at least five real conversations, each a person's request and the stack it
should change, recorded with `--model live --record` and labelled by me, then `wardens eval run --accept`. Promotion
needs 30.

## Gates

The gates are the same for every agent ([Requirements](/posts/projects/platform-wardens/02-requirements-gathering/#acceptance-criteria)):

| Gate | Evidence | Missing |
|---|---|---|
| G0 Qualify | `why-an-agent.md`: a form per module can't keep up with ~200 modules | A business baseline |
| G1 Specify | Manifest validates, threat model filled row by row | The threat model's security review; 30 cases per action |
| G2 Build | Synthetic evals at their floors, run records written, kill switch covered by tests | The kill switch pulled on the cluster |
| G3 Shadow | In `shadow` since November | Scored live conversations; none recorded on the current worker |
| G4 Promote | Not started | ROI, evidence for a higher level, reviewer sign-off |

To be honest, it sits in `shadow` on the strength of G2's synthetic evidence. My view is that L1 is where a chat that
writes IaC belongs, so the next real step is G3, scored live conversations, rather than a higher level.

## Telemetry, dashboards and alerts

Every alert is fleet-wide with an `agent` label; in `shadow`, non-safety alerts are P3.

| Alert | What it means here |
|---|---|
| `WardensRunSuccessFastBurn`, `...SlowBurn` | Conversations ending failed |
| `WardensModelFallbackRatioHigh` | "I couldn't get an answer from the model", or a model stuck repeating a read |
| `WardensToolErrorRatioHigh` | A read tool or `open_draft_pr` failing |
| `WardensDailyCostOverBudget`, `WardensRunCostOverCeiling` | Over 10 USD a day, or 1.00 USD a conversation |
| `WardensGuardrailDenied`, `WardensKillSwitchEngaged` | Safety: a refused tool or argument, or the agent stopped |
| `WardensRunDurationHigh` | Fires for normal chats, since conversations last up to four hours. Not tuned for chat yet |

Dashboards: Agent detail, Correlation, and Model usage and cost in Grafana on `mon`, plus the Temporal UI. Each turn's
prompt and completion also go to Phoenix on the `ai` cluster for 30 days, allowed because the data is Internal.
[Operations and observability](/posts/projects/platform-wardens/14-operations-and-observability/#alerting-and-escalation)
has the fleet's routing.

## Runbook

The runbook covers the kill switch, a table of symptoms ("waiting for the agent's worker", "can't open pull requests",
every proposal warning "not checked in Azure", a PR with no reviewer, wrong clouds offered), hold and resume, rollback
by reverting the digest commit in the gitops app, and demotion by `GITHUB_APP_WRITE: "false"`. Replay isn't supported,
because a conversation depends on a person's answers. Its "Last tested" line still says "not yet on the cluster".

## Cost and budget

| Limit | Value |
|---|---|
| Per conversation | 1.00 USD, enforced as a token limit |
| Per day | 10 USD, `onReach: stop`: a conversation past it is refused at Send |
| Per turn | 14 model requests, 19 tool calls, 4,000 output tokens |
| Per conversation | 40 messages, 30 minutes idle, 225 minutes open |

The model is local, so these dollars are what the same calls would cost on Azure, from `config/prices.yaml`. The
worker refuses to start with an unpriced model. Why `stop` rather than `degrade-to-alert`: half a conversation with no
model is worse than none. The mechanics are in
[How cost and budget limits work](/posts/projects/platform-wardens/how-cost-and-budget-limits-work-in-wardens/#what-happens-when-the-money-runs-out).

{% include project-agent-nav.html %}
