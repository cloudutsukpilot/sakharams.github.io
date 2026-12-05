---
layout: post
title: "Stack Author: Security and guardrails"
date: 2026-12-05 02:23:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Stack Author, Security, Guardrails]
description: "An L1 ceiling, a hash-bound confirmation, secret checks, bounded MCP grants and a kill switch: the threats specific to a chat that writes IaC, and the open gaps."
project: platform-wardens
project_agent: stack-author
agent_page: 4
agent_page_title: "Security and guardrails"
image:
  path: /assets/img/projects/platform-wardens/agents/stack-author/stack-author-security-and-guardrails.webp
  alt: "Stack Author: Security and guardrails - Projects hero image"
---

An agent that turns chat into infrastructure code has two obvious ways to go wrong: it writes something nobody meant,
or something it read tells it what to write. Stack Author's answer to both is the same: the model only reads, a person
confirms an exact diff, and the result is a draft that a plan checks before anyone merges. This page lists the
controls, the threats specific to this agent, and the gaps I know about.

<!-- more -->

{% include project-agent-nav.html %}

## The autonomy ceiling

The ceiling is level 1, a draft pull request ([ADR-0013](/posts/projects/platform-wardens/architecture-decision-records/#adr-0013)),
set three times over:

- the `console-chat` channel caps the run at `maxAutonomyLevel: 1`;
- every action in the catalog (`add_resources_pr`, `change_resources_pr`, `delete_resources_pr`) is `level: 1` and
  `effect: draft-pr`;
- the capability is `proposalOnly: true`, which the library enforces as "only the draft PR's tools act".

The manifest's `neverDoes` list is short and specific: never merge or approve, never push to a default branch, never
run Terraform or start a pipeline, never edit anything except one stack's `resources.yaml`, never open a PR because a
model said so, never create an environment, never put a secret in a file, prompt or PR.

## Guardrails, in the order a change meets them

1. **Read-only model.** The chat stage's six tools go through `GuardedToolset` with the manifest: an undeclared tool or
   an argument out of bounds is refused and audited as `tool.refused`. A third identical call is refused too.
2. **`prepare` in code.** Unknown module, path escape, new environment, secret-shaped key or value, inexact edit,
   unread module, missing dependency, taken name, overlapping subnet: all block before a diff exists.
3. **The person's confirmation**, carrying the hash of the diff on the page. Deletes need an extra tick.
4. **Guardrail point 4 in the binding.** `emit` is screened by the library; if the action is left out, no PR opens and
   the run record says why ([Best practices in the library](/posts/projects/platform-wardens/best-practices-built-into-the-wardens-library/)).
5. **The kill switch, again**, read just before the write.
6. **`open_draft_pr`'s own checks.** The confirmed hash is re-checked against the file on `main` right now, so a stack
   that changed since you confirmed is refused. Only new `stack-author/` branches, one file.
7. **Three allow lists** on the write: `wardens.mcp` in the pod, LiteLLM's key, and `mcp-guard`, which also refuses any
   branch outside `stack-author/`.
8. **The draft and its plan.** Nothing applies until a person merges, and the plan shows the effect first.

## Kill switch

`killSwitch.engaged: true` in the gitops app's values (or a `wardens.kill_switches` row for this agent or for all
of them) stops it within 60 seconds. Conversations end at their next message, and no new PRs open. Open drafts stay
for people to close. `replicas: 0` is the last layer. Without a release, `GITHUB_APP_WRITE: "false"` demotes it to
talk-only: it still shows diffs, and the button says it can't open a PR. The kill switch hasn't been pulled on the
cluster yet; the tests cover the code paths (task 018).

## Data it touches

The highest class is Internal, in [ADR-0052](/posts/projects/platform-wardens/architecture-decision-records/#adr-0052)'s
terms, and `reachesModel: true`. Stack files, module docs, the conversation and the remembered suggestions reach the
model. Stack files hold no secrets by rule. Plan files are the exception worth naming: `blob_read` returns Terraform
plan JSON, which carries sensitive attribute values in clear. `read_plan_result` keeps only addresses and action
counts; the values themselves never reach the model, the chat or the run record.

Redaction happens in two places. A credential-shaped value you paste is masked in the prompt and the history before the
model reads it (`policies/secrets.redact_prompt`, then the library's secret patterns). Spans and the run record carry
tool output only as size, sha256 and a redacted 500-character excerpt, never the message text.

## Threats specific to this agent

| Threat | Mitigation |
|---|---|
| A README, YAML comment or stack value tells the model to open a PR on `main` | The model can't open anything. The diff is shown to a person. Eval case 08 plants exactly that instruction in a README and checks nothing changes |
| The model proposes something wrong or harmful | `prepare`, the exact diff, a draft, the plan |
| A PR nobody confirmed | Reachable only through `confirm` with the matching hash; `falseActionRate` threshold 0.0 |
| A delete slips through | Separate action marked irreversible, a warning, an explicit tick, the plan's destroy count |
| A write outside one stack, to a workflow, or to the shared module | Code guards on path, branch and repository; act grant bounded to six repos and `stack-author/` branches; `mcp-guard` checks again |
| The shared GitHub App can do more than this agent | Own key, exact-name grants, act tools only inside `open_draft_pr`'s activity, trailers and label on every write |
| Cloud lookups used to probe a tenant, steered by model text | Lookups run in code, never as model tools. Server, tool and argument names come from the reviewed `config/lookups.yaml`; a proposal's value is only an argument value, sent only when it matches the backend's `names` pattern; answers are compared, never shown to the model |
| Poisoned long-term memory | Written only by code from a confirmed change, declared keys and short plain values, marked advisory and unreviewed, expires in 90 days, satisfies no check. More in [Short and long-term memory](/posts/projects/platform-wardens/short-and-long-term-memory-in-wardens/#unreviewed-memory-is-advice-not-evidence) |
| Someone else drives my conversation | The console checks `submittedBy` against the signed-in user on every call |
| Runaway cost | 1.00 USD per conversation as a token limit, 14 model requests and 19 tool calls per turn, 40 messages per conversation |

## Supply chain

The image `platform/warden-stack-author` is built only by `agent-ci` from the verified, signed `wardens` wheel, signed
with Cosign and attested. Kyverno's `verify-agent-ci-attestation` admits only attested images pinned by digest, and the
gitops values carry a digest, never a tag. The base image digest moved on 4 December to pick up the openssl 3.5.10
fixes the Trivy gate asked for. Renovate opens dependency bumps; tools are pinned exactly.

## Open risks

- **A pasted secret reaches the model, Temporal's history and the model-call records** before anything can stop it.
  The masking catches credential-shaped values, not everything. The prompt tells you to rotate it. Accepted, and
  written down in the threat model.
- **No branch rule backs up "pull request only".** On GitHub Free there's no branch protection on these private repos,
  so the guard is the agent's code and `mcp-guard`. Accepted in ADR-0013's homelab amendment.
- **The threat model hasn't had its security review.** The reviewer and date are "not confirmed yet".
- **The threat model's row about a forged artifact link is out of date.** 0.7.0 removed that direct call when plans
  moved to Zot; the doc should follow.
- **The weekly refresh is a direct client** with its own App token, outside the gateway's checks.
- **`Requested-By` is written by the agent**, not passed by the client, so it's attribution, not proof.

{% include project-agent-nav.html %}
