---
layout: post
title: "RAG Platform: Security and Privacy"
date: 2026-12-11 00:06:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, Security, Privacy]
description: "How the RAG engine keeps a family's records away from the platform: separate stores, keys and realms, a server-built filter, and nothing personal in logs, caches or traces."
project: rag-platform
project_step: 6
image:
  path: /assets/img/projects/rag-platform/06-security-and-privacy.webp
  alt: "RAG Platform: Security and Privacy - Projects hero image"
---

Security for this engine is mostly one question asked many ways: what would it take for text from the `personal`
space to show up somewhere on the platform side? A wardens agent's tool, a cache entry, a span in Phoenix, a log
line, a query from the portal. Each of those has its own wall, and the design assumes any single wall can fail.

<!-- more -->

{% include project-nav.html %}

## Threat modeling
{: #threat-modeling }

| Threat | Where | Control |
|---|---|---|
| An agent reads personal data | `mcp-rag`, a wardens grant | No grant names `personal`; no network path from `wardens` to its Qdrant; platform tokens are nobody there |
| A user reads another family's records | `rag-api` `personal` | Server-built filter from the token's subject and the hub's scope, checked again per result |
| A request widens its own filter | `POST /query` | The request can't pass a filter; unknown scope fields are refused, not ignored |
| Personal text leaks through telemetry | logs, spans, metrics, cache | No body or question is logged; no spans, cache or debug output for `personal` |
| Word statistics leak across workspaces | the sparse index | `personal` gets no sparse vectors, since Qdrant counts IDF over the whole collection ([L004](/posts/projects/rag-platform/lessons-learned/#lesson-l004)) |
| Prompt injection in indexed text | the answer | The prompt says passages are reference text, not instructions; agents treat passages as untrusted |
| A stolen hub service credential | `rag-api` `personal` | Also needs a live user token, and then reaches only that user's reach in one workspace |
| A leaked gateway key | LiteLLM | Each key is limited to its service's models; `configure.sh --rotate` replaces both |
| Someone signs in to the console who shouldn't (spoofing) | `rag-console` sign-in | Keycloak's gate admits only the console's groups; the code flow uses PKCE, a one-time `state` and a `nonce`, and the ID token's issuer, audience and expiry are checked on the server |
| A stolen browser session becomes a token (information disclosure) | the console's cookie | The cookie is a random session id, HttpOnly, Secure, SameSite=Lax; tokens are dropped after sign-in and the service token never leaves the server |
| Another site makes the console act (tampering) | `POST /api/*` | Every POST needs the session's CSRF token in a header, on top of SameSite |
| A passage carries script (tampering) | the console's page | Engine data is written as text, never HTML; links only for http(s); a strict CSP with no inline script |
| A viewer re-indexes (elevation of privilege) | "Re-index now" | Only the admin and editor groups get `rag-reindex`; the console's service account can re-index, so the console checks the person's role before every call |
| The console shows personal data | the overview | Of `personal` it keeps a status and a count, cut down to those two fields whatever rag-ingest answers; no console route takes a space |

## Authentication and authorization
{: #authentication-and-authorization }

{% include flow-anim.html id="projects/rag-platform/personal-space-auth" %}

Both services verify Keycloak access tokens themselves: RS256 by JWKS, `aud` naming the service, `exp`, `iat`,
`iss`, `sub`, and the role in the realm roles or the service's client roles. The `ops` callers are service-account
clients made by a re-runnable script: no redirect URI, no browser flow, 5-minute tokens, one audience mapper,
`fullScopeAllowed` off, so the token carries its one role and nothing else.

For `personal`, three things travel together: the hub's service token, the user's own access token (verified by
`rag-api`: hub realm, the hub API's audience, a `sub` that is a user, not a service account), and the scope the hub
computed under row-level security. The filter is:

```text
workspace_id = scope.workspace_id
AND ( owner_user_id IN {sub} ∪ full_access_owner_ids
   OR ( visibility = workspace AND owner_user_id NOT IN restricted_owner_ids )
   OR ( visibility = members AND sub IN visible_to AND owner_user_id NOT IN restricted_owner_ids ) )
```

Every returned point is checked against the same rule in Python, and a dropped point is counted in
`rag_api_personal_passages_dropped_total`, which must stay 0.

## Secrets and key management
{: #secrets-and-key-management }

Secrets live only in OpenBao and reach the pods through External Secrets: the Qdrant API key, each service's LiteLLM
key, the Redis password, and the callers' client secrets next to the other Keycloak secrets. Nothing is in Git.

The gateway keys are made by `configure.sh`, which earned its rules the hard way
([L002](/posts/projects/rag-platform/lessons-learned/#lesson-l002)): it reads OpenBao before changing anything,
stops on any answer other than "found" or "not there", never prints a key, and has `--check`, `--rotate` and
`--models`. `--models` widened the `rag-api` key to the reranker without changing the key itself, so no Secret or
restart was needed.

```bash
host/rag/configure.sh && host/rag/configure.sh --check
```

## Encryption requirements
{: #encryption-requirements }

In transit: callers reach the services over HTTPS through Traefik with cert-manager certificates; `rag-api` calls
LiteLLM over HTTPS; LiteLLM reaches the Spark's models through their own ingress. Inside the `ai` cluster, calls to
Qdrant (6333) and Redis (6379) are plain, limited by network policies to the `rag` namespace.

At rest: Qdrant and Redis sit on local volumes of the homelab PC without application-level encryption.

> **TODO:** Is disk encryption on for the homelab PC's data volumes? For the `personal` Qdrant this should be a
> requirement, not a nice-to-have, before the space is switched on.
{: .prompt-warning }

## Network security
{: #network-security }

- The endpoints are tailnet only, never public.
- Qdrant and Redis admit only the `rag` namespace (and the monitoring pack).
- `rag-api`'s own network policy admits Traefik and the monitoring pack.
- The `personal` Qdrant gets its own network policy, and nothing in the `wardens` cluster has a path to it.
- The Qdrant dashboard sits behind Keycloak with oauth2-proxy, admins only (a realm gate, then the proxy's group
  check), and the proxy adds the API key to each signed-in request and drops any key the browser sends (task 110),
  so nobody handles the key to open it. Callers that bring their own key, and the health probes, still reach Qdrant
  directly, and Qdrant still checks the key.

## Input validation and secure coding
{: #input-validation-and-secure-coding }

Pydantic models reject unknown fields. A `personal` scope must name all four fields, empty lists included, so a
caller can't forget one; a field `rag-api` doesn't know is a 403, because it could be an attempt to widen the
search. Owner lists are capped at 64 ids and must be identifiers. `ops` refuses `scope` and `entities`; `personal`
refuses any retrieval mode but `dense` and refuses `debug` with a 400 before anything is searched. Error responses
name the field and the rule, never the value.

## Vulnerability and dependency management
{: #vulnerability-and-dependency-management }

Images build from pinned base images (`python:3.12-slim` and `uv`, both by digest) with an `apt-get upgrade` step
whose date is bumped whenever the image gate's Trivy scan finds a fixed HIGH or CRITICAL. The shared build
workflow runs SAST and dependency scans on the service's own path. Renovate opens updates. Packages come through the
homelab's Nexus proxy only, from `uv.lock`.

## Privacy and data-protection requirements
{: #privacy-and-data-protection-requirements }

For `personal`, by construction:

- Local models only; the gateway keys have message logging off.
- No answer written by a model: passages only, so the hub's assistant can mask before it writes.
- No cache, no sparse vector, no span, no debug output, no request body or record key in a log line.
- uvicorn's access log off; httpx's request log at warning.
- Deletes and purges (by person or workspace) are idempotent API calls; a 503 means "send them again".

Tests read the logs, Redis and the span exporter to prove it: a `personal` query, answered or refused, with the
cache and tracer configured, leaves nothing behind.

## Audit logging
{: #audit-logging }

Each `ops` query logs one line: space, client id, retrieval mode, passage count, whether an answer was asked for,
and the cache result. No question text. Re-index runs log their source, commit and counts. For `personal`, the log
says that a query happened and its outcome, nothing about what was asked.

> **TODO:** Where do these logs land and for how long (Loki's retention for the `rag` namespace)? An audit trail
> for `personal` access needs a retention the hub's privacy policy agrees with.
{: .prompt-warning }

## Security testing and incident response
{: #security-testing-and-incident-response }

The two-space rules are tests, not intentions: a `personal` query without a workspace is refused; a token of one
realm is refused by the other; the scope can't speak for another user; a `personal` query leaves nothing in Redis,
logs or spans even when `ops` traffic runs beside it. `smoke.sh` checks the live callers: right token 200, wrong
audience 401, no token 401.

If a leak were suspected, the first moves are cheap: rotate both gateway keys (`configure.sh --rotate`), disable the
caller's client in Keycloak, and, for `personal`, purge and replay from the hub's outbox, because the engine is never
the source of truth.

## Checklist
{: #checklist }

- [x] Threats listed with a control each
- [x] Two realms, two Qdrants, separate keys
- [x] Filter built by the server and checked twice
- [x] No personal text in logs, cache or spans, proven by tests
- [ ] Disk encryption confirmed for the `personal` store
- [ ] Log retention agreed for audit
- [x] Threat model of the console
- [ ] Qdrant dashboard behind Keycloak (task 110)

{% include project-nav.html %}
