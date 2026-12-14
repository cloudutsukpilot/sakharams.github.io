---
layout: post
title: "Personal Assistant: Architecture Decision Records"
date: 2026-12-09 00:30:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, Architecture, ADR]
description: "Every architecture decision behind Personal Assistant, with its context, the options considered and the consequences."
project: personal-assistant
project_adrs: true
image:
  path: /assets/img/projects/personal-assistant/architecture-decision-records.webp
  alt: "Personal Assistant: Architecture Decision Records - Projects hero image"
---

Every significant decision in Personal Assistant is written down as an architecture decision record (ADR): what
forced the decision, what was decided, which options lost and why, and what it costs. This post is the
full log, generated from the project's repo (`personal-hub/docs/adr`), so it always matches what the project works to.

<!-- more -->

{% include project-nav.html %}

## How to read this log
{: #how-to-read-this-log }

- **Proposed** decisions are still waiting on evidence, such as a spike or a baseline; **accepted** ones
  are what the platform is built to. A changed decision never edits an accepted ADR: a new ADR replaces
  it and the old one is marked **superseded**, with a link forward, so the history stays.
- Each ADR names the repos it affects. The summary table is in the
  [Technical Architecture](/posts/projects/personal-assistant/05-technical-architecture/#architectural-decision-records) post.

<!-- adr:begin -->
{% raw %}

## ADR-0001: A multi-tenant personal hub on the homelab with local models only
{: #adr-0001 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-09 · `personal-hub`, `homelab-services`, `flashy`</span>

#### Context

The owner wants an assistant that answers questions about their own life (finances, job search, tasks, calendars,
mail, chats, health, plans, a child's learning, work) from the apps they use, for themselves, their family and
other families. The platform plans a RAG engine (homelab roadmap phase 5, `rag-ingest` and `rag-api`, not built)
that platform-wardens will also consume for runbooks and RCAs. The data is financial, health, children's and
private correspondence.

#### Decision

- A new repo, personal-hub (with apps-personal-hub for its Argo CD apps), owns the collector, the personal store,
  the knowledge graph, the hub API, masking and the assistant's tools.
- It uses the platform's one RAG engine, in a `personal` space of its own (own collection, key, network policy and
  MCP grant), never granted to a wardens agent. The platform decision is recorded in homelab-gitops.
- It is multi-tenant: workspaces (a family or one person), members with roles, `workspace_id`, `owner_user_id` and
  `visibility` on every record, enforced by Postgres row-level security and mandatory Qdrant filters set from the
  user's token. Identity is Keycloak with Google sign-in, invite-only.
- Personal data is processed by local models only (vLLM on the homelab through LiteLLM). It runs on the homelab
  and is designed to move to a cloud later.
- Each app exports one record contract (`GET /export?since=`); the hub pulls. Exact questions are answered from SQL
  views, text from vector search.
- v1 covers every source for every user, including raw mail, WhatsApp and work data; the assistant answers and sends
  insights, and takes no actions.

#### Considered options

1. **A separate hub repo on the shared RAG engine** (chosen): one engine to run, a space the platform can't reach.
2. **A fully separate personal RAG stack**: a second engine to build and operate for the same job.
3. **The hub inside platform-wardens as an agent**: puts personal data on the operations platform and its agents.
4. **Hosted in a cloud with cloud models**: works when the homelab is down, but sends private data to a provider.

#### Consequences

- Good: one RAG engine; tenancy enforced below the model; private data never leaves the homelab for a model.
- Good: new trackers are built on the contract from day one.
- Bad: every existing app is single-user and needs an export and a user mapping.
- Bad: other families' data brings DPDP obligations (consent, children, deletion, breach notice), Google's
  verification for Gmail past 100 users, and an unofficial WhatsApp bridge per user.
- Bad: one GPU serves every user; per-user limits are needed.

#### Related

- Decisions and the personal record contract
- Architecture

## ADR-0002: The knowledge graph is a property graph in Postgres
{: #adr-0002 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-09 · `personal-hub`</span>

#### Context

The hub must link records across sources (a company's job application, the recruiter's mails, the interview
meeting and the travel expense) and to the platform's systems. Vectors find similar text and SQL answers one
domain; neither connects them. The graph holds several families' private data, so tenancy, forget and backup must
be as strong as for the records. The owner asked to follow industry practice.

#### Decision

- The graph is a **property graph** (typed nodes and edges with properties) in `personal-db` Postgres tables:
  `entities`, `entity_aliases`, `edges`, `mentions`, all under the same row-level security as the records.
  Multi-hop queries are recursive CTEs; names follow openCypher conventions so Apache AGE or a graph database can
  be added later by export.
- Edges carry `source_record`, `extracted_by` (`rule`, `llm`, `person`), `confidence` and `valid_from`/`valid_to`.
- Links come from rules over structured records and `refs`, and from local-model extraction over text, used
  directly with confidence and provenance, as in GraphRAG, LightRAG and Graphiti. Entity resolution is automatic
  (aliases, embeddings, an LLM check), logged and reversible (*Wrong link*, *Split*); two Persons from different
  users' private data are never merged automatically.
- A shared systems graph (tools, services, clusters, repos, apps) is built by the hub; personal edges may point at
  it, never the reverse, so wardens agents read it without reaching personal data.
- The UI is an entity page; a full graph canvas waits in the backlog.

#### Considered options

1. **Property graph in Postgres tables** (chosen): one security model, one forget path, one backup.
2. **Apache AGE in the same Postgres**: Cypher now, but row-level security over its label tables is untested here;
   kept as an add-on.
3. **A graph database (Neo4j, FalkorDB, Kuzu)**: the common choice for GraphRAG, but per-tenant security needs
   Neo4j Enterprise or one database per tenant, and a second store needs its own forget and backup.
4. **LLM links only after the owner confirms them**: safer, but does not scale to every user's mail and chats.

#### Consequences

- Good: tenancy and forget work the same for records, vectors and the graph.
- Good: answers can cite the record behind every link.
- Bad: deep graph algorithms are slower than in a graph database; 1 to 3 hops is the target.
- Bad: automatic links and merges can be wrong; precision is measured before they are trusted.

#### Related

- Knowledge graph from app data
- Knowledge graph from text

## ADR-0003: Redaction happens on the server and is on by default
{: #adr-0003 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-09 · `personal-hub`, `flashy`</span>

#### Context

The owner wants to demo the app to others without showing personal and financial data, with an eye to reveal a
value. Hiding values only in the browser leaves them in the page, the network responses and the offline cache.

#### Decision

- Every field of the record contract has a privacy class (`identity`, `financial`, `health`, `content`, `public`);
  a field without one is masked.
- The server masks by default: responses carry masked values and a field token. `POST /reveal` returns one value
  after a passkey (WebAuthn) unlock, at most every 5 minutes, and is audited.
- The UI has an eye per value, per card and in the header; revealed values mask again after 30 s, in the background
  and on lock. Notifications are always masked. A demo mode also hides avatars and renames the workspace.
- Assistant answers are masked before display: tool values keep their tokens; free text is scanned with Presidio
  plus Indian recognisers and the graph's entity names.
- A Playwright leak check over a seeded demo workspace runs in CI.
- **Amended 2026-12-10 (owner): order without amounts.** With masking on, a question that compares hidden amounts
  is answered with the name and the amounts stay hidden ("September was unusual: a hidden total against a hidden
  usual one"; "the category we spent most on is groceries, with its hidden total"). A viewer may learn the
  ranking, never a figure. The comparison is made in SQL in the tools, never by the model: each group of a
  summary has a public `rank` and one public flag `unusual` (the largest group, more than 1.5 times the median
  group, of at least three); totals, the median, ratios and differences stay hidden values with tokens. A hidden
  group name stays a placeholder. What this lets a viewer learn is in
  docs/redaction.md.

#### Considered options

1. **Server-side masking with per-value reveal** (chosen): nothing private reaches the device until revealed.
2. **CSS blur in the browser**: simple, but the values are in the DOM, network and cache.
3. **A separate demo workspace with fake data only**: safe, but doesn't show the real app; kept as the test seed.

#### Consequences

- Good: a demo can't leak through developer tools, the cache or a screenshot.
- Bad: every reveal is a round trip; each app must classify its fields.
- Accepted (2026-12-10): the order of a summary's groups and one bound (the top group is, or is not, more than
  1.5 times the median) are visible without a reveal; after one figure is revealed they bound the others.

#### Related

- Redaction and the eye

## ADR-0004: Flashy grows into the hub's front end
{: #adr-0004 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-09 · `personal-hub`, `flashy`</span>

#### Context

The hub needs a front end people install on their phones. Flashy is already an installed PWA on Cloudflare Pages
behind Access, with no backend. Other options were Hermes on WhatsApp, the Backstage portal, the wardens console or
a new app.

#### Decision

Flashy grows into the hub's front end: Keycloak sign-in, a workspace switcher, Ask (through a Pages Function and the
homelab's Cloudflare tunnel), timeline, family view, entity pages and the health and planning trackers, while its
flashcards keep working offline. Hermes stays an optional channel for insights.

#### Considered options

1. **Grow flashy** (chosen by the owner): one installed app.
2. **A new hub PWA with flashy as a module**: cleaner separation, a second app to maintain.
3. **Hermes on WhatsApp**: already the personal assistant, but no screens for timelines, graphs or redaction.
4. **Backstage portal chat or the wardens console**: operations tools, not family apps.

#### Consequences

- Good: one app on the phone for study and for the hub.
- Bad: flashy changes from a single-user, backend-free app to a multi-user client of the homelab; answers need the
  homelab online.

#### Related

- Flashy as the hub

## ADR-0005: Services in Python with FastAPI and uv
{: #adr-0005 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-09 · `personal-hub`</span>

#### Context

The hub's services (API, collector, connectors, the personal-data MCP server, the assistant, redaction) need one
language. The platform's services (homelab-services, job-hunter-agent, platform-wardens) are Python; the RAG code,
FastMCP and Presidio are Python; flashy and expense-tracker are TypeScript.

#### Decision

The hub's services are Python 3.12 with FastAPI, managed with uv, tested with pytest and linted with ruff; the MCP
server uses FastMCP. The UI stays in flashy (TypeScript).

#### Considered options

1. **Python, FastAPI, uv** (chosen): one language with the RAG engine, FastMCP and Presidio.
2. **TypeScript with Hono**: one language with flashy, but Presidio and FastMCP would need a Python sidecar.

#### Consequences

- Good: shares tooling, images and CI patterns with homelab-services and job-hunter.
- Bad: the contract's types are written twice (Python and TypeScript); the JSON schema is the source for both.

#### Related

- Personal store and collector

## ADR-0006: Each source app becomes multi-tenant
{: #adr-0006 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-09 · `personal-hub`, `expense-tracker`, `taskboard`, `job-hunter-agent`, `[removed]-learning-app`</span>

#### Context

Other families will use the hub. Their expenses, tasks, job searches and children's learning have to come from
somewhere, and expense-tracker, taskboard and [removed]-learning-app are built for one user (job-hunter already has
accounts per Keycloak subject).

#### Decision

Each source app becomes multi-tenant: users and workspaces signed in with the hub's Keycloak, every record carrying
its owner and workspace, and an export that names the hub user and workspace. The hub stays a reader (homelab-gitops
ADR 0035: one writer per entity). expense-tracker reads each user's bank alerts from their own Gmail.

#### Considered options

1. **Each app multi-tenant** (chosen by the owner): every family uses the same apps.
2. **Trackers inside the hub**: one multi-tenant code base, but duplicates the apps the owner already uses.
3. **Mail, calendar and chat only for others**: least work, thinner answers.

#### Consequences

- Good: families use full apps, not only a chat over their data.
- Bad: four apps each need tenancy, sign-in and tests; their own plans grow.

#### Related

- Every source app serves every family

## ADR-0007: Flashy is public with Keycloak as the only gate
{: #adr-0007 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-09 · `personal-hub`, `flashy`, `infra-local`</span>

#### Context

Flashy sits behind Cloudflare Access for admins only. Invited families need to reach it, and Access's free plan
allows 50 users.

#### Decision

Cloudflare Access comes off flashy's site. The app shell and the flashcards load for anyone; sign-in is Keycloak
(Google, invite-only), and every `/api` call needs a valid Keycloak token. The hub API's tunnel hostname keeps Access
with a service token held by flashy's Pages Functions, so only flashy can reach the homelab.

#### Considered options

1. **Public site, Keycloak only** (chosen by the owner): no user cap, one sign-in.
2. **Access with Google plus Keycloak**: two locks, but at most 50 free users.
3. **Access only**: no app-level roles or workspaces.

#### Consequences

- Good: no cap on families; one sign-in.
- Bad: the site and its flashcards are public; the API's token check is the only gate, so it is tested on every route.

#### Related

- Flashy as the hub

## ADR-0008: Personal data backups stay on the homelab
{: #adr-0008 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-09 · `personal-hub`, `homelab-gitops`</span>

#### Context

personal-db holds several families' finances, health, mail and chats. The platform's Velero backups go to Azure
storage.

#### Decision

personal-db's backups stay on the homelab: a nightly `pg_dump` to a homelab disk other than the database's, 14
nightly copies, and personal-db excluded from the Velero backups that go to Azure. Qdrant is rebuilt by re-ingest.

#### Considered options

1. **Homelab only** (chosen by the owner): no copy of personal data leaves the house.
2. **Encrypted copy to Azure**: survives a house loss, but a copy leaves the homelab.
3. **No backup, re-ingest**: loses manual entries, lab reports and corrections.

#### Consequences

- Good: no personal data in any cloud, encrypted or not.
- Bad: a fire, theft or loss of both disks loses the data that can't be re-ingested; users are told so in the data
  policy.

#### Related

- Personal store and collector

## ADR-0009: expense-tracker and [removed]-learning-app keep their data in Cloudflare D1
{: #adr-0009 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-09 · `personal-hub`, `expense-tracker`, `[removed]-learning-app`</span>

#### Context

expense-tracker and [removed]-learning-app store their data in Cloudflare D1. Once they serve several families (ADR
0006), other families' spending and children's progress sit in a cloud, while the hub itself keeps everything on the
homelab (ADR 0001, ADR 0008).

#### Decision

Both apps keep their data in Cloudflare D1. The hub pulls from them and stays homelab-only. The data policy tells
every user which data is in Cloudflare.

#### Considered options

1. **Keep them on Cloudflare** (chosen by the owner): no migration, the apps stay available when the homelab is down.
2. **Move both databases to the homelab**: one rule for all personal data, but a rewrite of both back ends.
3. **Homelab instances for other families, D1 for the owner**: two deployments of each app to run.

#### Consequences

- Good: no rework of two apps; they keep working offline from the homelab.
- Bad: "personal data stays on the homelab" is true for the hub, not for these two apps; Cloudflare holds families'
  financial and children's data, with its own backups and access controls.

#### Related

- Every source app serves every family
- Refines [ADR 0006](#adr-0006)

## ADR-0010: The hub is the only Gmail reader and feeds expense-tracker
{: #adr-0010 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-09 · `personal-hub`, `expense-tracker`</span>

#### Context

ADR 0006 had expense-tracker read each user's bank alerts from their own Gmail, and the hub also reads each user's
Gmail. That is two Google consents per user, two sets of tokens and two verification efforts for Gmail's restricted
scope.

#### Decision

The hub is the only Gmail reader. Each user connects Gmail once, to the hub; the hub turns mail into records and
posts bank alert mails to expense-tracker's ingest API (the contract Hermes uses today), per user. expense-tracker
stays the only writer of transactions. This replaces the Gmail sentence of ADR 0006; the rest of ADR 0006 stands.

#### Considered options

1. **Hub reads, feeds expense-tracker** (chosen): one consent, one token, one verification.
2. **Each app reads Gmail itself**: independent apps, double consent and verification.
3. **Only expense-tracker reads Gmail**: the hub gets no raw mail, against the owner's v1 scope.

#### Consequences

- Good: one Google app to publish and verify; tokens in one place (OpenBao).
- Bad: expense-tracker depends on the hub for ingestion once Hermes is retired from that job; until the hub's Gmail
  connector exists, Hermes keeps feeding the owner's transactions.

#### Related

- Connectors for mail, chat and work data
- Amends [ADR 0006](#adr-0006)

## ADR-0011: Personal data is isolated from the platform by its own realm, Qdrant and databases
{: #adr-0011 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-09 · `personal-hub`, `infra-local`, `homelab-gitops`, `platform-wardens`</span>

#### Context

The hub runs on the platform that also runs the operations tools and the wardens agents. Checked on 2026-12-09:
every platform client (Argo CD, Grafana, OpenBao, Velero, the portal, the wardens console) is in Keycloak's `homelab`
realm; Qdrant in the `ai` cluster has one API key; the plan had the systems graph in personal-db.

#### Decision

- **Identity:** hub users (the owner's family and other families) are in a Keycloak realm of their own, with clients
  for the hub, flashy and the source apps. No hub user exists in the `homelab` realm because of the hub.
- **Vectors:** the `personal` space is a second Qdrant instance with its own volume, key and network policy. The
  RAG engine (code and services) is still one (ADR 0001).
- **Graph:** the shared systems graph lives in its own database behind its own service; personal records link to it
  by id. Nothing in the `wardens` cluster has a network path to personal-db or the personal Qdrant.
- **Tokens:** users' Google tokens, calendar links and WhatsApp sessions are in OpenBao, not in personal-db.
- **Telemetry and cache:** no personal text in traces, logs or metrics; `personal` queries are never cached.
- **Noted 2026-12-12 (owner): who holds the personal Qdrant's key.** Nothing outside the hub reaches personal-db.
  The personal Qdrant's API key (OpenBao `kv/ai/personal-hub/qdrant`) is held only by the hub's Qdrant itself and
  by the RAG engine's `rag-api` and `rag-ingest` (namespace `rag` in `ai`), its only clients; nothing else outside
  the hub may hold it (homelab-gitops ADR 0144, amended the same day; its task 109 wires the two services). The
  Qdrant's network policy admits only those two.

#### Considered options

1. **Separate realm, Qdrant instance, graph database and token store** (chosen): isolation that doesn't depend on
   every filter being right.
2. **Shared realm and Qdrant with filters and per-collection keys**: less to run, but one mistake in a group
   mapping or a filter crosses the boundary.

#### Consequences

- Good: an outside user can't even attempt a platform sign-in; an agent can't reach personal data by network.
- Bad: one more Qdrant, one more realm and one more small service to run and monitor; the owner has two identities
  (platform and hub) unless the realms are brokered.

#### Related

- Accounts, family workspaces and consent
- Refines [ADR 0001](#adr-0001)

## ADR-0012: Entities resolve by exact keys, and what is one thing is decided per reader
{: #adr-0012 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-10 · `personal-hub`</span>

#### Context

ADR 0002 put the knowledge graph in personal-db under the records' row-level security and said that two Persons
from different users' private data are never merged automatically. Building it from the structured records
(phase 45) needed the rule spelled out, because a shared graph leaks in ways a table of records does not:

- A shared node says something exists. If "Kiran" is one row for the whole workspace, a member who cannot read any
  record about Kiran can still learn that someone can, from a count, an alias or a path through that row.
- A merge is a statement. "This phone number and that email are one person" may be known only from one member's
  private record; if the merge rewrites rows, everyone sees its effect and it cannot be undone when the record goes.
- Names are not identities. Two members' "Rahul" are usually two people; "Sample Movers" and "Sample Movers Pvt
  Ltd" are usually one company.

#### Decision

- **An entity row is a key, and holds no personal value.** Its id is a hash of the workspace, the kind and one
  exact key (a member's hub id, an email, a phone number, a domain, an account number, a URL, a source's own id, or
  a normalised name). Names, addresses and labels live only in rows that belong to a record (`mentions`,
  `entity_aliases`, `edges`), which carry that record's owner and visibility and are read under the same rule as
  the record. An entity row is visible only through a visible mention.
- **Resolution is deterministic and exact.** A ref's strongest key picks its row. People and accounts are never
  matched by name: a name alone gives a key inside one owner's records of one source. Organisations, places,
  projects and the other kinds do match by normalised name (case, accents, punctuation and an organisation's legal
  form dropped), with confidence 0.8.
- **A merge is a row, never a rewrite.** When one record gives two keys for the same thing, `entity_merges` records
  "these two rows are one", with that record's owner and visibility, counted from the aliases that assert it.
  Nothing is rewritten: when the last asserting record goes, the merge goes.
- **What is one thing is decided per reader, at read time.** The tools close over the merges the reader can read.
  A merge only an unreadable record asserts does not exist for that reader, so two Persons are never merged across
  members' private records: each sees the union only of what they can read.
- **The collector's role builds the graph.** It already reads every record to deliver it; the builder runs in its
  process as the outbox's `graph` sink. No role bypasses row-level security, and the collector gets DELETE only on
  the derived graph tables, never on records.
- **Forgetting does not wait for a sink.** A trigger on the records table removes a deleted record's graph rows in
  the same transaction; the outbox's delete is then a no-op.
- **A handle, not an id, leaves the server.** Tools and the API name an entity by its row id sealed for one user
  and one sign-in session.

#### Considered options

1. **Exact keys, merges as rows, clusters per reader** (chosen): nothing a reader sees depends on a record they
   cannot read; every merge is reversible by deleting a row.
2. **One canonical row per thing, merged on write**: simple reads and one row per company, but a merge from a
   private record changes what everyone sees, undoing it needs a history, and forget has to split rows.
3. **A graph per member**: no shared rows at all, but a family's shared records would be linked once per member
   and never meet each other's.
4. **Fuzzy matching (embeddings, an LLM check) now**: finds more duplicates; wrong merges of people are the costly
   mistake, and it needs the text pipeline. Left to phase 85, which adds rows with `extracted_by = 'llm'` and a
   confidence to the same tables.
5. **A dedicated `personal_hub_graph` role**: a narrower writer, but it would need the collector's read of every
   record anyway and a second connection in the same process; nothing would be better protected.

#### Consequences

- Good: the inference tests hold by construction: with and without unreadable records every tool answer is the
  same, byte for byte.
- Good: forget and tombstones remove a record's part of the graph exactly, and a rebuild from the records gives
  the same rows as the incremental build.
- Bad: reads do more work: the merge closure and the name vote run per call. Bounded (4 links, 50 per row) and
  measured in `scripts/bench_graph.py`.
- Bad: the same person under a name only (no email, phone or id) in two apps stays two entities until something
  gives a key, or phase 85 proposes a merge.
- Bad: the visibility rule exists twice: `hub.can_read` per row for the records, and a set-based form of it for
  the graph tables (one lookup per statement). A test compares them for every reader and row.

#### Related

- The knowledge graph
- [ADR 0002: the knowledge graph is a property graph in Postgres](#adr-0002)
- Knowledge graph from app data
- Knowledge graph from text

## ADR-0013: Calendars come through the hub's own Google app and a copy of the Outlook link
{: #adr-0013 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-11 · `personal-hub`, `infra-local`, `infra-openbao`, `homelab-gitops`</span>

#### Context

Task 016 brings calendars into the hub as `calendar_event` records. Two kinds of calendar exist today:

- **A published Outlook (ICS) link.** Hermes already reads one for the daily brief (homelab-gitops ADR 0064); the
  link is in OpenBao `kv/platform/hermes`. Anyone with the link reads the calendar, so it is a secret.
- **Google Calendar.** Hermes has its own Google sign-in for one person, with its token in Hermes' data volume. The
  hub needs each family member's calendar, with each member's own consent (a child's through an adult).

Google's testing mode expires refresh tokens after 7 days, so a Google app the hub relies on has to be published.
The read-only calendar scope is a sensitive scope: a published app either goes through Google's verification
(a privacy policy page, a homepage, a reason for the scope) or stays unverified, with a consent warning and a cap
of 100 users.

#### Decision

- **The Outlook link is copied** into the hub's own path, `kv/ai/personal-hub/sources`. The hub's OpenBao role is
  not given read on `kv/platform/hermes`. Each copy is rotated on its own.
- **The hub has its own Google app**, a web OAuth client in a Google Cloud project of its own, asking only for
  `calendar.readonly`, with its redirect URI on the hub's sign-in host. Every member, the owner included, signs in
  through the hub's consent flow; Hermes' Google sign-in stays Hermes' own and the hub does not reuse it.
- **The app is published without Google's verification.** Its users are one family, far below the 100-user cap,
  and the warning shows only at each member's first consent.
- **Each member's refresh token has its own path**, `kv/ai/personal-hub/google/<member id>`, readable only by the
  hub's role. The OAuth client id and secret are in `kv/ai/personal-hub/google`. Forgetting a member (task 013)
  deletes that member's path.

#### Considered options

- Outlook link: the hub's role reads Hermes' path (one copy, but the hub could read all of Hermes' secrets); no
  Outlook calendar in the hub.
- Google: reuse Hermes' sign-in (the owner's calendar only, its token outside OpenBao); the hub's own app with
  Google's verification (no warning, but a privacy policy page, a homepage and a review); no Google calendars.
- Tokens: one shared path for every member (simpler, but forgetting one member edits a secret all of them share).

#### Consequences

- Good: the hub's secrets stay in its own paths (ADR 0011), and a member's calendar access is removed by deleting
  one path and revoking one grant.
- Good: no Google review to wait for.
- Bad: each member sees Google's "unverified app" warning once at consent, and the app is capped at 100 users. A
  second family beyond that, or a wish to drop the warning, means going through verification.
- Bad: the Outlook link exists twice; rotating it means updating both copies.
- The Google app and every consent wait for the hub's deployment (task 011), since the redirect URI is on the
  hub's sign-in host.

#### Related

- Calendars from Hermes (task 016)
- [ADR 0011: personal data is isolated from the platform](#adr-0011)

## ADR-0014: The personal Qdrant keeps its index on a volume inside the ai node, rebuilt by re-ingest
{: #adr-0014 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-11 · `personal-hub`, `apps-personal-hub`, `infra-local`</span>

#### Context

ADR 0011 gives the `personal` space a Qdrant instance of its own (own volume, key and network policy). The
first-deploy runbook (decision D2, option A) planned a host folder for it, mounted into the `ai` cluster's node in
the same change as personal-db's folder. Adding a host mount changes the cluster's k3d config, which recreates `ai`
(LiteLLM, ai-db, Qdrant, Phoenix, redis and the RAG services go down until Argo CD brings them back).

On 2026-12-11 personal-db's folder was ready (infra-local #288), but the personal Qdrant had no manifest and no host
path yet. Leaving it out means a second recreation of `ai` later, if its data needs a host folder.

ADR 0008 already says Qdrant is not backed up: it is rebuilt by re-ingest from personal-db, the source of truth.

#### Decision

The personal Qdrant stays a separate instance, as ADR 0011 decided. Its storage is a `local-path` volume inside the
`ai` node, not a host folder:

- No mount in the `ai` cluster's k3d config for it, so no recreation of `ai` is needed when it is added.
- When `ai` is recreated, the personal index is empty; a full re-index of the `personal` space from personal-db
  rebuilds it. Until that run, personal questions find nothing.
- personal-db keeps its host folder (`/srv/homelab/pg/personal-db`): its data can't be collected again.

#### Considered options

1. **Own Qdrant on a volume inside the node** (chosen): keeps ADR 0011's isolation, needs no host folder and no
   second recreation; costs a re-index after each recreation of `ai`.
2. **Own Qdrant on a host folder, mounted in the same change as personal-db**: survives a recreation, but the
   instance isn't defined yet, so it would delay personal-db or cost a second recreation.
3. **The platform's Qdrant, with a collection and a collection-scoped key for `personal`**: nothing new to run, but
   it reverses ADR 0011 (which rejected shared Qdrant with keys): one misconfigured key or filter mixes personal
   vectors with the platform's, and the network policy can't separate them.

#### Consequences

- Good: one planned outage of `ai` (for personal-db only); ADR 0011 holds unchanged.
- Good: the index holds nothing that isn't in personal-db, so losing it loses no data.
- Bad: after any recreation of `ai`, personal answers stop until a full re-index runs; the runbook's checks after a
  recreation include starting it.
- Bad: re-index time grows with the data; if it gets long, revisit option 2 at the next planned recreation of `ai`.

#### Related

- [0008](#adr-0008): Qdrant is rebuilt by re-ingest.
- [0011](#adr-0011): the separate personal Qdrant.
- Runbook first-deploy.md, decision D2.

## ADR-0015: The hub API's public name admits only flashy's service token, for its /v1 routes
{: #adr-0015 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-12 · `personal-hub`, `infra-local`, `apps-personal-hub`, `flashy`, `infra-cloudflare`</span>

#### Context

Flashy runs on Cloudflare Pages and the hub API runs in the homelab's `ai` cluster, on a name that exists only on
the tailnet (`hub.ai.home.cloudutsuk.com`). ADR 0007 already settled the shape: the site is public with Keycloak as
the only gate, and the API's tunnel hostname keeps Cloudflare Access with a service token held by flashy's Pages
Functions. The first-deploy runbook ("Still missing for a public hostname") described the pieces. Building them
(task 027) left a few choices open. The owner asked on 2026-12-12 for the task to be built start to finish without
asking, taking the most restrictive option wherever the design left a choice. This ADR records those choices,
taken under that standing go-ahead.

#### Decision

- **The name** is `hub.cloudutsuk.com`, a route on the existing `homelab` tunnel to the `ai` cluster's Traefik
  (`https://172.30.0.4:443`, `originServerName: hub.cloudutsuk.com`), the same pattern as `auth.cloudutsuk.com` and
  `llm.cloudutsuk.com` (infra-local `host/cloudflared/routes.yaml`).
- **Only the API's routes** go through: the tunnel sends `/v1/…` and `/healthz` to the origin and answers every other
  path with 404 (`/readyz`, the API docs). The second Ingress, `hub-api-public` (apps-personal-hub), has the same two
  paths and its own certificate, so a path the tunnel let through by mistake would still not reach the API.
- **Access: one service token and nothing else.** The application "Personal Hub API" (infra-local
  `host/cloudflare/access.yaml`) has a single Service Auth policy for the token `flashy-hub`. There's no
  identity-provider sign-in and no admins' bypass. A browser, the owner included, gets 403 from Cloudflare, so the
  only caller is flashy's Pages Functions. The token's client id and secret are kept in OpenBao `kv/host/flashy`
  (`hub_access_client_id`, `hub_access_client_secret`), next to flashy's other Pages secrets.
- **One token, for production only.** It's set on the Pages project's production deployments only. Preview
  deployments (`*.flashy-cards.pages.dev`) don't get it, so a branch preview can't reach personal data.
- **The user's Keycloak token is still required.** The Function forwards the user's `Authorization` header
  unchanged, and the API checks it on every `/v1` route (hub realm, audience `personal-hub-api`). The service token
  only says that the request comes from flashy, never who the user is.
- **CORS stays at flashy's origin only** (`PERSONAL_HUB_API_CORS_ORIGINS=https://flashy.cloudutsuk.com`, never `*`)
  until flashy's same-origin forwarder is live. Then it is removed, because the browser never calls the hub
  directly.
- **Rate limit at the edge: the zone's existing rule.** The Free plan allows one rate-limiting rule, which matches on
  the path only and so already covers every proxied name, this one included (infra-cloudflare `waf`, 150 requests in
  10 seconds per IP and data centre). A rule for this name alone isn't possible on that plan, so nothing changes in
  infra-cloudflare. The API's own limits (questions per user, body size) stay.
- **Rotation**: `access.sh` creates the token for a year and prints its expiry on every run. To rotate it, re-run
  `access.sh` after removing `hub_access_client_id` from `kv/host/flashy`, then flashy's `scripts/set-secrets.sh`, and
  write the next expiry in the calendar.

#### Considered options

1. **Service token only, `/v1` and `/healthz` only** (chosen): the smallest surface the design allows. Only flashy
   can reach the API, and only the routes it calls.
2. **Service token or the admins' Keycloak group**: the owner could call the API from a browser for debugging, but it
   adds a second way in. The tailnet name already serves that purpose.
3. **The whole host to the origin**: simpler routes, but it would publish `/readyz` and anything added to the app
   later without a decision.
4. **A rate-limit rule for this name**: not possible on the Free plan (one rule, path-only expressions). The
   zone-wide rule covers it.

#### Consequences

- Good: without the service token Cloudflare refuses the request before it reaches the homelab. With it, the API
  still wants a valid hub-realm token. A new route needs an edit in two places (tunnel and Ingress), which is a
  deliberate step.
- Good: until the Access application exists, the catch-all (`*.cloudutsuk.com`, admins only) keeps the name private,
  so the order the scripts run in can't open it.
- Bad: debugging over the public name needs the service token. Use the tailnet name instead.
- Bad: every user's calls come from the Pages Function's egress, so the per-IP edge limit counts them together. With
  a few families that stays far below 150 requests in 10 seconds, and the API's per-user limits do the real work.
- To build in flashy: the forwarder under a prefix of flashy's own `/api`, which adds the two `CF-Access-Client-*`
  headers, passes `Authorization` and the body through unchanged, and streams `/v1/ask`'s events without buffering.
  The service token stays on the server, and the browser never sees it.

#### Related

- Flashy as the hub, task 027
- [ADR 0007: Flashy is public with Keycloak as the only gate](#adr-0007)
- First deploy runbook, "Public hostname"

## ADR-0016: The owner's own flashy routes keep Cloudflare Access
{: #adr-0016 }

<span class="adr-status adr-status-proposed">Proposed</span> <span class="adr-meta text-muted">2026-12-14 · `personal-hub`, `flashy`, `infra-local`</span>

#### Context

ADR 0007 takes Cloudflare Access off flashy's site and says every `/api` call needs a valid Keycloak token. Flashy's
own API predates the hub. The owner's briefs (written from Gmail and Outlook), to-dos, goals, events and push
subscription are one person's data. Their Pages Functions have no Keycloak check: they only check that Access's
`cf-access-jwt-assertion` header is present, which anyone can send once Access is not in front. The service worker's
reminders read `/api/notifications/current` with no page around to hold a token. Removing the Flashy Access app
outright would not make the site public either: the `*.cloudutsuk.com` catch-all (admins only) would take over the
custom name, and the `pages.dev` names would lose Access altogether.

#### Decision

Access comes off flashy's site by path, not as a whole (infra-local `host/cloudflare/access.yaml`; the most specific
path wins):

- `flashy.cloudutsuk.com`, the app shell and the flashcards: bypass, public.
- `flashy.cloudutsuk.com/api/hub`, the hub forwarder: bypass. The forwarder verifies the person's Keycloak token
  (hub realm, audience `personal-hub-api`, RS256 signature, expiry) before it adds the hub's service token, and
  the hub checks it again (flashy #64).
- `flashy.cloudutsuk.com/api`, everything else under `/api`: admins only, as before. A new route lands here until it
  gets its own gate (fail closed). Access's identity provider is the homelab realm's Keycloak, so these calls are
  still behind a Keycloak sign-in, through Access.
- `/api/ingest` keeps its service-token app; the `pages.dev` names stay admins only.

flashy's `tests/api-gate.test.ts` lists every `/api` Function with its gate and fails for a new one without one.

#### Considered options

1. **Access by path** (proposed here): the owner's data stays exactly as protected as today, and nothing in flashy's
   own features changes. It is the most restrictive choice that still makes the site and the hub public.
2. **Hub-realm tokens on the owner's routes too**: matches ADR 0007 to the letter, but needs an owner check in every
   Function, the token sent by every screen, and a way for the service worker's reminders to authenticate. That is a
   project of its own and left for later.
3. **Remove the Flashy app**: the catch-all closes the custom name again, and the `pages.dev` names become public
   with the owner's routes behind a forgeable header. Refused.

#### Consequences

- Good: the site, the flashcards and the hub are open to invited families; the owner's data keeps its gate.
- Good: rolling back is one command (runbook) that deletes the three new apps and restores the old one.
- Bad: two sign-ins for the owner (Access for the owner's tiles, the hub realm for the hub). A signed-out visitor's
  app still calls the owner's routes and shows a Sign in banner until those tiles are hidden for anyone but the
  owner.
- Bad: "every `/api` call needs a Keycloak token" holds through Access for the owner's routes, not in the
  Functions themselves. Option 2 would close that.

#### Related

- [ADR 0007: Flashy is public with Keycloak as the only gate](#adr-0007)
- [ADR 0015: The hub API's public name admits only flashy's service token](#adr-0015)
- Flashy as the hub; steps, checks and rollback in
  first-deploy.md, "Access off flashy's site"

## ADR-0017: An invite with an email creates the invited person's realm user, and the hub keeps no address
{: #adr-0017 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-14 · `personal-hub`, `flashy`, `infra-local`, `apps-personal-hub`</span>

#### Context

The hub realm is invite-only (ADR 0011, task 006): its first-login flow never creates a user, it links a Google
sign-in to the realm user with the same email or refuses. That user had to be made by the owner, on the homelab PC,
with infra-local `host/personal-hub/configure-realm.sh --invite <email>`, once per person, next to the workspace
invite the person gets in flashy. The first-deploy runbook already said where this was going: "Later: the hub
creates the realm user when an invite is made (task 008)".

The hub has kept no address of anybody so far: `hub.users` holds the identity provider's opaque subject and an
optional display name, and an invite is a role, an expiry and the SHA-256 of a token (architecture, section 9).
The owner decided on 2026-12-14 how the hub may now take an address without becoming a place that keeps one.

#### Decision

- **The invite form takes the invited person's Google email** (optional). `POST /v1/workspaces/{id}/invites`
  takes `email`; the response says what happened to the realm user in `account`: `created`, `exists`, `not_asked`
  (no email) or `off` (this hub has no invite client).
- **The hub uses the address once and forgets it.** It creates the realm user in realm `hub` and nothing else: the
  address is not written to personal-db, the audit event (`invite.created` holds the role and the `account`
  outcome), a log line, a metric label or a response. It exists only in Keycloak, as it did with `--invite`.
- **The call** is the one `configure-realm.sh --invite` makes for a new user:
  `POST /admin/realms/hub/users` with `{username: email, email, enabled: true, emailVerified: true}` and no
  credential, the address in the body only (never in a URL, so no access log holds it). **An existing user is a
  no-op**: a 409 counts as done, the user is never read or changed, so a user `--disable` turned off is never
  enabled again by an invite (`--invite` on the PC still does that, by hand).
- **The client** is `personal-hub-invites` in realm `hub`: confidential, service account only (client credentials,
  5-minute tokens), whose only roles are realm-management's `manage-users` and `view-users`, on the service account
  and as its whole scope (`fullScopeAllowed` off). `configure-realm.sh` creates it idempotently, stores its secret
  first in OpenBao `kv/ai/personal-hub/keycloak-invite` (`client_id`, `client_secret`) and compares all of it in
  `--check`. apps-personal-hub reads that path with an ExternalSecret of its own, `hub-api-keycloak-invite`, which
  the hub API reads as an optional Secret (`PERSONAL_HUB_KEYCLOAK_INVITE_CLIENT_ID`, `…_CLIENT_SECRET`). Keycloak's
  address and realm are the API's token issuer's.
- **Order: the account first, then the invite.** The owner check runs first (nobody else can get a realm user made),
  then the Keycloak call, then the invite row and its audit event. If the account step fails, the API answers 502
  `account_not_created` and no invite is made, so an owner never hands out a link that cannot be used to sign in.
  The step is retried in the call (three attempts, a short wait between, on no answer, a 5xx or a 429; a refused
  token is fetched again once): asking again is safe, because a second create answers 409. A refusal (403, a
  client without its roles) is not retried.
- **Off until the secret exists.** Without the two variables the API makes invites as before and answers
  `account: off`; flashy says the admin still adds the account. The apps-personal-hub change merges only after the
  owner has run `configure-realm.sh`, because an ExternalSecret whose path does not exist cannot sync.

#### Considered options

1. **The hub creates the realm user with a narrow client (chosen)**: one step for the owner, the address in
   Keycloak only, and the hub's client can manage users of its own realm and nothing else.
2. **Keep `--invite` on the PC per person**: no new credential in the hub, but every invite needs the admin at a
   shell, and a family member cannot invite anyone themself.
3. **Store the address on the invite and create the user at accept**: the user does not exist before the first
   Google sign-in, which the first-login flow refuses, so accept would come too late; and the hub would keep
   addresses.
4. **Let the first-login flow create users** (self-registration through Google): anybody with a Google account
   could make a realm user; the realm stops being invite-only.

#### Consequences

- Good: an invite with an email is all the owner does; the person can sign in with Google straight away.
- Good: still no address in the hub's database, logs, metrics or audit; the leak sweep, its end-to-end run over the
  running API and the invite tests check it with a stand-in Keycloak.
- Bad: the hub API holds a credential that can create, change and disable users of realm `hub`. It is that realm
  only (the `homelab` realm is untouched), the API uses only the create call, and a leaked secret is rotated by
  deleting the OpenBao property and running `configure-realm.sh` again.
- Bad: an invite with an email made by mistake leaves a realm user, which can sign in but sees nothing until it
  accepts an invite; the owner removes it with `--disable` (and deletes it in the admin console if wanted).

#### Related

- The phase: 20, accounts and family workspaces, task 008
- [ADR 0011: personal data is isolated from the platform](#adr-0011)
- infra-local `host/personal-hub/configure-realm.sh` and its README, "The invite client"

## ADR-0019: Members' Google tokens live outside the cluster's secret sync, and the hub connects Gmail itself
{: #adr-0019 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-14 · `personal-hub`, `apps-personal-hub`, `infra-openbao`, `infra-local`, `flashy`, `expense-tracker`</span>

#### Context

Tasks 053 and 020 let each member connect their own Gmail once, so their mail becomes records in the hub (ADR 0010:
the hub is the only Gmail reader). ADR 0013 put each member's Google refresh token at
`kv/ai/personal-hub/google/<member id>`. Two facts make that path wrong:

- The ai cluster's External Secrets Operator reads every path under `kv/ai/*` (policy `ai-eso`). A member's token
  there could be copied into a Kubernetes Secret by one `ExternalSecret` in any namespace's app on that cluster.
- Tokens are written while the hub runs (a member presses "Connect Gmail"), not by an owner's script, so the hub
  itself needs write access to them, and a member's token has to be deleted the moment they disconnect.

The consent itself also needs a home: flashy holds its sign-in in memory only (ADR 0007), so a full-page redirect
to Google and back must not lose the member's place, and the PKCE verifier must survive that trip without being
stored in the browser or in personal-db.

Gmail's `gmail.readonly` is a restricted scope. An unverified app is capped at 100 users and shows a warning; a
verified one needs Google's review and, for restricted scopes, a security assessment (CASA).

#### Decision

- **Tokens:** each member's Google refresh token is at `kv/personal-hub/users/<member id>/google`, outside `kv/ai/*`,
  so no External Secret can read it. Two OpenBao roles on the ai cluster's Kubernetes auth reach it:
  `personal-hub-api` (service account `hub-api`: write, read, delete) and `personal-hub-gmail` (service account
  `hub-gmail`, the sync job: read, list, delete). Nothing else has a policy on `kv/personal-hub/users/*`.
- **The hub's Google app** (client id and secret) is at `kv/ai/personal-hub/google`, read by the hub at run time
  through its own role, not through an `ExternalSecret`. Until it is there the hub says Gmail is "not available"
  and keeps running. This amends ADR 0013's token path; the app and its project stay ADR 0013's.
- **No token or session in personal-db.** personal-db holds the connection's state (connected, needs reconnect,
  disconnected), the scopes granted and error codes. A connect attempt is kept as the SHA-256 of its one-time state;
  the PKCE verifier is an HMAC of the state under a key derived from the hub's redaction key, so it is never stored.
- **The consent flow** runs from flashy: the hub returns Google's consent URL, Google sends the member back to
  flashy's root with `?code&state` (Keycloak uses the fragment, so the two returns never clash), flashy signs the
  member in again if it must and posts both to the hub, which exchanges the code, stores the token in OpenBao and
  only then writes the connection and the member's `collect` consent for `gmail`.
- **Consent for Gmail is its own.** A workspace-wide `collect` consent for every source (`*`) does not cover Gmail;
  only a `collect` consent for `gmail`, given by the connect flow, does. Withdrawing it, disconnecting or being
  forgotten stops the sync and deletes the token within one run; a sweep deletes any token path that no live
  connection owns once it is an hour old.
- **Mail is private.** Every email record is `private` to the member whose mailbox it came from; row-level security
  keeps it from every other member, whatever their role.
- **Bank alerts** found in a member's mail go to expense-tracker's existing ingest API (the contract Hermes uses),
  only for members listed in the hub's ingest settings who ticked "pass bank alerts on" at connect. expense-tracker
  dedupes by the bank reference and the Gmail message id, so the hub and Hermes can both send during the overlap.
  Hermes keeps running until the owner switches it off (ADR 0010).
- **The app stays published in production, unverified,** while the hub has fewer than 100 users. Verification and
  the security assessment come before a 100th user, or before anyone outside the owner's family and friends.

#### Considered options

1. **Tokens under `kv/personal-hub/users/` with the hub's own roles** (chosen): out of ESO's reach, one path per
   member, deleted on disconnect.
2. **Tokens under `kv/ai/personal-hub/google/<member>`** (ADR 0013): any `ExternalSecret` on the ai cluster could
   read them.
3. **Tokens encrypted in personal-db** (with OpenBao transit): one store less, but tokens would be in every dump and
   backup, against the task's done-when.
4. **Google app's client through an `ExternalSecret`**: an `ExternalSecret` for a path that does not exist yet goes
   Degraded and holds the deploy back; reading at run time lets the hub ship before the owner stores the client.
5. **Keep Google's app in testing mode** with the members as test users: no warning, but refresh tokens expire after
   7 days, so every member would reconnect weekly.

#### Consequences

- Good: no member's token can reach a Kubernetes Secret, personal-db, a dump or a backup of it; disconnecting deletes
  the path and revokes the grant at Google.
- Good: the hub deploys and runs before the owner's Google and OpenBao steps; the feature turns on when they are done.
- Bad: the hub API now talks to Google and OpenBao, so it needs egress on 443 and a `system:auth-delegator` binding
  for its service accounts (as External Secrets has); a stolen hub-api service account token could read every
  member's Google token until OpenBao's 15-minute token expires.
- Bad: members see Google's "unverified app" warning once, and the app is capped at 100 users.
- Bad: a member who leaves the hub without disconnecting keeps a grant at Google until the sweep or their next run
  revokes it; they can also remove it themselves in their Google account.

#### Related

- Connectors for mail, chat and work data
- Gmail for each user (task 020)
- Users' tokens in OpenBao (task 053)
- [ADR 0010](#adr-0010), [ADR 0011](#adr-0011),
  [ADR 0013](#adr-0013)
- The Gmail connector

{% endraw %}
<!-- adr:end -->

{% include project-nav.html %}
