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
- **Note 2026-12-29 (task 032), how free text is scanned.** With patterns and check digits for the Indian formats, the
  record's own hidden values and the graph's names, not with Presidio: Presidio's recognisers for these formats are
  patterns too, and what it adds, names nobody knows yet, needs a language model in the image and on the runners. It can
  still be added beside them. What is found and what is not:
  docs/redaction.md.
- **Amended 2027-01-01 (owner): a reveal window of up to 1 hour.** "At most every 5 minutes" above is the default,
  not the limit. A person may choose a reveal window of up to 1 hour: how long one passkey step-up (`acr` 2) counts
  before the hub asks for the passkey again. The deployment's cap is 3600 s
  (`PERSONAL_HUB_REDACTION_MAX_REVEAL_WINDOW_SECONDS`; the code's cap without it stays 900 s, and 3600 s is its hard
  limit), and Keycloak keeps a passkey sign-in at level 2 for 3600 s (`loa-max-age` of the level-2 condition in the
  realm's sign-in flows), so a step-up inside the hour needs no new passkey. The owner chose 1 hour for
  convenience on their own phone. Each person's default stays 5 minutes (300 s); a longer window is their own
  choice in My Hub (Me, Privacy settings). Every reveal is still audited, revealed values still mask again after
  30 s, and a field token still works for 15 minutes.

#### Considered options

1. **Server-side masking with per-value reveal** (chosen): nothing private reaches the device until revealed.
2. **CSS blur in the browser**: simple, but the values are in the DOM, network and cache.
3. **A separate demo workspace with fake data only**: safe, but doesn't show the real app; kept as the test seed.

#### Consequences

- Good: a demo can't leak through developer tools, the cache or a screenshot.
- Bad: every reveal is a round trip; each app must classify its fields.
- Accepted (2026-12-10): the order of a summary's groups and one bound (the top group is, or is not, more than
  1.5 times the median) are visible without a reveal; after one figure is revealed they bound the others.
- Accepted (2027-01-01): with a 1-hour window, anyone holding the unlocked device can reveal protected values for
  up to an hour after the last passkey check, without being asked again. The default of 5 minutes keeps that
  exposure short for everyone who does not choose longer.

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
- [ADR 0029: My Hub is the one app where each person manages their hub, and the tracker apps become its modules](#adr-0029) (amends this decision)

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
- [ADR 0028: Flashy signs in once, on its server](#adr-0028) (amends this ADR: the Keycloak check is a server-side session of the hub realm, checked by flashy's Functions on every `/api` route but ingest, instead of a token the browser sends)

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

#### Amended

- [ADR 0032](#adr-0032) (2026-12-23): how the backup is built, the
  document store in it, and the retention: 7 nights on the PC, 14 daily and 8 weekly on the DGX Spark.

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
  recreation include starting it (first-deploy.md, "After a recreation of `ai`").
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
- [ADR 0026: The tracker apps take their workspaces and members from the hub](#adr-0026) (amends this ADR: a second Access application admits each tracker app's own service token for the app routes only, and the hub API limits a tracker's token to those routes)
- [ADR 0029: My Hub is the one app where each person manages their hub, and the tracker apps become its modules](#adr-0029) (amends this decision)

## ADR-0016: The owner's own flashy routes keep Cloudflare Access
{: #adr-0016 }

<span class="adr-status adr-status-superseded">Superseded by <a href="#adr-0028">ADR-0028</a></span> <span class="adr-meta text-muted">2026-12-14 · `personal-hub`, `flashy`, `infra-local`</span>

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
- [ADR 0028: Flashy signs in once, on its server, kept for 7 days, and Cloudflare Access leaves its site](#adr-0028) (supersedes this ADR: the owner's routes check flashy's own session and an owner role, and Access leaves the site)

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

## ADR-0018: Each member adds their own calendar link, kept in the store of users' secrets
{: #adr-0018 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-14 · `personal-hub`, `flashy`, `apps-personal-hub`, `infra-openbao`</span>

#### Context

[ADR 0013](#adr-0013) planned one Outlook link, the owner's, copied by hand
into `kv/ai/personal-hub/sources` and synced as a source of the collector's sources file. The hub is now for a family:
each adult has a calendar of their own, and the owner asked (2026-12-14) for each user's events to become records so
that "next week's meetings" is answered per user. A published calendar link (Outlook's ICS link, Google's secret
iCal address) is a key: anyone with it reads the calendar. Task 053 builds the hub's store for users' secrets in
OpenBao (one path per member and account, never in personal-db).

#### Decision

- **A member adds their own link in flashy** (`POST /v1/calendars`). That request is the consent flow: the link goes
  to the store of users' secrets under the member's id, and one transaction writes the link's row, the member's
  `collect` consent for it, a first "sync now" request and an audit event. Only owners and adults add links; a
  child's calendar is an adult's consent and comes with the Google part.
- **Each link is a source of its own**, with its own slug (`ics-<8 hex>`): its own consent, cursor and records.
  Removing a link is a forget of that slug (its records go and do not come back), and its secret is deleted.
- **personal-db holds no link**: `hub.calendar_links` has the slug, the member's label, the link's host and the
  snapshot of what was read (record ids and SHA-256 fingerprints).
- **The collector reads the links itself**: every hop checked (https on 443, public names, public addresses only,
  at most three redirects), and its network policy admits the public internet on 443 only.
- **The store is task 053's**: OpenBao, `kv/personal-hub/users/<member>/ics-<8 hex>`, outside `kv/ai/*` like the
  Google tokens (ADR 0019). The API writes and deletes links as `personal-hub-api`; the collector's sync jobs read
  and delete them as their own role, `personal-hub-calendars`.
- **Until that store is deployed**, the hub runs without it: the list says `available: false`, adding a link
  answers 503, and the collector skips calendar links.

This replaces the Outlook half of ADR 0013 (the link copied into `kv/ai/personal-hub/sources`). Its Google half
stands: the hub's own Google app, each member's refresh token in the same store.

#### Considered options

1. **The owner's link copied into the deployment's secrets** (ADR 0013): one calendar only, and every new member
   means a change by the owner in OpenBao.
2. **The link in personal-db, encrypted with a key from OpenBao**: one store less, but the link would be in every
   dump and backup of personal-db, which task 053 rules out for every user's token.
3. **All of a member's links as one source**: one consent for several calendars, and removing one calendar could
   not forget only its events.

#### Consequences

- Good: each member connects and disconnects their own calendar without the owner, and their events are private to
  them by the visibility rule.
- Good: removing a link, withdrawing its consent, forgetting its source or leaving the workspace deletes the secret
  (the collector's sweep).
- Bad: the collector calls addresses that members typed. The checks above and the network policy keep it off the
  homelab and the cluster.
- Bad: a slug per link adds a consent row and a cursor per calendar.

#### Related

- Phase 40: connectors for the apps, task
  016; the store: task
  053
- [ADR 0013](#adr-0013)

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

## ADR-0020: Warranty and insurance are two apps shaped like expense-tracker, linked to it by exact transaction ids
{: #adr-0020 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-16 · `personal-hub`, `expense-tracker`, `flashy`, `infra-local`, `infra-github`, `apps-personal-hub`</span>

#### Context

The owner asked on 2026-12-16 for two new sources of the hub: a warranty tracker (the products the family bought,
their bills, warranty cards, manuals, how to reach customer support and every repair or service request) and an
insurance tracker (the family's policies and their details). Both feed the hub's RAG and the assistant. The warranty
tracker has to link to expense-tracker, so that a purchase and its warranty open each other and the assistant can
answer "what did my TV cost and is it still under warranty?".

What is already decided around it:

- every source app is multi-tenant, signed in with the hub's Keycloak, and exports the record contract
  ([ADR 0006](#adr-0006));
- expense-tracker keeps its data in Cloudflare D1 and the hub pulls it
  ([ADR 0009](#adr-0009)); its export is `GET /api/hub/export`, reached
  with a bearer token of its own and an Access service token (expense-tracker ADR 0003);
- the hub is the only Gmail reader ([ADR 0010](#adr-0010));
- entities in the graph resolve by exact keys, never by a guess
  ([ADR 0012](#adr-0012));
- flashy is public with Keycloak as the only gate ([ADR 0007](#adr-0007)).

The owner answered the plan's questions the same day: two separate apps; documents on the homelab only (ADR 0021);
four ways to enter data; four kinds of link; reminders in flashy's briefing; everything shared in the family
workspace; a claims and service log in v1; health, life and term, motor, and home, travel and other policies.

#### Decision

1. **Two apps, each shaped like expense-tracker.** `warranty-tracker` and `insurance-tracker` (working names, the
   owner may rename them before the repos are created) are each their own repository in `cloudutsukpilot`, a
   Vite + React PWA on Cloudflare Pages with its API in Pages Functions and its data in D1, on its own subdomain
   (working names `warranty.cloudutsuk.com` and `insurance.cloudutsuk.com`). Each app is the only writer of its
   records (homelab-gitops ADR 0035); the hub reads them through the export.
2. **Multi-tenant from the first migration.** Every user-owned table has `workspace_id` and `owner_user_id`,
   `NOT NULL` without a default, and every statement goes through a `Scope` (expense-tracker ADR 0003). In v1 every
   member of a workspace sees every product, policy and claim of that workspace (the owner's answer: shared within
   the family); a record is still owned by the member who entered it, for the audit and for forget.
3. **Sign-in with the hub's Keycloak realm, not Cloudflare Access.** Each app has a public client with PKCE in the
   hub realm, like flashy (ADR 0007). The site gets an Access `bypass` application so the zone's admins-only
   catch-all doesn't stand in front of it; Keycloak is the only gate. The app maps the token's `sub` to its own
   member row and the workspace the user chose.
4. **The export is the contract's**: `GET /api/hub/export?since=&limit=`, the same route, cursor, tombstones,
   bearer token and Access service token as expense-tracker's. The new entities and their privacy classes are
   contract v1 additions (task 076). Policy numbers, member and nominee names, vehicle registrations, serial numbers
   and support account ids are `identity`; sums, premiums, prices and bills `financial`; health cover details
   `health`; free-form coverage and notes `content`.
5. **Links are exact keys, written by the app that owns the record.**
   - A warranty (or product) holds `purchase_transaction_id`, the id expense-tracker gives the transaction, with
     the workspace it belongs to. A premium holds `payment_transaction_id` the same way. That key is the link;
     nothing matches by name or amount at read time.
   - The record's export carries it as a ref to another app's record (`kind: record`, the source, the entity and
     the id), which the graph resolves to the transaction's own entity row by its exact key (ADR 0012). The
     assistant then joins a product, its warranty and its purchase without guessing.
   - expense-tracker shows the other side (a warranty or policy badge on a transaction, and its link back) by asking
     each tracker for the links of the transactions on screen: `GET /api/links?transaction_ids=…` on the tracker,
     called from expense-tracker's Functions with a service token, the same shape as the hub's export (a bearer
     token of the tracker's plus an Access service token for that path only). expense-tracker stores no copy of the
     link, so there is one writer and nothing to keep in step.
   - **Add warranty** on a transaction opens warranty-tracker's new-product form with the price, date and shop
     filled in (a deep link carrying the transaction id; the tracker reads the values from expense-tracker, it does
     not trust the URL).
   - **A suggested match** comes from expense-tracker's `GET /api/matches?amount_minor=&date=&merchant=` (amount
     within a tolerance, date within days, merchant by its normalised name), called by the tracker's Functions with
     the same kind of service token. The user confirms a suggestion before the key is written.
6. **Workspace mapping across apps.** Each app keeps its own ids and maps them to the hub's (expense-tracker ADR
   0003, decision 2). A cross-app call names the hub workspace; each app answers only for the workspace that its
   token stands for. While expense-tracker is Access-only and has one workspace (until task 048), the links work
   for the owner's workspace only; for the family once expense-tracker is multi-tenant.
7. **Entry**: a manual form; a photo or PDF read by a local model and reviewed before saving (task 089, through the
   hub, ADR 0021); suggestions from the hub's Gmail reader (task 091, ADR 0010); and Add warranty from a
   transaction. No path saves a record the user hasn't confirmed.
8. **Reminders** (a warranty ending within 30 days, a policy renewal, a premium due) are computed by the hub from
   the records it already holds and shown in flashy's hub briefing; no push notifications in v1.

#### Considered options

1. **Two apps like expense-tracker** (chosen by the owner): each app does one job, can be shared or retired on its
   own, and follows a shape that is already built and tested.
2. **One app with two sections**: one repo, one sign-in and one D1, but a bigger app whose two halves change for
   different reasons, and the owner asked for two.
3. **Sections inside flashy, writing straight to the hub**: no new Pages projects, but the hub would become a writer
   of records, against ADR 0006 and homelab-gitops ADR 0035, and the data would have no home outside the homelab.
4. **Links by matching names and amounts at read time**: no stored key, but wrong answers when two purchases look
   alike, and nothing the user ever confirmed (against ADR 0012).
5. **A link table in expense-tracker written by the trackers**: badges without a cross-app read, but two writers of
   one fact and a second copy to forget.

#### Consequences

- Good: both apps reuse expense-tracker's code shape, tests and export; the contract validator checks them in CI
  from a vendored copy.
- Good: a link is one key that a person confirmed, so cross-source answers are exact and a forget of either side
  removes the link.
- Bad: product, warranty and policy metadata (not the documents) is in Cloudflare D1, like expense-tracker's
  (ADR 0009). The data policy (task 003) names both apps among the data kept in Cloudflare.
- Bad: expense-tracker gains two small server-to-server routes and an Access application for them, and its badges
  depend on the trackers being up (a badge that can't load is left out, never an error).
- Bad: until expense-tracker has sign-in and workspaces (task 048), the family sees the trackers but only the
  owner's workspace has links to transactions.

#### Related

- Warranty and insurance trackers
- [ADR 0006: Each source app becomes multi-tenant](#adr-0006)
- [ADR 0009: expense-tracker and [removed]-learning-app keep their data in Cloudflare D1](#adr-0009)
- [ADR 0012: Entities resolve by exact keys](#adr-0012)
- [ADR 0021: Documents stay on the homelab behind the hub](#adr-0021)
- [ADR 0023: The warranty tracker becomes a home inventory, and subscriptions, investments, vehicles and documents get apps of their own](#adr-0023) (amends this ADR)
- [ADR 0025: The hub's tracker apps sign in on their server](#adr-0025) (amends decision 3: confidential clients through each app's server, not public PKCE in the browser)
- [ADR 0026: The tracker apps take their workspaces and members from the hub](#adr-0026) (amends decisions 2 and 6: the apps' workspaces are the hub's, with the hub's ids, so nothing maps across apps)
- [ADR 0029: My Hub is the one app where each person manages their hub, and the tracker apps become its modules](#adr-0029) (amends this decision)

## ADR-0021: Documents stay on the homelab behind the hub, and the apps keep only a document id
{: #adr-0021 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-16 · `personal-hub`, `apps-personal-hub`, `infra-local`, `flashy`</span>

#### Context

The warranty and insurance trackers ([ADR 0020](#adr-0020)) hold papers:
bills, warranty cards, manuals, policy schedules, claim forms and their replies. They are photos and PDFs with
names, addresses, policy numbers and health details on them. The apps themselves run on Cloudflare Pages with D1,
which could store files in R2 or in D1 itself.

The owner decided on 2026-12-16 that documents are stored on the homelab only, never in Cloudflare storage, and go
through the hub: the hub API takes and serves them for the signed-in user's workspace, like flashy's forwarder does
for the rest of the hub. The hub's API is reachable publicly only through `hub.cloudutsuk.com`, whose Access
application admits flashy's service token and nothing else
([ADR 0015](#adr-0015)).

#### Decision

1. **No document byte is stored outside the homelab.** No R2, no D1 blob, no KV, no Cache API, no browser cache of a
   download (`Cache-Control: no-store`). The bytes pass Cloudflare in transit only (the app's Function and the
   tunnel), as answers already do.
2. **The hub owns the documents.** The hub API has `POST /v1/documents` (upload), `GET /v1/documents/{id}` (the
   bytes), `GET /v1/documents/{id}/meta`, `GET /v1/documents?record=<source>/<entity>/<id>` and
   `DELETE /v1/documents/{id}`. Each document row carries the workspace, the owner (the uploader), the visibility,
   the source app and the key of the record it belongs to, and is read under the same row-level security rule as
   the records. The store behind it is [ADR 0022](#adr-0022).
3. **The apps keep only a reference**: the hub's document id with its kind (bill, warranty card, manual, policy
   schedule, claim paper, other), a label, the content type, the size and the SHA-256, in D1. Their export carries a
   `document` record with that metadata and no content.
4. **Each app reaches the hub through its own forwarder**, the pattern flashy uses: a Pages Function under the app's
   own `/api/hub/` that adds the app's Access service token, passes the user's `Authorization` header and the body
   through unchanged and streams the answer back. The browser never calls `hub.cloudutsuk.com` and never sees the
   service token.
5. **The apps' tokens reach only their routes.** A second Access application on `hub.cloudutsuk.com/v1/documents`
   and `hub.cloudutsuk.com/v1/suggestions` admits the service tokens of flashy and of the two apps; the application
   for the rest of `/v1` stays flashy's alone. The hub API also checks the user token's client (`azp`) against the
   routes each app may call, so a token issued to warranty-tracker can't read the assistant's routes. This amends
   ADR 0015 for these paths; the rest of ADR 0015 stands.
6. **Uploads are checked on the server.** At most 15 MiB a file; PDF, JPEG, PNG, WebP and HEIC only, by their first
   bytes, not their name or declared type; images may be re-encoded and downscaled to the stored size; downloads go
   out as `Content-Disposition: attachment` with `X-Content-Type-Options: nosniff`, never rendered inline as HTML.
   A PDF is never parsed in the API process (extraction, task 089, runs it in its own worker).
7. **Forget and deletion follow the record.** Deleting a document in the app deletes it in the hub (through the
   forwarder, with the user's token). A tombstone of the record a document belongs to, a forget of the source, a
   member's removal or retention all delete its documents in the same transaction as the record's rows
   (architecture section 14).

#### Considered options

1. **On the homelab, behind the hub API** (chosen by the owner): one place for personal files, under the hub's
   rules for who reads what, forget and backup.
2. **Cloudflare R2 with signed URLs**: simplest for the apps and always up, but the owner ruled out Cloudflare
   storage for documents.
3. **Each app talks to a store on the homelab directly**: no change to the hub API, but each app would need its own
   way in through the tunnel and would enforce the workspace rules again.
4. **Documents in Google Drive or the user's mail**: nothing to store, but a third copy outside the homelab and a
   consent per user.

#### Consequences

- Good: a document is visible only to who may read its record, and forget removes it with the rest.
- Good: the extraction model (task 089) reads documents where they already are, on the homelab.
- Bad: uploads and downloads need the homelab up; the apps show "documents are unavailable" and keep working for
  everything else when it is down.
- Bad: three service tokens now reach part of the hub API; each is a Pages secret of production deployments only
  (as in ADR 0015) and rotated the same way.
- Bad: until task 058 (nightly backups) is built, documents have no backup, like the rest of personal-db.

#### Related

- Warranty and insurance trackers, tasks 082, 083, 084, 086, 089
- [ADR 0008: Personal data backups stay on the homelab](#adr-0008)
- Amends [ADR 0015](#adr-0015) for `/v1/documents` and `/v1/suggestions`

## ADR-0022: Documents are kept in a Garage bucket in the ai cluster, reached only by the hub API
{: #adr-0022 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-16 · `personal-hub`, `apps-personal-hub`, `infra-local`</span>

#### Context

[ADR 0021](#adr-0021) keeps the trackers' documents (bills, warranty cards, manuals,
policy schedules, claim papers) on the homelab behind the hub API, and the apps keep only a document id. It left
open where the bytes live. The first version of this ADR proposed `bytea` rows in personal-db, with a Garage bucket
in the `ai` cluster as the next step; on 2026-12-16 the owner chose the Garage bucket from the start.

The volumes are small: a family keeps a few hundred bills, cards and manuals and a few dozen policies, most under
2 MiB after an image is downscaled, so a few GiB at most for years. What matters:

- **Who reads what.** Records are read under Postgres row-level security in personal-db
  ([ADR 0011](#adr-0011), architecture section 9); a document must be
  readable by exactly who can read its record.
- **Forget** (architecture section 14): a forget, a tombstone, a member's removal or retention removes the record's
  documents too.
- **Backups**: personal data stays on the homelab ([ADR 0008](#adr-0008));
  personal-db's own backup (task 058) is not built yet.
- **Isolation**: nothing personal in a store, a key or a network path the platform shares (ADR 0011).

#### Decision

**The documents' bytes are objects in a Garage (S3-compatible) bucket in the `ai` cluster; their metadata are rows
in personal-db.**

1. **Its own Garage.** A single-node Garage (replication 1) in the `ai` cluster, namespace `personal-hub`, deployed
   from apps-personal-hub as its own app (`personal-documents`) beside personal-db and the personal Qdrant. Not the
   Garage on the DGX Spark that holds Velero's backups (mixing personal files with the platform's backups and keys
   is against ADR 0011), and nothing else on the platform uses this one: the hub is its only client.
2. **One bucket, one key.** The bucket `hub-documents`. The hub API holds the only access key that can use it,
   with read and write on that bucket and nothing more (not owner, no bucket creation). Objects are keyed
   `<workspace id>/<document id>`, the hub's own opaque ids, never a file name or a label. Each object carries its
   SHA-256, checked on every read.
3. **The hub API is the guard.** Row-level security can't reach into Garage, so the rule is held in two places
   that must agree: the document's metadata row in personal-db (workspace, owner, visibility, source, the record
   key, kind, label, content type, size, SHA-256) is read under the records' row-level security policies, and the
   API fetches an object only after that row was readable for the caller. No other process, user or app gets a
   key, and the network policy admits only hub-api to the S3 port.
4. **Keys in OpenBao.** Garage's RPC secret and admin token in `kv/ai/personal-hub/garage`; the hub's access key in
   `kv/ai/personal-hub/documents`, both generated by infra-local `host/personal-hub/configure-secrets.sh` (never
   printed) and read through ExternalSecrets. Garage's admin API is used only by a setup job of the hub's image
   (the layout, the bucket, importing the hub's key, its permissions; it changes only what is missing), so nobody
   runs commands inside the Garage pod.
5. **Forget spans two stores.** The metadata rows go in the same transaction as the record's rows; the object's
   delete goes through the outbox as a delete sink (like the embedding sink), so a forget that fails half-way is
   retried until the object is gone (task 083).
6. **Data on the homelab PC.** Garage's data and metadata belong in a host folder mounted into the `ai` node, as
   personal-db's are, so they outlive a recreation of the cluster. Adding a mount recreates `ai` (runbook,
   decision D2), so the folder waits for a planned recreation; until then Garage runs on a `local-path` volume
   inside the node, which a recreation empties. No document is uploaded before the move: the upload routes
   (task 083) open to the apps only once the data is on the host folder.
7. **Uploads start before backups (owner, 2026-12-16).** Documents are not backed up until personal-data backups
   (task 058) exist; uploads don't wait for them. Until then every app shows "Documents are not backed up yet" on
   its upload screen. Task 058 covers the bucket as well as personal-db: a copy to the same homelab disk, with a
   read-only key of its own. Garage is not in Velero's backups (no volume annotation): those go to the platform's
   store on the Spark, with the platform's keys (ADR 0011).
8. **One interface.** The hub reads and writes through `DocumentStore` (`put`, `get`, `delete`, `usage`, `check`;
   `personal_hub.documents`), with the Garage implementation and an in-memory one for tests, so the store can change
   without a change to the routes or the apps.

Limits: 15 MiB a file (ADR 0021), 2 GiB a workspace to start (a setting), counted from the metadata rows and
checkable against the bucket (`usage`).

#### Considered options

1. **A Garage bucket in `ai`** (chosen by the owner): made for files, streams, keeps personal-db and its dumps to
   records only, scales to anything a family keeps. Bad: a new service with its own keys, network policy, metrics
   and backup; the hub API is the only guard under the metadata; forget spans two stores.
2. **`bytea` rows in personal-db** (this ADR's first proposal): no new service, row-level security, forget and
   backups as they are. Bad: the database and its nightly dumps grow with the files; a download holds a database
   connection while it streams; not for large media.
3. **Postgres large objects** in personal-db: streaming reads, but `pg_largeobject` has no row-level security.
   Rejected.
4. **Garage's data inside personal-db's host folder** (a sibling of `pgdata`): no new mount, so no recreation of
   `ai`. Rejected: Postgres's pod mounts that folder, so each could rename the other's files, and a backup or a
   restore of one sweeps the other.
5. **A volume on the hub API's pod**: plain files, but a stateful API (one replica) with forget, backup and access
   rules by hand.
6. **The Garage on the DGX Spark that holds Velero's backups**: already running, but against ADR 0011. Rejected.
7. **Cloudflare R2**: ruled out by the owner (ADR 0021).

#### Consequences

- Good: personal-db and its dumps stay small; documents stream from a store made for them; the hub API's code
  sees only `DocumentStore`.
- Good: a recreated or emptied Garage is set up again by the setup job with the same bucket and key; only the
  objects themselves are data.
- Bad: the read rule lives in the API, not in the database: the leak and inference tests must cover the document
  routes (task 083), and a bug there is not caught by row-level security.
- Bad: one more service in `ai` to run, watch (its metrics go to the monitoring pack) and upgrade.
- Bad: until task 058 the documents have no backup, and the apps say so; until the host folder is mounted, the
  documents would not survive a recreation of `ai`, so uploads wait for it.
- Bad: forget is two steps (rows now, the object through the outbox), so for a short time an object can outlive
  its row; nothing can read it then, since every read starts from the row.

#### Related

- Warranty and insurance trackers, tasks 082, 083, 058
- [ADR 0021: Documents stay on the homelab behind the hub](#adr-0021)
- [ADR 0011: Personal data is isolated from the platform](#adr-0011)
- [ADR 0014: The personal Qdrant keeps its index inside the node](#adr-0014)
- [ADR 0032: The backups, the bucket's read-only key and when `backed_up` turns on](#adr-0032)
- Runbook first-deploy.md, "The document store"
- [ADR 0031: The intake worker is a CronJob with its own image](#adr-0031) (decision 3 amended: the intake worker reads with the same key)

## ADR-0023: The warranty tracker becomes a home inventory, and subscriptions, investments, vehicles and documents get apps of their own
{: #adr-0023 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-16 · `personal-hub`, `home-inventory`, `insurance-tracker`, `subscription-tracker`, `investment-tracker`, `expense-tracker`, `flashy`, `infra-local`, `infra-github`</span>

#### Context

[ADR 0020](#adr-0020) planned two new source apps on 2026-12-16, a
warranty tracker and an insurance tracker, with working names. The same day, before any repo existed, the owner
made more decisions:

1. The warranty tracker should keep every device and household product the family owns, not only what is under
   warranty: phones, TVs, monitors, laptops, appliances and network gear, where each one is, who uses it, whether it
   is in use, spare, lent, sold or recycled, and what was done to wipe it. A warranty is one fact about a device.
2. Subscriptions and recurring plans (OTT, internet, mobile, domains, cloud, software) need a tracker of their own,
   with prices over time and the dates to renew or cancel by, linked to the payments expense-tracker already holds.
3. Investments (bank accounts, FDs, PPF and EPF, mutual funds, stocks, NPS, gold) need a tracker of their own, with
   values over time, maturities and nominees, linked to the contributions and redemptions in expense-tracker.
4. Vehicles need a tracker of their own: registration, service history, odometer and fuel logs, tyres and battery,
   PUC, fitness and permit dates, and their papers, linked to fuel, service and toll payments, to the motor policy
   in insurance-tracker and optionally to the home inventory.
5. Important personal and household documents (passport, Aadhaar, PAN, driving licence, voter id, birth and
   marriage certificates, property papers, rent agreements, education certificates) need a tracker of their own,
   per family member: number, dates, issuing authority, where the original is kept, and a scan.
6. expense-tracker gets a Transfers and investments category kept out of spending totals, and investment
   contributions show there with a badge that opens the holding.

The repos are created by IaC: `home-inventory` and `infra-home-inventory` (renamed from the warranty tracker's),
`subscription-tracker` and `infra-subscription-tracker`, `investment-tracker` and `infra-investment-tracker`,
`vehicle-tracker` and `infra-vehicle-tracker`, `document-tracker` and `infra-document-tracker`. The
insurance tracker keeps its name and `insurance.cloudutsuk.com`.

#### Decision

1. **The warranty tracker is the home inventory.** The app is `home-inventory` at `inventory.cloudutsuk.com`. Its
   record is the device (a product): model, serial number, IMEI and MAC addresses, room or location, the members who
   use it, its state (in use, spare, lent, sold, recycled; a wipe and reset checklist when it is sold or recycled),
   its accessories and spare parts, and links to firmware or OS updates. Its warranties and extended warranties, the
   bill, warranty card, manual, customer support instructions and the service log hang off the device. Everything
   else ADR 0020 decided for the warranty tracker (the shape, tenancy, sign-in, export, the link to the purchase
   transaction, reminders) holds for home-inventory.
2. **A subscription tracker is a source app of its own**: `subscription-tracker` at `subscriptions.cloudutsuk.com`,
   shaped as ADR 0020 decisions 1 to 4 say (Pages, Functions and D1, multi-tenant, Keycloak hub-realm sign-in,
   shared in the family workspace, the record contract's export). It keeps each subscription's plan, price and price
   history, billing cycle, renewal date, cancel-by date and payment method (a label, never a card number). Its
   payments are links to expense-tracker transactions by their exact ids, both ways, as ADR 0020 decision 5 says;
   the suggestions come from expense-tracker's recurring transactions and the user confirms each one.
3. **An investment tracker is a source app of its own**: `investment-tracker` at `investments.cloudutsuk.com`, the
   same shape. It keeps accounts and holdings of every kind above, their values over time, maturity dates and the
   nominees on each account; contributions, redemptions, interest and dividends link two ways to expense-tracker
   transactions by exact ids. Values are entered by hand in v1; statements read by a local model come later (task
   107); there are no live broker or bank APIs in v1.
4. **A vehicle tracker is a source app of its own**: `vehicle-tracker` at `vehicles.cloudutsuk.com`, the same
   shape. A vehicle holds its registration, make, model and purchase, service history (date, odometer, workshop,
   work done, cost), odometer and fuel logs, tyres and battery, PUC, fitness and permit dates; its papers (RC, PUC,
   service bills) are documents in the homelab store. Fuel, service and toll payments link two ways to
   expense-tracker by exact ids; the vehicle links to its motor policy in insurance-tracker and, optionally, to its
   home-inventory item. Reminders: a service due by date or kilometres, PUC, fitness and insurance renewal.
5. **A document tracker is a source app of its own**: `document-tracker` at `documents.cloudutsuk.com`, the same
   shape. Each family member's documents with number, issue and expiry dates, issuing authority, where the original
   is kept, and a scan in the homelab store only. Reminders: passport, licence and rent agreement renewals. Whether
   identity document numbers are kept in D1 at all is open (decision 8).
6. **expense-tracker counts transfers apart**: a Transfers and investments category is left out of spending totals
   and budgets, and an investment contribution shows there with a badge that opens its holding.
7. **Sensitive ids are masked with an eye to reveal** on the apps' own screens and in the hub: serial numbers, IMEI
   and MAC addresses, account and folio numbers, policy numbers, registration numbers, document numbers and nominee
   names, all classed `identity` in the contract.
8. **Identity document numbers** (Aadhaar, passport, PAN) are, for now, masked in D1 like the other sensitive ids.
   The plan recommends keeping them off Cloudflare altogether, only in the hub on the homelab, with D1 holding a
   masked form (the last four characters) and the hub the full number: they are the most harmful numbers to leak,
   they can't be changed after a leak, the app never needs them for its own logic (dates, reminders and links work
   without them), and D1 is outside the homelab, where ADR 0021 keeps the documents. The owner decides before the
   document tracker's first migration (task 116).
9. **The contract grows in a task of its own** (task 094) after task 076: device fields on `product`, and
   `subscription`, `subscription_price`, `subscription_payment`, `investment_account`, `holding`, `valuation`,
   `investment_movement`, `vehicle`, `vehicle_service`, `vehicle_log` and `personal_document`.
10. **Reminders** for subscription renewals, price increases and cancel-by dates, investment maturities and
   renewals, vehicle services and renewals, and document expiries come from the hub's reminders route and show in flashy's hub briefing, as ADR 0020 decision 8 says.
11. **Home Assistant and the router are a future source** of devices (what is on the network, by MAC address), not
   planned now.

#### Considered options

1. **Six apps, one job each** (chosen by the owner): each follows expense-tracker's shape, can be shared or retired
   on its own, and links to the others only by exact ids.
2. **Subscriptions inside expense-tracker** (recurring transactions with a plan attached): no new app, but
   cancel-by dates, plans and price history are not transactions, and expense-tracker's scope would grow.
3. **Investments inside expense-tracker** (its planned v2 investment snapshots): one app for money, but holdings,
   nominees and maturities are a different record with different sensitivity, and the owner asked for an app.
4. **Vehicles inside home-inventory**: one app for things the family owns, but services by kilometres, fuel logs,
   PUC and fitness dates are a different record; the optional link keeps a vehicle visible in the inventory.
5. **Personal documents inside the hub only** (no app): the safest home for the numbers, but no screen to keep
   where the originals are or to add a scan, and the owner asked for an app. Decision 8 keeps this option open for
   the numbers alone.
6. **Keep the warranty tracker narrow and add an inventory later**: smaller first app, but the same device would be
   entered twice, and a warranty without its device has nothing to hang the service log, state or wipe on.

#### Consequences

- Good: a device, its warranty and its purchase are one record and one link; the inventory is useful after the
  warranty ends (who has the old phone, was it wiped).
- Good: subscriptions, investments, vehicles and documents reuse the shape, tests and export the first two apps build, so each is mostly
  its own schema and screens.
- Bad: six apps means six Pages projects, six Keycloak clients, six sets of export secrets and six sources in the
  collector, each set up by hand from the same pattern.
- Bad: investment account and folio numbers and nominees are kept in Cloudflare D1 like expense-tracker's account
  numbers (ADR 0009), masked and classed `identity`; the data policy (task 003) names the new apps.
- Bad: expense-tracker gains more badges and match filters; a badge that can't load is left out, never an error.
- Open: where identity document numbers are kept (decision 8).
- Open: whether expense-tracker's planned v2 investment snapshots are dropped in favour of investment-tracker (the
  plan assumes yes).

#### Related

- Home inventory, insurance, subscription, vehicle, investment and document trackers
- [ADR 0020: Warranty and insurance are two apps shaped like expense-tracker](#adr-0020) (amended by this ADR)
- [ADR 0021: Documents stay on the homelab behind the hub](#adr-0021)
- [ADR 0012: Entities resolve by exact keys](#adr-0012)
- [ADR 0024: Identity document numbers are stored masked in D1](#adr-0024) answers decision 8 (owner, 2026-12-16). The owner also confirmed on 2026-12-16 that expense-tracker's planned v2 investment snapshots are dropped in favour of investment-tracker (the second *Open* consequence).
- [ADR 0025: The hub's tracker apps sign in on their server](#adr-0025): the six apps sign in through their own server as confidential clients (amends ADR 0020 decision 3, which this ADR reuses).
- [ADR 0029: My Hub is the one app where each person manages their hub, and the tracker apps become its modules](#adr-0029) (amends this decision)

## ADR-0024: Identity document numbers are stored masked in D1 like the other sensitive ids
{: #adr-0024 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-16 · `personal-hub`, `document-tracker`</span>

#### Context

[ADR 0023](#adr-0023) decision 8 left open where document-tracker keeps
identity document numbers (Aadhaar, passport, PAN): masked in Cloudflare D1 like the other sensitive ids (the
default), or only in the hub on the homelab with D1 holding the last four characters (the plan's recommendation).
The recommendation weighed that these numbers are the most harmful to leak and can't be changed after a leak, that
document-tracker needs them for none of its own logic, and that the scans are already on the homelab only (ADR
0021). Against it: revealing a number would need the homelab up, and the app would have two stores for one record.

The apps built since keep their sensitive ids the same way: home-inventory (serial numbers, IMEI and MAC addresses)
and insurance-tracker (policy numbers, registrations, names) store them in D1, send them out of the API only masked,
reveal one value at a time through an audited, rate-limited route, and export them classed `identity` (their ADRs
0004). The owner answered on 2026-12-16.

#### Decision

1. Identity document numbers (Aadhaar, passport, PAN, and the other numbers document-tracker keeps) are stored in
   document-tracker's D1 like every other sensitive id: masked in every API answer, revealed one value at a time
   with the eye through an audited, rate-limited route, and exported classed `identity` (contract
   `personal_document`). They are not moved to the homelab.
2. ADR 0023 decision 8 is answered by this ADR; the rest of ADR 0023 stands. The scans stay on the homelab only
   (ADR 0021).

#### Considered options

1. **Masked in D1, like the other sensitive ids** (chosen by the owner): one store per app, the same masking,
   reveal and export code as home-inventory and insurance-tracker, and a reveal that works when the homelab is down.
2. **Only in the hub on the homelab, D1 keeping the last four characters** (the plan's recommendation): the numbers
   never reach Cloudflare, but every reveal needs the homelab and the hub API, and document-tracker would be the
   only app with a second store.
3. **Not kept at all, only the scan**: nothing to leak, but no number to quote without opening the scan.

#### Consequences

- Good: document-tracker is built like the apps before it (task 116 starts from home-inventory's masking, reveal
  and export), and a number can be revealed from anywhere the app opens.
- Bad: the most harmful numbers the family has are in Cloudflare D1, protected by the app's sign-in, server-side
  masking and the audit of each reveal, not by staying on the homelab. The data policy (task 003) names them with
  expense-tracker's account numbers (ADR 0009).
- Bad: a leak of the D1 database would expose them in clear; encryption at rest before the first outside family
  joins (task 059) covers them with the rest.

#### Related

- Home inventory, insurance, subscription, vehicle, investment and document trackers
- [ADR 0023: The warranty tracker becomes a home inventory](#adr-0023) (decision 8, answered here)
- [ADR 0021: Documents stay on the homelab behind the hub](#adr-0021)
- [ADR 0009: expense-tracker keeps its data in Cloudflare D1](#adr-0009)

## ADR-0025: The hub's tracker apps sign in on their server, and the browser keeps only a session cookie
{: #adr-0025 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-16 · `personal-hub`, `home-inventory`, `insurance-tracker`, `subscription-tracker`, `vehicle-tracker`, `investment-tracker`, `document-tracker`, `infra-local`, `infra-openbao`</span>

#### Context

[ADR 0020](#adr-0020) decision 3 gave each tracker app a **public**
Keycloak client with PKCE in the hub realm (issuer `https://auth.cloudutsuk.com/realms/hub`), like flashy
([ADR 0007](#adr-0007)). The browser does the whole flow itself: it fetches the realm's
discovery document, navigates to the authorization endpoint, and then calls the token endpoint with `fetch` to swap
the code for tokens, which it keeps. home-inventory (`inventory.cloudutsuk.com`), insurance-tracker and
subscription-tracker are live this way; vehicle-, investment- and document-tracker are still to be built.

On 2026-12-16 the owner could not sign in to home-inventory from their phone with Tailscale on. On the tailnet,
`auth.cloudutsuk.com` resolves to a private address, and Chrome's **Local Network Access** rule stops a page served
from a public address from calling a private one. The fetch to discovery fails with:

> blocked by CORS policy: Permission was denied for this request to access the `local` address space

The same day it was reproduced with Playwright: with the issuer resolving privately the fetch was blocked; with the
public address the same flow went on to Google. Keycloak logged nothing from the phone, because no request left the
browser. Job-hunter, behind the same Keycloak, works on the same phone: its server does the code exchange and the
browser only navigates, and top-level navigation is not subject to the rule.

So any app whose browser code calls the issuer with `fetch` breaks for every member whose device resolves the issuer
privately, and fixing it per device does not scale to a family.

#### Decision

1. **Backend for frontend (BFF).** Each tracker app's Pages Functions run the OpenID Connect authorization code flow
   themselves, with PKCE, `state` and `nonce`, as a **confidential** client in the hub realm. The browser only
   navigates (to the app's login route, then Keycloak, then back to the app's callback); it never calls Keycloak with
   `fetch` and never sees a token.
2. **The client secret** is generated per app and kept in OpenBao at `kv/host/personal-hub/oidc/<app>`; a host
   script in infra-local copies it to the Pages project's secret `OIDC_CLIENT_SECRET`. It never enters a repository.
3. **Tokens stay on the server.** The access, refresh and ID tokens are kept in the app's D1, in a session row keyed
   by a random session id. The browser holds only a `__Host-session` cookie: `HttpOnly`, `Secure`,
   `SameSite=Lax`, `Path=/`, no `Domain`.
4. **Routes** (the same in every app):
   - `GET /api/auth/login` starts the flow (optional `returnTo`, same-origin paths only; optional `max_age`);
   - `GET /api/auth/callback` checks `state`, swaps the code with the verifier and the secret, checks the ID
     token's `nonce`, issuer and audience, creates the session and sets the cookie;
   - `POST /api/auth/logout` deletes the session row, clears the cookie and sends the browser to Keycloak's end
     session endpoint;
   - `GET /api/auth/session` tells the UI who is signed in (user id, name, workspace), never a token.
5. **Refresh happens on the server**: a request with an expired access token uses the stored refresh token; if that
   fails, the session is deleted and the API answers 401, and the UI sends the user to `/api/auth/login`.
6. **CSRF**: every state-changing request (`POST`, `PUT`, `PATCH`, `DELETE`) must carry an `Origin` equal to the
   app's own origin, on top of `SameSite=Lax`.
7. **Machine endpoints keep their tokens**: `/api/hub/export` and `/api/links` still take their bearer and Access
   service tokens (ADR 0020 decision 4); the session cookie is not accepted there, and a bearer token is not accepted
   on the user routes.
8. **The masked-id reveal step-up** (ADR 0023 decision 7) sends the user through `/api/auth/login` with `max_age`,
   so Keycloak asks again, and the callback records the new `auth_time` on the session.
9. **Rollout**: home-inventory is the reference implementation; insurance-tracker and subscription-tracker copy it;
   vehicle-, investment- and document-tracker are built with it from their first commit. Each client's redirect URI
   becomes `https://<host>/api/auth/callback`; the old `https://<host>/` redirect is removed once the app has moved.

This amends ADR 0020 decision 3 (and ADR 0023, which reuses it for the four later apps): the apps still sign in
with the hub realm behind an Access `bypass` application, but as confidential clients through their own server,
not as public clients in the browser.

#### Considered options

1. **Keep browser PKCE and fix DNS** (tailnet split DNS so the issuer resolves publicly on every device): no code
   change, but fragile: it has to hold on every member's device and network, the next private-address rule in a
   browser breaks it again, and tokens stay in the browser.
2. **Proxy only discovery and the token call through the app** (the browser calls `/api/oidc/token` on its own
   origin): fixes the blocked fetch with a small change, but tokens still live in the browser's storage, open to any
   script injection, and the app still runs a public client.
3. **Backend for frontend** (chosen): the browser only navigates, so the private-address rule never applies; tokens
   never reach the browser; the client is confidential; this is what the current IETF guidance for browser-based apps
   (OAuth 2.0 for Browser-Based Applications) recommends first, and it is the shape job-hunter already uses
   successfully.

#### Consequences

- Good: sign-in works on any device, whatever the issuer resolves to; Keycloak sees a normal confidential-client
  exchange.
- Good: no token in browser storage; an XSS can act within a session but cannot steal a token to use elsewhere.
- Good: one auth module, written once in home-inventory and copied, with the same routes and tests in every app.
- Bad: each app gets a D1 sessions table, a secret per app in OpenBao and Pages, and a rotation step in the runbook.
- Bad: the cutover of each live app is a realm change, a secret copy and a deploy in order; a member signed in the
  old way signs in once more.
- Bad: every API call needs a session lookup in D1 (one indexed read).
- Open: flashy (ADR 0007) and the other hub-realm browser clients sign in the same old way and may hit the same
  block; they are not changed by this decision.

#### Related

- Task 122: the tracker apps sign in on their server
- Home inventory, insurance, subscription, vehicle, investment and document trackers
- [ADR 0020: Warranty and insurance are two apps shaped like expense-tracker](#adr-0020) (decision 3 amended by this ADR)
- [ADR 0023: The warranty tracker becomes a home inventory, and subscriptions, investments, vehicles and documents get apps of their own](#adr-0023)
- [ADR 0007: Flashy is public with Keycloak as the only gate](#adr-0007)
- Runbook: the tracker apps (the cutover and the troubleshooting entry)
- [ADR 0026: The tracker apps take their workspaces and members from the hub](#adr-0026) (amends decision 4: the session names the hub's workspace, read from the hub at sign-in)
- [ADR 0029: My Hub is the one app where each person manages their hub, and the tracker apps become its modules](#adr-0029) (amends this decision)
- [ADR 0028: Flashy signs in once, on its server](#adr-0028) (answers the *Open* item: flashy moves to this pattern)

## ADR-0026: The tracker apps take their workspaces and members from the hub, and keep no invites of their own
{: #adr-0026 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-17 · `personal-hub`, `home-inventory`, `insurance-tracker`, `subscription-tracker`, `vehicle-tracker`, `investment-tracker`, `document-tracker`, `infra-local`, `apps-personal-hub`</span>

#### Context

Each tracker app (home-inventory, insurance-tracker and subscription-tracker live on Cloudflare Pages;
vehicle-, investment- and document-tracker to come) keeps its own workspaces, members and one-time invite links
(each app's ADR 0003 decision 4, ADR 0002). The family therefore has one workspace and one invite in the hub
(flashy's family screen) and another in every app: six apps mean six more invites to send and six member lists that
drift apart. The hub's export settings of each app (`HUB_WORKSPACE_ID`, `HUB_OWNER_USER_ID`, its ADR 0005) exist only
to map an app's own ids to the hub's.

Each app's ADR 0003 considered "workspaces from the hub" (option 3) and deferred it until the hub exposes them.
Since [ADR 0025](#adr-0025) every app signs in on its server: its Pages Functions hold
the user's access token (audience: the app's own client) server-side. The hub API is reached from Cloudflare only
through `hub.cloudutsuk.com`, behind an Access application that admits service tokens
([ADR 0015](#adr-0015)); task 083 already plans the apps' own
service tokens and forwarders for the document routes. No member has created a workspace in an app yet (checked with
the owner, 2026-12-17), so the apps' tenancy tables hold nothing to move.

The owner decided on 2026-12-17 that the apps stop keeping their own workspaces and invites.

#### Decision

1. **The hub is the only place workspaces, members, roles and invites are made.** An app never shows "create a
   workspace" or an invite link; one hub invite (flashy, [ADR 0017](#adr-0017))
   covers every app.
2. **The user's own token proves the user.** Each tracker client in the hub realm gets a second audience mapper,
   `personal-hub-api`, next to its own (infra-local `configure-realm.sh`). The app's server sends the access token
   it already holds (ADR 0025) to the hub unchanged, as `Authorization: Bearer`. The browser never sees it.
3. **The hub limits what an app's token may do.** A token whose `azp` is a tracker client (the six built into the
   hub API, plus `PERSONAL_HUB_API_APP_CLIENTS`) may call only the app routes: today `GET /v1/me/workspaces`, later
   task 083's document routes. Every other route answers 403 `client_not_allowed` before it runs. So adding the
   hub's audience to an app's token gives that app the user's memberships and nothing more (no records, no
   assistant, no reveal, no invites).
4. **The route:** `GET /v1/me/workspaces` → `{"items": [{"workspace_id", "name", "role"}], "count"}`: the caller's
   own memberships, read-only, scoped by the token's `sub` and nothing else. No other member is named. The name is
   in clear (unlike `/v1/me`, where it is masked as `identity`): it is the family's label for its own workspace,
   which the app shows as the workspace's title. A person the hub has never seen gets an empty list.
5. **The way in:** `hub.cloudutsuk.com` through the existing tunnel, and an Access application for the app routes
   (`hub.cloudutsuk.com/v1/me/workspaces`, then task 083's paths) that admits **one service token per app**
   (`<app>-hub`), each in OpenBao at `kv/host/personal-hub/hub-access/<app>` and copied to the app's Pages
   production secrets `HUB_ACCESS_CLIENT_ID` and `HUB_ACCESS_CLIENT_SECRET`. The rest of `/v1` still admits only
   flashy's token. Each app's server also needs `HUB_API_URL` (`https://hub.cloudutsuk.com`). The service token says
   which app is calling; the user's token says who for; both are needed.
6. **At sign-in, and every 15 minutes of a session,** the app's server asks the hub and makes its local copy match:
   - each hub workspace becomes the app's workspace **with the hub's id** (`ws_…`): created when missing, renamed
     when the name changed. The app's user row stays keyed by `sub`;
   - the member's role maps as: `owner` → `owner`, `adult` → `adult`, `viewer` → `viewer`, `child` → `viewer`
     (a child reads the family's records in the apps and changes none in v1);
   - a membership the hub no longer lists is ended in the app: the person loses access at once; the records they
     entered stay with the workspace (they are shared within the family, ADR 0020 decision 2) and go only through
     a forget, as before. A workspace the person was the last member of in the app is left, not deleted;
   - the session holds the hub's list and the time it was read. With no hub workspace, the app shows "Ask the
     family's owner for an invite in the hub", with a link to flashy, and nothing else.
7. **When the hub can't be reached** (a timeout, 5xx, or Access refusing), the app keeps the last membership it read
   for that person for **24 hours** from that read and serves from it; after that it answers 503 with "The family
   hub can't be reached" and asks again on the next request. A 401 from the hub ends the app session (sign in
   again); a 403 is a configuration fault, logged, and treated like an outage. The app never widens access from its
   copy: an outage can only keep, never add, a membership.
8. **The apps' tenancy tables change** in one migration per app: `workspaces.id` and `members.workspace_id` hold the
   hub's id, `members` gains `synced_at`, the `invites` table and the create-workspace and invite routes and screens
   go. No data moves (there is none); a workspace made by hand before the migration is dropped by it.
9. **Export settings:** since an app's workspace id *is* the hub's, nothing maps. `HUB_WORKSPACE_ID` goes;
   `HUB_EXPORT_WORKSPACE_ID` holds the hub's workspace id, and `HUB_OWNER_USER_ID` (the member's `sub`, which the
   app stores as is) stays as the one member the export token serves (each app's ADR 0005 decision 1: a source is
   one member's connection to one app). `LINKS_WORKSPACE_ID` (expense-tracker's link calls) is the hub's id too, so
   ADR 0020 decision 6's mapping across apps is gone for the trackers.

This amends ADR 0020 decisions 2 and 6 (the apps' workspaces and the mapping across apps), ADR 0015 (a second Access
application on the hub's name admits the apps' tokens for the app routes only), ADR 0025 decision 4 (`/api/auth/session`
names the hub's workspace), and supersedes decision 4 of each tracker app's ADR 0003 (option 3 is now taken) and the
mapping part of its ADR 0005 decision 1.

#### Considered options

1. **Add the hub's audience to the apps' tokens and limit them by client** (chosen): no new grant and no new
   Keycloak feature; the user's token travels from the app's server only; the hub's rule (the identity is the
   token's) stays whole; the `azp` limit means the extra audience opens one route.
2. **Keycloak token exchange** (the app's server swaps its token for one with the hub's audience): the cleanest
   token per hop, but needs the exchange feature and its permissions per client in the realm, one more Keycloak call
   per check, and gives no more safety than option 1's `azp` limit, since the hub would still have to know which
   app asked.
3. **The app's service token plus the user's `sub`**: simplest to call, but then any app (or a leak of its token)
   can ask for anyone's memberships by naming a `sub`; the hub would trust a user id from a header, which its first
   rule forbids.
4. **Workspaces as a claim in the token** (a Keycloak mapper reading the hub's membership): Keycloak does not hold
   the hub's members, and a stale token would carry a removed member until it expires.

#### Consequences

- Good: one invite for the family in one place; a removal or a role change in the hub reaches every app within 15
  minutes, or at the next sign-in.
- Good: the apps' and the hub's workspace ids are the same, so exports, cross-app links and the assistant join by the
  same key, and three export settings per member become two.
- Good: an app's token gets only the membership route; the route names only the caller.
- Bad: sign-in now depends on the hub (on the homelab) as well as Keycloak: covered for 24 hours by the last read,
  not beyond it. A new member can't use an app while the hub is down.
- Bad: one more service token per app to create, store, copy and rotate every year (runbook), and a second audience
  mapper per tracker client.
- Bad: a child is read-only in every app in v1; giving a child their own records there is a later decision.
- Open: expense-tracker (the older sibling) keeps its own workspaces for now (its task 048); it can move the same way
  later with its own client in this list.

#### Related

- Task 123: the hub's workspaces for the tracker apps
- [ADR 0025: the tracker apps sign in on their server](#adr-0025)
- [ADR 0020: warranty and insurance are two apps shaped like expense-tracker](#adr-0020) (decisions 2 and 6 amended)
- [ADR 0015: the hub API is public only to flashy's service token](#adr-0015) (amended)
- [ADR 0006: each source app becomes multi-tenant](#adr-0006)
- [ADR 0023: the warranty tracker becomes a home inventory](#adr-0023)
- The hub API: `GET /v1/me/workspaces`
- Runbook: the tracker apps, section *Workspaces from the hub*
- [ADR 0029: My Hub is the one app where each person manages their hub, and the tracker apps become its modules](#adr-0029) (amends this decision)

## ADR-0027: Document intake: one reader routes an uploaded document to its tracker, matches it to existing entries and links it across the apps
{: #adr-0027 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-17 · `personal-hub`, `flashy`, `home-inventory`, `insurance-tracker`, `subscription-tracker`, `vehicle-tracker`, `investment-tracker`, `document-tracker`, `expense-tracker`, `apps-personal-hub`, `infra-local`</span>

#### Context

The family's paper arrives as photos and PDFs: bills and invoices, warranty cards, policy schedules and renewal
notices, subscription receipts and mails, vehicle papers (RC, PUC, motor insurance) and identity documents. Each
belongs to one of seven trackers (home-inventory, insurance-tracker, subscription-tracker, vehicle-tracker,
investment-tracker, document-tracker, expense-tracker), and most of them also touch a record in another one: a TV
in the inventory and its purchase in expense-tracker, a subscription and its monthly payments, a policy and its
premiums, a vehicle and its motor policy.

The plan so far had pieces of this, each on its own: task 089 reads a stored document with a local vision model and
each app shows a review screen; task 091 turns Gmail mails into suggestions per app; tasks 080, 087, 097, 103 and
111 suggest links from expense-tracker's `GET /api/matches` and the user confirms each. Nothing decided which
tracker a document goes to, whether it is new, a renewal of an entry already kept or a copy of one, or how a
proposal reaches an app's D1 once it is confirmed.

The owner decided on 2026-12-17:

- **Upload in both places**: one "Add from a document" inbox in flashy, the hub's front end, that routes a document
  to the right tracker, and an upload button in each app for its own kinds. The same reader is behind both.
- **Matching**: the hub proposes "update this existing entry" or "new entry" and the links it found. Exact matches
  (the same serial number, the same transaction id, the same amount on the same date) are linked automatically and
  shown to the owner afterwards with an undo; everything else waits for confirmation. A new entry is never created
  without confirmation.

Standing decisions this builds on: documents live on the homelab only (ADR 0021) in a Garage bucket in `ai` (ADR
0022), and uploads stay off until the bucket's data is on its host folder (ADR 0022 decision 6, an owner sudo step);
only local models read personal data, and only demo data goes to a model during development and evaluation;
sensitive ids are masked and classed `identity` (ADR 0024); entities resolve by exact keys (ADR 0012); the hub is the
only Gmail reader (ADR 0010); the apps sign in on their server (ADR 0025) and take their workspaces and members from
the hub (ADR 0026, tasks 123 to 129).

#### Decision

### 1. One pipeline, in the hub, on the homelab

| Step | What happens | Where it runs |
|---|---|---|
| Upload | The browser sends the file to its own app's Function (flashy's or a tracker's), which forwards it with the user's token and the app's service token to `POST /v1/intake` | App Function (transit only), hub API |
| Store | The hub checks the file (ADR 0021 decision 6), writes the bytes to Garage and a `hub.documents` row with no record yet (`status = inbox`), and queues an intake job | Hub API |
| Classify | The worker decides the document's kind (bill, warranty card, policy schedule, renewal notice, premium receipt, subscription receipt, RC, PUC, ID document, statement, other) and so its tracker and entity; an upload from an app's button carries that app's kinds as a hint | Extraction worker |
| Extract | The kind's extractor reads the fields of the contract entity it maps to (product, warranty, insurance_policy, premium, subscription, subscription_payment, vehicle, personal_document, holding, transaction), with a confidence per field and the page it came from; one bill with several items gives one proposal per item | Extraction worker, local model through the gateway |
| Match | The worker looks for the entry in the hub's copy of the apps' records (the collector's records in personal-db, read under the uploader's row-level security): same entry, a renewal or update of one, a duplicate, or none; and the links to records in other apps | Extraction worker |
| Propose or auto-link | The worker writes one suggestion per proposal (decision 4); exact links and the document's attachment to an exactly matched record are applied at once (decision 3) and recorded in the audit | Extraction worker |
| Confirm | The user accepts (after correcting fields and picking a candidate), re-routes or dismisses, in flashy's inbox or the app's suggestions list, which call the same hub routes | flashy or the app, hub API |
| Write | The hub's applier calls the owning app's machine write route `POST /api/hub/apply` (decision 2); the app validates, writes to its D1 and answers the record's id; the hub then sets the document's record | Extraction worker, app Function |

The extraction worker is a separate deployment in the personal namespace of `ai` (task 089), never the API process:
it is the only process that parses a PDF or an image. Jobs are queued in personal-db and run one at a time per
model, behind the model gateway's local-only key; a busy or cooling gpu cluster delays a job, it never fails it.

### 2. Writes go to each app through a machine write route, not a pull

Each tracker app gains `POST /api/hub/apply`, guarded like `/api/hub/export` and `/api/links` (ADR 0020 decision 4,
ADR 0025 decision 7): its own bearer token (not the export's) and an Access service token for that path only. The
body is one typed operation: `create` an entity, `update` named fields of a record (with the `updated_at` the
proposal saw), `link` or `unlink` an exact key between two records, `attach` or `detach` a document, or `revert` an
earlier operation. Every operation carries the suggestion id (the idempotency key: a repeat answers the first
result), the workspace and the confirming member (or `auto` for an automatic link). The app checks the member
against its workspace's members from the hub (ADR 0026), validates the fields with its own rules, writes, keeps an
`applied_operations` row with the prior values so `revert` can restore them, and answers the record's id. A stale
`updated_at` is refused with 409 and the hub matches the suggestion again.

The app's own suggestions list calls the hub's accept route like flashy does, so there is one write path, through
the same applier, whoever confirms.

Pulling accepted suggestions from the app was rejected: Pages Functions have no schedule, so an accepted suggestion
(and every automatic link) would sit unwritten until someone opened that app; the hub could not tell the user it was
saved; and the state would live in two places.

### 3. Matching rules: exact keys act, everything else proposes

A match is **exact** only on a stored key, compared after normalising (case, spaces and separators), and only when
exactly one record in the workspace has it:

| Kind | Exact key of the same entry | Proposed only (fuzzy candidates) |
|---|---|---|
| product (home-inventory) | serial number, IMEI, MAC address | brand and model with a purchase date within 30 days |
| warranty | the product (by its exact key) and the warranty or certificate number | the product and an overlapping period |
| insurance_policy | insurer and policy number; a later period on the same number is a **renewal** | insurer, type and insured members |
| premium | receipt number | the policy and an amount and date near the due date |
| subscription | provider and account or subscription id | provider and plan name |
| subscription_payment | invoice or order number | the subscription and an amount within 10% in its billing rhythm |
| vehicle and its papers | registration number; PUC certificate number; motor policy number | make and model |
| holding and statement lines | account or folio number | institution and holder |
| personal_document | document type and number; a new expiry on the same number is a **renewal** | type and holder |

Links to expense-tracker are exact on the transaction's own id or bank reference (UTR, UPI or order reference) found
on the document, or on **the same amount on the same date with one transaction only**; a shop or merchant name alone
never makes a match exact. The same SHA-256 already in the workspace is a duplicate upload: the hub points at the
first document and its suggestion and runs nothing again.

What happens at once, without a confirmation, and nothing else:

- a **link** between two records that already exist, both found by exact keys (a device and its purchase
  transaction, a premium and its payment, a subscription payment and its transaction, a vehicle and its motor policy);
- **attaching** the document to the one record it matches exactly.

Everything else waits for the user: a new entry (never created without confirmation), a change to an existing
entry's fields, a renewal, a fuzzy candidate. Two exact matches that disagree (the serial number names one device
and the transaction is already linked to another) are a **conflict**: nothing is applied and both candidates are
shown.

Every automatic action is a row in the hub's append-only `hub.intake_actions` (the suggestion, the operation, the
rule and keys that fired, the app's answer, when, and when it was undone) and shows in a "Linked automatically" list
in flashy's inbox and on the record's suggestions list in the app, with **Undo**, which sends the app a `revert`.
Undo stays available as long as both records exist. Matches inform the knowledge graph only through the refs the
apps then export; a fuzzy candidate is never a graph merge (ADR 0012).

### 4. One suggestions model, shared with Gmail

Uploads (this ADR), Gmail mails (task 091) and later recurring-payment candidates are rows of one table,
`hub.suggestions`, under the records' row-level security: the workspace, the owner and visibility, the origin
(`upload`, `gmail`) and its reference (the document id or the mail's id), the target app and entity, the action
(`create`, `update`, `renewal`, `link`, `attach`, `duplicate`), the matched record and other candidates, the proposed
fields with their confidence and page, and a state (`queued`, `unreadable`, `needs-routing`, `pending`, `accepted`,
`applied`, `auto-applied`, `undone`, `dismissed`, `conflict`, `failed`). A dismissed suggestion keeps a fingerprint
(origin, entity, exact keys) so the same document or mail does not offer it again.

Routes on the hub API, reached by flashy's forwarder and each app's (ADR 0021 decision 5 already admits the apps'
service tokens on `/v1/suggestions`): `POST /v1/intake`, `GET /v1/suggestions` (by app, state, origin),
`GET /v1/suggestions/{id}`, `POST /v1/suggestions/{id}/accept` (corrected fields, the chosen candidate),
`POST /v1/suggestions/{id}/route` (another tracker; extracts again for that kind), `POST /v1/suggestions/{id}/dismiss`
and `POST /v1/intake-actions/{id}/undo`. An app's token sees only its own app's suggestions (the `azp` check of ADR
0021 decision 5); flashy's sees them all for its user.

### 5. Privacy

- Bytes, extracted text and proposed fields stay on the homelab: Garage, personal-db and the worker. Only local
  models through the gateway's local-only key; no cloud model, no Cloudflare storage (ADR 0021).
- Proposed fields carry the contract's privacy classes. Identity-class values (serial, IMEI and MAC, policy,
  account, folio, registration and document numbers, nominees) are masked in every suggestion answer, in flashy's
  inbox and in the apps' lists, and revealed one at a time through the same step-up as the records (ADR 0023
  decision 7, ADR 0025 decision 8). Matching compares the full values inside the worker only.
- No document text, field value or model output in logs, traces or metrics: only ids, kinds, states, timings and
  confidences (the leak check covers the new routes and the worker).
- The model's raw output is deleted when a suggestion is decided; the decided fields stay on the suggestion for
  the audit until its document or record is forgotten, and forget removes both (ADR 0021 decision 7).
- Development, tests and evaluation use only the demo family's documents (task 139); a real document is never a test
  fixture or an evaluation case.

### 6. Failure modes

- **Unreadable** (blurred, password-protected, an unknown layout, below the confidence floor): the document is kept,
  the suggestion is `unreadable` with the reason, and the user can enter the entry by hand with the document
  attached, or try again after rotating or picking pages.
- **Wrong or unsure routing**: below the routing threshold, or when an app's button gets a document of another
  app's kind, the suggestion is `needs-routing` and asks "which tracker?" with the two likeliest; the user can
  re-route any suggestion, which extracts again for the new kind.
- **Conflicting matches**: nothing is applied; both candidates are shown, and the user picks one or a new entry.
- **App down or refusing**: an accepted suggestion stays `accepted` and the applier retries with backoff (the
  suggestion id makes it idempotent); a 409 re-matches it; a validation error is `failed` with the app's reason.
- **Homelab or gpu down**: uploads are unavailable in the apps (ADR 0021); queued jobs wait.
- **Duplicate**: the same file is not processed twice, and an entry that already holds every proposed value is
  offered as `duplicate` with the document attached, not as a new entry.

### 7. The model is not chosen here

The classifier and the extractors use the model or models task 089 picks by a measured comparison on the demo
documents of task 139 (the chat model's vision encoder on the gpu cluster, or a small dedicated vision model), in
its own ADR.

### What this amends

- **Task 089**: extraction becomes the per-kind *Extract* step of this pipeline, its output is a suggestion
  (decision 4), and the review happens in the shared suggestions list instead of a review screen per app.
- **Task 091**: Gmail's suggestions are rows of the same model and go through the same matching and applier.
- **ADR 0021**: decision 2 gains `POST /v1/intake` and documents in the inbox before they have a record (the record
  is set when a suggestion is applied or the user attaches it); decision 3's apps still keep only the document's id;
  the hub now writes to the apps through `POST /api/hub/apply` (decision 2 here).
- **ADR 0020 decision 4 and ADR 0025 decision 7**: the apps' machine routes gain `/api/hub/apply`, with its own token.

#### Considered options

1. **One reader in the hub, writes through each app's machine write route** (chosen): one place for models, documents
   and matching on the homelab; the apps keep their own validation and their D1 as the only store of their records;
   automatic links are written at once and can be undone.
2. **The apps pull accepted suggestions and write them themselves**: no new write route into the apps, but nothing
   is written until the app is opened, automatic links wait for a visit, and the hub can't say "saved".
3. **Each app reads its own documents** (a reader per app): simpler routing, but seven copies of the model calls and
   matching, no hub inbox, and no cross-app links from one document.
4. **Match by a model's judgement (embeddings or an LLM check)**: finds more, but a wrong automatic update or merge is
   the costly mistake; a model may rank fuzzy candidates later, never make a match exact.

#### Consequences

- Good: one upload anywhere ends in the right tracker with its links, and the owner sees every automatic action with
  an undo.
- Good: Gmail suggestions, uploads and later recurring matches share one list, one matcher and one write path.
- Good: nothing about the documents leaves the homelab, and the apps stay the only writers of their D1.
- Bad: a new write route into every app, with a token to rotate and an `applied_operations` table each.
- Bad: matching reads the collector's copy, which can be minutes old; the app's 409 and its own unique keys catch a
  record changed or added since.
- Bad: everything waits on the documents' host folder (ADR 0022 decision 6) before real uploads, and on task 089's
  model before real extraction.

#### Related

- Home inventory, insurance, subscription, vehicle, investment and document trackers,
  tasks 089, 091 and 130 to 139
- [ADR 0010: The hub is the only Gmail reader](#adr-0010)
- [ADR 0012: Entities resolve by exact keys, and what is one thing is decided per reader](#adr-0012)
- [ADR 0020: Warranty and insurance are two apps shaped like expense-tracker](#adr-0020) (decision 4 amended)
- [ADR 0021: Documents stay on the homelab behind the hub](#adr-0021) (decisions 2 and 3 amended)
- [ADR 0022: Documents are kept in a Garage bucket in ai](#adr-0022)
- [ADR 0024: Identity document numbers are stored masked](#adr-0024)
- [ADR 0025: The hub's tracker apps sign in on their server](#adr-0025) (decision 7 amended)
- [ADR 0029: My Hub is the one app where each person manages their hub, and the tracker apps become its modules](#adr-0029) (amends this decision)
- [ADR 0030: Document fields are read from the document's text by the local chat model](#adr-0030) (answers decision 7)
- [ADR 0031: The intake worker is a CronJob with its own image](#adr-0031) (how decision 1's worker runs)

## ADR-0028: Flashy signs in once, on its server, kept for 7 days, and Cloudflare Access leaves its site
{: #adr-0028 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-17 · `personal-hub`, `flashy`, `infra-local`</span>

#### Context

Flashy has two sign-ins today:

1. **Cloudflare Access** (identity provider: the homelab realm's Keycloak) in front of flashy's own `/api` routes:
   briefs, to-dos, goals, events, notifications and push ([ADR 0016](#adr-0016),
   the path rules in infra-local `host/cloudflare/access.yaml`). The Functions check only that Access's header is
   present, so Access is their only gate.
2. **A hub-realm sign-in in the page** for Ask and the account screens: the browser runs the code flow with PKCE as
   the public client `flashy`, keeps the tokens in memory only, and sends the access token to the site's `/api/hub`
   forwarder ([ADR 0007](#adr-0007), [ADR 0015](#adr-0015)).

The owner is asked to sign in again on every app open, and for Ask separately (2026-12-17). The in-memory tokens go
when the installed app closes; Access's own session is a separate one. The browser's `fetch` to the issuer is also the
call Chrome's Local Network Access blocks when `auth.cloudutsuk.com` resolves to a private address (Tailscale), which
is why the tracker apps moved to a server-side sign-in ([ADR 0025](#adr-0025)); ADR
0025 left flashy open.

#### Decision

1. **One sign-in, on flashy's server.** Flashy's Pages Functions sign in like the tracker apps (ADR 0025), with a
   copy of home-inventory's `server/auth-bff/`: the authorization code flow with PKCE (S256), `state` and `nonce` as
   a **confidential** client, routes `/api/auth/login`, `/api/auth/callback`, `/api/auth/session` and
   `/api/auth/logout`. Every server-side fetch to Keycloak uses `redirect: "manual"` (Cloudflare's runtime refuses
   `"error"`). The browser only navigates; no token is ever in the page.
2. **The client.** The hub realm's client `flashy` becomes confidential: client secret, standard flow only, PKCE S256
   still required, redirect URI exactly `https://flashy.cloudutsuk.com/api/auth/callback` (the old `/` and the
   localhost redirects go), post-logout redirect `https://flashy.cloudutsuk.com/`, no web origin. Its access tokens
   keep the hub API's audience `personal-hub-api` and last 5 minutes. The secret is generated once into OpenBao
   `kv/host/personal-hub/oidc/flashy` (`client_id`, `client_secret`) by infra-local
   `host/personal-hub/configure-realm.sh` and copied to the Pages project `flashy-cards` as `OIDC_CLIENT_SECRET` by
   `host/personal-hub/set-app-oidc-secret.sh flashy`.
3. **The session.** Tables `auth_attempts` and `auth_sessions` in flashy's existing D1; the tokens are encrypted with
   a key derived from the session id and stored under its hash; the browser holds only `__Host-session` (`HttpOnly`,
   `Secure`, `SameSite=Lax`, `Path=/`). Refresh happens on the server. A flashy session lasts at most **7 days**.
4. **Kept for 7 days in Keycloak too.** The hub realm's SSO Session Idle becomes 7 days (it was 12 hours) and its SSO
   Session Max stays 7 days; Remember Me is on, with its idle and max also 7 days. The hub's browser flow sends a
   person straight to Google (identity-provider redirector), so Keycloak's remember-me box never shows; the plain idle
   and max carry the 7 days, and the remember-me values are set equal so they never shorten it. Flashy and the
   tracker apps then open without Google for 7 days after a sign-in.
5. **The gates, per route**, all in flashy's Functions:
   - `/api/hub/*`: any signed-in hub-realm session. The forwarder sends the session's access token, not a token from
     the browser, and adds the hub's Access service token as before; the hub decides workspace roles.
   - The owner's routes (briefs, to-dos, goals, events, notifications, push): a session whose ID token carries the
     client role **`owner` of client `flashy`** (`resource_access.flashy.roles`, from a client-role mapper on the
     client). No session is 401, a session without the role 403. The owner gets the role with
     `configure-realm.sh --flashy-owner <email>`; a role change takes effect at the next refresh (5 minutes at most).
   - `/api/ingest/*`: unchanged, Access service tokens and `INGEST_TOKEN`.
   - `/api/signin` (kept for old installed apps) sends the browser to `/api/auth/login`.
   - flashy's `tests/api-gate.test.ts` lists every `/api` Function with its gate and fails for a new one without one.
6. **CSRF.** A write (anything but GET, HEAD and OPTIONS) to `/api` needs the site's own `Origin`, except
   `/api/ingest/*`, which is called server to server. The service worker leaves `/api/*` (so `/api/auth/*`) to the
   network.
7. **In the app.** One sign-in screen for every tab: **Sign in** navigates to `/api/auth/login?return=…`. The reveal's
   step-up goes through the same route with `acr=2` and `max_age=300` (the hub's `max_age`: 300 s by default, the
   person's own reveal window of up to 1 hour since ADR 0003's amendment of 2027-01-01).
8. **Access leaves flashy's site.** The Access apps "Flashy owner API" and "Flashy hub forwarder" go; "Flashy site"
   (bypass) covers `flashy.cloudutsuk.com`, and "Flashy ingest" keeps `/api/ingest` for the service tokens. The
   `pages.dev` names (`flashy-cards.pages.dev` and its previews) stay admins only: nobody uses them (page loads
   redirect to the custom name), a preview build runs unreviewed branch code with the D1 binding, and sign-in cannot
   work there anyway (the cookie is host-only and the client has one redirect).

This **supersedes ADR 0016** and **amends ADR 0007**: "every `/api` call needs a valid Keycloak token" now means a
valid server-side session of the hub realm, checked by flashy's Functions on every route but ingest, instead of a
token the browser sends (and, for the owner's routes, Access).

#### Considered options

1. **Keep Access and lengthen both sessions** (Access 7 days, keep the hub token in memory): no code change, but still
   two sign-ins, the hub token still lost on every app open, and the in-page `fetch` to the issuer still blocked on
   a phone that resolves it privately.
2. **Keep the browser flow, with the tokens in IndexedDB**: one fewer sign-in per open, but a refresh token in
   browser storage, readable by any injected script, and still the blocked `fetch`.
3. **Access for everything** (the hub realm as Access's identity provider for the whole site): one lock, but every
   invited family member takes a Zero Trust seat (50 free), and the hub API still needs a hub-realm token that Access
   does not give the app. Refused for the same reason as in ADR 0007.
4. **Server-side sign-in, the tracker apps' pattern** (chosen): one session for every tab, kept 7 days, no token in
   the browser, no Local Network Access block, and the same code and tests as the tracker apps.

#### Consequences

- Good: one sign-in on the phone, kept between visits for 7 days; Ask and the owner's tiles use the same session.
- Good: no token in the page; the gate on the owner's data is in flashy's own code and tested on every route.
- Good: the owner's routes no longer trust a header anyone could send once Access is gone.
- Bad: a client secret for flashy in OpenBao and Pages, with a rotation step; one D1 read per API call.
- Bad: the cutover is ordered (realm, owner role, secret, deploy, then Access): between the realm change and the
  deploy, the old in-page sign-in (Ask) does not work. The runbook keeps that to minutes.
- Bad: a 7-day Keycloak session is longer than the 12-hour idle it replaces; a lost phone stays signed in until
  `configure-realm.sh --disable` or a sign-out. Access tokens are still 5 minutes and refresh tokens still rotate.
- Bad: the service worker's reminder fetch (`/api/notifications/current`) works only while the session lives; after 7
  days without opening the app, notifications stop until the next sign-in.

#### Related

- [ADR 0025: The hub's tracker apps sign in on their server](#adr-0025) (the pattern; its *Open* item for flashy is answered here)
- [ADR 0016: The owner's own flashy routes keep Cloudflare Access](#adr-0016) (superseded by this ADR)
- [ADR 0007: Flashy is public with Keycloak as the only gate](#adr-0007) (amended by this ADR)
- [ADR 0015: The hub API's public name admits only flashy's service token](#adr-0015) (unchanged: the forwarder still adds that token)
- Tasks 142,
  143,
  144 and
  145 in Flashy as the hub
- Runbook: flashy's one sign-in (the cutover order, checks and rollback)

## ADR-0029: My Hub is the one app where each person manages their hub, and the tracker apps become its modules
{: #adr-0029 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-17 · `personal-hub`, `my-hub`, `infra-my-hub`, `flashy`, `home-inventory`, `insurance-tracker`, `subscription-tracker`, `vehicle-tracker`, `investment-tracker`, `document-tracker`, `expense-tracker`, `infra-local`, `infra-openbao`, `infra-github`, `infra-cloudflare`, `platform-as-code`, `homelab-gitops`</span>

#### Context

A person's hub is managed in several places today:

- **flashy** (flashcards, the morning briefing and Ask) also holds the hub's account screen, the family screen
  (members, roles, invites, removal, rename; task 141), Gmail and the calendar links (ADRs 0013, 0018, 0019), the
  redaction settings and the export and forget screens. It grew into the hub's front end
  ([ADR 0004](#adr-0004)), so every hub setting sits next to the flashcards.
- **Each tracker app** is its own repository, Pages project, D1 database, hostname, Keycloak client, Access
  application, infra repository, runner scale set and OpenBao CI roles
  ([ADR 0020](#adr-0020), [ADR 0023](#adr-0023)).
  home-inventory, insurance-tracker and subscription-tracker are live and sign in on their server
  ([ADR 0025](#adr-0025)); vehicle-, investment- and document-tracker are empty
  repositories. Six apps mean six installs on the phone, six sign-ins, six copies of the same sign-in, tenancy and
  reveal code (the sign-in module alone is about 800 lines, the same in all three), and six sets of infrastructure to
  keep and rotate. [ADR 0026](#adr-0026) already took workspaces and
  invites away from them.
- The Cloudflare account has 8 of its 10 free D1 databases in use; the plan as it stood needed three more.
- No member has created a workspace in any tracker app (ADR 0026, checked with the owner), so their D1 databases hold
  no family records.

The owner decided on 2026-12-17: one app, **My Hub**, at `my.cloudutsuk.com`, where each person manages their hub,
and the tracker apps become its modules. The phone is an Android phone and the app is installed as a PWA.

#### Decision

### 1. One app, one of everything

My Hub is one repository (`my-hub`), one Cloudflare Pages project with Pages Functions, **one D1 database**
(`my-hub`), one hostname (`my.cloudutsuk.com`), one confidential Keycloak client `my-hub` in the hub realm, one Access
`bypass` application, one infra repository (`infra-my-hub`), one runner scale set and one pair of OpenBao CI roles. It
is mobile-first and installable.

### 2. What it holds

| Area | Route | What |
|---|---|---|
| Home | `/` | The modules with their state (records, last sync from `GET /v1/sources`), what needs attention |
| Profile and privacy | `/me` | Name, passkeys (Keycloak's own registration, decision 6), masking on or off, the classes shown, the reveal window |
| Family | `/family` | Members and roles, invites by email or link, open invites, removal, rename, a child's settings (ported from flashy) |
| Connected accounts | `/accounts` | Gmail and calendar links (ported from flashy) |
| Your data | `/data` | Export, forget, retention, the audit of reveals, exports and automatic links |
| Document inbox | `/inbox` | ADR 0027's "Add from a document" (task 134 moves here from flashy) |
| Modules | `/inventory`, `/insurance`, `/subscriptions`, then `/vehicles`, `/investments`, `/documents` | The tracker apps' screens, unchanged in what they do |

The modules' list replaces an "app launcher": they are sections of the same app. expense-tracker stays its own app for
now; it holds real data and moves in later as its own phase, with its own migration plan.

### 3. One D1 database: core tables and a prefix per module

- **Core tables**, shared by every module: `users`, `auth_attempts`, `auth_sessions`, `rate_limits`, the copy of the
  hub's workspaces and memberships (ADR 0026 decisions 6 to 8, with `synced_at`), and `reveals` (the audit of each
  value revealed, with its module).
- **Module tables** carry the module's prefix: `inventory_devices`, `inventory_warranties`, `insurance_policies`,
  `subscriptions_payments`, and so on, including each module's `*_documents`, `*_deletions` and export tables. Every
  module table keeps `workspace_id` and `owner_user_id`, NOT NULL, with a foreign key to the core members table.
- **Migrations**: `migrations/core/` and one folder per module (`migrations/inventory/` …), applied in that order by
  one `scripts/d1-setup.ts`, each migration one transaction, recorded with its folder; a deploy stops if any table has
  fewer rows after migrating than before (as in the trackers today).
- Forget, export and restore work per module through the prefix: a module's forget deletes from its own tables only.

### 4. The machine routes stay per module

`/api/<module>/hub/export` (the collector's export, ADR 0020 decision 4), `/api/<module>/links` (expense-tracker's
link badges) and later `/api/<module>/hub/apply` (ADR 0027 decision 2) keep a bearer token **per module**
(`HUB_EXPORT_TOKEN_INVENTORY`, `LINKS_TOKEN_SUBSCRIPTIONS` …), never the session cookie. No caller uses the old
apps' machine routes yet, so nothing has to move.

### 5. Sign-in and the hub

- **Server-side sign-in** exactly as [ADR 0025](#adr-0025): the `/api/auth/*` routes, the
  `__Host-session` cookie, tokens only in D1, refresh on the server, the `Origin` check on every write, the reveal
  step-up through `/api/auth/login?max_age=…`. Secret in OpenBao at `kv/host/personal-hub/oidc/my-hub`, copied to the
  Pages secret `OIDC_CLIENT_SECRET`; redirect `https://my.cloudutsuk.com/api/auth/callback` only.
- **The `my-hub` client gets the hub API's audience `personal-hub-api` and, like flashy, the whole user API**: My
  Hub's server manages family, invites, roles, connected accounts, settings, export and forget for the signed-in
  person. It is not in `TRACKER_APP_CLIENTS`, so ADR 0026 decision 3's limit (only the app routes) does not apply to
  it. Every rule of the hub still holds: the identity is the token's `sub`, row-level security decides, values are
  masked, a reveal needs a step-up.
- **The way in**: My Hub's server calls `https://hub.cloudutsuk.com/v1/…` with the user's access token and its own
  Access service token `my-hub-hub` (OpenBao `kv/host/personal-hub/hub-access/my-hub`, Pages secrets
  `HUB_ACCESS_CLIENT_ID` and `HUB_ACCESS_CLIENT_SECRET`, variable `HUB_API_URL`), admitted by the "Personal Hub API"
  Access application next to flashy's. The browser calls only My Hub's own `/api/hub/*` forwarder, which passes on an
  allowlist of routes (`/v1/me`, settings, workspaces, invites, members, consents, sources, connections, calendars,
  forget, export, retention, reveal, and later the suggestions and intake routes) and nothing else.
- **Workspaces from the hub** exactly as ADR 0026 decisions 6 and 7, once for all modules: at sign-in and every 15
  minutes, the last read serving for 24 hours when the hub is out of reach; `child` maps to `viewer` in the modules.
- **The old tracker clients** stay in `TRACKER_APP_CLIENTS` and in the realm until their apps are retired (decision 7).

### 6. Passkeys stay Keycloak's

My Hub does not store credentials. "Add a passkey" sends the user through `/api/auth/login` with Keycloak's
application-initiated action for WebAuthn registration and back; "Manage sign-in" links to the realm's account
console. The hub never sees a credential.

### 7. Moving the live trackers, then retiring them

1. Each live tracker's code moves into its module with its tests (tables renamed to the prefix; routes under
   `/api/<module>/`; screens under `/<module>`). The three empty repositories' planned work (tasks 101 to 121) is built
   as modules, not as apps.
2. Once a module is checked on the phone, the old hostname redirects to `https://my.cloudutsuk.com/<module>`, keeping
   the path and query, with a Cloudflare redirect rule managed as code in infra-cloudflare (one rule per old name;
   cheaper and steadier than keeping an old Pages deployment alive only to redirect).
3. After the cutover is verified: the old Pages projects and their three D1 databases are deleted (an owner-confirmed
   step; they hold no family records), the tracker repositories are **archived, not deleted** (vehicle-, investment-
   and document-tracker at once, being empty), and their infra repositories, Keycloak clients and OIDC and hub-access
   secrets, Access and Pages-domain entries, runner scale sets, OpenBao CI roles and placement entries are removed,
   and their client ids leave `TRACKER_APP_CLIENTS`.

### 8. flashy slims down

flashy keeps flashcards, the briefing and Ask. Its account, family, connected-accounts, privacy and data screens move
to My Hub, and flashy shows "Manage in My Hub →" in their place. Members are invited **in My Hub** from then on.

### What this amends

- **ADR 0004** (flashy grows into the hub's front end): flashy stays the place to *use* the hub (Ask, briefing);
  managing it moves to My Hub.
- **ADR 0015** (the hub API admits only flashy's service token): the "Personal Hub API" Access application admits
  `my-hub-hub` too, for the whole of `/v1`.
- **ADR 0020** decisions 1 to 3 and 6, **ADR 0023**: the trackers are modules of one app with one D1, one hostname
  and one client, not apps of their own; decision 4's machine routes become per module (decision 4 here).
- **ADR 0025**: the same sign-in, in one app and one client; its rollout list is replaced by decision 7.
- **ADR 0026** decisions 1, 5 and 6: invites are made in My Hub (not flashy); the "ask for an invite" link points to
  My Hub; one service token and one sync serve every module.
- **ADR 0027**: the "Add from a document" inbox is in My Hub, and the module's upload button is in its module.
- **The trackers' own ADRs** (home-inventory, insurance-tracker, subscription-tracker: ADR 0001 one app per domain on
  its own hostname, ADR 0002 and 0003 tenancy, ADR 0005 export settings): superseded for the module by this ADR when
  the module moves; the repositories are archived with a pointer here.

#### Considered options

1. **One app with one D1 database and a prefix per module** (chosen): one sign-in, one install, one copy of the
   shared code, one set of infrastructure; one D1 slot instead of six. The cost is renaming every module table, cheap
   now because the trackers' databases hold no records.
2. **One app with one D1 database per module**: no table renames and a per-module Time Travel restore, but six D1
   databases where the free plan has two slots left, and the tenancy copy repeated in each.
3. **My Hub only for the hub's settings, the trackers stay separate apps** (the first brief): the smallest change,
   but keeps six installs, six sign-ins and six sets of infrastructure, and the duplicated code.

#### Consequences

- Good: one install and one sign-in on the phone for the hub's settings and every tracker; one place to invite the
  family; one session for the reveal step-up.
- Good: the shared code (sign-in, tenancy, hub sync, masking, reveal) is written once; a fix lands everywhere.
- Good: one Pages project, one D1, one hostname, one client, one infra repository: far less to create, rotate and
  watch; two D1 slots stay free.
- Bad: every module ships in one deploy, so a fault in one can stop all; per-module tests in CI and D1 Time Travel are
  the guard.
- Bad: one D1 means one restore point for every module; a module's bad data is repaired with its own migration, not
  a whole-database restore.
- Bad: My Hub's token reaches the whole user API, as flashy's does: an XSS in My Hub can act as the user within a
  session (no token leaves the server).
- Bad: a one-time move of three live apps and a redirect per old hostname; an installed tracker PWA is replaced by
  My Hub.
- Open: expense-tracker's move (real data) and when flashy's own sign-in moves to its server (ADR 0028).

#### Related

- Phase: My Hub
- [ADR 0004: flashy grows into the hub's front end](#adr-0004) (amended)
- [ADR 0015: the hub API is public only to flashy's service token](#adr-0015) (amended)
- [ADR 0020: warranty and insurance are two apps shaped like expense-tracker](#adr-0020) (amended)
- [ADR 0023: the warranty tracker becomes a home inventory](#adr-0023) (amended)
- [ADR 0025: the tracker apps sign in on their server](#adr-0025) (amended)
- [ADR 0026: the tracker apps take their workspaces from the hub](#adr-0026) (amended)
- [ADR 0027: document intake](#adr-0027) (amended)
- Runbook: the tracker apps

## ADR-0030: Document fields are read from the document's text (its text layer, or local OCR) by the local chat model
{: #adr-0030 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-17 · `personal-hub`, `homelab-gitops`, `apps-personal-hub`</span>

#### Context

Document intake ([ADR 0027](#adr-0027)) classifies an uploaded
document and reads the fields of its kind. ADR 0027 decision 7 left the model to a measured comparison on the demo
family's documents (task 139's golden set, docs/intake.md), between the vision encoder of the chat
model already on the gpu cluster and a small dedicated vision model.

What the cluster offers today (checked 2026-12-17): the hub's gateway key reaches `qwen3.6-35b-a3b` (the chat model,
served with `--language-model-only`, so its vision encoder is not loaded) and `gemma-4-26b-a4b` (served with
`--limit-mm-per-prompt {"image": 0, "audio": 0}`), both text only, and an embedding model. Turning a vision encoder on
is a change to the gpu cluster's model deployments (more memory on a Spark that has shut down on heat, ADR 0150 in
homelab-gitops), outside this repository.

Most of the family's papers are PDFs with a text layer (invoices, policy schedules, receipts and mails saved as PDF);
the rest are scans and phone photos.

#### Decision

1. **Text first, then a text model.** The extraction worker reads a PDF's text layer; a page without one (a scan or
   a photo) is read by **local OCR** in the worker (RapidOCR, PP-OCR models on ONNX Runtime, CPU), after enlarging it
   to about 300 dpi. The text goes to a **local chat model through the gateway**, which classifies the document and
   reads its kind's fields as JSON; the worker checks and types every value and grounds it in the text for its
   confidence and page (docs/intake.md, "Read a document").
2. **`qwen3.6-35b-a3b` is the model** for classification and extraction (accepted by the owner on 2026-12-17): on the golden
   set it read **96.2 % of the held-out fields** (177 of 184) and 95.3 % of the tuning fields, routed every readable
   document right, and marked the password-protected PDF unreadable (the run of 2026-12-17, recorded in
   `tests/golden/intake/runs/`).
   `gemma-4-26b-a4b` could not be measured: on 2026-12-17 its first two requests waited 15 minutes each without
   an answer (most likely the model arbiter not loading it next to the chat model: homelab-gitops ADR 0150's cap of
   two loaded models and its memory floor; not checked further, no access to the gpu cluster from this work), so the comparison between the two local text models is left for a quieter hour
   (`python -m personal_hub.intake run --model gemma-4-26b-a4b`, then score). The chat model wins by default as
   the one that is loaded for the assistant anyway. The gemma run may happen later at a quiet hour; the model
   switches only if gemma does better on the same golden set, and the held-out set is never tuned on.

   Field accuracy per kind, `qwen3.6-35b-a3b`:

   | Kind | Tuning fields | Held-out fields |
   |---|---|---|
   | `bill` | 91.7 % (55/60) | 100.0 % (25/25) |
   | `id_document` | 100.0 % (18/18) | 100.0 % (12/12) |
   | `policy_schedule` | 94.5 % (52/55) | 100.0 % (33/33) |
   | `premium_receipt` | 100.0 % (24/24) | 93.8 % (15/16) |
   | `puc` | 100.0 % (15/15) | 100.0 % (10/10) |
   | `rc` | 95.8 % (23/24) | 93.8 % (15/16) |
   | `renewal_notice` | 94.4 % (17/18) | 75.0 % (9/12) |
   | `statement` | 100.0 % (21/21) | 100.0 % (14/14) |
   | `subscription_receipt` | 94.0 % (47/50) | 93.3 % (28/30) |
   | `warranty_card` | 93.8 % (30/32) | 100.0 % (16/16) |
   | **All** | **95.3 % (302/317)** | **96.2 % (177/184)** |

   By layout over both sets: text PDFs 98.6 % (285 of 289 fields), scans 94.7 % (144 of 152), phone photos 83.3 %
   (50 of 60). A text PDF takes about 5 s (median), a scan about 8 s (2 s of it OCR on the Spark's CPU).
3. **No vision model for now.** Text layer plus OCR reaches the numbers above with what already runs; a vision model
   is reconsidered when photos are a large share of real uploads (phone photos are the weakest layout: 83.3 % of
   their fields, against 94.7 % for flat scans and 98.6 % for text PDFs), measured on the same golden set.
4. **CI holds the recorded run to floors** (`tests/golden/intake/floors.json`): tuning fields 0.93, held-out fields
   0.93, routing and readable 1.0 on both sets. A change to the prompts, the OCR or the model records a new run.

#### Considered options

1. **Text layer, local OCR, then the text chat model** (chosen): runs on what is deployed, measured, and the OCR
   stays in the worker on CPU.
2. **The chat model's vision encoder** (`qwen3.6-35b-a3b` without `--language-model-only`): reads layout and photos
   directly, but more GPU memory on the Spark, a change to the gpu cluster, and every page as an image even when the
   PDF has its text. Not measured: not served today.
3. **A small dedicated vision or document model** (a document VLM on the gpu cluster): good at forms, but one more
   model under the arbiter's cap of two loaded models (homelab-gitops ADR 0150), and not served today.
4. **Rules and regular expressions per layout**: no model, but every shop's and insurer's layout is different; the
   held-out set's unseen wording is exactly where rules break.

#### Consequences

- Good: no new model on the gpu cluster; extraction shares the chat model's queue and its thermal gate.
- Good: text PDFs, the common case, read at 98.6 % of fields in about 5 s each; nothing leaves the homelab.
- Bad: OCR drops spaces and confuses `0` and `O` on blurred photos; those values get a low confidence when the text
  doesn't hold them, and the user corrects them in the suggestion.
- Bad: the worker image needs ONNX Runtime, OpenCV and the OCR models (about 100 MiB), which go through the image
  security gate when the worker is built; the API image stays without them.
- Accepted by the owner on 2026-12-17. Still open: the gemma comparison at a quiet hour (a switch only on a better
  score on the same golden set), and a vision model measured if real photos read poorly.

#### Related

- Phase 91, tasks 089 and 139
- [ADR 0027: Document intake](#adr-0027) (decision 7 answered here)
- docs/intake.md: the golden set, the scorer, the reading steps

## ADR-0031: The intake worker is a CronJob with its own image, queued in personal-db, reading documents with the hub's document key
{: #adr-0031 }

<span class="adr-status adr-status-proposed">Proposed</span> <span class="adr-meta text-muted">2026-12-23 · `personal-hub`, `apps-personal-hub`</span>

#### Context

[ADR 0027](#adr-0027) decision 1 puts the reading of an
uploaded document in an extraction worker, never the API process, with jobs queued in personal-db that wait (never
fail) while the gpu cluster is busy or cooling. [ADR 0030](#adr-0030)
picked how it reads: the PDF's text layer or local OCR (RapidOCR on ONNX Runtime, OpenCV), then the local chat model,
and said the API image should stay without the OCR. Task 131 builds the worker; three things were left open:

- **Where it runs.** The hub already has a nightly CronJob that talks to the model, `hub-collector-extract` (21:15
  UTC, the knowledge graph's links from text, task 036). An upload read once a night is a day late.
- **Which image.** The hub has one image for the API, the MCP server, the collector and the migrations.
- **How it reads the bytes.** [ADR 0022](#adr-0022) decision 3 gave the
  hub API the only key to the documents' bucket and let only hub-api reach Garage's S3 port.

The model is on the DGX Spark and the hub on the homelab PC; the cable between them has flapped, so the worker must
leave every document waiting, unharmed, while the model can't be reached.

#### Decision

1. **Its own CronJob, every two minutes**: `hub-intake` in the `personal-hub` namespace, `python -m
   personal_hub.intake worker`, one run at a time (`concurrencyPolicy: Forbid`). A run takes the due jobs one by one
   for at most ten minutes and exits; with nothing queued it exits at once. Not the nightly extraction CronJob: its
   window, budgets and schedule are the graph's, and an upload should be read in minutes.
2. **The queue is personal-db**: `hub.intake_jobs` (migration 0017), one row per upload suggestion that is `queued`
   (a new upload, or a person's re-route), made by a trigger. A run claims a job with `FOR UPDATE SKIP LOCKED` and a
   15-minute hold. A model or store that doesn't answer moves the job's `not_before` on (a minute, doubling, at most
   an hour) and ends the run; the suggestion stays `queued`. Nothing is lost and nothing fails for that reason.
3. **Its own image**: `Dockerfile.intake` builds `personal-hub-intake`, the same package with the `intake` extra
   (pypdf, RapidOCR, ONNX Runtime, headless OpenCV), built, gated, signed and promoted by the same CI into the same
   app folder. The hub's main image stays without a PDF or image reader.
4. **It reads documents with the hub's document key** (amends ADR 0022 decision 3): the worker's Secret takes the
   same OpenBao values as hub-api's (`kv/ai/personal-hub/documents`), and the network policies let the
   `hub-collector` pod with component `intake`, and no other, reach Garage's S3 port. Its code only reads (`get`),
   and checks each object's SHA-256 against the row before reading it. It also takes the redaction key (the
   suggestions' fingerprint is derived from it), the collector's database role and the hub's gateway key: values
   OpenBao holds already, no new secret.

#### Considered options

1. **A CronJob every two minutes with its own image, reading with the hub's key** (chosen): reads within minutes,
   nothing runs between uploads, no new secret, and the queue survives a crash, a restart or a model outage.
2. **The nightly `hub-collector-extract`**: no new workload, but an upload waits up to a day.
3. **A Deployment that polls**: reads in seconds, but a pod with ONNX Runtime and the OCR models in memory all day
   for a few uploads a week.
4. **A read-only key of its own** for the worker: the narrowest access, but a new key generated in OpenBao and
   imported into Garage (infra-local `host/personal-hub/configure-secrets.sh` and the setup job), an owner step; a
   later improvement, not a precondition.
5. **The bytes handed over through personal-db** (the API copies them next to the job): no key outside the API,
   but documents in the database, its WAL and its backups, and a re-route needs them again.
6. **One image for everything**: simpler CI, but ONNX Runtime and OpenCV in the API process's image, against ADR 0030.

#### Consequences

- Good: an upload is read within minutes, on what already runs; a flapping cable or a busy model only delays it.
- Good: the API image and process never parse a document; only the worker pod does.
- Bad: a second key holder of the documents' bucket; the worker could write or delete objects if its code did. A
  read-only key of its own is the follow-up (option 4).
- Bad: a second image to build and keep patched (about 530 MB with the OCR models), and a pod start every two
  minutes (it exits at once when nothing is queued).
- The applier (task 133) runs in the same CronJob, before the reading: it needs no extra pod, and only public
  egress to My Hub and the modules' apply tokens (an optional Secret: without it the applier is off).

#### Related

- [ADR 0027: Document intake](#adr-0027) (decision 1)
- [ADR 0030: Document fields are read from text by the local chat model](#adr-0030)
- [ADR 0022: Documents are kept in a Garage bucket in ai](#adr-0022) (decision 3 amended)
- docs/intake.md, "The intake worker"; task 131 in
  phase 91

## ADR-0032: Backups of personal-db and the documents are made on the homelab PC each night and kept, restore-checked, on the DGX Spark
{: #adr-0032 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-23 · `personal-hub`, `apps-personal-hub`, `infra-local`, `homelab-gitops`</span>

#### Context

Since 2026-12-19 the hub holds real data: the owner's Gmail records, family records, and since 2026-12-23 uploaded
documents in the Garage bucket `hub-documents` (ADR 0022). [ADR 0008](#adr-0008)
says backups stay in the house, on a disk other than the database's, 14 nightly copies; the owner chose the DGX Spark
as that disk and left encryption for later (task 058, 2026-12-09; task 059). ADR 0022 decision 7 adds the bucket to
the same backup with a read-only key of its own, and the apps say "Documents are not backed up yet" until it exists.

What shapes how it is built:

- personal-db and Garage run in the `ai` cluster on the homelab PC, with network policies that admit only the hub's
  own processes (ADR 0011), and every hub table forces row-level security, so only a superuser sees every row.
- The link between the PC and the Spark (the direct cable) comes and goes; a night must not be lost to it.
- Adding a host folder to the `ai` node recreates the cluster, so an in-cluster job can't write to a new folder
  on the PC without a recreation.
- `ai`'s Velero backups go to the platform's store on the Spark with the platform's keys (homelab-gitops ADR 0073),
  without volume data or Secrets; personal-db and Garage are deliberately not in them (ADR 0011, ADR 0022).

#### Decision

1. **Made on the PC, by a host job.** A systemd timer on the homelab PC runs infra-local
   `host/personal-hub/backup/backup.sh` as the owner, hourly, and makes a new night once the newest good one is 20
   hours old (first try 22:30 UTC). It takes `pg_dump --format=custom` of `personal` inside the personal-db pod
   (`kubectl exec`, as the pod's bootstrap superuser over its local socket, the way the wardens dumps work:
   homelab-gitops ADR 0077) and the roles without their passwords, then copies the bucket with rclone through a
   `kubectl port-forward` to Garage, with **the backup's own key, which may only read `hub-documents`**
   (`kv/ai/personal-hub/documents-backup`, imported and limited by the hub's setup CronJob). No new database role,
   no new network path in the cluster, no recreation of `ai`.
2. **Every night is restore-checked before it counts.** The dump is restored into a throwaway Postgres container
   (no network, in memory) that counts every table's rows and lists every document row's SHA-256; every document
   file must match its row; a manifest lists every file's SHA-256. Only then is `<night>.partial` renamed.
3. **Copied to the Spark, drilled again.** A timer on the Spark (`copy.sh`, hourly) pulls each new night over the
   existing `ssh homelab` with rsync (hard links to the previous night for unchanged files) and runs the whole
   restore drill (`restore-drill.sh`: manifest, restore, the same row counts, every document's SHA-256) before it
   keeps it. A night that fails stays `.partial` and alerts.
4. **Retention: 7 nights on the PC, 14 daily and 8 weekly on the Spark** (the newest night of each of the 8 ISO
   weeks before the 14 days). This amends ADR 0008's "14 nightly copies". Folders are 0700 and the owner's, on each
   machine's own disk: `/srv/homelab/backups/personal-hub` on the PC, `/srv/backups/personal-hub` on the Spark.
5. **No cloud copy, no Velero.** Nothing of this leaves the two machines (ADR 0008 stands). Not encrypted until task
   059 decides how; the folders' permissions and the two machines' disks are the protection until then.
6. **Watched.** Each machine's node exporter reports `homelab_personal_backup_last_success_timestamp_seconds` with
   `copy="pc"` or `copy="spark"` (and size, documents, nights). homelab-gitops alert `PersonalBackupTooOld` fires
   when either is over 36 hours old or missing: one missed night and a margin, since both jobs retry hourly.
7. **The apps' notice comes off by a setting.** `GET /v1/documents/status` answers `backed_up` from
   `PERSONAL_HUB_API_DOCUMENTS_BACKED_UP` (off by default). It is turned on in apps-personal-hub once the backup is
   installed on both machines and a drill on the Spark has passed with the bucket in it; from then on the alert,
   not the API, says when a backup is late.

#### Considered options

1. **A host job on the PC, copied to the Spark** (chosen): works with the cluster as it is, a night is made even
   when the Spark can't be reached, and the Spark keeps only copies that passed a restore.
2. **A CronJob in `ai` writing to a host folder**: in the cluster like the rest of the hub, but needs a new mount,
   which recreates `ai`, a superuser password in a second Secret and a new network path into personal-db.
3. **A CronJob in `ai` pushing to a store on the Spark**: no new mount, but the platform's backup store would mix
   personal data with the platform's backups and keys (ADR 0011), and a new personal store on the Spark is another
   service to run.
4. **Velero with file-system backup of the two volumes**: one tool for everything, but the copies would sit in the
   platform's store under the platform's keys (ADR 0011), and a raw copy of Garage's files is not a consistent
   object store.
5. **The Spark pulls directly, with nothing on the PC** (the wardens dumps): one machine less, but a night is lost
   whenever the link is down at that hour, and a failed dump leaves nothing to look at.

#### Consequences

- Good: the hub's data that can't be re-ingested (manual entries, corrections, documents) has a restore-checked
  copy on a second machine every night, and the first loss of the PC's disk costs at most a day.
- Good: the document notice in the apps comes off on a stated condition, and staleness is an alert.
- Bad: a forget reaches the backups only as they age out: a forgotten record or document stays in the copies for
  up to 14 days plus 8 weeks (data policy, "Backups"). Restoring a night brings back what was forgotten after it,
  so a restore is followed by the forgets made since that night, read from the live audit log before the restore
  while it can still be read (infra-local `host/personal-hub/backup/README.md`, "Restoring for real").
- Bad: both machines are in the same house: fire or theft can take both (ADR 0008).
- Bad: the job runs with the owner's cluster access (exec, port-forward) on the PC; the copies are unencrypted
  until task 059.
- Bad: the PC's job reaches Garage around its network policy (a port-forward lands inside the pod); the read-only
  key, not the policy, limits what it can do.

#### Related

- Personal store and collector, task 058
- [ADR 0008: Personal data backups stay on the homelab](#adr-0008) (amended: retention)
- [ADR 0022: Documents are kept in a Garage bucket in ai](#adr-0022), decision 7
- infra-local `host/personal-hub/backup/README.md` (install, every day, restoring for real)

## ADR-0033: Bank and card statements are read in the hub and applied to expense-tracker through its own apply route
{: #adr-0033 }

<span class="adr-status adr-status-accepted">Accepted</span> <span class="adr-meta text-muted">2026-12-24 · `personal-hub`, `expense-tracker`, `my-hub`, `apps-personal-hub`</span>

#### Context

The owner uploaded a monthly bank statement to My Hub's inbox. Document intake
([ADR 0027](#adr-0027)) knew only an investment `statement`
(a holding in investment-tracker), so the bank statement was classified `other` and filed as a personal document with
no fields. The owner wants the hub to read bank-account and credit-card statements and make sense of them. Their
answers: both kinds; the PDFs are not password protected; the banks are not named, so the reader must work for any
Indian bank or card issuer.

Three things shape the decision:

- **expense-tracker is still its own app** (Cloudflare Pages at `expenses.cloudutsuk.com`, behind Cloudflare
  Access), with its own transaction ingest and de-duplication (bank alert mails, bank references). It moves into My
  Hub later, carefully, as its own phase (task 168). The applier ([ADR 0029](#adr-0029)
  decision 4) knows only My Hub's module routes, so expense-tracker suggestions end `failed` (`no-apply-route`).
- **A statement is long and exact.** A month has tens to hundreds of lines, and every amount must be right. The
  local chat model reads a bill's ten fields well ([ADR 0030](#adr-0030)),
  but asking it to copy hundreds of amounts is slow on the Spark and invites a dropped or changed line.
- **A statement says whether it was read right**: its opening balance, the lines and its closing balance (a card's
  previous balance, the lines and its total due) must add up, and many print their totals.

#### Decision

1. **The hub reads statements**, in the intake worker, as two kinds: `bank_statement` and `card_statement`. They are
   recognised from the text by a deterministic check (a statement's words and a table of dated amounts) before the
   classifier is asked, so the classify prompt measured on the golden set, and the investment `statement`, are
   unchanged.
2. **A deterministic parser first; the model only for what it leaves.** The header (institution, the account's last
   four digits, the period, balances, printed totals) and every transaction line (date, description, amount, debit or
   credit, balance, reference) are read by a generic table and line parser that knows Indian date and money formats
   and the usual column and label names, not any one bank's layout. The local model (the intake model, through the
   same gateway and allowlist) is asked only for header fields the parser could not read and for lines it could not
   parse, a long statement in chunks. Its answers are checked like any extraction.
3. **Reconciliation is part of the reading.** Bank: opening + credits - debits = closing; card: previous balance +
   debits - credits = total due; and the summed debits and credits against the printed totals when present, to the
   paisa. A statement that does not reconcile is still offered, with `reconciled: false` and a note that says what
   did not match, shown prominently; the person decides.
4. **Unlocked PDFs only.** A password-protected PDF is not read: it ends `unreadable` (`password-protected`), nothing
   is proposed, and the hub never asks for, stores or tries a password.
5. **One suggestion per statement, for expense-tracker.** Target app `expense-tracker`, entity `statement`, action
   `create`, with the contract's proposed fields (the header, the reconciliation and the lines as one list). Nothing
   is applied without the person's accept.
6. **The applier gets an expense-tracker route** until expense-tracker moves into My Hub (task 168): an accepted
   statement is one apply operation (contract version 1, the suggestion id as its idempotency key) sent to
   `POST https://expenses.cloudutsuk.com/api/hub/apply` with a bearer token and a Cloudflare Access service token
   (`CF-Access-Client-Id`, `CF-Access-Client-Secret`), because the hostname is behind Access. expense-tracker inserts
   the lines through its own ingest and de-duplication, so a line already there from a bank alert collapses by its
   reference. An undo sends a `revert`, which removes only the rows that import created. An account expense-tracker
   does not know answers 422 `unknown_account`: the suggestion fails with the refused field `account_hint`, and the
   inbox asks to add the account first. The route is off, as today, until all four settings
   (`PERSONAL_HUB_EXPENSE_APPLY_URL`, `_TOKEN`, `PERSONAL_HUB_EXPENSE_ACCESS_CLIENT_ID`, `_SECRET`) are set, from
   OpenBao `kv/ai/personal-hub/expense-apply`.
7. **The month is summarised in the hub** from the applied statements the caller reads: money in and out, by
   category, top merchants, recurring payments, largest spends and the change from the month before, over the API
   and as an assistant tool.

#### Considered options

1. **Read statements in expense-tracker** (an upload there): it would need its own PDF parser and model access, and
   the inbox, the reconciliation view and the summary would live outside the hub. Not chosen.
2. **The model reads every line**: one prompt per page with the whole table. Slower, and an amount copied wrong does
   not show until the reconciliation fails. Kept only as the fallback for lines the parser can't read.
3. **One parser per bank**: exact for the banks it knows, nothing for the rest, and the owner did not name the banks.
   Not chosen: one generic parser, with the model as the fallback.
4. **Wait for task 168** and apply through a My Hub module: the owner wants the statement read now, and 168 is a
   careful data move planned for later. The separate route is retired with it.
5. **Ask for a locked PDF's password**: a password is a secret the hub should never hold, and the owner's statements
   are not locked. Not chosen.

#### Consequences

- Good: a statement is read without the model in the common case, quickly and exactly; a wrong read shows as a
  reconciliation note before anything is applied.
- Good: the ten kinds and the golden set's measured prompts are untouched.
- Good: expense-tracker keeps owning its rows and its de-duplication; a revert takes back only the import's rows.
- Bad: a second write route with its own secrets (a bearer token and an Access service token) to keep and rotate,
  until task 168.
- Bad: a layout the parser does not know leans on the model, line by line, and may come out not reconciled; the
  person then corrects it or enters it by hand.

#### Related

- Phase 94: Statements, tasks 175, 176 and 177
- [ADR 0027](#adr-0027), [ADR 0029](#adr-0029), [ADR 0030](#adr-0030)

{% endraw %}
<!-- adr:end -->

{% include project-nav.html %}
