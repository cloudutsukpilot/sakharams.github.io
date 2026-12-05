---
layout: post
title: "Incident Triage: Authentication and access"
date: 2026-12-05 02:12:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Incident Triage, Authentication, MCP]
description: "What Incident Triage can reach and who can start it: no cloud identity, an MCP-only LiteLLM key with one grant, and a bearer-token alert webhook."
project: platform-wardens
project_agent: incident-triage
agent_page: 3
agent_page_title: "Authentication and access"
image:
  path: /assets/img/projects/platform-wardens/agents/incident-triage/incident-triage-authentication-and-access.webp
  alt: "Incident Triage: Authentication and access - Projects hero image"
---

The access story for Incident Triage is short because the agent reads nothing outside its input. It has no cloud
identity, no cluster access and no model key. What it does hold is one LiteLLM key that can call exactly one MCP tool,
a few secrets for writing out its results, and a worker that only routing or a signed-in console user can start.

<!-- more -->

{% include project-agent-nav.html %}

## Workload identity: deliberately none

The manifest says it plainly:

```yaml
identity:
  provider: "None: it reads nothing outside its input, so it has no cloud or cluster identity yet
             (Phase 6 step 2 adds read-only cluster access)."
  authMode: own-identity
```

The worker runs as an ordinary pod in its own namespace, `incident-triage`, on the `wardens` cluster. It has no Azure,
AWS or GCP federation, no kubeconfig for another cluster, and no GitHub App. `authMode: own-identity` is the shape the
agent will keep: when it does get reads, they'll be its own, not a person's borrowed rights.

The things the pod does connect to are platform plumbing, and each comes with its own credential through External
Secrets from OpenBao:

| Connection | Credential | Why |
|---|---|---|
| Temporal | The cluster's Temporal namespace | Poll its task queue, run the workflow |
| `wardens-state-db` | A DSN as the agent role | Run records (enabled in the app's values since an owner decision on 2026-11-18) |
| Slack | Incoming-webhook URLs for the `sre` and `sre-oncall` audiences | One message per run |
| LiteLLM `/mcp` | `WARDENS_MCP_API_KEY` | The one MCP grant, below |
| OTLP | None, the node's collector | Logs, traces and metrics to `mon` |

None of these let it read or change anything about an incident. The network policy keeps it to DNS, Temporal, OTLP, the
state database and HTTPS.

## The LiteLLM key: MCP-only, no models

Every Wardens agent reaches MCP the same way: a LiteLLM virtual key in a team named after the agent, granted exactly
the servers and tools its registry entry grants. The full path, from `wardens.mcp` through LiteLLM's signed token to
`mcp-guard`, is in [How a warden authenticates to MCP](/posts/projects/platform-wardens/how-a-warden-authenticates-to-mcp/).

For this agent the generated grants file says:

```json
"incident-triage": {
  "mcp_servers": ["web_search"],
  "mcp_tool_permissions": {"web_search": ["searxng_web_search"]}
}
```

And the key has **no models**. `models: []` in the manifest, and the key's team has no model access, so even a bug that
tried to call a model through the gateway would be refused at LiteLLM. That's stronger than "the code doesn't call a
model", which is also true.

## MCP grants and bounds

One tool, declared in the manifest and checked three times:

```yaml
tools:
  - name: web_search-searxng_web_search
    source: mcp:web-search
    kind: read
    scope: Public web search through the platform's SearXNG (mcp-searxng behind mcp-guard); results are untrusted data
    reviewedServerEntry: mcp-searxng-2.7.0
    definitionSha256: b72920af…
```

1. `wardens.mcp` in the pod refuses any tool not in the manifest, and refuses this one if the server's tool definition
   no longer hashes to the pinned value.
2. LiteLLM refuses any tool not in the key's team grants.
3. `mcp-guard` refuses any tool not on its own allow list, which is generated from the manifests in wardens-deploy and
   lists `searxng_web_search` for `incident-triage` and nothing else.

The manifest declares no `bounds` for the tool: web search has no resource to narrow to. Under
[ADR-0052](/posts/projects/platform-wardens/architecture-decision-records/#adr-0052) it's a public, control-plane-style
read; nothing about it could return secrets or PHI.

No stage calls this tool. The grant exists for the gateway's smoke check. When diagnosis comes, the planned grants are
the Kubernetes MCP server's read-only tools, and evidence from the Log analysis and Metrics analysis agents through
child tasks, not through tools of its own
([ADR-0056](/posts/projects/platform-wardens/architecture-decision-records/#adr-0056)).

## Webhook auth: a bearer token, because Alertmanager can't sign

Alertmanager has no request signing, so the alert receiver checks a bearer token instead. The token lives in OpenBao,
reaches Mimir's Alertmanager config through an External Secret, and is compared in constant time:

```python
def token_valid(token: bytes, header: str | None) -> bool:
    if not header or not header.startswith("Bearer "):
        return False
    return hmac.compare_digest(token, header.removeprefix("Bearer ").encode())
```

The receiver refuses a token shorter than 32 bytes at startup, and refuses a request without a valid token (401)
before it parses the body. It's internal only: the receiver has no route through the Cloudflare tunnel. Even a valid
token buys little: the sender can only start an agent that a rule names, with four length-capped labels.

## Who can start it

| Who | How | Requester recorded |
|---|---|---|
| Alertmanager | A firing group that matches the rule `routing-test` | The framework identity `alertmanager` |
| A signed-in console user | Picks the agent's sample (or edited data) and sends it | That person |
| Another agent | Not possible: it accepts no handoffs (`acceptsHandoffs: {from: []}`) | - |
| The classifier | Not today: its threshold is unset, so unmatched alerts escalate | - |

The console sits behind Keycloak, and its roles are in
[ADR-0038](/posts/projects/platform-wardens/architecture-decision-records/#adr-0038). A console send takes the same
ingress path as an alert and runs under the same incident workflow, so the two look identical in the incident view.

Every task from the `alert` channel gets that channel's constraints from wardens-deploy `config/entry-points.yaml`,
narrowed to the agent's own grants: a maximum autonomy level of 1 (the agent's own ceiling of L0 wins), a 0.50 USD cost
limit, a 60-minute deadline ("an alert's answer is no use after an hour") and a hop budget of 3 it never uses.

## Who can stop it

The manifest's `killSwitch.operators` names who may pull the switch: one person, the owner. How it works is on
[Security and guardrails](/posts/projects/platform-wardens/incident-triage-security-and-guardrails/). Changing the
agent itself takes a pull request to its repository. `CODEOWNERS` gives the whole repository to the owning `devops`
team, and adds the independent `sre` reviewer team on everything that raises risk: the manifest, the input schema, the
policies, the evals, the gates, the threat model and the CI.

{% include project-agent-nav.html %}
