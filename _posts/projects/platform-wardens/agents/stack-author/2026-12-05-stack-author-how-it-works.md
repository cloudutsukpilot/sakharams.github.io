---
layout: post
title: "Stack Author: How it works"
date: 2026-12-05 02:21:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Stack Author, Temporal, MCP]
description: "One Temporal workflow per conversation: a model turn with six read tools, deterministic checks that build the exact diff, and a draft PR only on the person's button."
project: platform-wardens
project_agent: stack-author
agent_page: 2
agent_page_title: "How it works"
mermaid: true
image:
  path: /assets/img/projects/platform-wardens/agents/stack-author/stack-author-how-it-works.webp
  alt: "Stack Author: How it works - Projects hero image"
---

Stack Author has exactly one model stage, and it's the part I trust least. The model decides what to ask next and
what to propose. Everything between its proposal and a pull request is code: the checks, the diff, its hash, the
confirmation and the write. This page walks through a conversation from the first message to the plan result.

<!-- more -->

{% include project-agent-nav.html %}

## How a conversation starts

Nothing starts Stack Author but a signed-in person. You open the **Author** tab in the operator console, pick
"Infrastructure change" (or let `Auto` route to it, since it's in `shadow`), and type. The console starts one
`ConversationWorkflow` per conversation on the `console-chat` channel, which sets the ceiling for the whole
conversation: level 1, 1.00 USD, a 240-minute deadline, and no handoffs. It requests none and accepts none. No alert,
webhook or schedule can start it, and no other agent can hand work to it.

That shape, one durable workflow per conversation, is [ADR-0026](/posts/projects/platform-wardens/architecture-decision-records/#adr-0026).
A conversation that outgrows Temporal's history continues as a new run with its state carried over (the model's
short-term memory, the transcript's last 80 lines, the change on the table, the plans being watched), which
[How Temporal works](/posts/projects/platform-wardens/how-temporal-works-in-wardens/#long-runs-hold-resume-and-continue-as-new)
covers in general.

## The stages

| Stage | Model or code | What it does |
|---|---|---|
| Kill switch | code | Checked at the start, before each turn and again before the write |
| Recall | code | The person's remembered cloud, stack and location, as unreviewed suggestions |
| Wake | code | A one-token request so a model scaled to zero starts loading while you type |
| Chat turn | **model** | Asks a question (with up to 8 choices) or proposes a change: cloud, stack path, up to 25 operations |
| Choices | code | Cuts a cloud question's choices to the clouds that have a module for the request |
| Prepare | code | Builds the exact line-level diff and its `patch_sha256`, or errors that block |
| Confirm | code | Opens only when your button carries the hash of the diff on the page; deletes need a ticked box |
| Emit and draft PR | code | The `proposed-action` artifact, then the pull request |
| Remember | code | Your last cloud, stack and location, with the confirmed action as provenance |
| Plan watch | code | Polls every 60 seconds for up to 45 minutes and posts the plan's addresses and action counts |

The model gets six read tools: `list_targets`, `find_resource`, `list_stacks`, `read_stack`, `search_modules` and
`read_module`. They read `main` of the six infra repositories and of `platform-as-code`, nothing else. It never sees
`open_draft_pr` or `read_plan_result`; those are code paths, not tools.

## What prepare checks

`prepare` is where a proposal earns a diff. It **blocks** on an unknown cloud or module, a stack path outside the
cloud's `environments/`, a new stack outside an existing environment, a value that looks like a secret, an edit it
can't make exactly, a missing or duplicate entry, and a module the model didn't `read_module` in the same turn.

Since 0.4.0 it also checks dependencies. Every resource a new entry names (its resource group, VNet, subnet,
identity) must either be in the same stack or already exist. Outside the stack the agent asks the provider, through
its MCP server, the way a reviewed table (`config/lookups.yaml`) says for that resource type:

```yaml
# config/lookups.yaml (trimmed)
backends:
  azure:                  # azure-mcp-3.0.0 group_list + mcp-azure-extras resource_exists (Resource Graph)
    provider: azure
```

In Azure it blocks a name already taken outside the stack, a subnet outside its VNet or overlapping another, and a
storage account, key vault or registry name that isn't free. A location that differs from its group's is a warning.
So is anything it can't check: a provider whose server isn't on the gateway, a tool not granted yet, or a provider
with no live account (JFrog, the k3d host). It warns rather than blocks there, because the plan is still the real
check.

A rejected proposal goes back to the model with the reasons, twice at most. After that the turn ends with a reply
naming the problem, and no diff.

## The confirmation is the control

This is the code that stands between a model and a pull request, trimmed from `workflow.py`:

```python
async def _confirm(chat: _Chat, message: dict[str, Any]) -> None:
    prepared = chat.prepared
    if prepared is None or message.get("patchSha256") != prepared.patch_sha256:
        chat.say("That diff is no longer the current one, so nothing was opened. ...")
        return
    if prepared.has_deletes and message.get("acknowledgeDeletes") is not True:
        chat.say("This change deletes resources. Tick the box to acknowledge that, then confirm again.")
        return
    if await chat.acts.kill_switch_engaged():
        chat.ended = "kill switch engaged"
        return
    emitted = await chat.acts.emit(EmitRequest(prepared=prepared, ...))
    if not any(a.get("type") == "proposed-action" for a in emitted.artifacts):
        chat.say("The pull request wasn't opened: the guardrails refused the change. ...")
        return
    pr = await chat.acts.open_draft_pr(PrRequest(prepared=prepared, idempotency_key=emitted.idempotency_key, ...))
```

Only the console's button sends `confirm`, and the console checks the conversation belongs to the signed-in person.
The model can write "I've opened the PR" all it likes; nothing happens.

## Outputs

- **The conversation view:** questions, choices, the diff, warnings, the plan result.
- **A `proposed-action` artifact** per confirmed change: `add_resources_pr`, `change_resources_pr` or
  `delete_resources_pr`, all level 1 and `effect: draft-pr`. Delete is the one marked irreversible in consequence.
- **The draft pull request:** one stack's `resources.yaml` on a new branch `stack-author/<stack>/<key>` from `main`,
  with the reviewers from `config/targets.yaml` asked once, and a `Requested-By` trailer naming you.
- **The plan result** in the chat: addresses and action counts from the PR's `terragrunt-cicd.yaml` run, never values.

## MCP tools it uses

All of these are called from code, not by the model ([ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051)):

| Server | Tools | Used by |
|---|---|---|
| `github` | `list_commits`, `get_repository_tree`, `get_file_contents`, `list_pull_requests`, `actions_list` | The model's read tools, and finding the plan run |
| `github` | `create_branch`, `create_or_update_file`, `create_pull_request` | `open_draft_pr` only |
| `zot` | `tag_list`, `manifest_get`, `blob_read` | `read_plan_result`: the plan files CI pushed to Zot |
| `azure` | `subscription_list`, `group_list` | `prepare`: subscription name to id, resource groups |
| `azure_extras` | `resource_exists`, `virtual_network_get`, `name_availability_check`, `resource_get` | `prepare`'s Azure checks |
| `entra`, `aws`, `gcp` | `resource_exists` | `prepare`'s dependency check for those providers |

How the key, LiteLLM and `mcp-guard` fit together is in
[How a warden authenticates to MCP](/posts/projects/platform-wardens/how-a-warden-authenticates-to-mcp/), and
[Authentication and access](/posts/projects/platform-wardens/stack-author-authentication-and-access/) has this
agent's bounds.

## One real conversation

The clearest live run I have on record is from 20 November: "I need to create a storage account in azure", on
`qwen3.6-35b-a3b`. It didn't end in a pull request. The model re-read the same stacks and modules, the guard
refused each third identical call, and the turn ran out of tool calls. Both failures became 0.2.1's fixes. The diagram
shows that conversation's path, and past the point where it stopped, the path the eval cases and the conversation
tests drive. I'll replace it with a fully live run once one is recorded on 0.7.0.

```mermaid
sequenceDiagram
    actor P as Person (console)
    participant W as ConversationWorkflow
    participant M as Chat model (LiteLLM)
    participant G as MCP gateway + mcp-guard
    participant R as infra-azure
    P->>W: "I need to create a storage account in azure"
    W->>W: kill switch, recall, wake model
    W->>M: chat turn
    M->>W: find_resource, list_stacks, read_stack, read_module
    W->>G: github get_file_contents (main)
    G-->>W: stack and module files
    M-->>W: Ask: which stack? (choices)
    Note over W,M: 2026-11-20: repeated reads hit the limit here
    P->>W: picks a stack, gives a name
    M-->>W: Propose: add one storage account entry
    W->>G: prepare: group_list, name_availability_check
    G-->>W: group exists, name free
    W-->>P: exact diff + patch_sha256
    P->>W: confirm (hash)
    W->>W: kill switch, emit proposed-action
    W->>G: create_branch, create_or_update_file, create_pull_request
    G->>R: draft PR on stack-author/ branch
    loop every 60 s, up to 45 min
        W->>G: actions_list, then zot tag_list / blob_read
    end
    W-->>P: plan: addresses and action counts
```

{% include project-agent-nav.html %}
