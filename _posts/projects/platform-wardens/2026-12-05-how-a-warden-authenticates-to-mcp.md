---
layout: post
title: "How a Warden Authenticates to MCP: One Key, One Signed Token, Two Allow Lists"
date: 2026-12-05 00:10:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, MCP, LiteLLM, Identity, Security]
description: "How a wardens agent reaches GitHub, Azure or Zot: an MCP-only key, a token LiteLLM signs, mcp-guard's checks, and the server's own identity upstream."
mermaid: true
image:
  path: /assets/img/projects/platform-wardens/how-a-warden-authenticates-to-mcp.webp
  alt: "How a Warden Authenticates to MCP: One Key, One Signed Token, Two Allow Lists - Projects hero image"
---

When Stack Author reads a file from `infra-azure`, it doesn't hold a GitHub token. It holds one LiteLLM key that
can't reach a model and can only call the MCP tools its manifest grants. Between that key and GitHub sit four
separate checks: the agent's own client library, the LiteLLM gateway, the `mcp-guard` sidecar in front of the
server, and finally the server's own identity, which is the only thing GitHub ever sees. This post walks one call
through all of them, then answers the question I get most about it: does any agent still call an external system
directly? The honest answer is yes, four of the six still have some direct calls, and I'll say which and what's planned.

<!-- more -->

## The path in one picture

The rule since [ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051) is that
agents reach external systems only through MCP servers behind the gateway. Here's what one read looks like:

```mermaid
sequenceDiagram
    autonumber
    participant A as Agent code (wardens.mcp)
    participant L as LiteLLM /mcp
    participant G as mcp-guard (sidecar)
    participant S as MCP server (loopback)
    participant B as Backend (GitHub, Azure, Zot)
    A->>A: grant, bounds, act scope, pin check
    A->>L: tools/call + MCP-only key, x-wardens-run, traceparent
    L->>L: key's team = agent; team grants include this tool?
    L->>G: tools/call + 60 s RS256 JWT (act.sub = agent, scope = tool)
    G->>G: verify JWT (JWKS), allow list, scope, run + trace, bounds, attribution
    G->>S: tools/call + guard-to-server token
    S->>B: request with the server's own identity
    B-->>S: result
    S-->>G: result
    G-->>L: result (logged: agent, run, tool, decision)
    L-->>A: result
```

Every hop checks on its own. None of them trusts the hop before it to have done the job, which is the point: a bug
in one layer shouldn't become a hole.

## The agent's credential: an MCP-only key

The agent's identity at the gateway is a LiteLLM virtual key. `infra-local`'s `host/wardens/mcp-keys.sh` creates, for
each agent:

- a LiteLLM **team** whose id is the agent's name, granted exactly the servers and tools the agent's registry entry
  grants (the list comes from `wardens-deploy`'s generated `mcp/litellm-grants.json`, so there's no hand copy);
- a key `wardens-<agent>-mcp` in that team, stored in OpenBao under the agent's path, which the worker gets as
  `WARDENS_MCP_API_KEY` through External Secrets.

The key has `models: ["no-default-models"]`, because an empty list in LiteLLM means every model. So the key can't
reach a model, and the agent's model key can't reach an MCP server. In the agent's Helm values it looks like this:

```yaml
env:
  WARDENS_MCP_URL: https://<litellm>/mcp
secretEnv:
  # Its MCP-only LiteLLM key (no models; grants from its manifest), from infra-local host/wardens/mcp-keys.sh.
  - {name: WARDENS_MCP_API_KEY, path: wardens/stack-author, property: litellm_mcp_api_key}
```

There's no workload identity in the agent pod for MCP. Workload identity federation is used one layer further out,
by the servers, which I come to below. An agent that's compromised gets a key that can call its granted tools, inside
its bounds, and nothing else.

## What `wardens.mcp` checks before anything leaves the pod

Agent code calls MCP through one client in the `wardens` library:

```python
from wardens.mcp import McpClient

mcp = McpClient(manifest)
result = await mcp.call("github", "get_file_contents", {"owner": "cloudutsukpilot", "repo": "infra-azure", "path": path})
```

Before it sends anything, `McpClient.call` does four things:

1. **Grant.** The tool must be one the manifest grants. Grants name tools by pattern for plain reads (`get_*`) and
   by exact name for acts; they're expanded against the reviewed server list. Anything else raises `ToolNotGranted`
   and nothing is sent.
2. **Arguments.** Guardrail point 2 checks the arguments against the tool's declared parameters and the grant's
   `bounds`. An unknown parameter or a value outside its bounds is refused locally.
3. **Acts.** An act tool may only be called inside an act tool's activity, and the kill switch is read right before
   the call. A model never calls an act tool: only deterministic stages do, after the guardrails and any approval.
4. **Pins.** The gateway's definition of the tool must match the `definitionSha256` pinned in the reviewed list. A
   server that quietly changes a tool's description or schema is refused until someone reviews it again.

Then it sends the call with the agent's key, the run id (`x-wardens-run`) and a W3C `traceparent` for the run, and
writes one log line per call with the agent, run, trace, server, tool, decision and duration.

Stack Author's grant is a good example of what "bounded" means in practice:

```yaml
mcp:
  - server: github
    tools: [list_commits, get_repository_tree, get_file_contents, list_pull_requests, actions_list]
    bounds:
      owner: { enum: [cloudutsukpilot] }
      repo: { enum: [infra-aws, infra-azure, infra-cloudflare, infra-gcp, infra-github, infra-local, platform-as-code] }
  - server: github
    tools: [create_branch, create_or_update_file, create_pull_request]   # open_draft_pr only
    bounds:
      branch: { pattern: "stack-author/[a-z0-9._-]+/[0-9a-f]{16,64}" }
      base: { enum: [main] }
```

The client-side check is a convenience and a fast failure. It isn't the security boundary, because the agent's own
code runs it. The boundary is the next two hops.

## LiteLLM: the key becomes a signed token

I won't repeat why the gateway is LiteLLM rather than agentgateway; that's in
[Securing MCP Calls from AI Agents](/posts/agenticai/securing-mcp-calls-litellm-vs-agentgateway/). What matters here
is what LiteLLM does with the call:

- It resolves the key to its team (the agent) and refuses a server or tool the team isn't granted.
- Every server is registered with `available_on_public_internet: false`, so a call that comes in through the public
  hostname is refused even with a valid key.
- Its `mcp_jwt_signer` guardrail signs a fresh RS256 token for each call: issuer the gateway, audience `mcp`, a
  60-second lifetime, `act.sub` set to the caller's team, and a `scope` naming the tool.
- It forwards only the headers each server's entry lists. Most get `x-wardens-run` and `traceparent`. Only the
  GitHub server also gets the person headers used for Slack acts (the
  [Slack post](/posts/projects/platform-wardens/how-slack-users-authenticate-to-wardens/) covers those).

```yaml
guardrails:
  - guardrail_name: mcp-jwt-signer
    litellm_params:
      guardrail: mcp_jwt_signer
      mode: pre_mcp_call
      default_on: true
      audience: mcp
      ttl_seconds: 60
```

The agent's key never reaches a server. What arrives at the server's pod is a token that says which agent asked and
for which tool, and that expires a minute later.

## mcp-guard: the second allow list

Every server runs with `mcp-guard` as a sidecar in the same pod. The server itself listens only on `127.0.0.1`; the
guard is the only thing the Service and Ingress point at, and a NetworkPolicy lets in only Traefik (for the gateway)
and the metrics collector. Per request to `/mcp`, the guard checks:

1. **The token**: signature against LiteLLM's JWKS (cached, keeping the last good keys if the endpoint blips), `iss`,
   `aud`, `exp`, `nbf` with 30 seconds of leeway. No token or a bad one is a 401.
2. **The agent**: `act.sub`. An agent that isn't in the allow list gets a 403.
3. **The call**: `initialize`, `ping` and notifications pass; `tools/list` is filtered down to the agent's tools;
   `tools/call` passes only when the tool is in the agent's allow list, the token's `scope` names that tool,
   `x-wardens-run` and `traceparent` are present, every bounded argument is inside its bounds, and the server's
   attribution hook accepts it. Resources, prompts, sampling and batches are refused.

The allow list isn't written by hand. It's generated from the agents' manifests into `wardens-deploy` and mounted
into the guard as a ConfigMap; the guard reloads it within seconds of a change, so a new grant needs no restart. Here
is the one for the Zot server:

```yaml
# Generated by `uv run python -m wardens.runtime.mcp_allowlist` from the agents' manifests. Don't edit.
agents:
  stack-author: [blob_read, manifest_get, tag_list]
bounds:
  stack-author:
    tag_list:
      repository:
        pattern: ^ci/plans/cloudutsukpilot/infra-(aws|azure|cloudflare|gcp|github|local)$
```

So there are two exact-name allow lists, LiteLLM's and the guard's, both from the same registry. Patterns never
reach either: the registry expands `get_*` into exact names at publish time.

There's one deliberate gap in "no token, no answer". LiteLLM's background health check opens a session without a
token. Since guard 0.2.3 the guard answers that handshake itself (`initialize`, `ping`, an empty `tools/list`) while
its upstream is healthy, and forwards none of it. Every other request without a token is still a 401.

## Upstream: the server's own identity

Once the guard lets a call through, it forwards it with the **server's** credential, never the gateway's token. There
are two credentials in play here:

| Hop | Credential |
|---|---|
| Guard to server, on loopback | A random token generated in the cluster by External Secrets. The server refuses a request without it, so even a process inside the pod can't skip the guard |
| Server to backend | One identity per server ([ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051) point 5), chosen for the least it needs |

The backend identities, briefly:

- **GitHub**: one GitHub App. The guard mints its installation token itself (an App JWT exchanged for a token, renewed
  before the hour runs out) and sends it per request, because `github-mcp-server` in HTTP mode takes a token per
  request but can't do App auth itself.
- **Azure, Azure extras, Entra**: one Entra app with Reader, signed in by workload identity federation from the
  `wardens` cluster's issuer. No secret is stored.
- **AWS, GCP**: a role by web identity and a service account by workload identity federation, both read-only, with
  AWS narrowed to `ViewOnlyAccess` plus an explicit deny on data reads.
- **Zot, Jira, Cloudflare**: a read-only account or token in OpenBao, delivered by External Secrets.

The full table is in [Security and Privacy](/posts/projects/platform-wardens/06-security-and-privacy/#authentication-and-authorization).
The accepted risk is that one server identity holds the union of every agent's granted tools. The mitigations are
the ones above: the server is reachable only through its guard, two allow lists, argument bounds, acts only from
deterministic code, and a review whenever a grant widens.

## Attribution: a shared identity that still names the agent

If five agents share one GitHub App, a commit by "the App" tells you nothing. So for act tools the guard writes the
agent into the change:

- **GitHub**: branches, commits and pull requests are only allowed on `<agent>/…` branches; the commit message and PR
  body get `Wardens-Agent: <agent>` and `Wardens-Run: <run>` trailers (and `Requested-By` when a person asked); a new
  PR gets the label `agent:<agent>`. A trailer that names a different agent or run is refused, so a caller can't
  pin its change on someone else.
- **Azure**: every request upstream gets `x-ms-correlation-request-id` set to the trace id.

Each call is also logged three times with the same run id and trace: by `wardens.mcp` in the agent, by LiteLLM, and
by the guard (`agent`, `run`, `trace`, `tool`, `decision`, `reason`, `bounds`, `attribution`). The guard counts every
decision in `mcp_guard_requests_total`, with an unknown agent counted as `unknown` so a caller can't invent labels.

## Does any agent still call an external system directly?

The rule says no. The owner tightened it on 2026-12-03: there is no direct-call exception any more. Agent code never
reaches an external system through `wardens.clients` or an SDK, and a missing tool is built as one of our own MCP
servers rather than declared as `directAccess`.

The code isn't all there yet. On each agent's `main` as of today:

| Agent | Direct calls left | What's planned |
|---|---|---|
| `incident-triage` | None | — |
| `cicd-triage` | None: its GitHub reads go through `github` | — |
| `stack-author` | The weekly targets refresh, which runs in a GitHub workflow outside the cluster (declared `directAccess`) | Move the refresh into the cluster as a scheduled run through MCP |
| `terraform-drift` | GitHub reads, its draft PR and approved acts, through `wardens.clients`. Its Slack-started rescan dispatches through MCP, and since 0.6.0 (2026-12-04) its Zot plans and run records come through `mcp-zot` | GitHub through `github` is an open pull request, held for the owner |
| `change-correlator` | GitHub, Azure, AWS CloudTrail and Jira through `wardens.clients` | `repository_events` in our `mcp-github-extras`, a bounded `cloudtrail_lookup` on `mcp-aws`, and our `mcp-jira` are built; the agent hasn't moved yet |
| `cluster-upgrade-readiness` | `kubectl` reads and the public k3s release channels | Through `mcp-kubernetes`; its pull request is open |

What enforces the rule is check-agent's `external-access` rule. It reads the agent's code under `src/` (the AST,
nothing imported) for any `wardens.clients` client module (`github`, `azure`, `aws`, `jira`, `kube`, `http`) and
checks it against the manifest. Today it's a **WARN**: new rules start that way so the last release's agents still
pass. Epic task 040 turns it into a **FAIL** in a major `wardens` release, with the `directAccess` field removed from
the manifest contract, once task 038 has moved every agent. Until then a reviewer sees the warning, and CI doesn't
stop it.

## What isn't done yet

- **Four agents still have direct calls** (above). The rule is written; the migration isn't finished.
- **`external-access` is a WARN**, not a FAIL, until the major release in task 040.
- **The close-out control tests** aren't recorded yet: a granted tool allowed and an ungranted one denied at both
  the gateway and the guard as evidence, and the attribution trail from a real Azure or GitHub change back to its
  agent. The checks run in day-to-day use; the formal evidence is phase 7 of the plan.
- **Kubernetes and Grafana lookups** for Stack Author aren't live; the Kubernetes server reads the `wardens` cluster,
  and the other clusters wait on an owner step.
- **The shared-identity risk** is accepted, not removed. If it ever stops being acceptable, the fallback is a
  separate read and act identity per server, which the original decision considered and set aside.

For the wider picture, see [Technical Architecture](/posts/projects/platform-wardens/05-technical-architecture/#identity-and-access-architecture)
and the decisions this rests on: [ADR-0031](/posts/projects/platform-wardens/architecture-decision-records/#adr-0031)
(the gateway and tool credentials), [ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051)
(MCP only) and [ADR-0058](/posts/projects/platform-wardens/architecture-decision-records/#adr-0058) (where the reviewed
server list lives). How to add a server is the subject of
[Building an MCP Server for Wardens](/posts/projects/platform-wardens/building-an-mcp-server-for-wardens/).
