---
layout: post
title: "CI/CD Triage: Authentication and access"
date: 2026-12-05 02:17:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, CI/CD Triage, MCP, Identity]
description: "CI/CD Triage holds one MCP-only gateway key and no GitHub credential: eight read tools on the shared GitHub MCP server, bounded to the org, and nothing that writes."
project: platform-wardens
project_agent: cicd-triage
agent_page: 3
agent_page_title: "Authentication and access"
image:
  path: /assets/img/projects/platform-wardens/agents/cicd-triage/cicd-triage-authentication-and-access.webp
  alt: "CI/CD Triage: Authentication and access - Projects hero image"
---

Until 0.8.0 CI/CD Triage had a GitHub App of its own, with read access to Actions, contents and pull requests across
the org. Since 2026-12-03 it has nothing of the sort. Its one credential is a gateway key that can't call a model and
can only reach the eight GitHub tools its manifest grants. This page walks through what it can reach and who can make
it run.

<!-- more -->

{% include project-agent-nav.html %}

## Its credential: one MCP-only key

The worker pod gets two things from its Helm values: the gateway URL (`WARDENS_MCP_URL`, the LiteLLM gateway's `/mcp`
endpoint) and `WARDENS_MCP_API_KEY`. The key is synced by an External Secret from OpenBao `kv/wardens/cicd-triage`,
property `litellm_mcp_api_key`, and was made by the infra-local script that issues every agent's MCP key
(`host/wardens/mcp-keys.sh`). It allows no models, only the MCP tools in the agent's grant.

Without that key a run doesn't fail silently: it ends in a `stage-failed` finding that says the GitHub reads had no
credential. `python -m wardens.runtime.mcp_check` inside the pod checks the grant end to end.

The general mechanics (the key becomes a signed token at LiteLLM, mcp-guard checks it again, the upstream server uses
its own identity) are in
[How a Warden Authenticates to MCP](/posts/projects/platform-wardens/how-a-warden-authenticates-to-mcp/). I won't
repeat them here.

## Workload identity

The manifest says `authMode: own-identity`, but the identity isn't the agent's. GitHub sees the shared GitHub MCP
server's App, `cloudutsuk-wardens-mcp-github`. The gateway and mcp-guard attribute each call to `cicd-triage`, so the
audit trail still names the agent even though GitHub doesn't.

That trade has a cost, and the threat model says so: the shared server's App holds more rights than these reads need.
It's the accepted risk in point 4 of
[ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051). What keeps the agent inside its
lane is the grant, not GitHub's permissions.

The old App, `cloudutsuk-wardens-cicd-triage`, still exists (installed 2026-11-20, sign-in last checked from the
worker pod on 2026-12-03) but the code no longer uses it. Its keys live beside the MCP key in the same OpenBao path.

## MCP grants and their bounds

The grant is in three places that must agree: the manifest's `mcp:` block, the LiteLLM grant list in the deploy
repository, and mcp-guard's allow list. The manifest:

```yaml
mcp:
  - server: github                # github-mcp-server-2.3.0
    tools: [actions_get, actions_list, get_job_logs, get_commit, pull_request_read,
            list_pull_requests, get_file_contents, search_repositories]
    bounds:
      owner: { enum: [cloudutsukpilot] }
      method: { enum: [get_workflow_run, list_workflow_jobs, list_workflow_runs, get] }
      query: { pattern: "repo:cloudutsukpilot/[A-Za-z0-9._-]+" }
```

What those bounds do:

- **`owner`** pins every call to the org. A run URL from another owner is refused at the guard, whatever the agent's
  code does.
- **`method`** limits the multi-method tools (`actions_get`, `actions_list`, `pull_request_read`) to the four reads the
  agent uses. `actions_list` can't be used to list, say, the org's secrets.
- **`query`** keeps `search_repositories` (used only for a repository's `private` flag) on one org repository.

There's no `repo` bound: the agent must be able to read any private repository whose run fails. The manifest's tool
scopes narrow it further in code: only the failed job's log, only `.github/workflows/` files up to 256 KB, only file
names from a commit, never an author or a pull request's text.

The granted tools are pinned in the reviewed server entry `github-mcp-server-2.3.0` by a hash of their definitions.
`wardens.mcp` checks the hash before each call, so a server upgrade that changes a tool's shape stops the calls until
someone reviews the new definition.

None of the eight tools can write. The action catalog is empty. If the fix pull requests of
[ADR-0028](/posts/projects/platform-wardens/architecture-decision-records/#adr-0028) are ever built, write tools come
in as a new grant, and that raises risk in the registry and needs an approval.

## Direct clients

None. The framework's `external-access` check reports no direct client in the agent's code; every external call goes
through `wardens.mcp`. That's the platform rule since 2026-12-03: an agent reaches nothing except through an MCP
server, and a missing tool becomes our own server rather than an exception.

## Model access

The explain stage would use the homelab model through LiteLLM with a separate key (`WARDENS_LLM_*`). No such key exists
yet, so the deployed worker has no model at all. The plan is to store it as `litellm_api_key` in the same OpenBao
path, and only then add the environment variables in the deploy values: an External Secret that names a missing
property would stop the other secrets in that path from syncing too.

## Notifications

Two Slack webhook URLs come from OpenBao `kv/wardens/notify`: one for the DevOps cell's findings (medium severity and
above) and one for SRE on-call (run failures). Both currently point at the same shared wardens channel. The agent
posts, it never reads Slack.

## Cloud roles

None. CI/CD Triage reads GitHub only. It never touches Azure, AWS, GCP or a cluster API, even when the failed step was a
Terragrunt apply: it reads the log of the apply, not the cloud.

## Person-delegated tokens

None. The agent never acts as a person. `/wardens run` can act as the person who asked for agents that support it
(see [How Slack Users Authenticate](/posts/projects/platform-wardens/how-slack-users-authenticate-to-wardens/)), but
CI/CD Triage has no tool that takes a person's credential, and its `neverDoes` forbids sending a person's name or
email to a model.

## Who can start it

| Entry point | Today | Who |
|---|---|---|
| CLI on a recorded folder | Works | Anyone with the repository; no network, no credential |
| CLI on a live run URL | Works | An operator holding the agent's MCP key |
| Console Send | Refused at `build` | Signed-in console users, from `shadow` on |
| Slack | Refused at `build` | Linked Slack users, through the same incident workflow |
| `workflow_run` webhook | Not enabled | GitHub, HMAC-checked by the shared receiver, from `shadow` on |

The CLI's live mode is the one path that uses the real key outside the cluster. 0.8.1 exists because of it: outside a
workflow run the client had no run id or trace header, so mcp-guard refused its calls as `missing_trace`. The CLI now
names its session `cli-<uuid>`.

## Who can stop it

The kill switch operators are listed in the manifest (one, the owner). Details on
[Security and guardrails](/posts/projects/platform-wardens/cicd-triage-security-and-guardrails/#kill-switch).

{% include project-agent-nav.html %}
