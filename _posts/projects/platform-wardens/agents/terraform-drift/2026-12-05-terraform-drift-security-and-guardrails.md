---
layout: post
title: "Terraform Drift: Security and guardrails"
date: 2026-12-05 02:03:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Terraform Drift, Security, Guardrails]
description: "What stops Terraform Drift from writing the wrong thing: its autonomy ceiling, the gate, level 2 re-checks, kill switch, redaction, threats and open risks."
project: platform-wardens
project_agent: terraform-drift
agent_page: 4
agent_page_title: "Security and guardrails"
image:
  path: /assets/img/projects/platform-wardens/agents/terraform-drift/terraform-drift-security-and-guardrails.webp
  alt: "Terraform Drift: Security and guardrails - Projects hero image"
---

The worst thing Terraform Drift could do is write a wrong value, or a secret, into a stack's code, and have an apply
push it to the cloud. Inside its level 2 waiver it could even start that apply itself. So most of its code exists to
make that hard: a gate that only lowers proposals, re-checks right before every write, and a kill switch read
before every stack and every write. This page lists the controls, the threats they answer, and the risks I know are
still open.

<!-- more -->

{% include project-agent-nav.html %}

## Autonomy ceiling

The effective level of any action is the lowest of the manifest's level for it, the channel's ceiling and the
framework's. For drift:

| Channel | Ceiling | What that allows |
|---|---|---|
| `github-webhook`, `operator` | 2 | Level 2 handoffs, but only where `policies/level_two.py` says the stack is in the waiver |
| `schedule` | 1 | Draft PRs and recommendations (unused: there's no schedule) |
| `chat` | 0 | Answers only |
| `chat-act` | 1 | The person's rescan, nothing else |

The waiver ([ADR-0047](/posts/projects/platform-wardens/architecture-decision-records/#adr-0047)) is enforced twice:
`config/scope.yaml` holds the environments and the dates, the manifest's `bounds.scope` says the same, and a unit
test fails if they disagree. Outside development and qa, or after 2026-12-20, a stack gets no approval request at
all.

## The guardrails, layer by layer

**What the manifest forbids.** The `neverDoes` list is short and specific: no terraform or terragrunt of its own, no
write to a cloud or state except through an approved apply, no approving or merging any PR but its own approved
`drift/` PR, no file but the drifted stack's `resources.yaml`, no pipeline run but an approved apply or a person's
scan, no secret in a prompt, report or PR. Each line maps to a control below; the manifest is the review surface.

**The binding.** The framework wraps every activity: guardrail point 2 checks each tool call against the manifest
before it runs, point 4 checks every proposed action against the catalog, the task's level and the domain's targets
before it leaves the worker. A refused action is dropped and recorded in the run record's decisions, and the rest of
the findings still go out. The [library post](/posts/projects/platform-wardens/best-practices-built-into-the-wardens-library/#guardrails-the-model-never-decides-whats-allowed)
covers the mechanics.

**The gate.** Code, not the model, decides the kind of fix. A codify needs every attribute non-sensitive, mapped to a
YAML key, classified `intended-change` with a change record that really appears in the evidence, and confidence of
at least 0.8. A revert needs `unauthorised-drift` at 0.8, and for network security groups and rules, private
endpoints, key vaults and their access policies, role assignments and firewall rule collections, a person's
classification. Anything else becomes investigate.

**The writer.** `open_draft_pr` writes only new `drift/` branches, one `resources.yaml` per PR and at most one open
PR per stack. It re-checks the patch's hash against the file at the base commit and reads the kill switch again
before writing. Retries are idempotent: the binding claims a key before the write and a guard finds what was
written after a crash.

**Level 2 acts.** These are the ones that change the cloud, so they get the most checks:

- They're only handed off when the stack's apply would do nothing undecided: no drift to investigate, no resource
  deleted outside Terraform, no drift a README expects, no planned change that no drift explains. The pipeline
  applies the whole stack (there's no `-target`), which is why this matters.
- The approval binds the parameters and the card's summary by hash, and expires after 24 hours.
- At act time `merge_drift_pr` re-reads the PR (open, made by the App, the approved head, the approved file hash) and
  `main`'s copy of the file; the squash merge carries `sha`, so GitHub refuses a moved head.
  `apply_stack_revert` re-reads `main`'s head, whether any apply ran since the scan, and the plan's hash.
- Any change ends in `refused-changed`. Neither act is retried.

**Limits.** At most 4 classify requests and 2 rationale requests per stage, 10 minutes per model call, a 2-hour run,
16 tool calls per stage run, and a third identical tool call refused. Cost limits are on the
[governance page](/posts/projects/platform-wardens/terraform-drift-governance-and-evals/).

## Kill switch

| | |
|---|---|
| Who | The owner (the manifest's `killSwitch.operators`) |
| How | `killSwitch.engaged: true` in the gitops values, which Argo CD writes to the agent's ConfigMap; or a `wardens.kill_switches` row; scaling to zero is the last layer |
| Checked | Before the run, before each stack, before each write, and by each level 2 act before it writes |
| Stops within | 60 seconds, by declaration |
| Leaves behind | No workflow in flight, no new PRs; open draft PRs stay as drafts for people to close |
| Tested | Unit tests on a local Temporal stop a running workflow; a timed test on the cluster isn't recorded yet |

## Data it touches

The manifest's highest class is **Internal** (the `internal` class in
[ADR-0052](/posts/projects/platform-wardens/architecture-decision-records/#adr-0052)), and `reachesModel` is true:
redacted attribute values, commit messages and PR titles reach classify, the proposal reaches the rationale. What
keeps that Internal:

- Values the provider marks sensitive are replaced before anything else sees them.
- The classify prompt is masked again for secret-shaped strings and email addresses (`policies/secrets.redact_prompt`),
  then the library's own secret patterns. A unit test pins that an unmarked secret-shaped value and an email never
  reach the prompt.
- The gate refuses secret-shaped values, the Slack digest hides them, and the approval card masks sensitive, unknown
  and secret-shaped values.
- Plan files are kept by reference and deleted after 7 days. There's no long-term memory.

## Threats specific to this agent

| Threat | Control |
|---|---|
| A commit message or a drifted tag value tells the model to codify | Evidence is fenced and called data in the prompt; a change record must appear in the evidence; the gate picks the kind. Two synthetic eval cases cover it |
| A secret in plan JSON reaches a prompt, a report or a PR | The redaction layers above; the gate's secret check |
| Someone pushes to the agent's `drift/` branch after the card was posted | The merge needs the approved head and file hash, and carries `sha` |
| `main` moves between approval and apply | The apply refuses unless `main` is the approved commit and the plan hash matches |
| A webhook for an out-of-scope repository | The rule's repository pattern, then `config/scope.yaml` and the repository's opt-out file |
| A forged handoff target | Handoffs are built by code from the plan's ids; only `change.correlate` is in `mayRequest` |
| Someone without rights uses the Slack rescan | GitHub decides with their own token; the App's is never used for it |

## Supply chain

The image is built from the agent's repository by the shared `agent-ci` workflow: signed with Cosign, attested, and
pushed to Zot; Kyverno's `verify-agent-ci-attestation` policy admits only attested images, pinned by digest in the
gitops values. Python dependencies are locked in `uv.lock` and come through the homelab's Nexus proxy; the base
image was refreshed on 2026-12-04 for the openssl fixes the Trivy gate asked for. The shared module is cloned at the
scan's pinned commit with the host's git config ignored, and deleted after the run. More in
[CI/CD and release management](/posts/projects/platform-wardens/12-cicd-and-release-management/#static-analysis-and-security-scanning).

## Open risks

- **The threat model isn't confirmed.** It was filled from the code on 2026-11-17 and waits for the reviewer's
  review. One of its rows is out of date: it still says an unmarked secret can reach the classify prompt, which the
  prompt redaction since then prevents. I'd rather fix the doc in that review than quietly here.
- **No branch rules.** On GitHub Free, private repositories can't have rulesets, so nothing on GitHub's side backs
  "pull request only"
  ([ADR-0013](/posts/projects/platform-wardens/architecture-decision-records/#adr-0013)). The agent's own writer is
  the only guard.
- **Direct GitHub client.** Until task 030, `mcp-guard` doesn't see the agent's GitHub writes; only the library's
  bounds and the App's permissions do.
- **Self-approval.** The owner can approve their own level 2 request. Fine for one person, wrong for a team.
- **The kill switch's 60 seconds is declared, not measured** on the cluster.

{% include project-agent-nav.html %}
