---
layout: post
title: "Personal Assistant: Security and Privacy"
date: 2026-12-11 00:06:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, Security, Privacy]
description: "How Personal Assistant keeps families apart and values hidden: forced row-level security, server-side masking, AES-SIV field tokens, passkey reveal and leak tests."
project: personal-assistant
project_step: 6
image:
  path: /assets/img/projects/personal-assistant/06-security-and-privacy.webp
  alt: "Personal Assistant: Security and Privacy - Projects hero image"
---

Personal Assistant holds a family's money, job search, calendars and a child's progress, so security here isn't a
layer on top. It's the shape of the system: the database refuses rows the person can't see, the server masks every
value before it leaves, the model is never shown a hidden value, and one value at a time comes back only after a
passkey. Everything below is tested over an invented family, and nothing real has been loaded yet.

<!-- more -->

{% include project-nav.html %}

## Threat modeling
{: #threat-modeling }

The threats I designed against, and where each is stopped:

| Threat | Stopped by |
|---|---|
| A member reads another family's records | Forced row-level security in Postgres; tested as every member of two families |
| A member reads another member's private records | The same rule: owner, child-of-adult, workspace, or named members only |
| The model is talked into reading someone else's data | No tool takes a user, a workspace or SQL; the user comes from the verified token |
| A shoulder-surfer or screen recording sees values | Masked by default on the server; reveal needs a passkey step-up and hides after 30 s |
| A record's text carries instructions ("ignore previous …") | Record text is marked untrusted and wrapped with a per-question nonce; read-only tools; no rendered links (task 052 continues it) |
| A source app writes into another workspace | Every record must name the source's workspace, member and app, or the whole page is rejected |
| Personal data leaks through telemetry | Logs and audit events hold counts, codes and names of things, never a value |
| A stolen machine | **Open:** backups and the PC's disk aren't encrypted yet (task 059) |
| The homelab's operator | **Accepted for now:** the operator can read the database; recorded as a risk |

## Authentication and authorization
{: #authentication-and-authorization }

**Authentication:** Keycloak, in a realm of its own for hub users (ADR 0011), with Google sign-in and invite-only
registration. flashy is public and Keycloak is its only gate (ADR 0007). Every API route except the health checks
needs a bearer access token checked for issuer, audience and signature; there are no cookies, so there's no CSRF
surface, and CORS is closed unless origins are configured.

**Authorization** lives in the database, not the API. The application role sets the token's user for one
transaction, and every policy compares rows with it. The API has no rule of its own: what row-level security hides
becomes a 404, and what a policy or trigger refuses becomes a 403 or 409 with a fixed sentence.

**Reveal** needs more than a session: the token's `acr` must be at or above the configured level and its
`auth_time` within the window (5 minutes by default).

> **Update 2027-01-01:** a person may now choose a reveal window of up to 1 hour, and I chose 1 hour for myself.
> Five minutes meant a passkey prompt every few minutes on my own phone. The hub's cap and Keycloak's memory of a
> passkey check (the level-2 max age) both went to one hour, so one passkey check covers an hour of reveals. The
> cost: anyone holding my unlocked phone can reveal values for up to an hour without being asked. Everyone else
> still gets the 5-minute default, revealed values still hide again after 30 seconds, and every reveal is still
> audited. The amendment is in ADR 0003.
{: .prompt-info }

{% include flow-anim.html id="projects/personal-assistant/reveal-step-up" %}

The Keycloak realm (Google sign-in, the passkey step-up flow, the audience mapper) is live: level 1 is the Google
sign-in, level 2 asks for the passkey.

## Secrets and key management
{: #secrets-and-key-management }

Secrets live only in OpenBao and reach the pods through External Secrets; each process gets its own Secret, so a
pod holds only its own database role.

| Secret | Used by |
|---|---|
| Database passwords (owner, app, collector) | The migration Job, the API, the collector: one each |
| The redaction key (at least 32 random bytes) | The API: field tokens and pseudonyms |
| The model gateway key | The API (the assistant), limited to local models |
| One property per source token | The collector, added per source when that source goes live |

The collector's sources file holds **names of environment variables**, never values; a token in the file is
refused. Users' Google and WhatsApp tokens will also go to OpenBao, never to personal-db (task 053).

## Encryption requirements
{: #encryption-requirements }

- **In transit:** HTTPS from the phone to Cloudflare, the tunnel to the homelab, HTTPS to the apps behind Access.
- **Field tokens:** AES-256-SIV with a key from the secret store; a token names one field of one record for one user
  in one sign-in session for 15 minutes, and holds no value. Pseudonyms are a keyed hash, different per session.
- **At rest: not yet.** The homelab PC's disk isn't encrypted and the backups to the Spark won't be at first. Task
  059 is the owner's decision between per-family keys in OpenBao (deleting a key forgets a family), full-disk
  encryption, both, or neither, and it must be accepted **before the first outside family is invited**.

## Network security
{: #network-security }

The hub's namespace starts from deny. Only the hub's three processes reach personal-db; only the hub and the RAG
services reach the `personal` Qdrant; nothing from the agents' cluster reaches either. The public hostname is a
Cloudflare tunnel with Access in front, using a service token held by flashy's server-side functions (task 027,
[ADR 0015](/posts/projects/personal-assistant/architecture-decision-records/#adr-0015): one token, production only,
only the `/v1` routes), so no port is open on the home network. The collector never follows a redirect, so neither its token nor an
Access header can reach another host. The full path is drawn in
[Infrastructure and Environments](/posts/projects/personal-assistant/11-infrastructure-and-environments/#networking-and-dns).

## Input validation and secure coding
{: #input-validation-and-secure-coding }

- Every export page goes through the contract's validator; an error rejects the whole page.
- Every tool argument is typed and bounded (a longest window, a most rows); an argument a tool doesn't have, such as
  `user_id`, is refused and fed back to the model.
- Every SQL statement is fixed with bound parameters, including the user setting.
- The API caps request bodies at 64 KiB, sends `Cache-Control: no-store` and security headers on every response.
- The front end draws answer text as plain text, never HTML or markdown.
- A hidden value used as a filter is matched **by equality on the server**, never "contains", so a placeholder can't
  be used to guess a value by prefix.

## Vulnerability and dependency management
{: #vulnerability-and-dependency-management }

Packages come through the homelab's Nexus proxy, locked in `uv.lock`, and `uv lock` takes only releases at least 14
days old, so a freshly published malicious version doesn't land the day it appears. CI installs offline from a
cache built once per run, and a new dependency must ship a wheel. gitleaks scans the branch's history on every pull
request.

> **TODO:** No image scan yet: the image job (task 012) is on hold with the deployment. Which scanner and which
> severity threshold should block the image (the platform's other images use the shared build workflow)?
{: .prompt-warning }

## Privacy and data-protection requirements
{: #privacy-and-data-protection-requirements }

Privacy is by design, not by policy alone:

- **Masked by default** (ADR 0003): `identity`, `financial`, `health`, `content` and unclassified fields are
  hidden; `public` is shown. A user may show some classes; an unclassified field stays hidden until revealed.
- **The model sees masked results**: it reasons over pseudonyms and placeholders, and computations over hidden
  values are the tools' job. A comparison of hidden totals comes back as a rank and an "unusual" flag, never a
  figure.
- **Local models only**, and only the demo family's invented data has ever been sent to a model.
- **Consent per purpose**, a child's consent given by an adult, **forget** and **export** for every person, and
  retention per app.
- **Personal data is isolated from the platform** (ADR 0011): its own realm, Qdrant and databases.

## Audit logging
{: #audit-logging }

`hub.audit_events` is append-only: nobody updates or deletes. Every tool call, every question, every sync, every
reveal and every state-changing API call writes one event with the actor, the action, the target and a scope.
Reveal events record who, which record and field, and the class, **never the value**. A sync's event has the
collector as its actor and user scope, so not even the workspace's owner reads another member's counts. Log lines
carry the route template, status, duration and user id: never a path, a query, a question, an answer or a token.

## Security testing and incident response
{: #security-testing-and-incident-response }

Three leak tests run in CI's database job, over the demo family and its list of sensitive values:

| Test | What it does |
|---|---|
| Tools | Calls every tool as each member and fails if any sensitive value is in a result; then reveals every token and compares with the real values |
| Assistant | Asks seventeen questions through the assistant with a scripted model that repeats everything it's shown, and searches every event |
| API | Calls every route as each member and searches every body, header, error and stream event |
| End to end | Seeds the demo workspace the way a deployment does, starts the API and the MCP server as real processes from their configuration, runs the API sweep and every tool call against them, then searches both services' logs too |

In the masked golden runs no sensitive value was in any answer before the reveal: the model never holds one. The
end-to-end check also proves it can fail: a planted leak (a class shown in the settings, masking switched off in
the MCP server or the assistant, a value in a log line) is found every time. A Playwright walk of the screens
themselves is still to come.

> **TODO:** There's no incident response procedure for personal data yet (who is told, how fast, under DPDP's
> breach notification). It belongs in the data-handling policy (task 003).
{: .prompt-warning }

## Checklist
{: #checklist }

- [x] Row-level security is forced on every table, for every role, and tested across two families
- [x] Masking happens on the server, and the model never sees a hidden value
- [x] Reveal is audited without the value and needs a step-up
- [x] Leak tests over tools, the assistant and the API run in CI
- [x] The Keycloak realm with passkey step-up is configured
- [ ] Encryption at rest is decided (task 059) before outside families
- [ ] The image is scanned in CI
- [ ] The untrusted-content guard is complete and tested with an injection set (task 052)
- [ ] The breach-notification procedure is written

{% include project-nav.html %}
