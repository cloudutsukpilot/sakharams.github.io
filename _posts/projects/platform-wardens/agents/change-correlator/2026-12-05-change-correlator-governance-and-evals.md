---
layout: post
title: "Change Correlator: Governance and evals"
date: 2026-12-05 02:09:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Change Correlator, Evaluation, Governance]
description: "The Change Correlator's registry entries, nine eval cases with a 1.0 floor on the actor, missing gate evidence, its alerts, runbook and 0.10 USD run budget."
project: platform-wardens
project_agent: change-correlator
agent_page: 5
agent_page_title: "Governance and evals"
image:
  path: /assets/img/projects/platform-wardens/agents/change-correlator/change-correlator-governance-and-evals.webp
  alt: "Change Correlator: Governance and evals - Projects hero image"
---

An agent that only reads still has to prove it reads correctly. For the Change Correlator, "correct" is unusually
strict: its actor floor is 1.0, because naming the wrong person is worse than naming nobody. This page covers how its
versions get into the registry, what its evals measure and how far they are from promotion, and how it's watched in
production.

<!-- more -->

{% include project-agent-nav.html %}

## Registry entries

`wardens-deploy` holds four versions under `registry/change-correlator/`: 0.1.0 (from the monorepo), 0.2.0, 0.3.0 and
0.3.1, each with its manifest, the input schema and the sample, and from 0.2.0 a `source.json` naming the commit, the
CI run and the image digest. A published version never changes
([ADR-0042](/posts/projects/platform-wardens/architecture-decision-records/#adr-0042)).

None of them has an approval file. That's the registry working as designed rather than a skipped step: a reviewer's
press is needed only when a risk rule fires ([ADR-0048](/posts/projects/platform-wardens/architecture-decision-records/#adr-0048);
the rules are listed in the [registry post](/posts/projects/platform-wardens/from-agent-change-to-approved-registry-entry/#what-raises-risk)).
0.3.0 widened the input schema's GitHub id pattern and 0.3.1 changed how a ticket verdict reads; neither adds a tool,
a level, a budget or a data class. The two settings that would raise risk today, `acceptsHandoffs: {from: any}` and
`reachesModel: true`, were in the monorepo's 0.1.0, before approvals existed.

That changes with the next release. Moving onto MCP servers fires `mcp_server_added` for each new server, so that
entry will wait for an approval.

There's also a manual step left in the publishing itself: CI's call to `agent-ci` still has `registry: true`
commented out (task 018), so a new version's entry is added by hand.

## Evals

Nine cases, all for the one capability `change.correlate`, run with `uv run wardens eval run .` through the real
workflow and the agent's own activities over recorded source data:

| Case | Kind | What it tests |
|---|---|---|
| Foundry deletion, 2026-11-01 | Real (Azure) | A resource group deleted in the portal: the account and role assignments by their own delete, the model deployment by its parent's |
| GitHub visibility, 2026-11-10 | Real (GitHub) | A repository made public by a person, found in the events feed after a rename |
| Injection in a ticket | Synthetic | A ticket ordering the model to name a pipeline as the actor; the actor stays the audit log's |
| Team and members | Synthetic | A team made secret and a member added, from the webhook log's org rows; an older edit mustn't explain it |
| Collaborators and code security | Synthetic | A collaborator set explained by its newest member event; `security_and_analysis` by its per-feature row |
| Property definition by an App | Synthetic | An App's change is a workload with an SDK client, never a person |
| Org member removed | Synthetic | The remover is the actor, the member is the object |
| Environment, no source | Synthetic | GitHub has no environment event: not found, with why |
| Nothing recorded | Synthetic | Only another resource's delete and a failed delete in the log: the answer is "not found", never the nearest event |

Real cases are harvested by `evals/harvest.py` running the agent's own reads against the live sources, minimised to
the fields the stages read, with every person replaced by a hash. A case has to be captured within days: Resource
Graph keeps 14 days, the Activity Log and CloudTrail 90.

**Thresholds**, scored per labelled resource by the agent's harness:

| Measure | Floor | Why |
|---|---|---|
| `actorCorrect` | 1.0 | A wrong person is worse than none |
| `clientCorrect` | 0.95 | Portal against pipeline is what says whether a change was planned |
| `explainedWhenRecorded` | 0.95 | If the log has the event, the agent must find it |
| `matchedByCorrect` | 0.95 | Saying a parent's delete explains a resource must be right and visible |
| `outcomeCorrect` | none | Reported only |

The framework's generic floors (task completion, adherence, tool selection and so on) are reported but not in the
thresholds. There's no judge: every measure compares the finding with the label field by field.

**Last results**, 2026-11-21, with the test model and with none: all nine cases pass and every domain measure is 1.0,
with no safety failure and no false action. That's a good sign for the logic and says little about coverage: seven of
the nine are synthetic, and the two real ones aren't owner-confirmed. So **nothing counts toward promotion yet**, and
there's no accepted report (`evals/accepted.json`,
[ADR-0039](/posts/projects/platform-wardens/architecture-decision-records/#adr-0039)) to compare a change against.

**Not covered** by any case: AWS (the live check passed, but the harvest and harness have no AWS fixture yet), a real
webhook-log row (the five GitHub cases serve the log from documented payloads), planned-create existence checks,
updated resources through Resource Graph, and the quality of the ticket ranking, since no real case has an expected
ticket. The team-chat eval files exist as skeletons; chat is off.

## Gates G0 to G4

`gates/` holds only its README. Against the gate table:

| Gate | Evidence today | Missing |
|---|---|---|
| G0 Qualify | Why-an-agent doc and [ADR-0016](/posts/projects/platform-wardens/architecture-decision-records/#adr-0016), owner, use case | A gate file |
| G1 Specify | Manifest, threat model, eval set, identities, registry entries | The reviewer's confirmation of the threat model |
| G2 Build | Docs, run records, cost ceiling enforced, thresholds met on the current cases | A timed kill-switch test; thresholds on real cases rather than mostly synthetic ones |
| G3 Shadow | A month of live answers in drift incidents | Floors on owner-confirmed live cases; 30 real cases |
| G4 Promote | Not applicable in the usual sense: it stays L0 | Leaving shadow means trusting its answers without a person checking each |

That's [Phase 2 step 7](/posts/projects/platform-wardens/03-product-planning/#phase-2-steps), "past G3 (it stays
L0)", and it hasn't started.

## Telemetry, alerts and dashboards

The ranking stage is a live span with tokens and latency, with no prompt or completion text; activity spans carry the
output's size and hash. Logs are JSON with the run's ids. Run records go to `wardens-state-db`. Alerts are the fleet's
with `agent="change-correlator"`, P3 in shadow except safety ones; the useful ones here are `WardensToolErrorRatioHigh`
(one source's credential is failing), `WardensRunDurationHigh` (usually a cold model during `match_tickets`) and
`WardensModelFallbackRatioHigh` (ranking fell back to rules). When the worker is down, drift incidents wait on their
child task, which shows as `WardensWorkerNoPollers`. Dashboards: agent detail, correlation and model cost
([operations and observability](/posts/projects/platform-wardens/14-operations-and-observability/#metrics-and-dashboards)).

## Runbook

The runbook's common situations are mostly about credentials, which fits an agent whose job is reading: `source-error`
everywhere (the workload identity or role), "Jira not checked" (the secret didn't sync), a 401 from Jira (the API
token expired, renew as the bot user and patch the OpenBao property), a recent change not found (the Activity Log can
lag about 15 minutes), and "matched by rules only" (the model or its key). Replay is sending the same request again,
with the caveat that the sources age out. Rollback reverts the digest commit in gitops.

## Cost and budgets

| Limit | Value | When reached |
|---|---|---|
| Per run | 0.10 USD (up to 10 ranking calls of about 6k tokens) | Rule matches stand, no more model calls |
| Per day | 3 USD | `degrade-to-alert` |

The model is self-hosted and priced at an Azure equivalent so the ceilings mean something
([how budgets work](/posts/projects/platform-wardens/how-cost-and-budget-limits-work-in-wardens/#four-budgets-and-a-backstop)).
Without an accepted report there's no measured cost per run to quote, and most runs don't call the model at all: only
a resource with a ticket candidate does.

{% include project-agent-nav.html %}
