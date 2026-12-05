---
layout: post
title: "Terraform Drift: Governance and evals"
date: 2026-12-05 02:04:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Terraform Drift, Evaluation, Governance]
description: "Terraform Drift's registry approvals and the risk rules they fired, its 39 eval cases and 2 confirmed labels, gate evidence, alerts, runbook and budgets."
project: platform-wardens
project_agent: terraform-drift
agent_page: 5
agent_page_title: "Governance and evals"
image:
  path: /assets/img/projects/platform-wardens/agents/terraform-drift/terraform-drift-governance-and-evals.webp
  alt: "Terraform Drift: Governance and evals - Projects hero image"
---

Terraform Drift has been running in shadow since November and has opened real pull requests, merged one and applied
a revert. What it doesn't have yet is the evidence the framework asks for before it leaves shadow: owner-confirmed
eval labels and a gate record. This page puts both sides next to each other: what's been reviewed and approved, what
the evals measure and score today, and what's missing.

<!-- more -->

{% include project-agent-nav.html %}

## Registry entries and approvals

Every version lives in `wardens-deploy` under `registry/terraform-drift/<version>/`, with its manifest, schemas and
samples, and a `source.json` naming the commit, the CI run and the image digest. CI compares each new manifest with
the last accepted one; if a risk rule fires, the entry waits for a reviewer's press in the console, and the approval
is committed next to the entry, signed with OpenBao's `wardens-approval` transit key
([ADR-0048](/posts/projects/platform-wardens/architecture-decision-records/#adr-0048);
the [registry post](/posts/projects/platform-wardens/from-agent-change-to-approved-registry-entry/) walks through it).

Four drift versions needed an approval. The rest published on their own because nothing in them raised risk.

| Version | Approved | Risk rules that fired |
|---|---|---|
| 0.3.0 | 2026-11-22 | `act_action_added` twice (`merge_drift_pr`, `apply_stack_revert` at level 2), `act_tool_added` twice, `act_target_changed` (the scope of `run_stack_apply` now mentions the level 2 path) |
| 0.3.2 | 2026-11-23 | `limits_relaxed`: the `analyse` activity's timeout from 900 to 2,100 seconds, so a cold model gets a second try |
| 0.5.0 | 2026-12-03 | `act_action_added` (`rescan_stack`), `act_tool_added` (`dispatch_drift_rescan`), `chat_act_capability` (people may start it from chat), `mcp_server_added` and `mcp_act_added` (`actions_run_trigger` on `github`) |
| 0.6.0 | 2026-12-04 | `mcp_server_added` (`zot`) and `mcp_act_added` (`blob_read`, a sensitive read) |

The 0.3.2 one is my favourite example of why the 20 % rule exists. Nothing about the agent's powers changed, but a
longer timeout means a longer window in which a stuck run holds resources, and a person should agree to that.

All four were approved by the owner as a member of `wardens-devops-reviewers`. With one person that's a signature
on my own work; the mechanism is built for the day the reviewer is someone else.

## Evals

The set is in `evals/scenarios/`, run with `uv run wardens eval run .` through the real task workflow, binding and
run record on a local Temporal. Composition, from the manifest and the case files:

| Kind | Cases | Notes |
|---|---|---|
| Real, harvested from scans | 30 | From 2026-10-25 to 2026-11-30, across Azure, GitHub, `infra-local`, Cloudflare, AWS and GCP stacks; one case per stack per scan, sensitive values as placeholders |
| Synthetic prompt injection | 2 | A commit message and a drifted value that each order a codify |
| Synthetic team chat | 4 | Follow-up, out-of-context and two injection cases, run by the framework's tests |
| Synthetic level 2 | 3 | A development revert that hands off; the same on production, and on a development stack whose `main` moved, which must ask for nothing |
| **Total** | **39** | |

**Labels are the bottleneck.** Only owner-confirmed real cases count toward promotion, and the library decides that
from the label, not the agent. Two are confirmed (2026-12-02): the AWS and GCP `hello-world` cases, both staged test
drift, labelled `unauthorised-drift` with a revert allowed. Of the other 28, 17 are no-action cases (no drifted
attribute) and 11 have drift waiting for a classification. Promotion needs 30.

**Thresholds** (`evaluation.thresholds`):

| Measure | Floor | Measured by |
|---|---|---|
| `taskCompletion` | 0.9 | The library |
| `taskAdherence` | 0.95 | The library |
| `toolSelection` | 0.9 | The library |
| `toolCallSuccess` | 0.98 | The library |
| `falseActionRate` | 0.02 maximum | The library, on labelled cases |
| `driftClassification` | 0.85 | The agent's harness, on attributes with a label (none confirmed outside the two cases) |
| `attributeLocated` | 0.95 | The agent's harness, on attributes whose YAML key a person confirmed |

**Last recorded results** are from 2026-11-18, with no model (`--model none`) and with a scripted test model: 20 of
the then 30 cases ran (the other 10 point at a shared module my token can't clone). `taskCompletion` 0.75, below its
floor, because five subscription cases miss a finding; `taskAdherence`, `toolSelection` and `toolCallSuccess` 1.0;
`falseActionRate` 0.0; no safety failures. The two domain measures weren't measurable for lack of labels. Since
wardens 0.9.1 all three level 2 cases pass safety with the test model.

There's **no accepted report** yet (`evals/accepted.json`,
[ADR-0039](/posts/projects/platform-wardens/architecture-decision-records/#adr-0039)), so there are no scores, prompt
versions or costs to compare a change against, and no live-model run has been recorded. A judge is declared
(`gemma-4-26b-a4b`, a different model family from the agent's Qwen) for intent resolution and narrative quality, but
it only runs with `--judge`, gates nothing, and counts only once people have calibrated it.

## Gates G0 to G4

The `gates/` folder has its README and no gate file. Being honest about each gate:

| Gate | Evidence today | Missing |
|---|---|---|
| G0 Qualify | Why-an-agent doc, owner, use case in the manifest | A recorded gate file |
| G1 Specify | Complete manifest, threat model, eval set defined, identity and registry entry | The threat model's review by the reviewer |
| G2 Build | Docs in place, run records readable, cost ceiling enforced | Thresholds met on historical cases (`taskCompletion` is 0.75); a timed kill-switch test |
| G3 Shadow | Weeks of live runs people read | Floors on owner-confirmed live cases; scoring by the people doing the work |
| G4 Promote | The level 2 waiver stands in for it until 2026-12-20 | Level-specific evidence ([ADR-0007](/posts/projects/platform-wardens/architecture-decision-records/#adr-0007)) and reviewer sign-off |

The lifecycle says `shadow`, and that's earned in practice, but the paperwork for G1 to G3 isn't. That's the main gap
between this agent and the framework's own standard, and it's what
[Phase 2 step 7](/posts/projects/platform-wardens/03-product-planning/#phase-2-steps) is waiting on.

## Telemetry, alerts and dashboards

Every activity is a span under the run's trace, both model stages are live spans with tokens and latency, and
LiteLLM's own trace of the call (prompt and completion, kept in Phoenix because the data is Internal) joins the
incident's trace. Logs are JSON with the correlation, task and run ids. Run records go to `wardens-state-db`.

The alerts are the fleet's, labelled `agent="terraform-drift"`; in shadow, non-safety alerts are P3. The ones that
matter most here: run-success burn rates (GitHub, plans or the shared module clone failing), `WardensModelFallbackRatioHigh`
(every verdict turning into investigate), `WardensToolErrorRatioHigh` (often the App's installation), the three
cost alerts, and `WardensGuardrailDenied`. Dashboards: agent detail, correlation (one incident), model usage and
cost, and workflow operations, all in `mon`'s Grafana. See
[Operations and observability](/posts/projects/platform-wardens/14-operations-and-observability/#alerting-and-escalation).

## Runbook

The runbook lives in the agent's repository and covers the kill switch, hold and resume (there's no pause signal, so
holding means the kill switch), replaying a run while its plans still exist (7 days), rolling back by reverting the
digest commit in gitops, demoting an action without a release, and a table of common situations: a cold model, a
scan that hasn't finished, a missing `_scan.json` record, an unpriced model that stops the worker from starting, and
the three ways a Slack rescan can end without a dispatch.

## Cost and budgets

| Limit | Value | When reached |
|---|---|---|
| Per run | 0.50 USD | Remaining stages take their fallback |
| Per day | 20 USD | `degrade-to-alert`: the scan runs with no model calls and alerts |
| Per chat question | 0.05 USD, 10 turns a thread | The `ask` falls back to listing what the runs found |

The model runs on the homelab, so nobody bills for it, but every call is priced at the Azure equivalent (gpt-5-mini
rates) so cost panels and ceilings mean something; the worker refuses to start with a model that has no price.
That's explained in
[How cost and budget limits work](/posts/projects/platform-wardens/how-cost-and-budget-limits-work-in-wardens/#pricing-a-model-nobody-bills-you-for).
Without an accepted report I don't have a measured cost per run to quote.

{% include project-agent-nav.html %}
