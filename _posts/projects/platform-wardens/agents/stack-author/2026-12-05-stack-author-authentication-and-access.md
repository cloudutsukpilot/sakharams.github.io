---
layout: post
title: "Stack Author: Authentication and access"
date: 2026-12-05 02:22:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Stack Author, Identity, MCP]
description: "Stack Author holds no GitHub or cloud credential: two LiteLLM keys, bounded MCP grants, a shared GitHub App upstream, and one workflow token for the refresh."
project: platform-wardens
project_agent: stack-author
agent_page: 3
agent_page_title: "Authentication and access"
image:
  path: /assets/img/projects/platform-wardens/agents/stack-author/stack-author-authentication-and-access.webp
  alt: "Stack Author: Authentication and access - Projects hero image"
---

Stack Author opens pull requests in six infrastructure repositories, so the obvious question is what credential it
holds. Since 0.3.0 the answer is no GitHub credential and no cloud credential at all. It holds two LiteLLM keys, one
for the model and one for MCP, and everything else is somebody else's identity, reached through a gateway that checks
every call against the agent's manifest.

<!-- more -->

{% include project-agent-nav.html %}

## What the pod holds

The worker runs in namespace `stack-author` on the `wardens` cluster. Its secrets come from OpenBao through External
Secrets, never from the repository:

| Environment variable | OpenBao path | What it's for |
|---|---|---|
| `WARDENS_LLM_API_KEY` | `kv/wardens/stack-author` (`litellm_api_key`) | Model calls through LiteLLM |
| `WARDENS_MCP_API_KEY` | `kv/wardens/stack-author` (`litellm_mcp_api_key`) | MCP calls only: no models, grants from the manifest |
| Slack webhooks | `kv/wardens/notify` | Failed runs and opened pull requests to the team's channel |

The MCP key is written by `host/wardens/mcp-keys.sh` in `infra-local`, which needs an OpenBao admin sign-in. That's
why a grant change always ends with an owner step: approve the registry entry, then run the script so LiteLLM's copy
of the key carries the new tools. The run record, its memory items and its state go to `wardens-state-db` as the
agent's own database role, with row-level security keeping other agents out of its rows.

## Its identity upstream

The manifest says `authMode: own-identity`, and the identity is the shared GitHub MCP server's GitHub App
(`cloudutsuk-wardens-mcp-github`). The agent's own App, `cloudutsuk-wardens-stack-author`, stopped being used in
0.3.0 and was deleted on 28 November. The registry flagged that move as `credential_widened` in 0.4.0, because a
shared App can do more than a per-agent one could. [ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051)
accepts that trade, and the next section is how it's narrowed back down.

Attribution survives the shared identity. `mcp-guard` adds `Wardens-Agent` and `Wardens-Run` trailers to the commit
and the PR body and the `agent:stack-author` label, and refuses any branch outside `stack-author/`. The agent adds
`Requested-By: <person>` itself, because the client doesn't pass the person through yet. That last part is still on
the plan (phase 30).

Clouds work the same way. Azure reads go through the Azure MCP servers, which run as their own read-only identities;
AWS, GCP and Entra lookups go through our own `mcp-aws`, `mcp-gcp` and `mcp-entra`. The agent never sees a cloud
token.

## MCP grants and their bounds

Each grant names its tools exactly and bounds their arguments. `wardens.mcp` checks them in the pod before anything
leaves, LiteLLM checks the key's tool list, and `mcp-guard` checks again with its own allow list from `wardens-deploy`.
From the manifest, trimmed:

```yaml
mcp:
  - server: github                # reads
    tools: [list_commits, get_repository_tree, get_file_contents, list_pull_requests, actions_list]
    bounds:
      owner: { enum: [cloudutsukpilot] }
      repo: { enum: [infra-aws, infra-azure, infra-cloudflare, infra-gcp, infra-github, infra-local, platform-as-code] }
      method: { enum: [list_workflow_runs] }
  - server: github                # open_draft_pr only
    tools: [create_branch, create_or_update_file, create_pull_request]
    bounds:
      repo: { enum: [infra-aws, infra-azure, infra-cloudflare, infra-gcp, infra-github, infra-local] }
      branch: { pattern: "stack-author/[a-z0-9._-]+/[0-9a-f]{16,64}" }
      base: { enum: [main] }
  - server: zot
    tools: [tag_list, manifest_get, blob_read]
    bounds:
      repository: { pattern: "^ci/plans/cloudutsukpilot/infra-(aws|azure|cloudflare|gcp|github|local)$" }
```

What the bounds mean in practice:

- **Reads** reach the six infra repositories and `platform-as-code`, and nothing else in the organisation.
- **Writes** reach the six infra repositories, never `platform-as-code`, only on a new `stack-author/` branch made from
  `main`. There's no merge, approve, admin or workflow tool in the grant.
- **Zot** reaches only the plan repositories of those six repos. `blob_read` is marked sensitive in the reviewed
  server list, because a Terraform plan file holds every attribute value in clear.
- **Azure** `subscription_list` and `group_list`, and four `azure_extras` reads, each with the subscription bounded to
  a GUID.
- **Entra, AWS and GCP** `resource_exists`, one tool each.

Not granted on purpose: Cloudflare (no module README references a `cloudflare_*` type, so there's nothing to look up),
GitHub's `search_repositories` and team reads, Kubernetes and Grafana. Each of those is a warning in `prepare`, never a
call. Kubernetes `resources_get` is in the 0.8.0 draft, bounded to six contexts and three kinds.

## The one direct client left

The weekly targets refresh (`stack-author-targets.yaml`) runs in a GitHub Actions workflow on the homelab runner,
outside the cluster, where there's no gateway and no agent key. It's declared in the manifest as `directAccess`:

- The workflow signs in to OpenBao with its GitHub OIDC token, role `wardens-targets-refresh`.
- It reads a GitHub App's id and key from `kv/ci/wardens-targets-refresh`, revokes its OpenBao token straight away,
  and mints a short-lived App token for the refresh App (`cloudutsuk-stack-author-refresh`).
- With that token it reads module trees and stack files, and opens a pull request on `stack-author/targets-refresh`
  when the generated block changes.

The owner's rule of 3 December says no agent keeps a `directAccess` entry, so this one has to move into the cluster as
a scheduled run through MCP. [How a warden authenticates to MCP](/posts/projects/platform-wardens/how-a-warden-authenticates-to-mcp/#does-any-agent-still-call-an-external-system-directly)
lists it with the other agents' leftovers.

## Person-delegated tokens

None. Stack Author never acts as the person who asked. The PR is opened under the shared App's identity, with you
named in a trailer. The "acts as the person" path that `/wardens run` uses from Slack doesn't apply here.

## Who can start it

| Entry point | Can start a conversation? |
|---|---|
| The console's Author tab (signed in through Keycloak) | Yes, the only way |
| `Auto` routing in the console | Yes, but you still press the button to start it |
| Slack, webhooks, schedules, other agents | No |

Every console call checks the workflow's `submittedBy` against the signed-in user, so you can't read or drive someone
else's conversation. The kill switch is in the manifest's `killSwitch.operators`, which today is just me.

{% include project-agent-nav.html %}
