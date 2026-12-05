---
layout: post
title: "Building an MCP Server for Wardens: From Three Read Tools to a Granted, Guarded Deployment"
date: 2026-12-05 00:30:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, MCP, FastMCP, Python, CI/CD]
description: "How we add an MCP server to wardens, walked through with mcp-zot: tool design, image and CI, the reviewed entry, the guard, the grant and the deploy."
mermaid: true
image:
  path: /assets/img/projects/platform-wardens/building-an-mcp-server-for-wardens.webp
  alt: "Building an MCP Server for Wardens: From Three Read Tools to a Granted, Guarded Deployment - Projects hero image"
---

terraform-drift reads the plan files and run records our CI pushes to Zot, and Stack Author needs the plans of its
own pull requests. Both used to read Zot directly. Then the rule changed: every external call goes through an MCP
server, and a tool no server offers is built as one of ours rather than kept as a direct call. No MCP server reads
an OCI registry under a fixed set of repositories with a read-only account, and a generic "fetch a URL" tool can't
be bounded per repository. So we wrote `mcp-zot`: three read tools and a small client for the registry. This post walks
through how it went from that idea to a tool an agent can call, which is the same path every server of ours takes.

<!-- more -->

## Vendor server or our own?

The first choice is always a vendor's server, if it fits. The bar, from the plan for the MCP tool platform:

- it runs self-hosted over streamable HTTP, so it can sit behind our guard;
- it has a read-only mode or a tool filter;
- its tools take **typed arguments** the guard can bound.

`github-mcp-server`, Microsoft's Azure MCP Server and the Kubernetes MCP server passed. Several didn't: Cloudflare's
servers are hosted only, Google's MCP endpoint is hosted by Google, and the AWS servers we looked at were either
deprecated or took a free-form CLI string that no bound can limit. For those, and for Zot and Jira, we built our own:
`mcp-cloudflare`, `mcp-gcp`, `mcp-aws`, `mcp-azure-extras`, `mcp-entra`, `mcp-github-extras`, `mcp-zot`, `mcp-jira`.

They all live in `platform-wardens/mcp-servers/<name>/`, next to `mcp-guard`, as members of the same uv workspace.
[ADR-0058](/posts/projects/platform-wardens/architecture-decision-records/#adr-0058) considered one repository per
server and turned it down: the servers are small, share one test pattern and one guard, and have one owner.

## The shape of a server

`templates/mcp-server` is the starting point on paper, but honestly it's still a README and two empty folders. In
practice a new server starts as a copy of the nearest sibling. `mcp-zot` looks like this:

```text
mcp-servers/mcp-zot/
  pyproject.toml            # mcp>=2.3,<3 (MCPServer, FastMCP in mcp 1.x), httpx, pydantic, wardens for logs
  Dockerfile
  README.md
  src/mcp_zot/
    __main__.py             # settings from the environment, uvicorn on 127.0.0.1:3000
    app.py                  # the ASGI app: /mcp behind a bearer check, /healthz
    server.py               # the tools
    api.py                  # the Zot calls: GET only, size caps, digest checks
  tests/test_server.py      # the real HTTP endpoint against a fake registry
```

The server uses the official MCP Python SDK's `MCPServer`, which is what FastMCP is called from version 2 of the SDK.

## Designing the tools

This is where most of the security work happens, because the guard can only bound what the tool exposes as an
argument. The rules I follow:

- **Read-only, and say so.** Every tool carries `read_only_hint=True` and `destructive_hint=False`. The server has no
  write path in its code, and its account can't write either.
- **Typed, narrow arguments.** A `repository`, a tag `prefix`, a `reference`, a `digest` and a byte range, each with a
  pattern or a range in the schema. No free-form query string.
- **Caps.** `tag_list` returns at most 1,000 tags, `manifest_get` refuses a manifest over 1 MiB, `blob_read` returns at
  most 4 MiB a call and refuses a blob over 64 MiB.
- **Errors as tool errors**, with the registry's own code (`NAME_UNKNOWN`, `DENIED`) or ours (`DIGEST_INVALID`,
  `TOO_LARGE`), never a traceback.
- **One log line per call** with the tool, repository, outcome, status, duration and the run id from `x-wardens-run`,
  and no tags, digests or contents.

Trimmed, `tag_list` looks like this:

```python
READ = ToolAnnotations(read_only_hint=True, destructive_hint=False, idempotent_hint=True, open_world_hint=False)

Repository = Annotated[
    str,
    Field(
        description="The repository, such as ci/records/cloudutsukpilot/infra-azure. "
        "Only ci/records/ and ci/plans/ repositories can be read.",
        pattern=r"^ci/(records|plans)/[a-z0-9][a-z0-9._/-]{0,200}$",
    ),
]

@server.tool(annotations=READ, description="List the tags of a Zot repository under ci/records/ or ci/plans/ ...")
async def tag_list(
    repository: Repository,
    ctx: Context,
    prefix: Annotated[str | None, Field(pattern=r"^[A-Za-z0-9_][A-Za-z0-9._-]{0,127}$")] = None,
    limit: Annotated[int, Field(ge=1, le=MAX_TAGS)] = MAX_TAGS,
) -> TagList:
    ...
```

The repository scope is enforced three times: the schema's pattern, a prefix check in the server before any request
(`MCP_ZOT_REPOSITORIES`), and Zot's own access control for the account. A grant can narrow it further, as you'll see.

One tool needed a judgment call. `blob_read` returns plan files, and Terraform keeps sensitive values in a plan in
clear; it only marks them. So the reviewed entry marks `blob_read` as **sensitive**, which means a pattern like
`*_read` can never grant it: an agent has to name it exactly and give a reason.

## The app: loopback, a bearer token, stateless HTTP

The server listens only on `127.0.0.1` and refuses any request but `/healthz` without the token the guard sends:

```python
def create_app(api: Zot, token: str, *, host: str = "127.0.0.1") -> ASGIApp:
    server = build(api)
    app = server.streamable_http_app(streamable_http_path="/mcp", stateless_http=True, json_response=True, host=host)
    return BearerToken(app, token)   # constant-time compare; no token configured: refuse to start
```

The token is a second check that the caller is the guard in the same pod. Stateless JSON answers keep it simple: no
sessions to track, no event streams.

## Pins, and the test that keeps them honest

Agents don't trust a tool's definition just because the server serves it. Each tool's definition (name as the
gateway shows it, description, input schema) is hashed into a `definitionSha256` pin in the reviewed list, and
`wardens.mcp` refuses a tool whose served definition doesn't match. The server's own test fails first, so a changed
description can't slip into an image unnoticed:

```python
def test_definitions_match_the_reviewed_pins() -> None:
    reviewed = yaml.safe_load(config_path("mcp-servers.yaml", "WARDENS_MCP_SERVERS_CONFIG").read_text())
    entry = reviewed["servers"]["mcp-zot-0.1.0"]
    with client(FakeZot()) as c:
        tools = tools_list(c)
    alias = entry["gatewayAlias"]
    served = {t["name"]: pin(f"{alias}-{t['name']}", t["description"], t["inputSchema"]) for t in tools}
    assert served == {name: tool["definitionSha256"] for name, tool in entry["tools"].items()}
```

The rest of `tests/test_server.py` runs the real HTTP endpoint against an `httpx` mock of the registry.

## Image and CI

The `Dockerfile` follows `mcp-guard`'s: pinned `uv` and `python:3.12-slim` by digest, a build stage that syncs only
this package from the workspace's lock file, packages through the homelab's Nexus proxy with the account passed as
BuildKit secrets (never build args), a non-root user, and nothing written at run time so the root file system can be
read-only.

`.github/workflows/mcp-zot.yaml` runs on changes to the server, the framework or the lock file:

1. **test**: `uv run --directory mcp-servers/mcp-zot pytest -q` on the self-hosted runner;
2. **image**: the shared `build-image.yaml` from homelab-gitops, which runs the security gates, pushes a signed image
   to Zot, and on `main` commits the new digest into homelab-gitops `apps/mcp-zot`.

CI never deploys. Argo CD notices the digest change in Git and rolls the pod, which is the platform's rule for every
image ([CI/CD and Release Management](/posts/projects/platform-wardens/12-cicd-and-release-management/#deployment-automation)).

## The reviewed entry and its approval

Before any agent can use the server, it needs an entry in `wardens-deploy`'s `config/mcp-servers.yaml`, the reviewed
server list. ADR-0058 moved that list out of the `wardens` wheel on 2026-12-04, after four servers built in parallel
kept racing on framework releases. Now adding or re-pinning a server is one `wardens-deploy` pull request, with the
generated allow lists in the same change. Trimmed:

```yaml
mcp-zot-0.1.0:
  server: zot
  gatewayAlias: zot                      # LiteLLM shows the tools as zot-<tool>
  credential: server                     # the read-only Zot account mcp-zot
  delegation: {mode: none, live: false}  # no act tool: nothing to delegate
  version: 0.1.0
  image: <registry>/platform/mcp-zot
  tools:
    tag_list:
      kind: read
      definitionSha256: 1c1a47f5...
      probe: {repository: ci/records/cloudutsukpilot/infra-azure, prefix: wardens-mcp-check, limit: 1}
    manifest_get:
      kind: read
      definitionSha256: ae244c5c...
    blob_read:
      kind: read
      sensitive: true
      definitionSha256: 1dd3fd4f...
  notes:
    - GET only on Zot's distribution API; there is no write path in the code, and the account can only read.
```

Per tool: `kind` (read or act; a pattern only ever matches reads), `sensitive`, the pin, and a `probe`, the harmless
arguments the smoke check calls it with. `delegation` says how an act a person asks for in Slack would run as them;
for a read-only server it's `none`.

The approval rule depends on who's affected. A new server, or a tool nobody is granted, needs only the pull request's
review. A change to the definition, `kind`, credential, delegation or `sensitive` flag of a tool some agent **is**
granted needs a signed approval record from the console, the same flow as a widened agent grant. Without it,
`wardens registry check` refuses the change.

## Deploying it on the cluster

The deployment lives in homelab-gitops `apps/mcp-zot`, built like the other servers:

- **One pod, two containers**: `mcp-guard` on `:8080` (the Service and the Ingress) and the server on
  `127.0.0.1:3000`. Both run with read-only roots and digest-pinned images, as Kyverno requires.
- **Secrets from OpenBao** through External Secrets: the read-only Zot account, mounted into the server only, and the
  guard-to-server token, generated in the cluster and never typed anywhere.
- **NetworkPolicy**: in from Traefik and the metrics collector only; out to DNS, LiteLLM (for the JWKS) and Zot only.
  No internet.
- **Guard config**: `upstream_credential: static` and no attribution hook, because every tool is a read.
- **The allow list**: not in this folder. It's `wardens-deploy`'s generated `mcp/zot.allowlist.yaml`, rendered as a
  second Argo CD source, so the guard's grants always come from the registry.

Then the server is registered with the gateway in `apps/litellm/config.yaml`:

```yaml
zot:
  url: https://<mcp-zot ingress>/mcp
  transport: http
  available_on_public_internet: false
  extra_headers: [x-wardens-run, traceparent]
```

No person headers here: a read-only server has nothing to delegate.

## Granting it to an agent

An agent gets the tools through its manifest's `mcp:` section. Stack Author's grant narrows the server's own scope to
the plan repositories of the six infra repos:

```yaml
- server: zot
  tools: [tag_list, manifest_get, blob_read]
  bounds:
    repository: { pattern: "^ci/plans/cloudutsukpilot/infra-(aws|azure|cloudflare|gcp|github|local)$" }
  reason: read_plan_result's addresses and action counts from the plan files of a draft pull request's plan run
```

`blob_read` is named exactly, with its reason, because it's sensitive. When the agent's new version is published,
the registry compares its grants with the last accepted entry. A server the agent couldn't call before
(`mcp_server_added`), any act tool, or a sensitive read raises the risk and waits for the owner's approval in the
console; more plain reads on a server it already has publish on their own. Once the entry is accepted, the generated
allow list and `litellm-grants.json` pick it up, and `infra-local`'s `mcp-keys.sh` gives the agent's LiteLLM team the
new server and tools.

## Checking it

```mermaid
sequenceDiagram
    autonumber
    participant O as Operator
    participant S as mcp-zot (loopback)
    participant I as Ingress
    participant A as Agent pod (mcp_check)
    participant L as LiteLLM
    O->>S: tools/call tag_list with the upstream token (kubectl exec)
    S-->>O: tags
    O->>I: /mcp without a token
    I-->>O: 401 from the guard
    A->>L: mcp_check with the agent's MCP-only key
    L-->>A: granted tools listed, pins match, probes succeed
    L-->>A: ungranted tools refused
```

1. **On the pod's loopback**: a `tools/call` from inside the server container with the upstream token, to see the
   server answer a known repository and refuse one outside its scope.
2. **At the ingress without a token**: a 401 from the guard.
3. **Through the gateway**: `python -m wardens.runtime.mcp_check --manifest <path>` from the agent's pod with its own
   key. It lists what the gateway shows the agent (which must be exactly its grants), checks every pin, calls each
   granted read with its probe (fitted to the grant's bounds), and calls every other probed tool expecting a refusal.
   It exits 1 on any surprise.

The guard's decisions are in its log and in `mcp_guard_requests_total` in Grafana.

## The whole path, in order

1. Decide: vendor server if it meets the bar, otherwise ours in `mcp-servers/<name>/`.
2. Tools: read-only, typed and capped arguments, errors as tool errors, a log line with the run id.
3. Tests against a fake backend, plus the pin test.
4. Image and workflow: test, build with gates, sign, push to Zot, commit the digest to homelab-gitops.
5. The backend identity in the infra repo that owns it, federated where the cloud allows, else in OpenBao.
6. The reviewed entry in `wardens-deploy`, with pins measured from the served `tools/list`.
7. `apps/mcp-<name>` with the guard sidecar, NetworkPolicy and secrets; the LiteLLM entry.
8. The agent's `mcp:` grant, its registry approval if it widens access, and `mcp-keys.sh`.
9. `mcp_check` from the agent's pod.

## What isn't done yet

- **The template is a stub.** `templates/mcp-server` still holds a README and empty folders; turning it into a working
  skeleton with the guard wiring is on the plan. Copying a sibling works, but it's how drift between servers starts.
- **`mcp-zot`'s users.** Stack Author's manifest grants it on `main`, and terraform-drift reads its Zot plans and run
  records through it since 0.6.0 (2026-12-04); a live check of the server is still to do.
- **`mcp-github-extras`** is built, reviewed and deployed, but no agent is granted it yet; the Change Correlator will
  be the first when it moves onto MCP.
- **A separate repository for our servers** is deferred in ADR-0058. If the framework's changelog keeps getting in
  the way of server releases, that's the next step.

For the security side of these servers, see [How a Warden Authenticates to MCP](/posts/projects/platform-wardens/how-a-warden-authenticates-to-mcp/)
and [Security and Privacy](/posts/projects/platform-wardens/06-security-and-privacy/#authentication-and-authorization).
The decisions are [ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051) (MCP only, and
our own server for a missing tool) and [ADR-0058](/posts/projects/platform-wardens/architecture-decision-records/#adr-0058)
(where the reviewed list lives).
