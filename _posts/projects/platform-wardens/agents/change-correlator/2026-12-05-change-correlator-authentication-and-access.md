---
layout: post
title: "Change Correlator: Authentication and access"
date: 2026-12-05 02:07:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Change Correlator, Identity, Workload Identity]
description: "The Change Correlator's read-only identities: Entra workload identity, a CloudTrail-only AWS role, GitHub App tokens, a Postgres role and a Jira Viewer user."
project: platform-wardens
project_agent: change-correlator
agent_page: 3
agent_page_title: "Authentication and access"
image:
  path: /assets/img/projects/platform-wardens/agents/change-correlator/change-correlator-authentication-and-access.webp
  alt: "Change Correlator: Authentication and access - Projects hero image"
---

The Change Correlator reads audit trails in four systems and a database, so it holds more identities than any other
agent, and every one of them is read-only. That was the point of making it a separate agent: the credentials that
can read who did what across the estate live in one place, behind one small capability, instead of in every agent
that wants an answer. This page lists each identity, what it can reach, where its secret lives, and who can make the
agent run.

<!-- more -->

{% include project-agent-nav.html %}

## One identity per system, all its own

The manifest says `authMode: own-identity`. No person's credential, no shared one, and nothing delegated from a
person: the correlator has no act to run on anyone's behalf.

| System | Identity | Permission | Where the credential lives |
|---|---|---|---|
| Azure | Its own Entra app, `wardens-change-correlator`, through workload identity federation | Reader on every subscription; Microsoft Graph `User.Read.All` and `Application.Read.All` | No secret: the pod's projected service-account token is exchanged for an Entra token |
| AWS | IAM role `wardens-change-correlator`, through web identity federation with the same cluster issuer | `cloudtrail:LookupEvents` only | No secret: the chart projects a token and sets the role ARN |
| GitHub | The existing App `cloudutsuk-wardens-terraform-drift`, its own copy of the key | Tokens minted per call: `metadata: read` for the events feed; `contents` and `pull_requests: read` for stack commits | `kv/wardens/change-correlator` |
| Postgres | The agent role in `wardens-state-db` | `SELECT` on `wardens.github_change_events` | The state DSN from the chart |
| Jira | A dedicated Jira user with the Viewer role on the configured project | Search and issue reads; people's fields are never requested | `kv/wardens/change-correlator` (site, projects, user, classic API token) |

### Azure

The workload identity comes from the `infra-azure` stack that creates every warden's Entra app, with a federated
credential for exactly one subject: the `change-correlator` service account in the `change-correlator` namespace on
the `wardens` cluster ([identity and access architecture](/posts/projects/platform-wardens/05-technical-architecture/#identity-and-access-architecture)).
Reader is control-plane only, so the Activity Log and Resource Graph are reachable and data in storage accounts or
databases isn't. Without the client id in the gitops values the pod has no Azure access and every Azure resource
comes back `source-error`, which is the failure I'd rather have than a silent empty answer.

The two Graph permissions are the widest grant here, and I can't find a Graph call in the agent's own code today.
That's worth a look at the next access review.

### AWS

The role lives in `infra-aws` and trusts one subject on the wardens cluster's issuer, audience `sts.amazonaws.com`
([ADR-0035](/posts/projects/platform-wardens/architecture-decision-records/#adr-0035)). One action. The live check
on 2026-11-29 confirmed the pod assumes it, and the first answer it gave named a CLI change to a test VPC tag. The
infra-aws pipeline's own user is listed in `config/actors.yaml` so its writes read as "infra-aws CI", not as a
person.

### GitHub

Reusing drift's App was a pragmatic choice
([ADR-0034](/posts/projects/platform-wardens/architecture-decision-records/#adr-0034)): it already received the org's
events and was installed everywhere. The correlator never uses the App's wider permissions; it mints a token for one
call with only the scopes in the table. The cost of sharing is a rotation that has to cover both agents' copies of
the key, which the gitops values say in a comment so nobody forgets.

The recorded webhook log is written by the console's webhook receiver after it checks the App's HMAC signature. The
correlator only reads it.

### Jira

A read-only Jira user with the Viewer role on one project, and a classic API token stored by me on 2026-11-15.
Atlassian tokens expire within a year, and the runbook has the renewal steps. Unset, every answer says "Jira not
checked", and the rest still works.

## LiteLLM keys and MCP grants

| Key | OpenBao property | Can do |
|---|---|---|
| Model key | `kv/wardens/change-correlator` `litellm_api_key` | Call `qwen3.6-35b-a3b` only, for ticket ranking |
| MCP-only key | `kv/wardens/change-correlator` `litellm_mcp_api_key` | Nothing today: the manifest grants no MCP tool |

**MCP grants: none.** The generated LiteLLM grants list it with no servers and no tools.
[ADR-0016](/posts/projects/platform-wardens/architecture-decision-records/#adr-0016) said the correlator would only
query a provider through an MCP server that passed an acceptance test; none had, so every source is a direct client
through the library (`wardens.clients`). Since the owner's rule of 2026-12-03 that's no longer acceptable
([ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051)): every external call has to go
through `wardens.mcp`.

The planned grants, from task 020 and the platform's MCP work:

| Today (direct) | Planned (MCP) |
|---|---|
| Events feed with an App token | `repository_events` on our `mcp-github-extras` |
| Stack commits and their PRs with an App token | `list_commits` and `search_pull_requests` on `github` |
| Jira REST with the Viewer user | Our `mcp-jira` |
| CloudTrail with the agent's role | A bounded `cloudtrail_lookup` on `mcp-aws` |
| Activity Log and Resource Graph with Entra | No task yet |

When it moves, the credentials move with it: each MCP server reaches its backend with its own identity, and the
correlator's own Azure, AWS, GitHub and Jira credentials can go. How a call is checked on the way is in
[How a warden authenticates to MCP](/posts/projects/platform-wardens/how-a-warden-authenticates-to-mcp/).

## Who can start it

| Who | How |
|---|---|
| Terraform Drift | A suggested handoff on a finding. The incident workflow runs it only if drift lists `change.correlate` in `mayRequest`, the correlator accepts it (`acceptsHandoffs: {from: any}`), the caller's data class is no higher than Confidential, and the hop budget allows one more |
| Any other agent | The same way, once its manifest asks for it. Today only drift does |
| An operator | A console sample or `worker submit`, as a root task capped at level 0 |
| Slack | Nobody: team chat is off for this agent |

`from: any` sounds loose, but it's allowed only because the agent has no actions; the worst a forged request can do
is make it read another resource's history with read-only identities and report it to people. The
[security page](/posts/projects/platform-wardens/change-correlator-security-and-guardrails/) covers that case.

The kill switch's operator list has one name: the owner. It posts through the same Slack incoming webhooks as drift,
from `kv/wardens/notify`, which can post and can't read.

{% include project-agent-nav.html %}
