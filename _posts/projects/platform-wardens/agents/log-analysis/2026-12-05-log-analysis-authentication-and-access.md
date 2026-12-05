---
layout: post
title: "Log Analysis: Authentication and access"
date: 2026-12-05 02:32:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Log Analysis, MCP, Identity]
description: "Log Analysis holds no cloud credential: one data-plane MCP route and identity per log source, a GitHub grant bounded to one lab repository, and three routes still to build."
project: platform-wardens
project_agent: log-analysis
agent_page: 3
agent_page_title: "Authentication and access"
image:
  path: /assets/img/projects/platform-wardens/agents/log-analysis/log-analysis-authentication-and-access.webp
  alt: "Log Analysis: Authentication and access - Projects hero image"
---

Log lines are some of the most sensitive data the platform reads: a leaked token, a customer's email address, a
stack trace with a connection string. So the Log Analysis agent gets no cloud credential at all. Each source is read
through its own MCP route, under its own data-plane identity that can read logs and nothing else. Most of that is
designed rather than built, and this page is careful about which is which.

<!-- more -->

{% include project-agent-nav.html %}

## The agent's credential

Like every warden, the agent will hold one thing: an MCP-only gateway key for the LiteLLM gateway, which allows no
models and only the tools in its grant. It isn't deployed yet, so no key has been issued for it; when it is, the key
goes in OpenBao under the agent's `kv/wardens/` path, the same way as the others. The mechanics of the key, the
signed token and mcp-guard's second check are in
[How a Warden Authenticates to MCP](/posts/projects/platform-wardens/how-a-warden-authenticates-to-mcp/).

The manifest says `authMode: own-identity`, meaning the servers' identities, attributed to the agent by the gateway
and the guard. It never uses a person's credentials.

## One data-plane identity per source

[ADR-0055](/posts/projects/platform-wardens/architecture-decision-records/#adr-0055) point 4 separates the log
readers from the control-plane identities the other agents use. The existing Azure MCP identity has Reader on six
subscriptions and the existing AWS server's role denies log events on purpose; neither should grow into a log reader.

| Source | Route | Identity | Rights | Built? |
|---|---|---|---|---|
| Azure | `azure-logs`: a second instance of the vendor Azure MCP server with only its monitor log tools | Entra app `wardens-mcp-azure-logs`, workload identity federation, no secret | Log Analytics Reader on the listed workspaces only | No (task 061) |
| AWS | `mcp-aws-logs`, our own FastMCP server | IAM role `wardens-mcp-aws-logs`, by web identity | `logs:DescribeLogGroups`, `StartQuery`, `GetQueryResults`, `StopQuery` on the listed log groups | No (task 062) |
| GCP | `mcp-gcp-logs`, our own FastMCP server | Service account `wardens-mcp-gcp-logs` | `roles/logging.viewer` on the listed projects, deliberately not `privateLogViewer` (no Data Access audit logs) | No (task 063) |
| GitHub | the existing shared `github` server | the shared GitHub MCP App | Its existing rights; the grant narrows them | Yes |

Our own servers will follow the existing `mcp-aws` and `mcp-gcp` pattern: read-only, typed arguments a grant can
bound, listening on loopback behind the guard. The vendor CloudWatch server and Google's gcloud MCP server were
ruled out for the same reasons as before (free-form commands, stdio only). How such a server is built and granted is
in [Building an MCP Server for Wardens](/posts/projects/platform-wardens/building-an-mcp-server-for-wardens/).

## MCP grants and bounds

Only the GitHub grant exists, approved with 0.1.0:

```yaml
mcp:
  - server: github                # github-mcp-server-2.3.0
    tools: [actions_list, get_job_logs]
    bounds:
      owner: { enum: [cloudutsukpilot] }
      repo: { enum: [cicd-triage-lab] }        # config/targets.yaml's github repos
      method: { enum: [list_workflow_runs, list_workflow_jobs] }
```

That's a tight grant. `repo` is bounded to one repository, the failure lab with seeded CI faults, so even a bug in
the agent's own target check can't read another repository's logs: the guard refuses it. Compare CI/CD Triage, which
has to read any private repository and so has no `repo` bound. `method` keeps `actions_list` to runs and jobs.

The cloud grants are written in the manifest as a comment, because the framework's check refuses a grant to a server
that isn't on the reviewed list:

```yaml
#   - server: azure-logs   tools: [monitor_workspace_list, monitor_table_list, monitor_workspace_log_query]
#   - server: aws-logs     tools: [log_groups_list, logs_insights_query, log_events_filter]
#   - server: gcp-logs     tools: [logs_list, log_entries_list]
```

Every one of those is `plane: data`, with data classes internal, confidential and pii. Adding a data-plane tool to an
agent needs its own console approval, `mcp_data_plane_added`, on top of the registry review.

## Targets, twice

What the agent may read is listed in `config/targets.yaml` and checked twice: by stage 1 in the agent's code, and by
the grant's bounds at mcp-guard. Today's targets:

| Source | Target |
|---|---|
| Azure | The existing workspace from the RAG-on-cloud project (two Analytics tables), and a test workspace from task 060 |
| AWS | Two test log groups in `ap-south-1` (`/wardens/logtest/orders`, `/wardens/logtest/payments`), task 060 |
| GCP | A test project, task 060 |
| GitHub | The failure lab repository |

Only Analytics-tier tables are listed; Basic and Auxiliary tables cost per GB scanned and are never targets. Adding a
target is a registry review, by the owner's answer of 2026-12-03, and a target holding PHI gets `phi: true` and is
refused until the PHI check of [ADR-0052](/posts/projects/platform-wardens/architecture-decision-records/#adr-0052)
is live.

## Direct clients

None. There's no SDK and no cloud client in the code; `query_logs` goes through `wardens.mcp`
(`live.McpRunner`). That's the platform rule: every external call goes through MCP, and a missing tool becomes our
own server, which is exactly what tasks 062 and 063 are.

## Model access

The explain stage, when it's built, uses the homelab model through LiteLLM with a separate model key. The owner's
answer was firm: log text never leaves the homelab, so there's no external model even as a fallback. The fallback is
the fixed template.

## Person-delegated tokens

None. The agent never acts as a person, and it has nothing a person's sign-in would unlock.

## Who can start it

| Entry point | Today | Planned |
|---|---|---|
| CLI on a recording | Works, no network, no credential | |
| Console | Not deployed | From `shadow`, a signed-in console user (a sample request is ready) |
| Child task from incident triage or CI/CD Triage | Not accepted (`acceptsHandoffs: {from: []}`) | Task 067 |
| Slack | Not deployed | Through the incident workflow like any agent, from `shadow` |

The person who can stop it is the one kill switch operator in the manifest, the owner; see
[Security and guardrails](/posts/projects/platform-wardens/log-analysis-security-and-guardrails/).

{% include project-agent-nav.html %}
