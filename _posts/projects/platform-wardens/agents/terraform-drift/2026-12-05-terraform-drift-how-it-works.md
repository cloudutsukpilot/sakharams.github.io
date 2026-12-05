---
layout: post
title: "Terraform Drift: How it works"
date: 2026-12-05 02:01:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Terraform Drift, Terraform, Architecture]
description: "How Terraform Drift turns a drift scan into findings and a draft PR: triggers, deterministic stages, two model calls, the correlator handoff and a real AWS run."
project: platform-wardens
project_agent: terraform-drift
agent_page: 2
agent_page_title: "How it works"
mermaid: true
image:
  path: /assets/img/projects/platform-wardens/agents/terraform-drift/terraform-drift-how-it-works.webp
  alt: "Terraform Drift: How it works - Projects hero image"
---

The short version: a drift scan finds drift, a webhook starts an incident, and the agent reads the scan's plan,
masks anything sensitive, asks the model one narrow question per drifted attribute, and lets ordinary code decide
what to propose. The model never picks the fix, the file, the branch or whether a pull request opens. This page
follows one real run on an AWS stack from start to finish.

<!-- more -->

{% include project-agent-nav.html %}

## What starts it

There's no schedule ([ADR-0032](/posts/projects/platform-wardens/architecture-decision-records/#adr-0032)). Every
start is an event:

| Start | Rule or channel | What runs |
|---|---|---|
| A scheduled or dispatched drift scan whose record says a stack plans changes | Webhook rule `drift-scan` | A full incident: explain, propose, hand off to the Change Correlator, one Slack message |
| A drift scan that found nothing | Webhook rule `scan-completed` | A small task alone, no incident: it records "no drift in N stacks" so chat has something current to read |
| The plan of the agent's own import pull request | Webhook rule `own-pull-request-plan` (infra-azure) | Checks whether the object being imported differs from the code before the merge's apply overwrites it |
| An operator in the console | `operator` channel | Any of the samples, for a replay or a test |
| `/wardens ask terraform-drift ...` in Slack | `chat` channel, level 0 | The framework's read-only `ask` stage over this agent's own runs |
| `/wardens run terraform-drift rescan <repository> <stack>` | `chat-act` channel, level 1 | One stack's drift scan, dispatched with the person's own GitHub token |

The webhook side reads the scan's run record from Zot rather than guessing from job names
([ADR-0050](/posts/projects/platform-wardens/architecture-decision-records/#adr-0050)). The three rules are
configuration in `wardens-deploy`, trimmed here:

```yaml
- id: drift-scan
  event: workflow_run
  agent: terraform-drift
  capability: terraform.drift.explain
  workflowPath: .github/workflows/terragrunt-cicd.yaml
  runEvents: [schedule, workflow_dispatch]
  branchPattern: main
  repositoryPattern: "cloudutsukpilot/infra-(azure|aws|cloudflare|github|gcp|local)"
  scanResult: drift
  startDelaySeconds: 60
```

## Routing

Routing is the dull part, on purpose. The webhook starts `wardens.incident` on the router's queue, the router
resolves `terraform.drift.explain` to this agent from the registry, and starts the agent's task workflow as a child
on its own queue. The [Temporal post](/posts/projects/platform-wardens/how-temporal-works-in-wardens/#one-incident-end-to-end)
draws that whole path, including the level 2 approval that outlives the incident, so I won't repeat it.

## The stages

| Stage | Who decides | Output |
|---|---|---|
| Kill switch, scope, select run | Code | The repository is in `config/scope.yaml`, not opted out, and the run is a completed drift scan from the last 7 days |
| Inventory, attribute map | Code | Each stack's `tfplan.json`, and a map from module inputs to Terraform attributes built from the shared module at the scan's commit, including its READMEs' drift notes |
| Redact | Code | Attribute-level changes; values the provider marks sensitive become `(sensitive value)`; provider noise (`null` vs `""`) dropped |
| Classify | **Model** | Per attribute: `intended-change`, `unauthorised-drift` or `unknown`, a confidence, and a change record only if it's in the evidence |
| Group | Code | At most one codify, revert and investigate proposal per stack |
| Rationale | **Model** | Two to four sentences explaining a proposal that's already decided |
| Gate | Code | Downgrades to `investigate` if any rule fails; picks the delivery |
| Codify patch, imports | Code | The exact `resources.yaml` line edits and their hash |
| Emit, draft PR | Code | Findings, proposed actions, a draft PR on a `drift/` branch |
| Deletions (end of incident) | Code | Remove PR, restore and remove branches for a person to pick, or investigate ([ADR-0037](/posts/projects/platform-wardens/architecture-decision-records/#adr-0037)) |

The gate is the piece I'd point a reviewer at first. It can only lower a proposal:

```python
MIN_CONFIDENCE = 0.8

def evaluate(proposal: StackProposal, context: GateContext) -> GateDecision:
    """Apply every rule; downgrade to investigate if any fails."""
    reasons = _common(proposal, context)          # in scope, no secret-shaped value
    if proposal.kind == "codify":
        reasons += _codify(proposal)              # mapped key, intended-change, change record, >= 0.8
    elif proposal.kind == "revert":
        reasons += _revert(proposal, context)     # in the plan, unauthorised, protected types need a person
    if proposal.kind == "investigate" or reasons:
        return GateDecision(kind="investigate", delivery="none", reasons=tuple(reasons))
    if proposal.kind == "codify":
        delivery = "draft_pr" if context.draft_pr_checks_passed else "patch_text"
        return GateDecision(kind="codify", delivery=delivery, reasons=())
    return GateDecision(kind="revert", delivery="recommendation", reasons=())
```

When the model fails (an error, a timeout, a cold model that doesn't load in time, the budget gone), every
attribute is `unknown` and the gate turns it into investigate. Nothing gets written on the model's say. Both
model stages run Qwen (`qwen3.6-35b-a3b`) on the homelab's vLLM through LiteLLM, and neither has a tool it can call.

## Inputs and outputs

The input is small: `repository`, `trigger`, and optionally `driftScanRunId` and `stacks`. The outputs:

- **Findings**: one per drifted attribute and per deleted resource, plus `no-issue` findings for drift a module README
  says to expect and `terraform-config` findings where a stack contradicts the org's preferences.
- **Proposed actions** from the catalog: `codify_drift_pr`, `import_existing_pr`, `remove_deleted_pr`,
  `restore_deleted_pr`, `revert_stack`, and the two level 2 actions inside the waiver.
- **Artifacts in the world**: draft PRs that touch one `resources.yaml` each, and one Slack message per incident, a
  table per stack with what changed, who and when, the verdict and the next step.

## The handoff

The first finding of each stack whose provider the correlator reads (Azure, GitHub, and AWS for VPCs, subnets,
internet gateways, security groups and S3 buckets) carries a suggested handoff to `change.correlate`. Code builds
it from the plan's resource ids, not the model, so an injected value can't redirect it. Trimmed:

```json
{"capability": "change.correlate",
 "inputs": {"resources": [{"provider": "aws", "resourceId": "arn:aws:ec2:<region>:<account>:vpc/<id>",
                           "change": "updated", "attributes": ["tags"], "label": "aws_vpc.this"}],
            "windowEnd": "<scan start>"}}
```

Both manifests have to consent ([the contracts post](/posts/projects/platform-wardens/the-contracts-in-wardens/#handoff-consent-both-ends-have-to-agree)
explains how), and the channel's hop budget is one. At the end of the incident the agent reads the correlator's
answer for two decisions: whether an object a failed apply says "already exists" should become an import PR, and
whether a deleted resource should be removed from code or restored.

## One real run: a test tag on an AWS VPC

On 2026-11-29 I tested the AWS path end to end. I added a tag to the `hello-world` VPC in infra-aws with the AWS CLI
and dispatched a scoped drift scan of just that stack:

```mermaid
sequenceDiagram
    autonumber
    actor O as Owner
    participant G as infra-aws drift scan
    participant W as Webhook receiver
    participant R as Router (incident)
    participant D as terraform-drift
    participant M as LiteLLM (Qwen)
    participant C as change-correlator
    participant S as Slack
    O->>G: tag the VPC by CLI, dispatch scan of aws/dev/hello-world
    G->>W: workflow_run, scan record says drift
    W->>R: start incident (rule drift-scan)
    R->>D: child task terraform.drift.explain
    D->>D: kill switch, scope, select run, read plan, redact
    D->>M: classify tags and tags_all
    M-->>D: unauthorised-drift
    D->>D: gate: revert recommendation, level 1
    D-->>R: findings + suggested change.correlate (by ARN)
    R->>C: child task change.correlate
    C->>C: CloudTrail lookup: CreateTags by the account's root user, AWS CLI
    C-->>R: finding: who and when
    R->>S: one message, Who · when filled in
    O->>O: remove tag, rescan: no drift
```

The verdict was unauthorised drift on `tags` and `tags_all`, so the gate allowed a revert recommendation. It stayed
level 1, not level 2: the stack's environment folder is `dev`, and the waiver lists `development` and `qa`, so
`policies/level_two.py` didn't ask for an approval. Nothing was applied. The run also turned up a small bug: the
model's rationale wrote the address with a mangled quote escape, which is cosmetic but now on the list.

## The level 2 path, briefly

Inside the waiver, after its draft PR (or a revert recommendation), a run may hand `merge_drift_pr` or
`apply_stack_revert` to the framework's approve-then-act workflow, and only when the stack's apply would do nothing
anyone left undecided. The card shows the plan the way the pipeline's own summary does. At act time the agent reads
the PR head, the file hash, `main` and the plan hash again, reads the kill switch, and refuses on any change. The
[security page](/posts/projects/platform-wardens/terraform-drift-security-and-guardrails/) has the rules in full.

## Tools and MCP

Thirteen tools, the template's ceiling. Reads and acts are separate. Two go through MCP today:

| MCP server | Tools | Used for |
|---|---|---|
| `github` | `actions_run_trigger` | The person's rescan only, with their token |
| `zot` (our own) | `tag_list`, `manifest_get`, `blob_read` | Plans and run records, since 0.6.0 |

Everything else on GitHub still goes through the library's direct client with the agent's own GitHub App, which
task 030 is moving. Credentials and bounds are on the
[authentication page](/posts/projects/platform-wardens/terraform-drift-authentication-and-access/).

{% include project-agent-nav.html %}
