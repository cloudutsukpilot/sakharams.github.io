---
layout: post
title: "Personal Assistant: Technical Architecture"
date: 2026-12-11 00:05:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, Architecture, Design]
description: "Personal Assistant's architecture: a record contract, a collector, Postgres with forced row-level security, a property graph, read-only MCP tools and a local-model assistant."
project: personal-assistant
project_step: 5
mermaid: true
image:
  path: /assets/img/projects/personal-assistant/05-technical-architecture.webp
  alt: "Personal Assistant: Technical Architecture - Projects hero image"
---

The one architectural idea in Personal Assistant that everything else follows from is this: **exact questions are
SQL questions**. "How much did I spend on food in October" needs a sum, not a paragraph that looks similar, so the
hub keeps a structured store and answers through fixed queries, and only text (notes, mail, chats, meeting notes)
goes to vector search. The model never computes and never chooses whose data it reads; it picks tools, and the
database decides what those tools may return.

<!-- more -->

{% include project-nav.html %}

## System context and component architecture
{: #system-context-and-component-architecture }

Two paths, two roles. The collector writes; everything that serves a person reads, as that person.

{% include flow-anim.html id="projects/personal-assistant/system-architecture" %}

| Component | What it is | State (2026-12-11) |
|---|---|---|
| Record contract v1 | JSON Schemas, examples and a strict validator every app's export is checked against | Built |
| Source apps' exports | `GET /export` in expense-tracker, taskboard, job-hunter and the learning app | Merged, each off until its secrets exist |
| Collector | Pulls each source by cursor, validates, upserts, applies tombstones, feeds the graph | Built; its CronJobs run since 2026-12-12 |
| personal-db | Postgres 17, schema `hub`, forced row-level security, views per domain | Built (migrations), deployed 2026-12-12 |
| Knowledge graph | A property graph in the same database (migration 0008) | Built from structured records |
| personal-data MCP server | Read-only tools over the views and the graph, masked results | Built; no pod of its own yet (the API calls it in process) |
| Assistant | Tool loop on local models with citations and a grounding check | Built |
| Hub API | FastAPI `/v1`: ask, reveal, timeline, records, entities, workspaces, consents, forget, export | Built, deployed 2026-12-12 (sign-in check end to end left) |
| Front end | flashy's Ask, Timeline, Family and entity screens | Built behind a flag that is off |
| Text search | The shared RAG engine's `personal` space | Engine live for `ops`; `personal` comes with the hub |

The text engine is shared with the platform and has its own playbook,
<a href="/tags/rag-platform/" data-proofer-ignore>RAG Platform</a>. This project only uses its `personal` space.

## Technology and framework selection
{: #technology-and-framework-selection }

| Choice | Why | Decision |
|---|---|---|
| Python 3.12, FastAPI, uv | The same stack as the platform's other services and the RAG engine; one image for every process | ADR 0005 |
| FastMCP (the `mcp` package) | The assistant's tools are an MCP server, so the same tools can later be granted through the platform's MCP guard | ADR 0005 |
| Postgres 17 for records **and** the graph | One store, one row-level security rule for rows and links; no second database to keep consistent | ADR 0002 |
| Its own Postgres and Qdrant instance | Personal data never shares a server with platform data | ADR 0011 |
| Local models through the homelab gateway | Personal data never leaves the homelab for inference | ADR 0001 |
| AES-SIV field tokens | Deterministic, authenticated, opaque tokens that hold no value | ADR 0003 |
| flashy (React, Vite) as the front end | An installed phone app I already use daily | ADR 0004 |

The default chat model on the golden runs is `qwen3.6-35b-a3b`. `gemma-4-26b-a4b` was tried on the same code: faster
(5.3 s against 9.2 s median per question) but 35 of 46 against 44 of 46, because it left out figures the tools gave
it. Nine more right answers were worth four seconds.

## API and integration architecture
{: #api-and-integration-architecture }

There are three interfaces, each with one job:

1. **The export contract** (apps → hub): `GET /export?since=<cursor>&limit=<n>` returns `contract_version`,
   `records` in ascending `(updated_at, entity, id)` order (at most 1000), `next_cursor` and `has_more`. Deletions
   are tombstones the app keeps for at least 90 days.
2. **The MCP tools** (assistant → data): read-only, typed, bounded arguments; no tool takes a user, a workspace or
   SQL. Graph tools include `entity_profile`, `neighbors`, `entity_timeline`, `mentioned_with` and `path_between`.
3. **The hub API** (front end → hub): `/v1` routes behind one verified bearer token. `POST /v1/ask` streams
   server-sent events (`started`, `tool_call_started`, `tool_call_finished`, `answer_delta`, `final`); the
   timeline takes `sources`, `owner`, `workspace_id`, `shared` and a cursor; a record comes back with the graph's
   `entities` it names, so the entity page opens from any record.

"Sync now" is deliberately not an API call into the collector: it's a row in `hub.sync_requests` that the
collector's own process runs. Two processes, two database roles, and a request that survives a restart of either.

## Data architecture and data models
{: #data-architecture-and-data-models }

The core tables, simplified. Every record and every graph row carries its workspace, its owner and its visibility,
and the same `hub.can_read` rule applies to all of them.

```mermaid
erDiagram
    WORKSPACES ||--o{ MEMBERS : has
    USERS ||--o{ MEMBERS : "is"
    WORKSPACES ||--o{ RECORDS : holds
    USERS ||--o{ RECORDS : owns
    RECORDS ||--o{ MENTIONS : names
    ENTITIES ||--o{ MENTIONS : "is named by"
    RECORDS ||--o{ EDGES : asserts
    ENTITIES ||--o{ EDGES : links
    RECORDS ||--o{ ENTITY_ALIASES : gives
    USERS ||--o{ CONSENTS : gives
    RECORDS {
        text workspace_id
        text source
        text entity
        text id
        text owner_user_id
        text visibility
        jsonb data
        jsonb privacy
        jsonb refs
    }
    ENTITIES {
        bigint id
        text key_hash
    }
    EDGES {
        text relation
        text extracted_by
        real confidence
    }
```

Money is always `<name>_minor` (whole paise) plus an ISO 4217 currency; floats lose money. A record's `privacy` map
gives every field a class (`identity`, `financial`, `health`, `content`, `public`); a field without one is masked.
Views per domain (`hub.finance`, `hub.jobs`, `hub.tasks`, `hub.meetings`, `hub.calendar`) are `security_invoker`, so
the reader's row-level security applies. More in [Data and Integration](/posts/projects/personal-assistant/07-data-and-integration/#database-schema-and-migrations).

## Identity and access architecture
{: #identity-and-access-architecture }

- **People** sign in with Keycloak (a realm of its own for hub users, with Google sign-in and invites; ADR 0011).
  flashy is a public client using the authorization code flow with PKCE, with tokens in memory only.
- **The hub user is the token's `sub`.** Nothing in a request can name another user, workspace or role.
- **The database decides.** The application sets the user for one transaction
  (`set_config('app.user_id', $1, true)`), and every policy compares rows with it. The setting ends with the
  transaction, so a pooled connection never carries a user into the next request.
- **Three database roles:** the schema owner (migrations only, and even it reads no record), `personal_hub_app`
  (the API and the tools, always as one user, never writes a record) and `personal_hub_collector` (writes records
  and cursors, knows nothing about users or invites). Neither runtime role can switch row-level security off.
- **Reveal needs a step-up:** a passkey sign-in within a window, checked from the token's `acr` and `auth_time`.

## Hosting and deployment model
{: #hosting-and-deployment-model }

The hub runs on the homelab's `ai` cluster, next to the model gateway and Qdrant, in a namespace of its own. The
deployment repo holds two apps:

| App | Contents |
|---|---|
| `personal-db` | Its own Postgres 17, one pod, data in a host folder of its own, login roles for the owner, the API and the collector |
| `personal-hub` | One image: the hub API, the collector's CronJobs (`sync` every 6 hours, `run-requests` every 2 minutes), the migration Job as a sync hook |

Argo CD in the `platform` cluster will sync them. **It doesn't yet:** the owner decided on 2026-12-09 not to hand-wire
an Argo CD application and to wait for the platform-as-code tooling for project repos (its tasks 088 and 089).
Until then the manifests are merged and not synced, and the image digest is a placeholder of 64 zeros that the
deployment repo's own check refuses to deploy.

## Scalability and performance strategy
{: #scalability-and-performance-strategy }

The real limit is one GPU host for every model, so the assistant is bounded per question (at most six model calls,
time budgets, a cap on tool result size) and per user (a rate limit and a small queue, in process for now).

The graph was measured before it was trusted: a benchmark fills Postgres with 250,000 records, 50,000 entities and
about 1,000,000 links and walks it as an ordinary member under row-level security. On 2026-12-10 a 2-hop
`neighbors` call took 37.7 ms at p50 and 83 ms at p95, under the 200 ms target. Getting there needed three changes:

- The visibility rule as a **set comparison** evaluated once per statement, instead of a function per row (the
  first version hit the statement timeout).
- **No keys or names during the walk**, only for the rows returned.
- A **loose index scan** with bounds per entity, relation and direction (2 hops went from p95 710 ms to 83 ms).

> **TODO:** How many concurrent users can one GPU host serve with acceptable answer times? Task 056 measures it
> before any family is invited; there's no number yet.
{: .prompt-warning }

## Resilience and disaster recovery
{: #resilience-and-disaster-recovery }

Resilience is mostly about not losing what can't be re-collected. Records can be pulled again from the apps, but
manual entries, lab reports and graph corrections can't. The plan (task 058, owner's decision 2026-12-09):

- A nightly `pg_dump` of personal-db copied to the DGX Spark (a second machine in the homelab), 14 copies kept.
- personal-db **excluded** from the Velero backups that go to Azure: personal data backups stay on the homelab
  (ADR 0008).
- A restore test from last night's backup.
- **Not encrypted for now**; encryption is decided with task 059 before outside families join.

The collector is built to recover on its own: a failed page leaves the cursor at the last good page, a failed sink
keeps its keys in the outbox, and a repeat run writes nothing.

> **TODO:** What RPO and RTO does the family accept? A nightly dump means up to a day of manual entries could be
> lost; nobody has said whether that's fine.
{: .prompt-warning }

## Architectural decision records
{: #architectural-decision-records }

Every decision is an ADR in the project's repo, synced here. The full text of each is in the
[ADR post](/posts/projects/personal-assistant/architecture-decision-records/).

{% include project-adr-log.html project="personal-assistant" %}

## Checklist
{: #checklist }

- [x] The system context diagram shows both paths and both roles
- [x] Every component has a state, and "built" never means "deployed"
- [x] The data model carries workspace, owner and visibility on every row
- [x] The graph's performance target is measured and met
- [x] Every decision is an ADR, synced to this playbook
- [ ] The hub is deployed on the `ai` cluster
- [ ] Users per GPU is measured
- [ ] RPO and RTO are agreed, and the backup is encrypted or the risk accepted in writing

{% include project-nav.html %}
