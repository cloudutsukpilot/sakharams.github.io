---
layout: post
title: "Terraform Drift: Authentication and access"
date: 2026-12-05 02:02:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Terraform Drift, Identity, MCP]
description: "Every credential Terraform Drift holds: its GitHub App token sets, two LiteLLM keys, MCP grants and bounds, a person's sealed token, and who may start it."
project: platform-wardens
project_agent: terraform-drift
agent_page: 3
agent_page_title: "Authentication and access"
image:
  path: /assets/img/projects/platform-wardens/agents/terraform-drift/terraform-drift-authentication-and-access.webp
  alt: "Terraform Drift: Authentication and access - Projects hero image"
---

Terraform Drift can open pull requests in six infrastructure repositories, and inside its waiver it can merge one or
start an apply. That makes its credentials the most interesting part of its design. This page lists everything it
holds, what each credential can reach, where it lives, and who can make the agent do anything at all. Secret
values never appear here; OpenBao path names do, because they're how you'd go and check.

<!-- more -->

{% include project-agent-nav.html %}

## Its own identity, never a person's

The manifest says `authMode: own-identity`. The agent acts as itself: the GitHub App
`cloudutsuk-wardens-terraform-drift`, and its own LiteLLM keys. The one exception is deliberate and narrow: the
rescan from Slack runs as the person who asked, and the agent can't use its own App for it even if it wanted to
(more below).

It has **no cloud role**. It never reads Azure, AWS or GCP directly; everything it knows about the cloud comes from
the drift scan's plan, which the IaC pipeline produced with the pipeline's own identity. That's a design choice I'm
glad I made early: the agent that proposes changes to cloud resources can't read or touch them. The manifest's
identity line still mentions Entra workload identity for Foundry models, but the deployed values set none, because
the model is reached through LiteLLM.

## The GitHub App and its token sets

The App is installed on every repository in the org with read permissions, and `config/scope.yaml`'s pattern
(`^infra-(azure|aws|cloudflare|github|gcp|local)$`) is the actual limit. The worker mints short-lived installation
tokens per purpose, each down-scoped to what one job needs:

| Token set | Permissions | Minted when | Used by |
|---|---|---|---|
| Read | contents, actions, metadata, pull_requests: read | Every run | Scan runs, plan artifacts, `environments/**` and `config.yaml`, stack commits, the shared module checkout |
| Write | contents, pull_requests: write | Only with `GITHUB_APP_WRITE=true` | `open_draft_pr`: new `drift/` branches, one `resources.yaml` per PR |
| Merge act | contents, pull_requests: write | When an approved merge first writes | `merge_drift_pr`, from the approve-then-act workflow only |
| Apply act | actions: write, contents: read | When an approved revert first writes | `apply_stack_revert`, from the approve-then-act workflow only |

None of them has admin, approve or workflow permission. Turning `GITHUB_APP_WRITE` to `"false"` in the gitops values
disables the writer without a release, and fixes then arrive as patch text in the message.

The App's id, installation id and private key come from `kv/wardens/terraform-drift` through External Secrets. The
Change Correlator holds its own copy of the same key under its own path, so a rotation has to cover both.

## Two LiteLLM keys

| Key | OpenBao property | Can do |
|---|---|---|
| Model key | `kv/wardens/terraform-drift` `litellm_api_key` | Call the chat model for `classify`, `recommend` and `ask` |
| MCP-only key | `kv/wardens/terraform-drift` `litellm_mcp_api_key` | No models; only the MCP tools its manifest grants |

The MCP key is generated from the manifest by `infra-local`'s `host/wardens/mcp-keys.sh`, so the grants on the key
can't drift from what was reviewed. How the key becomes a signed token at the gateway, and how `mcp-guard` checks it
a second time, is in [How a warden authenticates to MCP](/posts/projects/platform-wardens/how-a-warden-authenticates-to-mcp/#mcp-guard-the-second-allow-list).

## MCP grants and their bounds

From the 0.6.0 manifest, mirrored in `wardens-deploy`'s `mcp/` allow lists and the generated LiteLLM grants:

| Server | Tools | Bounds |
|---|---|---|
| `github` (github-mcp-server 2.3.0) | `actions_run_trigger` | `owner` = `cloudutsukpilot`; `repo` one of the six `infra-*`; `method` = `run_workflow`; `workflow_id` = `terragrunt-cicd.yaml`; `ref` = `main` |
| `zot` (our `mcp-zot` 0.1.0) | `tag_list`, `manifest_get`, `blob_read` | `repository` matches `^ci/(plans\|records)/cloudutsukpilot/infra-(azure\|aws\|cloudflare\|github\|gcp\|local)$` |

`blob_read` is granted by name because it's a sensitive read: it returns plan JSON, which can hold values the agent
then has to redact. Since 0.6.0 the worker holds no Zot account. The gitops values still pass the old read-only
`drift-reader` account from `kv/wardens/zot-drift-reader`; 0.6.0 doesn't read it, and removing it is tidy-up I
haven't done yet.

## Direct clients that remain

The rule since 2026-12-03 is that every external call goes through `wardens.mcp`
([ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051) and its amendment). Drift
doesn't meet it yet. Still direct, through the library's GitHub client with the App tokens above: every GitHub read,
the draft-PR writer, both level 2 acts, and the blobless sparse `git clone` of the shared module at the scan's
commit. Task 030 moves them to the `github` server; until then the
[MCP post's table](/posts/projects/platform-wardens/how-a-warden-authenticates-to-mcp/#does-any-agent-still-call-an-external-system-directly)
lists drift as partly moved.

## A person's own token, for one act

`terraform.drift.rescan` is the one place the agent acts on someone's behalf. The person types the command in
Slack, signs in to GitHub in the console, and the console starts the task carrying only an OpenBao transit
ciphertext of their GitHub user token, bound to them and to the task. The agent can't decrypt it; only `mcp-guard`
can. For this agent and this tool, `mcp-guard` refuses the call without a person's token, so the App's installation
token is never used for a dispatch. GitHub then decides with the person's own rights: someone without write access
on the repository gets a 403, and the run ends with a "refused" finding. The token is revoked after the act. The
full path is in [How Slack users authenticate](/posts/projects/platform-wardens/how-slack-users-authenticate-to-wardens/).

## Who can start it, and who can approve

| Who | How | Highest level |
|---|---|---|
| A drift scan | Signed GitHub webhook, three rules | 2 (inside the waiver; the agent enforces the environments) |
| An operator | Console sample | 2 |
| A linked person in the DevOps cell's channel | `/wardens ask terraform-drift ...` | 0, read-only, only this agent's own runs |
| A person signed in to GitHub | `/wardens run terraform-drift rescan ...` | 1, on the `chat-act` channel |

Level 2 actions list `wardens-devops-editors`, a Keycloak group, as approvers. A press counts only from a Slack user
linked to a member of that group, and the owner may approve their own request (`self_approval`). That last part is
a homelab concession; with a real team I'd turn it off. Details in
[Level 2: who may press Approve](/posts/projects/platform-wardens/how-slack-users-authenticate-to-wardens/#level-2-who-may-press-approve).

Registry entries are a different approval: a member of `wardens-devops-reviewers` approves a new version when a
risk rule fires (the [governance page](/posts/projects/platform-wardens/terraform-drift-governance-and-evals/) lists
which ones did). The kill switch's operator list has one name on it: the owner.

## Slack

The agent posts through incoming webhooks from `kv/wardens/notify`: findings to the `devops` audience, run failures
to `sre-oncall`. Both currently point at the same channel. These are post-only credentials; the agent can't read
Slack.

{% include project-agent-nav.html %}
