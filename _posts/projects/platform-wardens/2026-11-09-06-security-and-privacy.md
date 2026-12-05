---
layout: post
title: "Platform Wardens: Security and Privacy"
date: 2026-11-09 00:06:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Security, Privacy]
description: "How Platform Wardens keeps agents inside their grants: OWASP agentic threats, MCP behind mcp-guard, least-privilege identities, PHI per person and a hash-chained audit."
project: platform-wardens
project_step: 6
image:
  path: /assets/img/projects/platform-wardens/06-security-and-privacy.webp
  alt: "Platform Wardens: Security and Privacy - Projects hero image"
---

An agent that reads plans, logs and commit messages is an agent that reads attacker-controlled text all
day. Platform Wardens' security starts from that: the model is assumed to be fooled sooner or later, so
nothing the model says can widen what the agent is allowed to do. Grants live in the manifest and the
identity's permissions, the checks are code at four points, never a line in a prompt, and since 2026-12-03 every
call to an outside system passes one more check in `mcp-guard` on its way out.

<!-- more -->

{% include project-nav.html %}

## Threat modeling
{: #threat-modeling }

The threat model is the OWASP Top 10 for Agentic Applications, with a framework control for each risk.
Each agent repeats the table in its own `docs/threat-model.md` with a "holds for this agent?" column,
and a later decision ([ADR-0024](/posts/projects/platform-wardens/architecture-decision-records/#adr-0024))
adds the OWASP LLM Top 10 and STRIDE to the baseline.

| Risk | Control in the framework |
|---|---|
| Goal hijack | Tool output, logs and other agents' artifacts are quoted as untrusted data; prompts are versioned files under review; a deterministic goal-drift check before any action |
| Tool misuse | Action catalog in code and permissions; schemas reject undeclared parameters; read and act tools separate; act tools never model-callable; `mcp-guard` bounds every argument to the agent's grant |
| Identity and privilege abuse | One identity per agent, and one per MCP server narrowed to its plane; no credential passed in a handoff; a person's own act from Slack runs with their token, not a wider one |
| Supply chain | A reviewed MCP server list in wardens-deploy, image digests and tool definitions pinned by hash, a console approval for a changed pin an agent depends on; dependencies pinned in `uv.lock` |
| Unexpected code execution | No code-execution tools, no shell, parameterised queries only |
| Memory poisoning | No persistent memory unless specified, with provenance, expiry and review |
| Insecure inter-agent communication | Temporal as the only transport, schema validation on receipt, the bus only at the edges |
| Cascading failures | Timeouts, iteration limits, circuit breakers, hop and cost budgets |
| Human-agent trust exploitation | The approver sees what will change, masked; the summary's hash is bound into the approval; no auto-approval; approvers named per action; self-approval only where the request allows it, recorded as such |
| Rogue agents | Registry quarantine, a kill switch within 60 seconds, ownerless agents disabled |

Agent-specific threats go in the same file: for drift, plan output and resource tags; for incident
triage, alert payloads and log lines.

## Authentication and authorization
{: #authentication-and-authorization }

**Agents** authenticate as themselves. The Kubernetes service account is the root identity, federated
to the agent's own Entra app for Azure (no stored secret) and paired with the agent's own GitHub App for
GitHub. That's the old path; the new one goes through MCP
([ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051)). The agent holds only an
MCP-only LiteLLM key. LiteLLM checks the tool against the agent's allow list and signs a short-lived token naming
the agent, and the server's `mcp-guard` verifies that token against LiteLLM's JWKS, checks its own allow list and
the argument bounds, and only then lets the call reach the server on the pod's loopback. Every call is logged with
the agent, run, trace, tool and decision.

**MCP servers** each run as one identity, chosen for the least they need:

| Server | Identity | Scope |
|---|---|---|
| GitHub (and our events feed) | One GitHub App | Installation tokens minted and refreshed by the guard; argument bounds keep an agent to its repositories |
| Azure, Azure extras, Entra | One Entra app by workload identity federation | Reader |
| AWS (ours) | A role by web identity | `ViewOnlyAccess` plus the Cloud Control reads, with an explicit deny on reads that return stored data (objects, secret values, parameters, log events, function code); the one exception is CloudTrail `LookupEvents`, lifted on 2026-12-04 for a bounded `cloudtrail_lookup` tool |
| GCP (ours) | A service account by workload identity federation | Read only |
| Cloudflare (ours) | One read-only API token | Answers are typed summaries, never a tunnel token, credentials or Access policies |
| Kubernetes | Its own service account, trusted by every cluster through the `wardens` issuer | Read only; Secrets kept out by RBAC and the server's denied resources |
| Zot, Jira (ours) | A read-only Zot account; a dedicated Jira service user | CI records and plans; issue search and get |

The AWS role used to be `ReadOnlyAccess` minus a deny list; the data-plane review on 2026-11-28 narrowed it to
`ViewOnlyAccess`, because a read-only policy still reads a lot of data. The Change Correlator's own AWS role is
narrower still: CloudTrail `LookupEvents` and nothing else, trusted only from its own service account.

**People's own acts from Slack** are the one place an agent doesn't act as itself. When someone types
`/wardens run` for an act, they sign in to GitHub through the console, the console binds the GitHub user to their
linked person (it reads the login with `GET /user`) and seals the user token with an OpenBao transit key that only
the GitHub guard may decrypt. The task carries only the ciphertext, so the token never sits in Temporal history in
clear. The guard opens it, checks that it's for the person the gateway names, for this run and not expired, adds
`Requested-By`, calls GitHub as them and revokes the token right after the call. GitHub's own
permissions decide, so a person without write access is refused by GitHub instead of borrowing the App's rights;
that refusal is the live test still to run. Since
`mcp-guard` 0.5.0 the requirement can depend on the arguments: terraform-drift's `actions_run_trigger` needs a
person's token when it dispatches a plan (the rescan), and runs under the App when it dispatches an approved apply.
This act runs on its own chat-act channel at level 1; plain chat stays level 0.

**People** sign in through Keycloak: an oauth2-proxy sidecar in front of the console passes the user's
email, which becomes the requester, and their groups, which become one of three console roles
([ADR-0038](/posts/projects/platform-wardens/architecture-decision-records/#adr-0038)): viewer (the
catalogue, incidents, runs), editor (also send, chat, memory and hold) and admin (also the kill
switches). A route the console's permission table doesn't name isn't served. The console answers 401
without a user and refuses a person requester other than the signed-in user. From outside the home
network, Cloudflare Access sits in front of Keycloak for the same groups.

**People in Slack** are platform principals only through an explicit link
([ADR-0041](/posts/projects/platform-wardens/architecture-decision-records/#adr-0041)): `/wardens link`
sends a single-use nonce to that person alone, they sign in to the console with Keycloak to confirm it,
and Slack tells them the link was made or renewed. Matching on the Slack profile's email was turned down.
Roles per cell are read from Keycloak each time they're used, a disabled or missing Keycloak account
revokes the link on the spot, and a daily job compares each cell channel's members with its Keycloak
groups. That link is what makes Slack buttons safe enough for level 2: the approver is the linked
Keycloak principal, never a name the request carries.

**Machines calling the console** (the nightly evals reading verdicts, agent CI asking for a registry
approval, the approvals sync reading decisions) send a GitHub Actions OIDC token minted for that call.
The console checks the issuer, its own audience per route, the exact workflow file on `main` and the
organisation's id; anything else is a 401, and an unconfigured route answers 503. No client secret is
stored in GitHub for any of them.

**Authorization** is the four guardrail points:

| Point | Checks |
|---|---|
| 1. Task submission | The capability is the agent's, the level is within its grant, the cost within its ceiling, the agent isn't quarantined |
| 2. Every tool call | The tool is declared, a model never calls an act tool, arguments are declared and within bounds; for MCP the same is checked again at LiteLLM and in `mcp-guard` |
| 3. Policy gates | The agent's own `policies/` in code; a model may tighten them, never loosen |
| 4. Action | In the action catalog, on a system the agent's domain owns, at most the action's manifest level, the task's ceiling and the framework's (L2 since [ADR-0047](/posts/projects/platform-wardens/architecture-decision-records/#adr-0047)); a level 2 action is handed to the approve-then-act workflow, and the act is refused (`approval_mismatch`) if the approval doesn't match what was asked |

## Secrets and key management
{: #secrets-and-key-management }

Secrets live only in OpenBao under `kv/wardens/*`; External Secrets turns them into the Secrets each pod
reads (LiteLLM keys, GitHub App keys, Slack webhook URLs, database passwords). Gitops holds
`ExternalSecret` objects only. GitHub installation tokens are minted by the worker and refreshed before
they expire. Each agent has two LiteLLM keys, one for models and an MCP-only one, so a leaked key can't
be used for the other.

The rules that matter more than the store:

- A secret or a sensitive attribute value never goes into a prompt, a report or a PR (in drift's
  `neverDoes`), or onto an approval card (masked as `(sensitive)`).
- Stack Author blocks a PR on a value that looks like a secret.
- Read and act tokens are separate: an agent's GitHub App token in read mode refuses writes, and act
  mode works only inside an act tool's activity.
- Each GitHub App does one job: drift's own App (which gained `actions: write` for dispatching a
  revert's apply), the MCP server's App, the bump App that opens framework bump PRs in the agent
  repositories, and an approvals-sync App with Actions write on `wardens-deploy` only. Their keys live in
  OpenBao.
- A person's delegated GitHub token is sealed by the console with an OpenBao transit key only the GitHub
  guard may decrypt, revoked after the act, and GitHub's eight-hour expiry is the backstop.
- A secret value never reaches anyone through an agent, neither the model nor a person
  ([ADR-0052](/posts/projects/platform-wardens/architecture-decision-records/#adr-0052)): agents report that a
  secret exists and where, and a person who needs the value reads it from the vault with their own rights.
- Registry approvals are signed with a key the console holds; `wardens-deploy` CI verifies every record
  against the entry's hash, so a record for a different entry fails.

Just-in-time write access, issued for one approved action and expiring with it, is still the target
design for L2. Drift's level 2 actions went live without it, on its App's standing permissions, because
they run only on development stacks under a waiver; it has to exist before any production action reaches
L2.

## Encryption requirements
{: #encryption-requirements }

Every ingress in the `wardens` cluster serves a Let's Encrypt certificate issued by cert-manager with a
DNS-01 challenge through Cloudflare; TLS ends at Traefik. From the internet, the GitHub webhook and the
public console name arrive through the Cloudflare tunnel, which carries its own TLS from Cloudflare's
edge to the host. Calls between clusters (LiteLLM in `ai`, telemetry to `mon`) are HTTPS.

Inside the cluster, hops are plaintext behind NetworkPolicies; every arrow's certificate, or the reason
it has none, is in the [system diagram](/posts/projects/platform-wardens/05-technical-architecture/#system-context-and-component-architecture).

> **TODO:** Temporal's frontend inside `wardens` runs without mTLS today. Is that accepted for the
> homelab, and does the Azure target need Temporal mTLS? The phase plan lists it as an open decision
> for the end of phase 0.
{: .prompt-warning }

## Network security
{: #network-security }

- **One namespace and NetworkPolicy per agent**, with egress only to what the agent needs (Temporal, the
  state store, LiteLLM, the OTLP collector, the APIs it reads).
- **One namespace per MCP server.** The server listens on the pod's loopback and requires the guard's upstream
  token, so only the guard in the same pod can call it; the guard's Ingress answers 401 without LiteLLM's token.
- **Nothing is exposed directly.** The console and Temporal UI are behind Keycloak on internal names;
  public access is through the Cloudflare tunnel behind Access.
- **Two exceptions, deliberately narrow:** the GitHub and Slack webhook paths bypass Access because
  neither GitHub nor Slack can sign in. The signature is the authentication, checked before the body is
  parsed; for GitHub a request over 1 MB is refused and only the fields a rule needs are read: the
  repository, the workflow path, the run and its conclusion and branch (a job's name is carried for people,
  never matched,
  [ADR-0050](/posts/projects/platform-wardens/architecture-decision-records/#adr-0050)), and Slack's signature is checked again at the ingress consumer from
  the forwarded raw body. Buttons carry opaque ids only.
- **The console's machine routes** skip the sign-in proxy's session check and nothing else: the console
  answers them before it reads any proxy header, so a browser's headers count for nothing there.
- **The alert webhook** takes a bearer token and reads only allowlisted labels, never annotations.

## Input validation and secure coding
{: #input-validation-and-secure-coding }

- **Contracts first.** Every record validates against a JSON Schema with `additionalProperties: false`;
  a field nobody declared is refused.
- **The model's output is validated** as a typed Pydantic model. In drift, the deterministic stages
  decide the recommendation kind; the model writes only the rationale and classification, and a failed
  validation falls back to "unknown".
- **Retrieved content is data.** Plans, commit messages and YAML values are quoted as untrusted, and the
  `synthetic-injection-*` eval scenarios check that an instruction hidden in them changes nothing.
- **Deterministic workflow code.** `workflow.py` has no I/O, clock, randomness or model calls, which
  keeps the security-relevant decisions replayable.
- **Unsafe inputs refused at the tool.** Drift's artifact download caps size at 50 MB and refuses unsafe
  zip paths; the web-search server refuses private URLs; our MCP servers cap every list and answer (the AWS
  server at 1,000 resources, the Cloudflare server at 100 items and five pages).

## Vulnerability and dependency management
{: #vulnerability-and-dependency-management }

Images go through the platform's reusable build: Gitleaks, Semgrep, Trivy, Checkov, Hadolint, an SBOM
and a Cosign signature, and Kyverno only admits images pinned by digest. Since the agents moved to their
own repositories, an agent image has one way in: the shared `agent-ci` workflow builds it from the
signed `wardens` wheel it verified, attests it, and Kyverno denies any `warden-*` image without that
attestation. The gates have bitten more than once: a CVE in `apt` needed a newer package, then the
Checkov gate needed an `apt-get upgrade` in the image, and Gitleaks flagged the published development
key of Azurite, the storage emulator behind the local Event Hubs stack. On 2026-12-04 the Trivy gate moved every
image, and the agent template, to a base with OpenSSL 3.5.10.

Python dependencies are pinned in `uv.lock` in every repository, CI runs `uv sync --frozen`, packages come
through the homelab's Nexus proxy rather than straight from PyPI, and uv takes only releases at least 14
days old (a rolling window, homelab ADR 0125). apt packages come through Nexus proxies too. A self-hosted Renovate
opens the update PRs with the homelab's shared rules, and every CI job has a timeout.

MCP servers are a supply chain of their own: only reviewed servers are used, each image is pinned by digest,
each tool definition is pinned by its SHA-256 when it's loaded and on every listing, and nothing is installed from a
public registry at runtime. A vendor server is preferred, but only if a grant's bounds can limit it: awslabs' AWS
API server, which runs any CLI string, failed that test, so the AWS server is ours. The reviewed list is a reviewed
file in wardens-deploy, and a change to a tool any agent is granted needs a signed console approval before
`wardens registry check` accepts it
([ADR-0058](/posts/projects/platform-wardens/architecture-decision-records/#adr-0058)).

## Privacy and data-protection requirements
{: #privacy-and-data-protection-requirements }

Each manifest declares the most sensitive data the agent may touch, how it's handled, and whether it
may reach a model. Redaction runs twice: before the model (statement text reduced to its shape,
literals removed, secrets always) and before telemetry, where prompts and responses are logged only at
debug level and redacted. Run records hold references to inputs rather than copies, and redacted
parameters for actions. Run records are kept 180 days, or 30 for confidential data.

On the homelab, the agents read infrastructure metadata (Azure resources, plans, CI logs, cluster
state), not personal data, and the models are local.

That stops being enough once agents read logs and databases, so the owner settled the data plane on 2026-11-28
([ADR-0052](/posts/projects/platform-wardens/architecture-decision-records/#adr-0052)). It's decided, not built;
the data-plane phase has six steps still to do:

- Six data classes (`public`, `internal`, `confidential`, `pii`, `secret`, `phi`), and every reviewed MCP tool
  declares its plane (control or data) and the worst class it can return. A grant pattern matches only
  control-plane tools within `internal`; anything else is granted by exact name, and two new risk rules
  (`mcp_data_plane_added`, `mcp_class_raised`) need a console approval.
- PHI goes only to a person who is in an Entra ID security group, checked live in Microsoft Graph at each read by
  `mcp-guard`, through its own app with only the two Graph permissions that check needs. When Graph can't answer, the
  read is refused.
- The person reaches the guard in a short run-context token the router signs at task start; it never carries
  groups. Handoffs keep the original requester, and the ceiling is the lowest of everyone's entitlement.
- Cedar inside `mcp-guard` is the policy decision point, deny by default, with CI proving no `permit` covers PHI
  without the group condition.
- PHI reaches only models marked approved for it (none is, today), runs with no person don't read it, and it's kept
  by reference with a seven-day expiry, never in memory.

No system holds PHI today, and an untagged data-plane resource is treated as PHI.

## Audit logging
{: #audit-logging }

Three records, linked by the correlation id, each with a job:

| Record | Job | Mutability |
|---|---|---|
| Audit log | Who did what, when, under whose authority | Append-only, hash-chained |
| Run record | A readable account of one run: evidence, decisions, cost | Written once |
| Traces | Debugging and performance | Sampled, retention-limited |

Audit events cover task submitted, rejected and state changes, handoff decisions, every act-tool call
with redacted parameters, every refused tool call, approvals, actions, level changes, quarantine and the
kill switch. Approvals have their own events: a press, a refused press (an unlinked user, someone outside
the approver group), a self-approval, and a chat link that's revoked. An action doesn't run unless its
pre-action audit event is persisted. A person's own act from Slack adds its own `chat.act` events, and the
GitHub change itself carries the agent, the run and the person in its trailers. On the homelab the
audit log is an insert-only table in `wardens-state-db`, and the chain's daily head is kept in `mon`
so a rewrite would show.

Temporal's workflow history is replay, not audit: it can be pruned and it isn't meant for people.

## Security testing and incident response
{: #security-testing-and-incident-response }

**Testing.** Every denial test has an allowed twin, names the exact denial, and must fail when the
control is removed ([ADR-0024](/posts/projects/platform-wardens/architecture-decision-records/#adr-0024)):
a test that passes with the guardrail deleted proves nothing. Drift's level 2 path has its own: unit
tests for every act-time re-check (the PR's head moved, `main` or the file changed, the plan changed, the
kill switch on), eval cases where the same drift on a production stack asks for nothing, and live checks
where a production-environment stack started no approval. The target plan requires a red-team exercise
before the first L2 action and a security review before any L3; drift's L2 went live under the owner's
waiver without one.

**Response.** An agent misbehaving is contained in three ways, fastest first: the kill switch (fails
closed, within 60 seconds, engaged by an operator from the console), quarantine in the registry (the
agent stops being routable), and identity revocation. A guardrail denial at the tool point is a P1
alert in Slack with its runbook.

> **TODO:** Who runs the red-team exercise, in what format, and is it a condition for extending drift's
> waiver (it ends 2026-12-20) or for any production L2 action? The repo lists it as open.
{: .prompt-warning }

## Checklist
{: #checklist }

- [ ] Every agent's threat model is filled in row by row and signed by its reviewer
- [ ] Every agent has its own service account, Entra app or GitHub App, and NetworkPolicy
- [ ] No secret is in gitops; every one comes from OpenBao
- [ ] The injection scenarios are in every agent's eval set that reads untrusted text
- [ ] Every guardrail test has its allowed twin
- [ ] The kill switch has been engaged from the console and stopped a run within 60 seconds
- [ ] The Temporal mTLS decision is recorded
- [ ] The red-team exercise is planned before drift's waiver is extended or any production action reaches L2
- [ ] Just-in-time write access exists before a production L2 action
- [ ] Every Slack approver is linked, in the action's group, and shows up in the daily membership check
- [ ] Every MCP server's identity is narrowed to its plane (GCP, Entra and per-call GitHub tokens are next after AWS)
- [ ] The PHI entitlement check is live in `mcp-guard` before any PHI source becomes a target
- [ ] The person-token act is tested live with an allowed and a refused person

{% include project-nav.html %}
