---
layout: post
title: "Personal Assistant: Interview Questions"
date: 2026-12-11 00:30:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, Interview Prep, Architecture]
description: "Software architect interview questions and answers drawn from Personal Assistant."
project: personal-assistant
project_interview: true
image:
  path: /assets/img/projects/personal-assistant/interview-questions.webp
  alt: "Personal Assistant: Interview Questions - Projects hero image"
---

These are the questions I'd expect in a design interview, answered from Personal Assistant as an architect, a
developer, a DevOps engineer and an SRE. The one-line pitch I'd open with: a private hub for a family's own data,
multi-tenant and masked by default, with an assistant on local models that answers across apps and cites every
record it used. Every example uses the invented demo family; the numbers are dated in the
[Metrics](/posts/projects/personal-assistant/10-quality-assurance/#metrics) section.

<!-- more -->

{% include project-nav.html %}

{% include project-iq-roles.html %}

## Project Overview and Your Role
{: #project-overview-and-your-role }

<details class="project-iq" markdown="1" id="project-overview-and-your-role-q1">
<summary>Walk me through a frontend or backend application you designed and built end to end.</summary>

<div class="iq-role" data-role="architect" markdown="1">

I'd pick Personal Assistant: a private hub for a family's own data with an assistant that answers questions about the person, with citations, on local models only. End to end it's five parts. Each source app (expenses, tasks, job search, a child's learning app) exports its records in one contract I wrote. A collector pulls those exports by cursor into Postgres with forced row-level security. A knowledge graph in the same database links the people, companies, accounts and places the records name. An assistant answers through read-only MCP tools that run as the signed-in person, and a FastAPI hub API serves it all, masked, to screens inside my phone app.

The trade-off I'd lead with: I made it multi-tenant and masked by default before a second person ever used it. That cost time up front, and it's the reason every later feature inherited isolation instead of re-implementing it.

Deeper: [system context](/posts/projects/personal-assistant/05-technical-architecture/#system-context-and-component-architecture), [first slice](/posts/projects/personal-assistant/03-product-planning/#mvp-definition)

</div>

<div class="iq-role" data-role="developer" markdown="1">

The backend is a Python 3.12 package with one module per concern: `contract`, `db`, `collector`, `graph`, `mcp`, `assistant`, `redaction`, `api`, `demo`. The concepts I'd walk through, each tied to the code:

- **ASGI and FastAPI:** the hub API, with a pure ASGI layer that verifies the bearer token before any route.
- **Dependency injection:** routes take the caller as `Annotated[Identity, Depends(current)]`, so no route can forget authentication.
- **Pydantic-style validation:** query parameters with patterns and bounds (`limit` 1 to 200, dates as ISO).
- **Transactions as identity:** every read runs inside `user_session(conn, user_id)`, one transaction with the user set.
- **Server-sent events:** `/v1/ask` streams `started`, `tool_call_started`, `answer_delta`, `final`.

```python
with conn.transaction():
    conn.execute("SELECT set_config('app.user_id', %s, true)", (user_id,))
    yield conn
```

```bash
make install && make test && make test-db
```

The gap I'd own: the assistant is single-turn; conversation history isn't built.

</div>

<div class="iq-role" data-role="devops" markdown="1">

From the DevOps side the project is one image and two repos. One `Dockerfile` builds the API, the MCP server, the collector and the migrations. The deployment repo holds two kustomize apps for the homelab's `ai` cluster: personal-db (its own Postgres 17) and the hub (the API, two collector CronJobs, a migration Job as an Argo CD sync hook), with default-deny network policies and one ExternalSecret per process.

- **CI:** GitHub Actions on self-hosted homelab runners; `deps` builds a uv cache through Nexus, then `checks`, `db-tests` and gitleaks.
- **GitOps:** Argo CD in the platform cluster syncs both apps from the deployment repo; CI never deploys.
- **Secrets:** OpenBao through External Secrets.
- **Policy:** Kyverno requires digest-pinned images, restricted security contexts and limits.

```bash
kubectl --context k3d-ai -n personal-hub get externalsecret,job,cronjob,deploy,pod,networkpolicy
```

It's been running there since 2026-12-12: personal-db, the API, the two CronJobs and the migration Job, every pod admitted by Kyverno with no exceptions. The owner chose to wait for the platform's tooling for project repos instead of hand-wiring an Argo CD application, so it went live later but with nothing to redo.

The honest gap: running isn't finished. The owner's end-to-end sign-in check, the hub's own Qdrant, real data sources and backups are still to come.

</div>

</details>

<details class="project-iq" markdown="1" id="project-overview-and-your-role-q2">
<summary>What business problem did it solve, and how did you know it was working?</summary>

<div class="iq-role" data-role="architect" markdown="1">

The problem was fragmentation: my family's data lives in half a dozen small apps, and no app can answer a question that crosses two of them, like "what did my interview trip cost?" The hub makes each app export to one contract and answers across all of them, exactly, with a citation for every claim.

How I know it works, before any real user: a golden question set over an invented family, scored strictly (every expected number stated exactly; one cited record outside the answer's support fails it). The tuned set went from 14 of 46 at baseline to 44 of 46 in two rounds, and with eleven multi-hop questions added it's 57 of 57 with masking off and 55 of 57 with masking on. A held-out set nobody tunes on is reported as counts only; its multi-hop part went from 5 of 9 to 7 of 9 (masking off) and 2 of 9 to 8 of 9 (masking on).

> **TODO:** Usage KPIs after deployment (questions per week, citations opened) aren't chosen yet.
{: .prompt-warning }

Deeper: [success metrics](/posts/projects/personal-assistant/01-vision-and-business-context/#success-metrics-and-business-kpis), [Metrics](/posts/projects/personal-assistant/10-quality-assurance/#metrics)

</div>

</details>

<details class="project-iq" markdown="1" id="project-overview-and-your-role-q3">
<summary>What was your role, and which architectural decisions did you own?</summary>

<div class="iq-role" data-role="architect" markdown="1">

I'm the owner and the only builder, so I owned every decision, and I wrote each one down as an ADR: a multi-tenant hub on the homelab with local models only (0001), the graph as a property graph in Postgres (0002), redaction on the server and on by default (0003), the front end inside my existing phone app (0004), Python with FastAPI and uv (0005), every source app becoming multi-tenant (0006), Keycloak as the only gate (0007), backups staying on the homelab (0008), personal data isolated from the platform by its own realm, Qdrant and databases (0011), and entities resolved by exact keys per reader (0012).

The one I'd talk about in an interview is 0003: masking on the server, so the model itself never sees a hidden value. It made the assistant harder to tune, and it means a screen recording or a model transcript can't leak what the person didn't unlock.

Deeper: [ADR log](/posts/projects/personal-assistant/05-technical-architecture/#architectural-decision-records)

</div>

<div class="iq-role" data-role="developer" markdown="1">

I wrote the code across the stack, but the parts I'd call mine as a developer are the assistant's tool loop and the redaction library.

- **Tool loop:** at most six model calls per question, the last without tools; tool results wrapped and labelled; refused arguments fed back to the model.
- **Citations:** the model cites short refs; the server builds the citations from the tool results, so a model can't invent a record key.
- **Grounding check:** every number, date and time in the answer is looked up in this turn's facts; money in minor units grounds the major unit exactly (1325683 grounds `13,256.83`, not `13,257`).
- **Masking:** `mask_result` replaces every hidden field with a mask object carrying a placeholder or pseudonym and an AES-SIV field token.

```bash
uv run pytest tests/test_assistant_unit.py tests/test_masked_answers_unit.py -q
```

The gotcha I'd mention: placeholders confused the model at first; answers said "the amount is hidden" until the prompt said the placeholder *is* the value.

</div>

<div class="iq-role" data-role="devops" markdown="1">

On the DevOps side I owned the CI, the deployment manifests and the first-deploy runbook.

- **CI on homelab runners without Docker or make:** a script runs a Makefile target's recipe lines, and another starts Postgres 17 from pinned binaries for the database tests.
- **Offline installs:** one job builds a uv cache through Nexus; the others install with `uv sync --frozen` and no network.
- **Manifests:** default-deny network policies, one ExternalSecret per process, the migration Job as a sync hook, CronJobs for `sync` (every 6 hours) and `run-requests` (every 2 minutes).
- **Runbook:** ten ordered steps with who runs each, on which machine, the checks and the way back, plus the decisions the owner had to make first.

```bash
python3 scripts/ci_postgres.py make test-db
```

The decision I'd describe is D2: mounting personal-db's host folder recreates the `ai` cluster. The owner chose one planned recreation after a backup, so there's one outage and the database's data lives outside the node. The hub's own Qdrant didn't make that change: its index will stay inside the node and be rebuilt by re-ingest, since it's derived data.

</div>

</details>

<details class="project-iq" markdown="1" id="project-overview-and-your-role-q4">
<summary>Who were the users and stakeholders, and how did their needs shape the design?</summary>

<div class="iq-role" data-role="architect" markdown="1">

The users are a family: two adults and a child in a workspace, and later other families. In the project I use an invented one (Asha, Ravi and Mira Demo) for every test and demo, and their needs shaped three things.

1. **A child's data.** Mira's records are hers but visible to the adults; she can't consent for herself, and a database trigger stops a child from ever being an owner.
2. **Privacy inside a family.** Ravi's birthday gift for Mira is shared with Asha only, which is why visibility has a "named members" option, not just private or shared.
3. **Showing it to someone.** The owner wanted to demo it safely, which made masking the default and reveal a one-value, passkey-gated, 30-second thing.

The stakeholder outside the family is the platform: personal data must never reach its agents, so the hub has its own realm, Qdrant and databases.

Deeper: [personas](/posts/projects/personal-assistant/01-vision-and-business-context/#target-users-and-personas), [business rules](/posts/projects/personal-assistant/02-requirements-gathering/#business-rules)

</div>

</details>

## System Design and Architecture
{: #system-design-and-architecture }

<details class="project-iq" markdown="1" id="system-design-and-architecture-q1">
<summary>If you had to design this application from scratch on a whiteboard, with a frontend, a backend and a data store, how would you approach it?</summary>

<div class="iq-role" data-role="architect" markdown="1">

I'd start from the questions, not the boxes. "How much did we spend in October" needs an exact sum; "what did the recruiter say" needs text search; "what links this payment to that interview" needs a graph. So: a structured store for numbers, a vector index for text only, and a graph for links, all filtered by the same tenancy rule.

On the whiteboard: apps export to one contract; a collector pulls and validates; Postgres with row-level security holds records, typed views and the graph; read-only tools run as the signed-in user; an assistant on local models picks tools and cites records; an API masks everything; a phone front end shows it with an eye per value. The key trade-off I'd name is putting authorization in the database rather than the API, so every new tool or route inherits it.

Deeper: [system context](/posts/projects/personal-assistant/05-technical-architecture/#system-context-and-component-architecture), [data model](/posts/projects/personal-assistant/05-technical-architecture/#data-architecture-and-data-models)

</div>

<div class="iq-role" data-role="developer" markdown="1">

I'd sketch the code path for one question, because that's where the design shows:

- **Route:** `POST /v1/ask` with a bearer token; the caller is resolved by a dependency, never from the body.
- **Assistant:** builds the prompt with today's date and named periods from an injectable clock, offers the tools with the MCP server's own schemas.
- **Tools:** called in process (`MCPServer.call_tool`); each opens `user_session(<user>)` and runs a fixed query over a `hub.*` view.
- **Masking:** results pass through the masker before the model sees them.
- **Answer:** text with `[n]` markers, citations built by the server, a `grounded` flag.

```python
work = queries.timeline_page(tz, **arguments, **narrowed)
with hub.db.session(caller.user_id, read_only=True) as session:
    return hub.masker.read(session, caller, work, tool="timeline", arguments=arguments)
```

```bash
make api   # 127.0.0.1:8080
```

What I'd add on a real whiteboard: conversation history, which today is only an interface.

</div>

</details>

<details class="project-iq" markdown="1" id="system-design-and-architecture-q2">
<summary>What are the main components, and how are responsibilities split between them?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Six components, each with one responsibility:

| Component | Owns |
|---|---|
| Record contract | What a record is, its privacy classes, its key |
| Collector | Getting records in: consent, cursor, validation, idempotent writes, tombstones |
| personal-db | Storing them and deciding who reads what (row-level security) |
| MCP tools | Read-only, bounded questions over the views and the graph |
| Assistant | Choosing tools, citing, refusing what it can't ground |
| Hub API | Identity from the token, masking, reveal, workspaces, consent, forget |

The split that matters most is the two database roles: the collector writes and knows nothing about users; the API and tools read as one user and never write a record. A bug in one can't become a breach in the other.

Deeper: [identity and access](/posts/projects/personal-assistant/05-technical-architecture/#identity-and-access-architecture)

</div>

<div class="iq-role" data-role="developer" markdown="1">

In code, the boundaries are modules with narrow interfaces:

- **`contract`:** the validator and `effective_privacy`, used by the collector and the tools.
- **`db`:** migrations, `user_session`, `upsert_record`; the only place SQL for writing lives.
- **`collector`:** sources file, export client, sync, and two sink interfaces (`EmbeddingSink`, `GraphSink`) fed from an outbox.
- **`mcp`:** the tools; each a function with typed arguments, a fixed query and an annotated result.
- **`assistant`:** the loop, the model client with its allowlist, grounding, citations.
- **`redaction`:** masking, tokens, reveal.
- **`api`:** routes that compose the above.

The sinks are the extension point I like: the graph builder is just the outbox's `graph` sink, idempotent and equal to a rebuild.

```bash
uv run python -m personal_hub.collector graph-rebuild --workspace ws_demo_family
```

The gap: the embedding sink does nothing yet; it arrives with the hub's own Qdrant, which isn't deployed even though the rest of the hub runs since 2026-12-12.

</div>

<div class="iq-role" data-role="devops" markdown="1">

Operationally the components collapse into three processes from one image, each with its own database role and its own Secret:

| Process | Kubernetes object | Database role |
|---|---|---|
| Hub API (with the tools and assistant in process) | Deployment | `hub_api`, member of `personal_hub_app` |
| Collector (`sync`, `run-requests`) | Two CronJobs | `hub_collector`, member of `personal_hub_collector` |
| Migrations | Job, Argo CD sync hook | `hub_owner` |

There's no pod for the MCP server yet: the API calls its tools in process, and nothing else may call them until the platform's MCP guard grants it. Fewer moving parts until there's a second caller.

```bash
kubectl --context k3d-ai -n personal-hub get cronjob,job,deploy
```

The gap: the rate limit lives in the API process, so a second replica would need a shared one (Redis or Postgres).

</div>

</details>

<details class="project-iq" markdown="1" id="system-design-and-architecture-q3">
<summary>Which non-functional requirements drove the architecture the most?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Three, in this order:

1. **Isolation.** A query as one user must never return another family's rows. That put authorization in Postgres, forced on every table, with the user set per transaction.
2. **Privacy on screen and in the model.** Masked by default, on the server, so neither the screen nor the model holds a value the person didn't unlock. That shaped the tools (they return masked results), the prompt (placeholders are values) and the API (reveal is a separate, step-up route).
3. **Local models only.** Personal data never leaves the homelab for inference, which means one GPU host for everyone: hence bounded rounds, a rate limit and a capacity check before inviting families.

Performance came fourth: a 2-hop graph walk under 200 ms on a million links, which forced a redesign of how the visibility rule is evaluated.

Deeper: [non-functional requirements](/posts/projects/personal-assistant/02-requirements-gathering/#non-functional-requirements)

</div>

<div class="iq-role" data-role="sre" markdown="1">

From an SRE angle the requirements that shaped the design are the ones I can measure:

- **Isolation and leaks** are tested on every pull request: every tool and route as every member of two families, and leak tests that search every body, header and stream event for the demo family's sensitive values.
- **Grounding** is an SLI of sorts: the golden run's pass rate, with masking off and on, dated.
- **Latency** is bounded by design: at most six model calls, time budgets per call and per question, a cap on tool result size.
- **Graph latency:** 2-hop p95 83 ms on a million links (target 200 ms).
- **Telemetry hygiene:** counts, codes and durations only.

```bash
uv run python -m personal_hub.collector status --json
```

The gap: no availability target is agreed and no metrics are exported yet (task 014), so today the SLIs live in test reports, not dashboards.

</div>

</details>

<details class="project-iq" markdown="1" id="system-design-and-architecture-q4">
<summary>Which architectural options did you consider and reject, and why?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Four I rejected:

| Option | Why not |
|---|---|
| Vector search for everything | "How much" needs a sum, not similar text. Numbers come from SQL; only text is embedded |
| A separate graph database | Two stores to keep consistent and two authorization models. A property graph in Postgres shares row-level security with the records (ADR 0002), with openCypher-friendly names so a graph engine can be added by export later |
| Masking in the UI only | The model and any transcript would hold real values. Masking happens on the server (ADR 0003) |
| Sharing the platform's databases and vector store | Personal data next to the platform's superusers. It got its own realm, Qdrant and Postgres (ADR 0011) |

I also turned down a hand-wired Argo CD application to deploy sooner: waiting for the platform's tooling meant nothing to redo later, and the hub went live through it on 2026-12-12.

Deeper: [ADRs](/posts/projects/personal-assistant/architecture-decision-records/)

</div>

</details>

<details class="project-iq" markdown="1" id="system-design-and-architecture-q5">
<summary>Monolith, modular monolith or microservices, what did you choose and why?</summary>

<div class="iq-role" data-role="architect" markdown="1">

A modular monolith, deployed as three processes from one image. The API, the MCP tools and the assistant run in one process; the collector and the migrations run as jobs from the same image.

Why: the boundaries that matter are about **privilege**, not scale. The collector writes, the API reads as one user, the migrations alter the schema, and those are separate processes with separate database roles and Secrets. Splitting the API, tools and assistant into services would add network hops and token handling without changing who can see what.

The seam for later is already there: the tools are an MCP server with their own token check, so when a second caller needs them (through the platform's MCP guard), they become their own deployment without code changes.

Deeper: [hosting model](/posts/projects/personal-assistant/05-technical-architecture/#hosting-and-deployment-model)

</div>

<div class="iq-role" data-role="developer" markdown="1">

In code the monolith is modular by import rules more than by folders:

- **Routes call libraries**, never SQL directly; the timeline route calls `queries.timeline_page`, the same query the MCP tool uses.
- **The assistant calls tools through the MCP server's own interface** (`MCPServer.call_tool`), with the server's schemas, so in-process and over-HTTP calls behave the same, including audit.
- **Sinks are interfaces**, so the collector doesn't import the graph builder's internals.

```bash
make mcp   # the same tools over streamable HTTP on 127.0.0.1:3000/mcp
```

The cost of the monolith I'd admit: one Python process holds the model client, the masker's key and the database role together; a compromise of the API process gets all three.

</div>

<div class="iq-role" data-role="devops" markdown="1">

For deployment, "monolith" means one image tag, one build, one signature, and three workload types:

- a **Deployment** for the API (with probes on `/healthz` and `/readyz`);
- two **CronJobs** for the collector, with their own ServiceAccount, Secret and database role;
- a **Job** for migrations as an Argo CD sync hook, so the schema is current before the API rolls.

One image keeps versions in lock-step: the collector and the API can't disagree about the schema. The separation that matters is in Secrets and network policies, not images: each process gets only its own database password, and the namespace starts from deny.

```bash
kubectl --context k3d-ai -n personal-hub get deploy,cronjob,job
```

This runs on the `ai` cluster since 2026-12-12. The gotcha from the first start: the API's settings check refused the model gateway's in-cluster `http` Service URL, because the code allowed plain http only for loopback ([L018](/posts/projects/personal-assistant/lessons-learned/#lesson-l018)). Now I load the deployed configuration through the app's own settings loader before a first deploy.

</div>

</details>

## Technology Choices
{: #technology-choices }

<details class="project-iq" markdown="1" id="technology-choices-q1">
<summary>Which technologies did you use across the stack, and why those?</summary>

<div class="iq-role" data-role="architect" markdown="1">

| Layer | Choice | Why |
|---|---|---|
| Services | Python 3.12, FastAPI, uv | Same stack as the platform's other services; one image for every process (ADR 0005) |
| Tools | FastMCP (`mcp` package) | The assistant's tools as an MCP server, grantable later through the platform's guard |
| Store and graph | Postgres 17 | Row-level security for rows and links alike (ADR 0002) |
| Text | The shared RAG engine's `personal` space, its own Qdrant | One engine for the platform, isolated per space |
| Models | Local models through the homelab gateway | Data never leaves the homelab (ADR 0001) |
| Identity | Keycloak, its own realm | Google sign-in, invites, passkey step-up |
| Front end | flashy (React 19, Vite) | An installed phone app already in daily use (ADR 0004) |
| Delivery | Argo CD, Kyverno, OpenBao | The platform's GitOps and policy |

Deeper: [technology selection](/posts/projects/personal-assistant/05-technical-architecture/#technology-and-framework-selection)

</div>

<div class="iq-role" data-role="developer" markdown="1">

The libraries I actually touch every day:

- **psycopg 3** (`psycopg[binary]`, a wheel, because CI installs offline): explicit transactions, bound parameters, `set_config` per transaction.
- **FastAPI:** `Annotated[..., Query(...)]` parameters with patterns and bounds, `Depends` for the caller.
- **httpx:** the collector's export client, streaming the body with a size limit and `follow_redirects=False`.
- **The `mcp` package:** `MCPServer` for the tools over streamable HTTP and in process.
- **AES-SIV** (from a crypto library) for field tokens; keyed hashes for pseudonyms.
- **python-dateutil:** recurrence rules for published calendars (added 2026-12-10).
- **pytest and ruff.**

```bash
uv add 'psycopg[binary]'   # a wheel; lock takes only releases at least 14 days old
uv run ruff check && uv run ruff format --check
```

The gotcha: `uv lock` refuses releases newer than 14 days, so a just-released fix has to wait or be pinned deliberately.

</div>

<div class="iq-role" data-role="devops" markdown="1">

On the delivery side:

- **GitHub Actions** on self-hosted homelab runners (`runs-on: homelab`), actions pinned by commit SHA.
- **uv with a Nexus-backed cache:** packages downloaded once per run, installs offline.
- **Zot** registry and **Cosign** signatures (with the image job).
- **Argo CD** in the platform cluster, **kustomize** apps in the deployment repo.
- **Kyverno** for digest pinning, security context and limits.
- **OpenBao + External Secrets** for secrets.
- **Keycloak** realm created by a host script.

```yaml
- uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
  with:
    persist-credentials: false
- run: uv sync --frozen
- run: scripts/ci-make.sh test
```

The gap: the runners have no Docker daemon, which is why tests start Postgres from pinned binaries, and why the image build has to go through the platform's build workflow.

</div>

</details>

<details class="project-iq" markdown="1" id="technology-choices-q2">
<summary>How do you evaluate and choose between competing technologies?</summary>

<div class="iq-role" data-role="architect" markdown="1">

I evaluate on three things, in order: does it fit the constraint that can't move, can I measure the difference, and what does it cost to undo.

For Personal Assistant the fixed constraint is privacy: anything that would put personal data in a second store, a cloud model or a shared database loses first. Measurement decided the rest. The chat model is the clearest example: on the same code, `qwen3.6-35b-a3b` answered 44 of 46 golden questions and `gemma-4-26b-a4b` 35 of 46, faster (5.3 against 9.2 seconds median) but leaving out figures the tools gave it. Nine more right answers were worth four seconds.

For the graph I compared a graph database with tables in Postgres and chose Postgres because the authorization model comes free; then I benchmarked it at a million links before trusting it.

Deeper: [technology selection](/posts/projects/personal-assistant/05-technical-architecture/#technology-and-framework-selection)

</div>

<div class="iq-role" data-role="developer" markdown="1">

As a developer I evaluate by building the smallest real thing and testing it against the hard case.

- **Models:** the golden run takes a model name; switching is one variable, and the report is ids, outcomes, counts and seconds.
- **Graph walks:** the benchmark script fills Postgres with 250,000 records and a million skewed links and times each tool under row-level security.
- **Libraries:** a dependency must ship a wheel and be at least 14 days old; that rules some out before any benchmark.

```bash
PERSONAL_HUB_ASSISTANT_MODEL=gemma-4-26b-a4b PERSONAL_HUB_GOLDEN_SET=tuned \
  PERSONAL_HUB_GATEWAY_URL=... PERSONAL_HUB_GATEWAY_KEY=... make test-db
uv run python scripts/ci_postgres.py uv run python scripts/bench_graph.py --edges 1000000
```

The gotcha: model runs vary; one or two questions change sides run to run, so I compare rounds, not single questions.

</div>

</details>

<details class="project-iq" markdown="1" id="technology-choices-q3">
<summary>Where did you build, and where did you buy or reuse?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Built: the contract, the collector, the store's schema and policies, the graph, the tools, the assistant, the redaction library, the hub API and the screens. Those are where the privacy guarantees live, so they had to be mine and tested.

Reused from the platform: Keycloak for identity, OpenBao for secrets, Argo CD and Kyverno for delivery, the model gateway and the local models, Qdrant and the shared RAG engine for text, the reusable CI workflows. The hub adds a realm, a Qdrant instance and a Postgres of its own, but on the platform's patterns.

Reused from my own apps: flashy as the front end instead of a new app, and Hermes' calendar reader rules for published calendars.

Bought: nothing. Cloudflare's free tier carries the tunnel and two apps' data.

Deeper: [dependencies](/posts/projects/personal-assistant/01-vision-and-business-context/#scope-assumptions-constraints-and-dependencies)

</div>

<div class="iq-role" data-role="devops" markdown="1">

From DevOps, reuse is most of the infrastructure:

- **Reused workflows:** the uv cache job and the image build come from the platform's reusable workflows, so the hub's CI is mostly calls.
- **Reused patterns:** personal-db is a host-folder Postgres like the platform's other databases; the apps live where the platform's pattern for project repos puts them.
- **Reused services:** OpenBao, External Secrets, Keycloak, Argo CD, Kyverno, Zot.
- **Built for the hub:** host scripts that write its secrets and create its realm, its manifests, the CI helper scripts.

```yaml
deps:
  uses: <platform repo>/.github/workflows/uv-cache.yaml@main   # the platform's reusable uv-cache workflow
```

The trade-off: reusing the platform's deployment pattern meant waiting for its tooling (platform-as-code 088/089), so the hub went live later than its code was ready, on 2026-12-12, through Argo CD from the deployment repo. The pay-off showed on the first start: both issues were fixed in code and manifests the same night, with no exception added to any platform policy.

</div>

</details>

## Frontend Architecture
{: #frontend-architecture }

<details class="project-iq" markdown="1" id="frontend-architecture-q1">
<summary>How is the frontend (or user-facing interface) structured, in terms of framework, routing, components and state?</summary>

<div class="iq-role" data-role="architect" markdown="1">

The front end lives inside flashy, my installed phone app, as one extra tile (ADR 0004). It's React with Vite. The hub's code is compiled in only when the build sets `VITE_HUB_ENABLED=true`; without it the build is byte for byte the one without the feature, and a test proves that.

Inside the tile there are three sections (Ask, Timeline, Family) and screens on top (a record, an entity, the account), each a history entry so the phone's back gesture works. State is deliberately thin: the server is the source of truth, nothing is cached, and a revealed value lives only in component state.

The trade-off: putting it in an existing app meant no new install and an app people already open; the cost is that the hub's screens share flashy's release cycle and deploy.

Deeper: [information architecture](/posts/projects/personal-assistant/04-user-experience-and-design/#information-architecture)

</div>

<div class="iq-role" data-role="developer" markdown="1">

The React concepts, as the hub's screens use them:

- **Components:** `AskView`, `TimelineView`, `FamilyView`, `EntityView`, `RecordView`, `AccountView` under `src/personal-hub/`.
- **Context:** a reveal provider holds revealed values and their timers; `useReveal()` gives pills `reveal`, `revealAll` and `revealNamed`.
- **Custom hooks:** `useAsk` drives the stream states.
- **Effects with cleanup:** timers that hide a value after 30 s, listeners for the app going to the background.
- **Conditional rendering:** empty, working, not found, rate limited, signed out, offline, error.
- **Environment variables:** `VITE_HUB_API_URL`, `VITE_HUB_OIDC_ISSUER`, `VITE_HUB_REVEAL_SECONDS`.
- **Lazy loading:** the hub's screens are their own chunk, loaded when Ask is opened.

```ts
// A revealed value lives in this provider's state and nowhere else:
// not in the URL, storage, a log or a cache.
type Shown = { status: "revealed"; text: string; until: number } | { status: "gone" | "stale"; until: number };
```

```bash
npm run dev && npm test && npm run build
```

Gap: no screen has run against the real hub yet.

</div>

</details>

<details class="project-iq" markdown="1" id="frontend-architecture-q2">
<summary>How does the user interface handle loading, errors and large data sets?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Loading and errors are explicit states, because a streamed answer has many: empty, working ("Looking at spending summary…" from the tool's name), text arriving, final, not found, could not answer, rate limited (counting down from `Retry-After`), busy, signed out, offline, and an error with its request id.

Large data sets never arrive whole. The timeline loads 30 records at a time on the server's cursor with "Load more"; the hub caps a page at 200 and a window at 366 days. The entity page draws only one and two links away. Every list is masked per field, so the screen never needs the full data to render.

The trade-off I chose is "Load more" over infinite scroll: on a masked screen, a person should decide when more of their data appears.

Deeper: [interaction patterns](/posts/projects/personal-assistant/04-user-experience-and-design/#interaction-patterns)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Streaming:** `sse.ts` reads the `/v1/ask` response as server-sent events and maps each event type to a state.
- **Errors:** one error shape from the hub; `step_up_required` is special-cased and carries `acr` and `max_age` for the identity provider.
- **Paging:** `next_cursor` from the timeline is sent back with the same filters; a cursor the server didn't write is a 422.
- **Rate limits:** a 429 shows a countdown from `Retry-After`.

```ts
if (error.code === "step_up_required") throw error;   // handled by the reveal flow, not shown as a failure
```

```bash
npx vitest run tests/personal-hub
```

The gotcha: the step-up redirect can't carry the answer (it can hold personal values), so only the question, the open record's key and the tapped eyes survive in sessionStorage, and the question is asked again on return.

</div>

</details>

<details class="project-iq" markdown="1" id="frontend-architecture-q3">
<summary>How do you keep the frontend fast and accessible?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Fast: the hub's code is a separate chunk loaded only when Ask opens, so flashy's start-up doesn't pay for it; the answer streams, so the first words arrive before the tools finish; lists page by 30. There's no caching of hub responses at all (`no-store`, no service worker route), which costs some speed and is the right call for personal data.

Accessible: the entity graph has a list twin with the same links for the keyboard and screen readers; citation chips are buttons; the status line says in words how many values are revealed.

> **TODO:** No accessibility audit has run on the hub's screens; I'd add axe to the Playwright leak check (task 034).
{: .prompt-warning }

Deeper: [accessibility design](/posts/projects/personal-assistant/04-user-experience-and-design/#accessibility-design)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Code splitting:** the hub is imported lazily behind the flag; with the flag off it isn't in the bundle at all.
- **SVG without a library:** the entity page's 1–2 link drawing is a fixed radial layout in `graph.ts`, so no graph library ships to the phone.
- **Plain text rendering:** answers are text nodes, never `dangerouslySetInnerHTML`, which is also a security choice.
- **Paging, not virtualisation:** the timeline appends 30 records per "Load more", so lists stay short enough not to need a virtual list.

```ts
// The hub API client. Every call carries the access token in Authorization, is never
// cached (`cache: "no-store"`; the service worker has no route for it either) and sends no cookie.
```

```bash
VITE_HUB_ENABLED=true npm run build && npx vite preview
```

Gap: no performance budget is measured on a real phone yet.

</div>

<div class="iq-role" data-role="sre" markdown="1">

For an SRE the front end's health is the hub's: the user feels the time to first streamed token and the answer's total time. The assistant's median on the golden runs is about 9 seconds per question with the default model, so the stream matters: people see tool progress while it works.

What I'd watch now that it runs (since 2026-12-12, demo data only): the API's latency for `/v1/ask` until `final`, 429s per user (the rate limit biting), 401 `step_up_required` rates (too many means the window is too short), and errors by code. The front end logs nothing and caches nothing, so all signals come from the server side.

```bash
curl -s "https://<hub-api-host>/readyz"
```

> **TODO:** An answer-latency objective isn't agreed. A cold model can take minutes to load; that's the first thing a latency alert would catch.
{: .prompt-warning }

</div>

</details>

<details class="project-iq" markdown="1" id="frontend-architecture-q4">
<summary>How is the frontend built, configured per environment and served?</summary>

<div class="iq-role" data-role="architect" markdown="1">

flashy is a static Vite build deployed to Cloudflare Pages by its own workflow. The hub adds build-time settings: the API's base URL, the identity provider's issuer and client id, the scopes, and how long a revealed value stays. There's one production environment; "per environment" is mostly the flag: unset in the deployed app, set in a local `.env.local` for development.

The design choice is that turning the hub on is a build, not a runtime toggle, so code that isn't ready can't be switched on by a setting, and the flag-off build is verifiably identical to before.

Before the flag goes on: the Keycloak client (public, PKCE S256, the hub API's audience, `acr`, `auth_time` and `sid` in the token), the deployed API over HTTPS, and a phone check.

Deeper: [feature flags](/posts/projects/personal-assistant/08-development-preparation/#feature-flags)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Vite env variables:** only `VITE_*` reach the client; `config.ts` validates them (HTTPS or a same-origin path for the API, HTTPS for the issuer, a client id, 5 to 900 seconds for reveal) and refuses to start the hub otherwise.
- **OIDC in the browser:** authorization code with PKCE (S256) on `fetch` and Web Crypto, no library; tokens in memory only; refresh tokens rotated.
- **Local development:** `.env.local` (not committed) and `npm run dev`.

```ts
if (!(secureUrl(apiUrl) || /^\/[^/]/.test(apiUrl))) problems.push("VITE_HUB_API_URL");
if (!secureUrl(issuer)) problems.push("VITE_HUB_OIDC_ISSUER");
```

```bash
# VITE_HUB_ENABLED, VITE_HUB_API_URL, VITE_HUB_OIDC_ISSUER, VITE_HUB_OIDC_CLIENT_ID in .env.local (not committed)
npm run dev
```

The gotcha: tokens in memory mean reopening the app signs in again, one redirect while the identity provider's session lasts. That's the price of not storing tokens.

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **Build:** `npm run build` type-checks the app, its server-side functions and its service worker, then builds with Vite.
- **Deploy:** flashy's own workflow deploys to Cloudflare Pages with credentials from OpenBao.
- **The flag:** the deploy workflow doesn't set `VITE_HUB_ENABLED`, so production stays without the hub; turning it on is a one-line change there.
- **Caching:** the service worker precaches only the app's own files and has no route for API calls.

```bash
npm ci && npm test && npm run build
```

The test I'd point at: it builds the app with the flag off and with it on, reads the output, and fails if the flag-off build differs from main's in any byte. That's how a hidden feature in a live app stays truly hidden.

</div>

</details>

## Backend and API Design
{: #backend-and-api-design }

<details class="project-iq" markdown="1" id="backend-and-api-design-q1">
<summary>How do CRUD operations work in the backend, from request to persisted data?</summary>

<div class="iq-role" data-role="architect" markdown="1">

There's very little classic CRUD, and that's deliberate. Records are created and updated only by the collector, from the apps' exports; the API never writes a record. What the API does write is account data: workspaces, members, invites, consents, settings, "sync now" requests, forgets. Each of those is a row the database's policies check, or a call to a function of the schema owner that checks the caller.

So "from request to persisted data" is: the token's `sub` becomes the user for one transaction, the statement runs as the application role, and row-level security or a trigger decides. A refusal comes back as 403, 404 or 409 with a fixed sentence and no detail. Deletes of records only happen through forget functions, which also queue the deletes for the graph and vectors in the same transaction.

Deeper: [hub API](/posts/projects/personal-assistant/05-technical-architecture/#api-and-integration-architecture), [retention and deletion](/posts/projects/personal-assistant/07-data-and-integration/#data-retention-and-deletion)

</div>

<div class="iq-role" data-role="developer" markdown="1">

The concepts, in the order a request meets them:

- **Routing:** FastAPI routes per resource (`/v1/workspaces`, `/v1/consents`, `/v1/sources/{name}/sync`, `/v1/forget`).
- **Dependencies:** the caller from `Depends(current)`; the services from `Depends(services)`.
- **Validation:** query and body parameters with patterns, lengths and ranges; a 64 KiB body limit.
- **Transactions:** `hub.db.session(caller.user_id)` wraps the call; it commits on success and rolls back on an exception.
- **Error mapping:** what row-level security hides is 404; what a policy, trigger or constraint refuses is 403 or 409.
- **Audit:** one event per state-changing call, written once (by the library or by the database function that already writes it).

```python
with hub.db.session(caller.user_id, read_only=True) as session:
    return hub.masker.read(session, caller, work, tool="timeline", arguments=arguments)
```

```bash
uv run pytest tests/test_api_unit.py -q && make test-db
```

The gotcha: removing a member takes two calls with a ten-minute single-use token, because a remove also forgets their rows.

</div>

</details>

<details class="project-iq" markdown="1" id="backend-and-api-design-q2">
<summary>How did you design the API, in terms of style, resources, versioning, pagination and errors?</summary>

<div class="iq-role" data-role="architect" markdown="1">

REST-ish JSON over HTTPS, versioned in the path (`/v1`), plus one streaming route.

- **Resources:** `/v1/me`, `/v1/timeline`, `/v1/records/{source}/{entity}/{id}`, `/v1/entities/{handle}` and its neighbours and timeline, workspaces, members, invites, consents, sources, settings, forget, export.
- **Streaming:** `POST /v1/ask` as server-sent events, or JSON.
- **Pagination:** opaque cursors (`tl1.…`) that hold only the last item's time and key; the same filters must be sent again; a cursor the server didn't write is 422.
- **Errors:** one shape with a code, a sentence and a request id; `401 step_up_required` says what to ask the identity provider for.
- **Identity:** only from the token; no user id, workspace or role is accepted from the request.

OpenAPI is served only in development, so production doesn't publish its surface.

Deeper: [API architecture](/posts/projects/personal-assistant/05-technical-architecture/#api-and-integration-architecture)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Path versioning:** every route under `/v1`; health checks outside it.
- **Typed query parameters:** `Annotated[str | None, Query(alias="from", pattern=DATE_PATTERN)]`, lists that accept repeats or commas, `limit` 1 to 200.
- **Cursor pagination:** `next_cursor` set when `truncated` is; the client sends it back with the same `from`, `to` and filters.
- **Handles instead of ids:** an entity is named by `en1.` plus 43 characters, its row id sealed with AES-SIV for one user and one session, so a URL can't be guessed or shared.
- **Error shape:** `{"error": {"code", "message", "request_id"}}`, and `step_up` details for reveal.

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  "http://127.0.0.1:8080/v1/timeline?from=2026-11-01&to=2026-11-30&entities=task,meeting&limit=50"
```

The gap: the paged-timeline test failed once on ties in ordering; the fix is ordering by time and then key, the pair the cursor encodes.

</div>

</details>

<details class="project-iq" markdown="1" id="backend-and-api-design-q3">
<summary>How is the backend structured internally, and where does background work run?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Inside one process: routes compose libraries, libraries own SQL, and the database owns authorization. The assistant and the MCP tools are libraries the API calls in process.

Background work runs **outside** the API, in the collector's process with its own database role: a `sync` CronJob every 6 hours over every source, and a `run-requests` CronJob every 2 minutes that runs the "sync now" rows people wrote through the API. That split is on purpose. The API can't write records, and the collector can't read who anyone is. A request that survives a restart of either process is just a row.

Graph building and (later) embeddings are sinks fed from an outbox after each commit, so a failed sink retries on the next run without blocking the sync.

Deeper: [event contracts](/posts/projects/personal-assistant/07-data-and-integration/#event-and-messaging-contracts)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Layers:** `api/routes/*` → `mcp` queries and `redaction` → `db.session`.
- **Background tasks:** none inside the API process; "sync now" inserts into `hub.sync_requests` and returns.
- **The worker:** `python -m personal_hub.collector run-requests` takes waiting rows under an advisory lock, runs each source, and writes the outcome and reason back.
- **Idempotent sinks:** the graph builder is the outbox's `graph` sink, equal to a rebuild.

```bash
uv run python -m personal_hub.collector run-requests
uv run python -m personal_hub.collector graph            # hand what waits in the outbox to the graph
uv run python -m personal_hub.collector graph-rebuild    # build it again from the records
```

The gotcha: one waiting request per source is enforced by the database, so a person tapping "sync now" five times gets one run.

</div>

<div class="iq-role" data-role="devops" markdown="1">

Background work is two CronJobs from the same image as the API, each with the collector's Secret and database role:

| CronJob | Schedule | Runs |
|---|---|---|
| `sync` | 47 minutes past every sixth hour, UTC | Every source in the sources file |
| `run-requests` | Every 2 minutes | Waiting "sync now" rows |

One run per source at a time is an advisory lock in Postgres, so overlapping CronJob runs skip a busy source rather than double-writing. The sources file holds names of environment variables, and the collector's ExternalSecret is added with the first real source: an ExternalSecret that can't sync would hold the whole app's sync wave.

```bash
kubectl --context k3d-ai -n personal-hub create job --from=cronjob/<sync-cronjob> sync-now-manual
```

They run on the `ai` cluster since 2026-12-12. The first sync failed to apply: the homelab's k3s API servers refuse a CronJob's `timeZone`, so the field went and the schedule is written in UTC with the local time in a comment ([L020](/posts/projects/personal-assistant/lessons-learned/#lesson-l020)).

The gap: no real source is connected yet, so `sync` has nothing to pull.

</div>

</details>

<details class="project-iq" markdown="1" id="backend-and-api-design-q4">
<summary>How do you validate input and keep operations safe to repeat?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Validation happens at every boundary, and repeatability is designed in, not bolted on.

- **Input:** every export page through the contract's validator (one error rejects the page); every record must name its source's workspace, member and app; every tool argument typed and bounded; every API parameter with a pattern and range.
- **Repeatable writes:** records are upserted on `(workspace_id, source, entity, id)`, and an older `updated_at` never replaces a newer one, so a sync run twice writes nothing, not even a timestamp.
- **Repeatable requests:** one waiting "sync now" per source; a forget is one transaction; removing a member uses a single-use token.

Deeper: [data validation](/posts/projects/personal-assistant/07-data-and-integration/#data-validation-and-quality)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Contract validation:** JSON Schemas (draft 2020-12) per entity, plus rules the schema can't express: privacy classes, money as `_minor` integers, refs.
- **Ownership check:** a page with a record for another workspace, member or app is rejected whole.
- **Upsert logic:** `apply_record` reports `new`, `changed`, `deleted` or `unchanged`; a tombstone for a record the hub never had is ignored.
- **Tool arguments:** an argument a tool doesn't have, like `user_id`, is refused and fed back to the model.

```bash
uv run python -m personal_hub.contract validate --strict path/to/export-page.json
```

The gotcha: the validator's messages aren't copied into logs or results, because a message can quote the record it complains about.

</div>

<div class="iq-role" data-role="sre" markdown="1">

From reliability's side, repeatability is what lets me retry anything:

- A failed page leaves the cursor at the last good page; the next run asks for the same page again.
- A failed sink keeps its keys in the outbox; the next run hands them over first.
- A sync run twice writes nothing, so a CronJob that fires twice is harmless.
- Retries are bounded: network errors, 5xx and 429 are retried `retries` times with a doubling wait; anything else fails at once with a reason code.

```bash
uv run python -m personal_hub.collector sync --source <name>   # one JSON line: status, reason, counts
```

What I'd alert on: a source with `failed` on consecutive runs (by reason code), and a `cursor-stuck` reason, which means the app's export isn't advancing.

</div>

</details>

## Database and Data Modeling
{: #database-and-data-modeling }

<details class="project-iq" markdown="1" id="database-and-data-modeling-q1">
<summary>Which data store did you choose, and why?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Postgres 17, for records and the knowledge graph alike, in a server of its own (ADR 0011).

Why Postgres: row-level security is the authorization model, and it applies to the graph's tables with the same rule as the records, so a link is readable exactly when its record is. JSONB holds each record's typed payload, privacy map and refs; views give typed columns per domain; SQL does the arithmetic the model isn't allowed to do. And it's what the platform already runs.

Why not a graph database (ADR 0002): a second store with a second authorization model. The graph uses openCypher-friendly names so it can be exported to one later. Why its own server: personal data shouldn't sit next to the platform's database superusers.

Deeper: [data architecture](/posts/projects/personal-assistant/05-technical-architecture/#data-architecture-and-data-models)

</div>

<div class="iq-role" data-role="developer" markdown="1">

The Postgres features the code depends on:

- **Row-level security, forced:** `ALTER TABLE hub.records FORCE ROW LEVEL SECURITY`, so even the table's owner is subject to it.
- **Policies per role:** `records_read` for `personal_hub_app` uses `hub.can_read(...)`; the collector's role has its own.
- **Transaction-local settings:** `set_config('app.user_id', $1, true)`.
- **`security_invoker` views:** the reader's policies apply through `hub.finance`, `hub.jobs` and the others.
- **`SECURITY DEFINER` functions:** forget, accepting an invite.
- **JSONB** for `data`, `privacy` and `refs`.

```sql
CREATE POLICY records_read ON hub.records FOR SELECT TO personal_hub_app
    USING (hub.can_read(workspace_id, owner_user_id, visibility, visible_to));
```

```bash
PERSONAL_DB_OWNER_URL='postgresql://owner@host/personal' make migrate
```

Gotcha: a function per row in a policy was too slow for graph walks; the graph uses a set computed once per statement.

</div>

<div class="iq-role" data-role="devops" markdown="1">

Operationally personal-db is one Postgres 17 pod with its data in a host folder of its own on the homelab, the same pattern as the platform's other databases. Five roles: three login roles (owner for migrations, one for the API, one for the collector) that are members of two group roles; none is superuser, none bypasses row-level security, none can create roles.

```bash
kubectl --context k3d-ai -n personal-hub exec deploy/personal-db -- psql -U postgres -Atc \
  "select rolname, rolcanlogin, rolsuper, rolbypassrls from pg_roles where rolname like 'hub\_%' order by 1"
```

That check is in the runbook's smoke tests. The trade-off: the host folder means mounting it into the `ai` node, which recreates the cluster once; the owner chose that over a volume inside the node that a recreation would lose.

It runs there since 2026-12-12, deployed with the rest of the hub. Gap: no backup yet (task 058); until then only the demo family goes in.

</div>

</details>

<details class="project-iq" markdown="1" id="database-and-data-modeling-q2">
<summary>How is the data modeled, and how did the access patterns shape the model?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Two layers. The raw record, as the contract defines it, keyed by `(workspace_id, source, entity, id)`, with owner, visibility, `data`, `privacy` and `refs`. On top, read-only views per domain with typed columns: `hub.finance`, `hub.jobs`, `hub.job_applications`, `hub.tasks`, `hub.meetings`, `hub.calendar`.

Access patterns shaped both. Questions are mostly "sum or list X in a window", so the views expose typed dates and money and the tools filter by window, member and category. Cross-source questions ("everything about a company") shaped the graph: `entities`, `mentions`, `edges` and `entity_aliases`, each row belonging to a record and carrying its owner and visibility. And the cursor pattern (`updated_at, entity, id`) shaped the export and the timeline.

Deeper: [database schema](/posts/projects/personal-assistant/07-data-and-integration/#database-schema-and-migrations)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Keys:** a natural composite key per record; upserts on it.
- **Money:** `amount_minor` (bigint) plus `currency`; `hub.finance` adds `signed_amount_minor`, negative for a debit.
- **Typed views over JSONB:** a value of the wrong type reads as `NULL` instead of failing the query.
- **Graph rows:** `entities` hold only a hash of one exact key (no personal value); names and aliases sit in rows that belong to a record.
- **Merges as rows:** two things are one only for a reader who can see a record asserting it (ADR 0012).

```sql
SELECT category, sum(signed_amount_minor)
FROM hub.finance
WHERE occurred_at >= '2026-11-01' AND occurred_at < '2026-12-01'
GROUP BY category;   -- as the signed-in user: row-level security applies through the view
```

Gotcha: people and accounts are never matched by name, only by an exact key (email, phone, account number), so the same person under a name only in two apps stays two entities until something links them.

</div>

</details>

<details class="project-iq" markdown="1" id="database-and-data-modeling-q3">
<summary>How were schema changes and data migrations handled?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Numbered SQL migrations, applied by the schema owner from a Job, each in one transaction, recorded in a table; running them again applies nothing, and an applied file is never edited. Eight so far, all additive: tenancy, records, domain views, the outbox, redaction settings, sync requests, forget and retention, and the knowledge graph.

There's no data migration in the usual sense: records come back from the apps through the collector, and a full graph rebuild from the records is a command. That's a deliberate property: anything derived can be thrown away and rebuilt.

Deeper: [database deployment](/posts/projects/personal-assistant/12-cicd-and-release-management/#database-deployment-strategy)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Migration runner:** `python -m personal_hub.db migrate` and `status`, as the schema owner's URL.
- **One transaction per file**, recorded in `hub.schema_migrations`.
- **Tests on a real server:** every CI database job applies all migrations on an empty Postgres 17 first.
- **Rebuildable state:** the graph from the records; the records from the apps.

```bash
PERSONAL_DB_OWNER_URL='postgresql://owner@host/personal' uv run python -m personal_hub.db status
uv run python -m personal_hub.collector graph-rebuild --workspace ws_demo_family
```

The gotcha came from a source app: job-hunter's new migration had the same timestamp prefix as another branch's, and Supabase treats the prefix as the version; it was renamed in the merge.

</div>

<div class="iq-role" data-role="devops" markdown="1">

Migrations ship in the image and run as an Argo CD sync hook Job before the API's pods, with only the schema owner's password in its Secret. The owner role can create and alter, and still reads no record: row-level security is forced on it too, with no policy on the data tables except while the forget functions switch a transaction-local flag on.

```bash
kubectl --context k3d-ai -n personal-hub get job
```

A failed migration fails the sync wave, and the API never starts against a schema it doesn't know. Rollback is roll-forward with the next number.

> **TODO:** The rule for a destructive change (drop or rename) once real data exists isn't written.
{: .prompt-warning }

</div>

</details>

<details class="project-iq" markdown="1" id="database-and-data-modeling-q4">
<summary>How do you handle data retention, backup and restore?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Retention is each person's choice per app (1, 3 or 7 years, or for ever), applied by the collector through the same function as a forget. Forget is one transaction across rows, the outbox's deletes for the graph and vectors, and a mark that stops a later sync from bringing the data back.

Backups (task 058, not built): a nightly `pg_dump` to the DGX Spark, 14 copies, a restore test, personal-db excluded from the Velero backups to Azure (ADR 0008), and not encrypted at first, with encryption decided before outside families (task 059). Until then there's no backup and only the demo family goes in.

Deeper: [backup and restore](/posts/projects/personal-assistant/07-data-and-integration/#backup-and-restore-strategy)

</div>

<div class="iq-role" data-role="devops" markdown="1">

The plan for task 058, as a DevOps job:

- a CronJob (or host timer) running `pg_dump` with a dedicated backup role that bypasses row-level security, the only role that may;
- the dump copied to a folder on the Spark readable only by the backup user;
- 14 copies kept;
- personal-db's namespace excluded from Velero's Azure backups;
- a restore into a throwaway database as the test.

```bash
pg_dump --format=custom --dbname "$BACKUP_URL" --file personal-$(date +%F).dump   # sketch, not built
```

The gap I'd say out loud: today there is no backup at all, which is acceptable only because nothing real is stored.

</div>

<div class="iq-role" data-role="sre" markdown="1">

For SRE the questions are RPO, RTO and proof.

- **RPO:** a nightly dump means up to a day. Records can be re-collected from the apps, so the real loss window is manual entries, lab reports and graph corrections.
- **RTO:** rebuild the cluster from code, restore the dump, let the collector catch up from the restored cursors.
- **Proof:** a restore isn't done until known answers check out. The demo family makes that testable: restore, then recompute some answers in SQL as each member, as the seed test already does.

```bash
pg_restore --clean --dbname "$SCRATCH_URL" personal-latest.dump   # restore test, planned
```

> **TODO:** RPO and RTO aren't agreed with the family, and the restore test's schedule isn't set.
{: .prompt-warning }

</div>

</details>

## Frontend, Backend and Database Communication
{: #frontend-backend-and-database-communication }

<details class="project-iq" markdown="1" id="frontend-backend-and-database-communication-q1">
<summary>How does the frontend connect to the backend?</summary>

<div class="iq-role" data-role="architect" markdown="1">

flashy calls the hub API over HTTPS with a bearer access token from Keycloak (authorization code with PKCE, a public client). No cookies, so no CSRF; CORS only for configured origins; every response `no-store`.

The public path (task 027, not built) is a Cloudflare tunnel to the homelab with Cloudflare Access in front, using a service token held by flashy's server-side functions, so the API isn't open to the internet and no home port is open. Inside, the API checks the bearer token again. Two checks, neither replacing the other.

Deeper: [network security](/posts/projects/personal-assistant/06-security-and-privacy/#network-security)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Auth flow:** `oidc.ts` does authorization code with PKCE (S256) on `fetch` and Web Crypto; tokens in memory; the refresh token rotates.
- **API client:** `api.ts` adds `Authorization: Bearer`, `cache: "no-store"`, no cookie.
- **Streaming:** `sse.ts` reads `/v1/ask` events.
- **Step-up:** `401 step_up_required` sends the app to the identity provider with `acr_values` and `max_age`, then repeats the reveal.

```ts
const acr = typeof e.step_up?.acr === "string" ? e.step_up.acr : /acr_values="([^"]+)"/.exec(header)?.[1];
```

```bash
npm test -- tests/personal-hub/api.test.ts
```

Gotcha: the issuer answers in the URL fragment, which the app removes before drawing anything, so tokens never sit in the address bar.

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **TLS:** HTTPS from the phone to Cloudflare; the tunnel from Cloudflare to the homelab; the API's internal name on the cluster's ingress for the tailnet.
- **Access:** a Cloudflare Access application on the API's public hostname with a service token policy (planned in task 027).
- **CORS:** only flashy's origin.
- **Network policies:** default deny in the namespace; the tunnel's path in, the database and the model gateway out.

```bash
curl -s -o /dev/null -w '%{http_code}\n' "https://<hub-api-host>/v1/me"   # 401 without a token
```

The gap: the public hostname isn't built, so the front end can't reach the hub yet, which is one reason the flag stays off.

</div>

</details>

<details class="project-iq" markdown="1" id="frontend-backend-and-database-communication-q2">
<summary>Trace a single user request from the browser to the data store and back.</summary>

<div class="iq-role" data-role="architect" markdown="1">

"How much did we spend on groceries last month?":

1. flashy sends `POST /v1/ask` with the bearer token, over Cloudflare and the tunnel.
2. The API verifies the token; `sub` is the user, `sid` the session.
3. The assistant builds the prompt with today's date and periods, and offers the tools.
4. The model calls `spending_summary` for last month, grouped by category.
5. The tool runs one read-only transaction as the user; row-level security filters; SQL sums.
6. The result is masked; the model sees `{hidden:amount:…}` placeholders.
7. The answer is checked: every number grounded, citations built by the server.
8. The stream ends with the answer, citations and field tokens; flashy shows `₹•••` with an eye.
9. Tapping the eye calls `/v1/reveal`, which reads the value again under row-level security and audits it.

Deeper: [system diagram](/posts/projects/personal-assistant/05-technical-architecture/#system-context-and-component-architecture)

</div>

<div class="iq-role" data-role="developer" markdown="1">

In code, the same trace:

- `routes/ask.py` resolves the caller and starts `Assistant.ask`, streaming its events.
- The assistant calls the tool in process through the MCP server; the tool calls `user_session(conn, user_id)` and a fixed query over `hub.finance`.
- The masker replaces hidden fields with mask objects and tokens bound to `sid`.
- `grounding.py` checks every number: an amount in minor units (1325683) grounds `13,256.83` exactly, not a rounded `13,257`.
- The final event carries the text with `[n]` markers and the citations' record keys.

```bash
PERSONAL_HUB_ENVIRONMENT=development uv run python -m personal_hub.assistant ask --dev \
  --as-user usr_demo_asha --today 2026-12-01 "How much did we spend on groceries last month?"
```

Gotcha: if the check fails or no tool returned data, the answer is "I could not find that in your data", never the model's text.

</div>

<div class="iq-role" data-role="sre" markdown="1">

What I'd look at along that trace when it's slow or wrong:

- **Edge:** Cloudflare and the tunnel (is the tunnel connected?).
- **API:** the request's log line (route template, status, duration, user id) and its request id.
- **Assistant:** the audit event for the question: tools called, row counts, model, durations, `grounded`.
- **Model gateway:** queue and latency; a cold model can take minutes to load.
- **Database:** statement time under the store's statement timeout.

```bash
kubectl --context k3d-ai -n personal-hub logs deploy/<hub-api> --since=10m | grep '<request-id>'
```

None of these hold the question, the answer or a value, so I can debug without reading anyone's data. The gap: no traces or dashboards yet (task 014).

</div>

</details>

<details class="project-iq" markdown="1" id="frontend-backend-and-database-communication-q3">
<summary>How does the backend connect to the data store, and how are connections, timeouts and concurrency handled?</summary>

<div class="iq-role" data-role="architect" markdown="1">

The API and the tools connect as `personal_hub_app` (a login role that's a member of it), the collector as `personal_hub_collector`. Every request opens one transaction with the user set, and the setting ends with the transaction, so a pooled connection can't carry a user into the next request. Reads are read-only transactions, bounded by the store's statement timeout.

Concurrency is bounded at the assistant (one answer in flight per user, a rate limit and a small queue) and at the collector (one run per source, an advisory lock). Timeouts are layered: per model call, per question, per export request, per statement.

Deeper: [identity and access](/posts/projects/personal-assistant/05-technical-architecture/#identity-and-access-architecture)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **psycopg 3** with explicit `conn.transaction()` blocks.
- **The user setting** as a bound parameter, transaction-local (`true` as the third argument).
- **Guard rails in `user_session`:** it refuses an identifier that isn't a hub id, and a connection already in a transaction, so sessions can't nest.
- **Read-only transactions** for every tool call.

```python
if conn.info.transaction_status != psycopg.pq.TransactionStatus.IDLE:
    raise RuntimeError("user_session needs a connection that is not already in a transaction")
with conn.transaction():
    conn.execute("SELECT set_config('app.user_id', %s, true)", (user_id,))
    yield conn
```

Gotcha: forgetting the transaction-local flag would make the user stick to a pooled connection, which is exactly the bug this design rules out.

</div>

<div class="iq-role" data-role="sre" markdown="1">

- **Connection budget:** one API pod and two CronJobs against one Postgres; small numbers, but worth a limit per role before real use.
- **Statement timeout:** every graph walk and tool query is bounded by it; the graph's slowest call (an entity with tens of thousands of records) is the one that could hit it.
- **Concurrency limits:** one answer in flight per user; the collector's advisory lock skips a busy source (`skipped`, `busy`).
- **Signals:** connection count, statement timeouts, lock waits.

```sql
SELECT usename, state, count(*) FROM pg_stat_activity GROUP BY 1, 2;
```

> **TODO:** The API's statement timeout defaults to 5 seconds; connection limits per role for production aren't set yet.
{: .prompt-warning }

</div>

</details>

<details class="project-iq" markdown="1" id="frontend-backend-and-database-communication-q4">
<summary>Where do you cache, and how do you keep cached data correct?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Almost nowhere, on purpose. There's no answer cache on personal data (the shared RAG engine's answer cache is for the `ops` space only), no caching of hub responses in the browser or service worker, and no cache of tool results.

The "caches" that exist are safe by construction: the uv package cache in CI, and pseudonyms and handles that are deterministic within one session (a keyed hash and AES-SIV), so the same value gets the same stand-in without storing anything.

If performance needs it later, I'd cache derived, non-personal aggregates per user with a short TTL and invalidate on the outbox, but I'd want evidence first.

Deeper: [distributed tracing](/posts/projects/personal-assistant/14-operations-and-observability/#distributed-tracing)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Browser:** `cache: "no-store"` on every hub call; the service worker precaches only the app's build and has no API route.
- **Server:** `Cache-Control: no-store` on every response.
- **Deterministic stand-ins instead of caches:** a pseudonym is a keyed hash per session, a handle is AES-SIV of a row id bound to the user and session, so they're stable without a lookup table.
- **CI:** the uv cache keyed by the lock file.

```ts
// the service worker only precaches the app's own build files and answers page loads
```

Gotcha: because nothing is cached, a revealed value disappears on navigation; the person taps the eye again. That's intended.

</div>

<div class="iq-role" data-role="sre" markdown="1">

Without caches, the risks are load and latency rather than staleness:

- the model gateway carries every question; a queue and per-user limits protect it;
- the database carries every screen; reads are bounded and the graph walks are benchmarked;
- the timeline pages by cursor, so a screen never asks for everything.

What I'd watch: 429s from the assistant's limit, gateway queue time, and p95 of the timeline and entity routes.

```bash
kubectl --context k3d-ai -n personal-hub top pod
```

The gap: these are design choices without production numbers yet.

</div>

</details>

<details class="project-iq" markdown="1" id="frontend-backend-and-database-communication-q5">
<summary>Where did you use synchronous and where asynchronous communication, and why?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Synchronous: everything a person waits for. The API, the tools, the database and the model call are synchronous within a request, and the answer streams so the person sees progress.

Asynchronous: everything that touches the source apps or derived stores. "Sync now" is a row the collector picks up; the graph and embeddings are fed from an outbox after commit; the collector runs on a schedule. That keeps the API from ever calling an app, which matters because the apps are on the internet, on the tailnet or behind Cloudflare, and can be slow or down.

Deeper: [event and messaging contracts](/posts/projects/personal-assistant/07-data-and-integration/#event-and-messaging-contracts)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Async in the API:** FastAPI route handlers; the ask route streams events as the assistant produces them.
- **Rows as messages:** `hub.sync_requests` (one waiting per source) and `hub.sync_outbox` (keys and `upsert` or `delete`, never a value).
- **Outbox semantics:** after the commit, sinks get keys; a sink that raises leaves them for the next run.
- **No broker:** Postgres rows are transactional with the data and survive restarts.

```bash
uv run python -m personal_hub.collector status   # waiting outbox entries per source
```

Gotcha: the sinks are told after the commit, so a crash between commit and sink leaves keys in the outbox, which is exactly what the next run drains first.

</div>

</details>

## Integrations and Background Processing
{: #integrations-and-background-processing }

<details class="project-iq" markdown="1" id="integrations-and-background-processing-q1">
<summary>Which external systems does the application integrate with, and how?</summary>

<div class="iq-role" data-role="architect" markdown="1">

The source apps, each through its own export in one contract: expense-tracker and the learning app (their data in Cloudflare D1, reached through Cloudflare Access with a service token and then the app's own bearer token), taskboard and job-hunter (reached by tailnet name with a bearer token). Published calendars are read as records; Google Calendar, Gmail and WhatsApp come later.

Platform integrations: Keycloak, OpenBao, the model gateway and the shared RAG engine's `personal` space.

The design point: the hub never calls an app's internal API; each app decides what it exports, with privacy classes, and every export is off (404) until its secrets exist.

Deeper: [external systems](/posts/projects/personal-assistant/07-data-and-integration/#external-systems-and-third-party-integrations)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **HTTP client:** httpx, streaming the body with a size limit, a timeout per request, no redirects.
- **Auth:** a bearer token from the environment variable a source names; extra headers (an Access service token) from `headers_env`, also by name.
- **Pagination:** `since=<cursor>&limit=<n>`, until `has_more` is false or `max_pages`.
- **Exports in the apps:** order by `(updated_at, entity, id)`, an opaque base64url cursor, rows changed in the last 2 seconds left for the next call, tombstones from a deletions table filled by triggers.

```yaml
- name: expense-tracker-asha
  base_url: https://expenses.example.com
  export_path: /api/hub/export
  token_env: EXPENSE_TRACKER_ASHA_TOKEN
  headers_env:
    CF-Access-Client-Id: EXPENSE_TRACKER_ACCESS_CLIENT_ID
    CF-Access-Client-Secret: EXPENSE_TRACKER_ACCESS_CLIENT_SECRET
```

Gotcha: `Authorization`, `Host`, `Cookie` and hop-by-hop headers are refused in `headers_env`.

</div>

</details>

<details class="project-iq" markdown="1" id="integrations-and-background-processing-q2">
<summary>How do you handle rate limits, retries and partial failures from external APIs?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Each source is isolated: one failing app doesn't stop the others, and every failure is a status and a reason code. Network errors, 5xx and 429 are retried a few times with a doubling wait; anything else fails at once. A failed page leaves the cursor where it was, so nothing is skipped or written twice.

Partial failure is first-class: a run that hits its page limit is `partial` and the next continues; a sink that fails keeps its keys in the outbox. Redirects are never followed, so a token or Access header can't reach another host.

Deeper: [import](/posts/projects/personal-assistant/07-data-and-integration/#import-and-export-requirements)

</div>

<div class="iq-role" data-role="developer" markdown="1">

The retry loop in the export client, abridged:

```python
for attempt in range(1, attempts + 1):
    try:
        with client.stream("GET", source.export_url, params=params, headers=headers,
                           timeout=limits.timeout_seconds, follow_redirects=False) as response:
            ...
            if status < 500 and status != 429:
                raise failure
    except httpx.TransportError as exc:
        # The class only: a transport error's text can hold the address.
        failure = ExportError("network", f"network error ({type(exc).__name__})", attempts=attempt)
    if attempt == attempts:
        raise failure
    sleep(min(limits.backoff_seconds * 2 ** (attempt - 1), MAX_BACKOFF_SECONDS))
```

- **Which errors retry:** transport errors, 5xx, 429.
- **Backoff:** doubling, capped.
- **Size limit:** a body over `max_response_bytes` fails as `too-large`.

Gotcha: the error text is reduced to the exception's class, because a transport error's message can hold an address.

</div>

<div class="iq-role" data-role="sre" markdown="1">

For on-call, every failure of an integration is a reason code in one log line and one audit event: `no-token`, `no-header`, `http-error`, `network`, `too-large`, `not-json`, `contract-errors`, `mismatch`, `cursor-stuck`, `database`, or skipped as `no-consent` or `busy`.

- `http-error` with 401: the app's token was rotated; update OpenBao.
- `contract-errors`: the app changed its export; check its recorded pages.
- `cursor-stuck`: the export returns the same cursor with `has_more`; a bug in the app.
- repeated `network`: the app or the tailnet is down.

```bash
uv run python -m personal_hub.collector status --json
```

The gap: these codes aren't metrics yet; task 014 turns them into counters and alerts.

</div>

</details>

<details class="project-iq" markdown="1" id="integrations-and-background-processing-q3">
<summary>How are scheduled and background jobs designed and coordinated?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Two schedules and a request queue, all in the collector's process: `sync` every 6 hours (at 47 past, in UTC) over every source, `run-requests` every 2 minutes for "sync now" rows. Coordination is in Postgres: an advisory lock per source so two runs never overlap, one waiting request per source, and the outbox for the sinks.

Retention and forget-by-operator are commands of the same CLI, so they run with the collector's role and leave the same audit trail. The graph builder runs as a sink, and a full rebuild is a separate command for when rules change.

Deeper: [backend structure](/posts/projects/personal-assistant/09-implementation/#database-and-infrastructure-implementation)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **CLI entry points:** `sync`, `status`, `run-requests`, `retention`, `forget`, `graph`, `graph-rebuild`.
- **Locks:** `pg_try_advisory_lock` per source; a second run skips with `busy`.
- **Idempotency:** writes compare `updated_at`; a repeat run writes nothing.
- **Results:** one JSON line per source with counts per entity.

```bash
uv run python -m personal_hub.collector sync --source taskboard-asha
# {"name": "taskboard-asha", "status": "ok", "records": {"new": 44, ...}, "duration_ms": 412, ...}
uv run python -m personal_hub.collector forget --user usr_x --dry-run
```

Gotcha: a forget leaves a mark the collector checks on every write, so a later sync counts forgotten records as `forgotten` instead of bringing them back.

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **CronJobs** for `sync` and `run-requests`, from the hub's image, with the collector's ServiceAccount and Secret.
- **Concurrency** handled in the database (advisory locks), so `concurrencyPolicy` is a second guard rather than the only one.
- **Secrets per source** added to OpenBao as each source goes live, with the collector's ExternalSecret added then.
- **Manual run:**

```bash
kubectl --context k3d-ai -n personal-hub create job --from=cronjob/<sync-cronjob> sync-manual-$(date +%s)
kubectl --context k3d-ai -n personal-hub logs job/sync-manual-<n>
```

Both CronJobs run since 2026-12-12, with their schedules in UTC because the k3s API servers here refuse `timeZone` ([L020](/posts/projects/personal-assistant/lessons-learned/#lesson-l020)). The gap: no real source is connected yet, and the embedding sink (text into the `personal` space) waits for the hub's own Qdrant.

</div>

</details>

## Security and Identity
{: #security-and-identity }

<details class="project-iq" markdown="1" id="security-and-identity-q1">
<summary>How do users authenticate, and how is authorization enforced?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Authentication is Keycloak only (ADR 0007), in a realm of the hub's own: Google sign-in, invite-only, a passkey for step-up. The API accepts a bearer token whose issuer, audience and signature check out; `sub` becomes the user.

Authorization is in the database. Every table has forced row-level security; each request is one transaction with `app.user_id` set from the token; a reader sees a record if they own it, if it belongs to a child of a workspace where they're an adult, or if its visibility includes them. Nothing in a request (no user id, workspace or role) is trusted. On top: masking by default, and reveal requires a strong sign-in in the last 5 minutes by default (each person may choose up to an hour).

The trade-off: authorization in SQL is harder to read than a decorator, but no new route or tool can skip it.

Deeper: [identity and access](/posts/projects/personal-assistant/06-security-and-privacy/#authentication-and-authorization)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Token verification:** a pure ASGI layer checks the JWT (issuer, audience, signature against the realm's keys, expiry) before any route.
- **Caller dependency:** `Annotated[Identity, Depends(current)]` gives every route the user, the session id, `acr` and `auth_time`.
- **Database policy:** the `hub.can_read` function in the policies.
- **Step-up:** reveal checks `acr` and `auth_time`; a weak or old sign-in gets `401 step_up_required` with what to ask for.

```sql
CREATE FUNCTION hub.can_read(ws text, row_owner text, visibility text, visible_to text[]) RETURNS boolean
    LANGUAGE sql STABLE SET search_path = pg_catalog
    AS $$ SELECT CASE
                     WHEN hub.current_user_id() IS NULL OR hub.my_role(ws) IS NULL THEN false
                     WHEN row_owner = hub.current_user_id() THEN true
                     WHEN hub.is_child(ws, row_owner) THEN hub.my_role(ws) IN ('owner', 'adult')
                     WHEN visibility = 'workspace' THEN true
                     WHEN visibility = 'members' THEN hub.current_user_id() = ANY (visible_to)
                     ELSE false
                 END $$;
```

Gotcha: an unset user means no rows, not all rows; the first `WHEN` makes a missing setting fail closed.

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **Keycloak realm:** created by a host script, first as a trial; Google as the identity provider; the hub's clients (a public PKCE client for flashy, the API's audience).
- **Token claims the hub needs:** `acr`, `auth_time`, `sid`.
- **Service-to-service:** the collector authenticates to each app with a bearer token and, through Cloudflare, an Access service token; both from OpenBao by environment variable name.
- **Database:** one login role per process, each in a group role; none superuser or bypassing row-level security.

```bash
kubectl --context k3d-ai -n personal-hub exec deploy/personal-db -- psql -U postgres -Atc \
  "select rolname, rolsuper, rolbypassrls, rolcreaterole from pg_roles where rolname like 'hub\_%'"
```

The gap: the realm script hasn't been run; the Google OAuth client is an owner step in the runbook.

</div>

</details>

<details class="project-iq" markdown="1" id="security-and-identity-q2">
<summary>How are secrets and credentials managed?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Every secret lives in OpenBao and reaches a pod through an ExternalSecret; nothing is in git, images or the sources file, which holds only the names of environment variables. Each process has its own Secret with only what it needs: the API has its database password, the redaction key and the identity provider's settings; the collector has its database password and the apps' tokens; the migration Job has the owner's password.

The redaction key is the most interesting one: rotating it invalidates every field token and entity handle at once, which is harmless because they last 15 minutes and are bound to one session.

Deeper: [secrets management](/posts/projects/personal-assistant/06-security-and-privacy/#secrets-and-key-management)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Settings from environment variables only**; config errors name the setting, never its value.
- **Sources file by reference:** `token_env` and `headers_env` name variables; a missing variable is a `no-token` or `no-header` status, not a crash.
- **No secret in output:** `collector status` prints "token set: yes/no".
- **CI:** gitleaks on every pull request.

```yaml
token_env: TASKBOARD_ASHA_TOKEN       # the name of the variable, not the token
```

```bash
uv run python -m personal_hub.collector status --json   # "token_set": true, never the value
```

Gotcha: errors are reduced to classes and codes, because exception text from a client library can hold a URL with credentials.

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **OpenBao paths** for the hub (database passwords, redaction key, identity settings, per-source tokens), written by a host script that generates values without printing them.
- **External Secrets**, one per process, synced into the namespace.
- **Rotation:** change the value in OpenBao; External Secrets refreshes the Secret; restart the Deployment or wait for the next CronJob.
- **CI secrets:** none for the hub's tests; the Nexus account comes from OpenBao through GitHub OIDC.

```bash
kubectl --context k3d-ai -n personal-hub get externalsecret   # every one SecretSynced
```

The gap: the secrets script is written and not run; until then every ExternalSecret would report a missing key.

</div>

</details>

<details class="project-iq" markdown="1" id="security-and-identity-q3">
<summary>How is sensitive data protected, and which compliance constraints applied?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Sensitive data is protected in four layers:

1. **Classification at the source:** every field in every export has a privacy class from its app (public, internal, personal, sensitive).
2. **Isolation:** row-level security per family and member; personal data in its own realm, Qdrant and databases (ADR 0011).
3. **Masking on the server:** sensitive and personal fields replaced before the model or screen sees them; one-value reveal with step-up, 30 seconds, audited.
4. **Local models only:** nothing goes to a cloud model.

Compliance: India's DPDP Act 2023. Consent per purpose and source, verifiable parental consent for a child, deletion on request. Gaps: encryption at rest and backups (tasks 058, 059), the published policy (003).

Deeper: [privacy](/posts/projects/personal-assistant/06-security-and-privacy/#privacy-and-data-protection-requirements)

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **In transit:** HTTPS from phone to Cloudflare, the tunnel to the homelab, TLS on the cluster ingress.
- **At rest:** the host folder on the homelab's disk. **Not encrypted yet**; decided before outside families.
- **Backups:** none yet; planned to stay on the homelab and be excluded from the Azure Velero backups.
- **Logs:** counts and codes only, checked by tests.
- **Network:** default-deny policies in the namespace.

```bash
kubectl --context k3d-ai -n personal-hub get networkpolicy
```

> **TODO:** Encryption at rest (disk, Postgres, or the backup only) is an open decision (task 059).
{: .prompt-warning }

</div>

</details>

<details class="project-iq" markdown="1" id="security-and-identity-q4">
<summary>Which threats did you design against?</summary>

<div class="iq-role" data-role="architect" markdown="1">

The threat model I designed against:

| Threat | Control |
|---|---|
| A family member reading another's private records | Row-level security with named-member visibility |
| Another family reading yours | Workspaces in every policy; tests as every member of two families |
| A prompt injection in a record ("ignore your rules…") | Tool results wrapped and labelled as data; read-only tools; no tool takes a user or SQL |
| A model inventing a record or number | Citations built by the server; grounding check |
| Shoulder surfing or a screen recording | Masked by default, one-value reveal, 30 s, hides when the app goes to the background |
| A stolen session | Field tokens bound to the session, 15 minutes; reveal needs a fresh passkey |
| Data going to a cloud model | Model allowlist checked before and after every call |

Deeper: [threat modelling](/posts/projects/personal-assistant/06-security-and-privacy/#threat-modeling)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Injection:** every SQL statement uses bound parameters; tools have fixed queries; an unknown tool argument is refused.
- **Prompt injection:** results are passed to the model as labelled data, and nothing the model writes can widen what it can read, because tools run as the user.
- **XSS:** answers are rendered as text nodes, never HTML.
- **Open redirects in the collector:** `follow_redirects=False`.
- **Leak tests:** every body, header and stream event searched for the demo family's sensitive values.

```bash
make test-db   # includes the leak checks over the tools, the assistant and the API
```

Gotcha: a hidden amount can't be grounded by the grounding check (there's no number to match), so the prompt tells the model the placeholder *is* the value and to copy it.

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **Supply chain:** actions pinned by commit SHA; uv lock with releases at least 14 days old; images signed with Cosign and pinned by digest (Kyverno refuses a tag).
- **Runtime:** restricted security context, read-only root filesystem, non-root, limits.
- **Network:** default deny; the API's public path behind Cloudflare Access.
- **Secrets:** gitleaks on every pull request.

```bash
gitleaks detect --redact --no-banner
```

The gap: no image scan has run because no image has been built yet.

</div>

</details>

## Performance and Scalability
{: #performance-and-scalability }

<details class="project-iq" markdown="1" id="performance-and-scalability-q1">
<summary>What load does the system handle, where are the bottlenecks, and how does it scale?</summary>

<div class="iq-role" data-role="architect" markdown="1">

The load is small: one family today, a few families later. The bottleneck is the GPU host: every question is up to six model calls, about 9 seconds median with the default model. So capacity is limited by design: one answer in flight per user, a rate limit, a small queue.

The database's bottleneck was the graph: the visibility rule evaluated per row made 2-hop walks slow. After computing the set of visible records once per statement and a loose index scan, a 2-hop walk on a million links is p50 37.7 ms, p95 83 ms.

Scaling is by family, not by request: task 056 measures how many families the GPU can serve before inviting anyone.

Deeper: [graph benchmark](/posts/projects/personal-assistant/10-quality-assurance/#performance-and-load-testing)

</div>

<div class="iq-role" data-role="sre" markdown="1">

- **Throughput limit:** the model gateway. Per-user rate limit (`429` with `Retry-After`), one answer in flight per user, queue length bounded.
- **Latency:** the golden runs give the per-question median (about 9 s, default model); a cold model is the outlier.
- **Database:** graph walks benchmarked at a million links; slowest known case is an entity with tens of thousands of records.
- **Collector:** each source runs alone, bounded by pages per run.

```bash
uv run python scripts/ci_postgres.py uv run python scripts/bench_graph.py --edges 1000000
```

The gap: no load test of the API with concurrent users; task 056 is the capacity check.

</div>

</details>

<details class="project-iq" markdown="1" id="performance-and-scalability-q2">
<summary>How would the design change at ten times the users or data?</summary>

<div class="iq-role" data-role="architect" markdown="1">

At ten times the families, the GPU is the first wall. I'd add a second model replica or a smaller model for simple questions (with the golden set deciding), and a fair queue per workspace.

The database would be fine at ten times: a million links was the benchmark. The `entity_timeline` of a very busy entity is the first query I'd pre-aggregate, with a summary table of links per pair.

What wouldn't change: the isolation model, masking, the tools. Those don't depend on scale.

Deeper: [scalability](/posts/projects/personal-assistant/05-technical-architecture/#scalability-and-performance-strategy)

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **API:** a second replica needs a shared rate limiter (Redis or a Postgres table) because today's lives in the process.
- **Collector:** CronJobs scale by source naturally; the advisory lock prevents overlap.
- **Database:** one Postgres is enough at ten times; a read replica would need the same policies, which Postgres replicates.
- **GPU:** the platform's model arbiter and KEDA already scale models on the GPU cluster.

```bash
kubectl --context k3d-ai -n personal-hub scale deploy/<hub-api> --replicas=2   # only after the limiter is shared
```

The gap: none of this is tested. The hub runs as one API replica since 2026-12-12, and scaling waits for real users.

</div>

<div class="iq-role" data-role="sre" markdown="1">

At ten times, the SLIs I'd watch change: queue time at the gateway becomes the main latency component, and 429s per user become a fairness signal.

- **Capacity model:** questions per family per day × model calls per question × seconds per call, against GPU hours. Task 056 measures it.
- **Graceful limits:** a busy assistant says "busy, try again" rather than timing out.
- **Data growth:** records per family per year and links per record, watched on the database size.

> **TODO:** The capacity numbers for task 056 aren't measured yet.
{: .prompt-warning }

</div>

</details>

<details class="project-iq" markdown="1" id="performance-and-scalability-q3">
<summary>How did you measure and improve performance?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Measured first, every time. The graph's first version timed out on a million links; the plan showed the visibility function evaluated per row. Rewriting the rule as a set comparison computed once per statement made it work (p50 305 ms, p95 710 ms); a loose index scan for the distinct neighbours brought it to p50 37.7 ms, p95 83 ms. The target was 200 ms at p95.

For the assistant the "performance" that mattered was quality per second: the faster model saved four seconds a question and lost nine questions, so I kept the slower one.

Deeper: [performance testing](/posts/projects/personal-assistant/10-quality-assurance/#performance-and-load-testing)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **EXPLAIN ANALYZE** under row-level security as a real user, not as the owner.
- **Set-based visibility:** the readable record keys computed once (`hub.read_scope()`), joined, instead of a function per row.
- **Loose index scan:** a recursive CTE walking an index to get distinct neighbours without reading every link.
- **The benchmark:** 250,000 records, a million skewed links, each tool timed.

```bash
uv run python scripts/ci_postgres.py uv run python scripts/bench_graph.py --edges 1000000
```

Gotcha: benchmarking as the table owner gives meaningless numbers, because policies don't apply the same way; the benchmark runs as the app role with a user set.

</div>

<div class="iq-role" data-role="sre" markdown="1">

- **Baseline first:** the benchmark's p50 and p95 per tool, recorded with the date.
- **Target:** 200 ms at p95 for a 2-hop walk; met at 83 ms.
- **Regression guard:** the benchmark is a script, not a CI job yet; I'd run it on any migration that touches the graph.
- **Assistant:** per-question seconds recorded in every golden run.

```bash
PERSONAL_HUB_GOLDEN_SET=tuned make test-db   # report: ids, outcomes, counts, seconds
```

The gap: no production latency yet; the numbers are from a benchmark and golden runs.

</div>

</details>

## Reliability and Resilience
{: #reliability-and-resilience }

<details class="project-iq" markdown="1" id="reliability-and-resilience-q1">
<summary>What are the failure modes, and how does the system degrade when a part fails?</summary>

<div class="iq-role" data-role="architect" markdown="1">

| Failure | Degradation |
|---|---|
| A source app down | That source is stale; others sync; answers use what's there |
| The model gateway down | Ask fails with a clear error; timeline, records and entities still work |
| A cold model | The first question can run out of its budget; the next works |
| A sink (graph, embeddings) failing | Keys stay in the outbox; records are fine; links catch up later |
| The database down | Everything fails closed: readiness turns false |
| The identity provider down | No sign-in; existing tokens work until they expire |

The principle: fail closed on privacy, degrade gracefully on freshness.

Deeper: [resilience](/posts/projects/personal-assistant/05-technical-architecture/#resilience-and-disaster-recovery)

</div>

<div class="iq-role" data-role="sre" markdown="1">

- **Source down:** detected by "last sync older than two intervals"; nothing for the person to do.
- **Gateway down or slow:** the assistant's per-call and per-question timeouts end it; the person sees "could not answer" with a request id.
- **Database:** `/readyz` false; Kubernetes stops routing.
- **Outbox growing:** a sink is failing; records are safe.

```bash
kubectl --context k3d-ai -n personal-hub get pods && curl -s "https://<hub-api-host>/readyz"
```

The gap: these are design behaviours tested in unit and database tests, not observed in production.

</div>

</details>

<details class="project-iq" markdown="1" id="reliability-and-resilience-q2">
<summary>What are the availability and recovery targets, and how are backup and disaster recovery handled?</summary>

<div class="iq-role" data-role="architect" markdown="1">

No availability target is agreed: one homelab site, one family. What's planned:

- **Backups:** nightly dumps to the Spark, 14 copies, a restore test (task 058).
- **DR:** rebuild the cluster from code, restore the dump, let the collector catch up from the cursors. Records come back from the apps; manual entries and corrections need the backup.
- **No cloud copy:** personal data stays on the homelab (ADR 0008).

> **TODO:** RPO, RTO and an availability target for the family.
{: .prompt-warning }

Deeper: [backup and restore](/posts/projects/personal-assistant/07-data-and-integration/#backup-and-restore-strategy)

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **Cluster:** rebuilt from code (k3d config, Argo CD apps); the hub's Secrets come back from OpenBao.
- **Database:** host folder plus nightly dump on another machine.
- **Exclusion:** the namespace excluded from Velero's Azure backups.
- **Restore test:** into a throwaway database, then known answers recomputed as each demo member.

```bash
velero backup describe <latest> --details | grep -c personal-hub   # expect 0 once excluded
```

The gap: nothing of this exists yet; only the demo family goes in until it does.

</div>

<div class="iq-role" data-role="sre" markdown="1">

- **RPO:** a day for manual data; minutes for app data (re-collected).
- **RTO:** a cluster rebuild plus a restore; not measured.
- **Proof:** a restore that recomputes known answers, not just "the dump loaded".
- **Rehearsal:** a full DR rehearsal on a throwaway cluster before the owner's data goes in.

> **TODO:** Measure the RTO in the first rehearsal and agree it.
{: .prompt-warning }

</div>

</details>

<details class="project-iq" markdown="1" id="reliability-and-resilience-q3">
<summary>How do you make jobs and deployments safe to retry?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Everything is designed to be safe to run twice:

- A sync run twice writes nothing (older `updated_at` never wins; equal writes nothing).
- A failed page leaves the cursor; the next run asks again.
- The outbox hands keys to sinks after commit; the graph sink is equal to a rebuild.
- Migrations are recorded; running them again applies nothing.
- "Sync now" allows one waiting request per source.
- Removing a member uses a single-use token.

Deeper: [import](/posts/projects/personal-assistant/07-data-and-integration/#import-and-export-requirements)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Upsert with a guard:** `ON CONFLICT (workspace_id, source, entity, id) DO UPDATE … WHERE r.updated_at < EXCLUDED.updated_at`.
- **Advisory locks:** `pg_try_advisory_lock` per source; a second run skips.
- **One transaction** for rows, outbox and cursor, so a crash leaves all or nothing.
- **Idempotent sinks**, tested by running the graph sink and a rebuild and comparing.

```bash
make test-db   # includes: sync twice, the second writes nothing; sink equals rebuild
```

Gotcha: a tombstone for a record the hub never had is ignored rather than stored, so a replay of old deletes doesn't create rows.

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **Migrations as a sync hook Job:** re-running it applies nothing; a failure stops the sync before the API rolls.
- **CronJobs:** safe to fire twice (the advisory lock and idempotent writes).
- **Deployments:** the image is pinned by digest, so a retry deploys the same bytes.
- **Rollback:** revert the digest commit in the deployment repo; Argo CD syncs.

```bash
kubectl --context k3d-ai -n personal-hub delete job <migrate-job> && argocd app sync <hub-app>
```

The gap: not exercised on a real cluster yet.

</div>

</details>

## Testing and Quality
{: #testing-and-quality }

<details class="project-iq" markdown="1" id="testing-and-quality-q1">
<summary>What is your testing strategy across the frontend, backend and data?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Four layers:

1. **Unit tests** for the contract, masking, grounding, the tool loop with a scripted model, the API with fakes.
2. **Database tests** on a real Postgres 17: every tool and route as every member of two families, migrations from empty, sync idempotency, forget.
3. **Leak tests** on every pull request: the demo family's sensitive values must not appear in any body, header, stream event or log.
4. **Golden runs** against the real local model: a tuned set and a held-out set (counts only), with masking off and on.

The demo family is the fixture for all of them: 237 records, known answers computed in SQL.

Deeper: [testing](/posts/projects/personal-assistant/10-quality-assurance/#unit-testing)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **pytest** with markers for database tests; `make test` and `make test-db`.
- **A scripted model** (`scripted.py`) for deterministic assistant tests.
- **An injectable clock** so "last month" is the same every run (the demo's base date 2026-12-01).
- **Vitest** for the front end, including the flag-off byte-for-byte build test.

```bash
make test && make test-db
PERSONAL_HUB_GOLDEN_SET=tuned PERSONAL_HUB_GATEWAY_URL=... make test-db
npm test
```

Gotcha: an early database test used an entity type with no schema; the strict validator would have rejected it in production. It was caught and fixed (L003).

</div>

</details>

<details class="project-iq" markdown="1" id="testing-and-quality-q2">
<summary>How do you test integrations with external systems?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Integrations are tested at the contract: recorded exports from the real apps are checked against the record contract's schemas, and the collector is tested against a fake source app (network errors, 5xx, 429, redirects that must not be followed).

The model is an integration too: unit tests use a scripted model; golden runs use the real one.

Deeper: [integration testing](/posts/projects/personal-assistant/10-quality-assurance/#integration-testing)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Recorded exports:** real pages from taskboard, job-hunter and the learning app, kept in the tests and run through the validator.
- **A fake source app** behind `httpx.MockTransport`: scripted connect errors, 503s, 429s and redirects, each with its expected status.
- **The demo family** as the end-to-end fixture: seeded through the same validator and upsert as a real sync.

```python
app = App([task(1)], script=[httpx.ConnectError("refused"), httpx.Response(503), httpx.Response(429)])
```

```bash
make validate-contract && uv run pytest tests/test_collector.py tests/test_app_exports.py -q
```

Gotcha: a D1 export test failed because a SQL splitter split triggers at their inner semicolons; the fix was a proper statement splitter (L004).

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **CI job `checks`:** lint, unit tests, `validate-contract`.
- **CI job `db-tests`:** Postgres 17 from pinned binaries on the runner (no Docker), all migrations, the database tests.
- **No network in tests:** installs from the uv cache; integrations faked.

```bash
python3 scripts/ci_postgres.py make test-db
```

The gap: golden runs need the model gateway, so they aren't in CI; they run by hand and are recorded with the date.

</div>

</details>

<details class="project-iq" markdown="1" id="testing-and-quality-q3">
<summary>Which quality gates does code pass before it merges and ships?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Before merge: lint, unit tests, the contract validator, database tests (isolation and leaks included), gitleaks, review. Before ship: the image built from `main`, signed, pinned by digest; Kyverno's admission policies.

For the assistant there's a gate that isn't CI: a change to the prompt, tools or model needs a golden run on the tuned set, and the held-out set only when a round is finished.

Deeper: [gates](/posts/projects/personal-assistant/12-cicd-and-release-management/#approval-gates)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **ruff** for lint and format.
- **pytest** unit and database suites.
- **The contract validator** on the schemas and examples.
- **gitleaks.**
- **Golden runs** for assistant changes, recorded in the doc with model, mode and date.

```bash
uv run ruff check && uv run ruff format --check && make test && make validate-contract
```

Gotcha: one paged-timeline test is flaky on ordering ties (L006); it's noted, not yet fixed.

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **Required checks** on the pull request: `checks`, `db-tests`, gitleaks.
- **Concurrency:** a new push cancels the previous run on a pull request.
- **Actions pinned by SHA**, `persist-credentials: false`.
- **Ship gate:** the deployment repo's check refuses the placeholder digest.

```bash
gh pr checks <number>
```

The image is built and pinned by digest in the deployment repo, and Argo CD deployed it on 2026-12-12. The gap: the first start showed the checks don't load the deployed configuration; a settings rule and the manifests disagreed until the pod started ([L018](/posts/projects/personal-assistant/lessons-learned/#lesson-l018)).

</div>

</details>

## Infrastructure and Environments
{: #infrastructure-and-environments }

<details class="project-iq" markdown="1" id="infrastructure-and-environments-q1">
<summary>Where and how is the application hosted, and why there?</summary>

<div class="iq-role" data-role="architect" markdown="1">

On the homelab, in the `ai` cluster (k3d on the always-on homelab PC), next to the model gateway and the shared RAG engine, running there since 2026-12-12; the hub's own Qdrant joins it next. Why there: the data must stay at home (ADR 0001), the models are local, and the platform already gives identity, secrets, GitOps and policy.

Two source apps keep their data in Cloudflare D1 (ADR 0009), read through Cloudflare Access. The public path for the phone is a Cloudflare tunnel to the homelab with Access in front (task 027).

The trade-off: one site, one machine. A homelab outage is a hub outage. For a family assistant that's acceptable; for other families it's a conversation to have before inviting them.

Deeper: [hosting](/posts/projects/personal-assistant/11-infrastructure-and-environments/#production-environment)

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **Cluster:** `ai` (k3d), apps by Argo CD from the deployment repo.
- **Namespace:** `personal-hub`, default deny, one ExternalSecret per process.
- **Database:** personal-db, Postgres 17, its data in its own host folder.
- **Vectors:** the hub's own Qdrant (`personal`), not deployed yet; its index stays on a volume inside the node and is rebuilt by re-ingest after a recreation (ADR 0014).
- **Edge:** Cloudflare tunnel and Access (planned).

```bash
kubectl --context k3d-ai -n personal-hub get all,externalsecret,networkpolicy
```

Deployed 2026-12-12 through the platform's project-repo tooling: personal-db, the API, the collector CronJobs and the migration Job, every pod admitted by Kyverno with no exceptions. `/readyz` answers and a call without a token gets 401.

The gap: the owner's end-to-end sign-in check, the hub's own Qdrant, the tunnel, and backups.

</div>

<div class="iq-role" data-role="sre" markdown="1">

From SRE's view the hosting decisions set the failure domains:

- **One site:** power or network at home takes it down. Accepted for now.
- **Shared GPU:** the hub competes with the platform's other model users; per-user limits and a queue protect fairness.
- **Shared cluster:** `ai` hosts other services; a recreation of the cluster (done once, on 2026-12-11, for personal-db's host folder) affects all of them, and the hub's Qdrant index would have to be rebuilt after one.
- **Edge:** Cloudflare's tunnel; if the tunnel is down, the phone can't reach the hub, the tailnet still can.

> **TODO:** An availability target for the family isn't agreed.
{: .prompt-warning }

</div>

</details>

<details class="project-iq" markdown="1" id="infrastructure-and-environments-q2">
<summary>Which environments exist, and how close is local development to production?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Two environments: development (a laptop or the Spark with a local Postgres from the test helper and the demo family) and production (the `ai` cluster). No staging: the demo family is the staging data, and the first production deployment (2026-12-12) is demo-only, with no real source connected.

Local is close to production where it matters: the same Postgres major version, the same migrations, the same roles and policies, the same tools, the real local model through the gateway for golden runs. It differs in identity (development token signing for tests) and the edge.

Deeper: [environments](/posts/projects/personal-assistant/11-infrastructure-and-environments/#environment-parity)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Local database:** `scripts/ci_postgres.py` starts Postgres 17 from pinned binaries, runs migrations, runs a command, removes it.
- **Demo data:** `make seed-demo` loads the demo family (237 records, 9 tombstones).
- **API and MCP locally:** `make api` on 127.0.0.1:8080, `make mcp` on 127.0.0.1:3000.
- **Assistant locally:** the CLI with `--dev --as-user`, refused outside a development environment.

```bash
python3 scripts/ci_postgres.py make test-db
PERSONAL_HUB_ENVIRONMENT=development uv run python -m personal_hub.assistant ask --dev \
  --as-user usr_demo_asha --today 2026-12-01 "What's on my calendar next week?"
```

Gotcha: the CLI bypasses the token check, which is why it refuses to run unless the environment is a development one.

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **CI:** homelab runners without Docker; Postgres from pinned binaries; installs from the uv cache.
- **Production:** the `ai` cluster through Argo CD.
- **Parity:** one image for every process; the same migrations in CI and production.
- **Config:** environment variables only; the Secret per process from OpenBao.

```bash
python3 scripts/ci_postgres.py make test-db   # the same in CI and on a laptop
```

The gap: there's no pre-production cluster; the demo-only first deployment plays that role. It caught what local runs couldn't: a settings rule that refused the in-cluster gateway URL ([L018](/posts/projects/personal-assistant/lessons-learned/#lesson-l018)) and a CronJob `timeZone` the k3s API servers refuse ([L020](/posts/projects/personal-assistant/lessons-learned/#lesson-l020)).

</div>

</details>

<details class="project-iq" markdown="1" id="infrastructure-and-environments-q3">
<summary>How is the infrastructure provisioned and configured?</summary>

<div class="iq-role" data-role="architect" markdown="1">

The cluster itself is code in the platform's IaC (k3d config, Terragrunt); the hub's workloads are kustomize apps in the deployment repo; the Argo CD application for that repo comes from the platform's project-repo tooling (owner decision D1), which deployed the hub on 2026-12-12. Host-side pieces (the database's host folder, secrets, the realm) are scripts run once by the owner, as with the rest of the platform.

Deeper: [IaC](/posts/projects/personal-assistant/11-infrastructure-and-environments/#infrastructure-as-code)

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **Cluster:** k3d config in the platform's IaC; changing a node's mounts recreates the cluster, hence one planned recreation, done on 2026-12-11 for personal-db's host folder only; the hub's Qdrant stays inside the node (ADR 0014).
- **Workloads:** kustomize, two apps (personal-db, personal-hub), images pinned by digest.
- **Secrets:** a host script writes OpenBao paths; ExternalSecrets read them.
- **Realm:** a host script, trial first.
- **Policy:** Kyverno on the cluster.

```bash
kubectl kustomize apps/personal-hub | kubectl --context k3d-ai apply --dry-run=server -f -
```

The gap: the first start showed that dry runs don't catch what the API server and the app refuse at run time: the CronJobs' `timeZone` ([L020](/posts/projects/personal-assistant/lessons-learned/#lesson-l020)) and the app's own settings check ([L018](/posts/projects/personal-assistant/lessons-learned/#lesson-l018)).

</div>

</details>

## CI/CD and Deployment
{: #ci-cd-and-deployment }

<details class="project-iq" markdown="1" id="ci-cd-and-deployment-q1">
<summary>Walk me through the pipeline from commit to production.</summary>

<div class="iq-role" data-role="architect" markdown="1">

Commit → pull request → CI (`deps`, `checks`, `db-tests`, gitleaks) → review → merge to `main` → the image job builds, signs and pushes to Zot, then commits the digest to the deployment repo → Argo CD syncs the `ai` cluster: the migration Job first, then the API and CronJobs.

CI never deploys; a deployment is a commit. Both ends are live: the first image was built, signed and promoted, and Argo CD deployed it on 2026-12-12.

Deeper: [pipeline](/posts/projects/personal-assistant/12-cicd-and-release-management/#build-automation)

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **`deps`:** the platform's reusable uv-cache workflow (OIDC to OpenBao for the Nexus account).
- **`checks`:** `uv sync --frozen`, `make lint`, `make test`, `make validate-contract` through `ci-make.sh`.
- **`db-tests`:** Postgres from pinned binaries, `make test-db`.
- **gitleaks.**
- **Image job:** the platform's build workflow on `main`, Cosign, digest to the deployment repo.

{% raw %}
```yaml
- name: make test
  if: ${{ !cancelled() }}
  run: scripts/ci-make.sh test
```
{% endraw %}

The gotcha from the first deploy: after I pushed a fixed image, Argo CD's running sync kept retrying the old revision, waiting for a pod that would never get healthy; ending the operation let the next sync take the fix ([L019](/posts/projects/personal-assistant/lessons-learned/#lesson-l019)).

</div>

</details>

<details class="project-iq" markdown="1" id="ci-cd-and-deployment-q2">
<summary>Which deployment strategy do you use, and how do you roll back?</summary>

<div class="iq-role" data-role="architect" markdown="1">

GitOps with a digest per release: rolling update of one API replica, migrations as a sync hook before it. Rollback is reverting the digest commit; migrations are forward-only, so a schema change is always additive in one release and cleaned up in a later one.

The front end is separate: flashy's deploy, with the hub's screens off until the flag is set; turning them off is a rebuild without the flag.

Deeper: [rollback](/posts/projects/personal-assistant/12-cicd-and-release-management/#rollback-and-roll-forward-procedures)

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **Strategy:** rolling update; one replica today.
- **Rollback:** `git revert` the digest commit in the deployment repo; Argo CD syncs.
- **Migrations:** forward only; additive changes first.
- **Flag:** front-end screens behind a build flag.

```bash
git revert <digest-commit> && git push   # in the deployment repo; Argo CD does the rest
```

The gap: a rollback isn't exercised yet. Roll-forward was, on the first night: two fixes went out as new commits, and one lesson was that a stuck sync must be ended before it picks them up ([L019](/posts/projects/personal-assistant/lessons-learned/#lesson-l019)).

</div>

<div class="iq-role" data-role="sre" markdown="1">

- **Release health:** after sync, `readyz`, the role check, ExternalSecrets synced, the migration Job complete.
- **Rollback trigger:** readiness failing, error rate up, or a leak report (privacy incident: scale to zero first).
- **Change correlation:** one digest per release in git, so "what changed" is a commit.

```bash
kubectl --context k3d-ai -n personal-hub rollout status deploy/<hub-api>
```

> **TODO:** No automatic rollback or canary; with one replica and one family that's deliberate for now.
{: .prompt-warning }

</div>

</details>

<details class="project-iq" markdown="1" id="ci-cd-and-deployment-q3">
<summary>How do data and schema changes ship alongside application changes?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Schema first, additive, in the same release: the migration Job runs as a sync hook before the API's pods, so new code never meets an old schema. A destructive change is split across releases: add, move readers, then drop. Data itself doesn't ship: records come from the apps, and derived data (the graph) is rebuilt by a command when its rules change.

Deeper: [database deployment](/posts/projects/personal-assistant/12-cicd-and-release-management/#database-deployment-strategy)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Numbered SQL files** in the package; `python -m personal_hub.db migrate` as the owner.
- **Never edit an applied file;** add the next number.
- **Rebuild derived data:** `collector graph-rebuild` after a change to the graph's rules.
- **Tests:** every database test starts from an empty server and all migrations.

```bash
PERSONAL_DB_OWNER_URL='postgresql://owner@host/personal' uv run python -m personal_hub.db migrate
uv run python -m personal_hub.collector graph-rebuild --workspace ws_demo_family
```

Gotcha: a source app's migrations are their own; a duplicate timestamp in job-hunter's Supabase migrations was caught at merge (L005).

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **Sync hook:** the migration Job with the owner's Secret only.
- **Order:** sync waves put the ExternalSecrets first, then the Job, then the Deployment and CronJobs.
- **Failure:** the Job failing stops the sync.

```bash
kubectl --context k3d-ai -n personal-hub logs job/<migrate-job>
```

The gap: the sync waves are in the manifests and not exercised on the cluster yet.

</div>

</details>

<details class="project-iq" markdown="1" id="ci-cd-and-deployment-q4">
<summary>How do you manage configuration and versions across environments?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Configuration is environment variables only, documented in each module with its default and bounds, read from one Secret per process in production. Versions: the image digest in the deployment repo is the release; the record contract has its own version (v1) that every export declares; the API is versioned in its path (`/v1`). Front-end configuration is build time.

Deeper: [configuration](/posts/projects/personal-assistant/08-development-preparation/#environment-configuration)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Settings modules** per component (`api/config.py`, `assistant/config.py`, `collector/config.py`) with defaults and bounds, refusing out-of-range values.
- **Contract version** in every export.
- **API version** in the path.

```python
max_body_bytes: int = 65536
statement_timeout_ms: int = 5000
```

Gotcha: the docs table of settings sits at the top of each config module, so it changes in the same diff as the code.

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **Images:** pinned by digest, signed.
- **Manifests:** kustomize, one app per component.
- **Secrets:** one ExternalSecret per process.
- **Dependencies:** `uv.lock` with a 14-day minimum age; actions pinned by SHA.

```bash
grep -rn 'image:' apps/ | grep -v '@sha256:'   # expect nothing
```

The gap: the placeholder digest of 64 zeros is the only image today, refused by the check.

</div>

</details>

## Monitoring and Observability
{: #monitoring-and-observability }

<details class="project-iq" markdown="1" id="monitoring-and-observability-q1">
<summary>How do you know the system is healthy in production?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Today, honestly, by the runbook's checks: the hub runs on the `ai` cluster since 2026-12-12, `/readyz` answers, and an unauthenticated call is refused with 401, but there's no real data and no hub metrics yet. The design: health and readiness routes, the collector's status (last sync per source, outbox), one log line per request or run with counts and codes only, audit events for every data access, and metrics and alerts in task 014 on the platform's monitoring stack.

The rule that shapes all of it: nothing personal in logs, traces, metrics or caches.

Deeper: [monitoring](/posts/projects/personal-assistant/14-operations-and-observability/#application-and-infrastructure-monitoring)

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **Probes:** `/healthz` and `/readyz` on the API.
- **Platform monitoring:** pods, nodes and Postgres covered by the `mon` cluster's stack.
- **Hub metrics:** task 014.
- **Checks after deploy:** the runbook's step 10.

```bash
curl -s "https://<hub-api-host>/readyz"
uv run python -m personal_hub.collector status --json
```

The gap: no hub metrics yet.

</div>

<div class="iq-role" data-role="sre" markdown="1">

SLIs I'd define first:

- sources synced within two intervals;
- questions answered without an error;
- answer latency until `final`;
- grounded rate and "not found" rate;
- golden set score, masking off and on, per run.

> **TODO:** None of these is exported yet (task 014) and no SLO is agreed.
{: .prompt-warning }

Deeper: [SLOs](/posts/projects/personal-assistant/16-support-and-maintenance/#service-level-objectives)

</div>

</details>

<details class="project-iq" markdown="1" id="monitoring-and-observability-q2">
<summary>What do you log, measure and alert on?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Log: route template, status, duration, user id; per sync run, counts and a reason code; per question, tool names, counts, durations. Measure: sync freshness, outbox depth, assistant latency and grounded rate, reveals per minute. Alert: stale source, failing source, assistant errors, outbox growth.

Never: a path, a query, a question, an answer, a value, a token.

Deeper: [logging](/posts/projects/personal-assistant/14-operations-and-observability/#logging-and-log-retention)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Structured JSON lines**, one per request or run.
- **Error codes, not messages,** for anything that could quote data.
- **Audit events** in an append-only table: actor, action, target, scope, no value.
- **Tests** that search logs and audit rows for the demo family's sensitive values.

```bash
uv run python -m personal_hub.collector sync --source taskboard-asha   # one JSON line: status, reason, counts
```

Gotcha: an exception's text from httpx can include an address, so only its class is logged.

</div>

<div class="iq-role" data-role="sre" markdown="1">

- **Alerts:** stale source (> 2 intervals), every sync failing, assistant error rate, outbox growing for an hour.
- **Routing:** the homelab's alert channel, with the source name and reason code only.
- **Each alert fired once on purpose** before real data.

> **TODO:** Thresholds need real numbers from the hub with real sources; it runs since 2026-12-12 with demo data only.
{: .prompt-warning }

</div>

</details>

<details class="project-iq" markdown="1" id="monitoring-and-observability-q3">
<summary>Walk me through how you would troubleshoot a production issue in this system.</summary>

<div class="iq-role" data-role="architect" markdown="1">

A person says "it said I spent nothing in November". I'd check, in order: is the expenses source fresh (collector status), did its last run succeed (reason code), did the assistant call the right tool with the right window (the question's audit event: tool names, arguments' shape, row counts), and was the answer grounded. Each step is visible without reading the person's data.

Deeper: [incident management](/posts/projects/personal-assistant/14-operations-and-observability/#incident-and-problem-management)

</div>

<div class="iq-role" data-role="devops" markdown="1">

```bash
kubectl --context k3d-ai -n personal-hub get pods,cronjob,job
kubectl --context k3d-ai -n personal-hub logs deploy/<hub-api> --since=30m | grep '"status": 5'
uv run python -m personal_hub.collector status --json
```

- Pods healthy? CronJobs running? Last sync per source?
- ExternalSecrets synced (a token rotated in the app but not in OpenBao shows as 401 `http-error`)?
- The gateway reachable from the namespace (network policy)?

The gap: these are runbook steps; no real incident has happened.

</div>

<div class="iq-role" data-role="sre" markdown="1">

1. **Scope:** one person, one source, or everyone?
2. **Freshness:** collector status for that source.
3. **The question:** its audit event (tools, counts, model, durations, grounded).
4. **Dependencies:** the gateway's queue and latency; the database's statement timeouts.
5. **Fix and prevent:** a golden question for an answer problem, a reason-code alert for a source problem, a lesson in the log.

The gap: no dashboards yet; the investigation is commands and SQL.

</div>

</details>

## Cost, Maintenance and Support
{: #cost-maintenance-and-support }

<details class="project-iq" markdown="1" id="cost-maintenance-and-support-q1">
<summary>What drives the cost of running the system, and how do you keep it under control?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Cost is electricity and hardware already bought; there's no cloud bill. The real constraint is GPU time, controlled by design: at most six model calls a question, the last without tools; tools that answer a hop directly; a per-user rate limit; and no cloud model at all.

Cloudflare's free tier carries the tunnel and two apps' data.

Deeper: [cost](/posts/projects/personal-assistant/11-infrastructure-and-environments/#capacity-and-quota-planning)

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **Compute:** the homelab PC's `ai` cluster and the GPU host.
- **Storage:** a host folder per database; dumps on the Spark (planned).
- **CI:** self-hosted runners; caches through Nexus reduce downloads.
- **Cloud:** none for the hub.

```bash
kubectl --context k3d-ai -n personal-hub top pod
```

The gap: the pods run since 2026-12-12, but no resource numbers from real use yet.

</div>

<div class="iq-role" data-role="sre" markdown="1">

- **GPU time per question:** the main capacity cost; measured as seconds per question in golden runs.
- **Fairness:** 429s per user.
- **Growth:** database size, links per record.

> **TODO:** Task 056 measures how many families the GPU can serve.
{: .prompt-warning }

</div>

</details>

<details class="project-iq" markdown="1" id="cost-maintenance-and-support-q2">
<summary>How is the system maintained and supported after go-live?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Self-service first (forget, export, retention, masking settings), runbooks per alert, a lessons log, and the plan's Progress table for what's left. Model changes are gated by the golden set; dependency updates by CI including the leak tests. Privacy bugs have their own incident path.

Deeper: [support](/posts/projects/personal-assistant/16-support-and-maintenance/#support-model-and-ownership)

</div>

<div class="iq-role" data-role="devops" markdown="1">

- **Updates:** pull requests through CI; images rebuilt from `main` and signed.
- **Secrets rotation:** in OpenBao, picked up by External Secrets.
- **Backups:** nightly with a restore test (planned).
- **Runbooks:** first deploy (used on 2026-12-12); one per alert with task 014.

```bash
uv lock --upgrade-package <pkg> && make test && make test-db
```

The gap: none of the operational routine runs yet.

</div>

<div class="iq-role" data-role="sre" markdown="1">

- **Toil budget:** a family hub should need minutes a week; anything recurring becomes automation or an alert with a runbook.
- **Reviews:** monthly look at sync outcomes, outbox, assistant errors, golden trend.
- **Incidents:** privacy first, then wrong answers, then freshness.

> **TODO:** Agree SLOs or decline them explicitly.
{: .prompt-warning }

</div>

</details>

## Leadership, Stakeholders and Governance
{: #leadership-stakeholders-and-governance }

<details class="project-iq" markdown="1" id="leadership-stakeholders-and-governance-q1">
<summary>How did you communicate the architecture and progress to stakeholders and executives?</summary>

<div class="iq-role" data-role="architect" markdown="1">

The stakeholders are the family and me as the platform's owner. Communication is: the plan's Progress table (rendered from the phase files, with what's waiting on the owner), ADRs for every decision, a first-deploy runbook with the decisions the owner had to make (options, for and against, a recommendation), and this public playbook with the demo family only.

Two plan reviews on 2026-12-09 set the shape; later calls are dated comments on tasks.

Deeper: [governance](/posts/projects/personal-assistant/17-governance-and-compliance/#project-governance)

</div>

</details>

<details class="project-iq" markdown="1" id="leadership-stakeholders-and-governance-q2">
<summary>How do you document and govern architectural decisions?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Every decision that changes privacy or architecture is an ADR (twelve, all accepted); smaller calls are dated comments on the task they affect. ADRs are synced to the playbook. Evidence is tests and dated runs, so a decision like "the strict citation rule stays" (2026-12-11) has its numbers next to it.

Deeper: [ADRs](/posts/projects/personal-assistant/architecture-decision-records/)

</div>

</details>

<details class="project-iq" markdown="1" id="leadership-stakeholders-and-governance-q3">
<summary>How did you bring other engineers onto the project?</summary>

<div class="iq-role" data-role="architect" markdown="1">

There aren't other engineers yet. If there were, the onboarding path is the README's develop section, the plan, the ADRs, the contract guide for app developers, and the demo family, which lets anyone run every test and golden question without seeing a real person's data. That last part is the one I'd stress: the project was built so nobody ever needs real data to work on it.

Deeper: [onboarding](/posts/projects/personal-assistant/15-documentation-and-knowledge-transfer/#onboarding-documentation)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- **Day one:** `make install && make test`, then `python3 scripts/ci_postgres.py make test-db`.
- **Data:** `make seed-demo`; the demo family only.
- **Where to start reading:** the contract, then `db/session.py`, then one MCP tool, then the assistant.
- **Plan:** a task in `epic/` per pull request.

```bash
make install && make test && python3 scripts/ci_postgres.py make test-db
```

The gap: no contributor guide beyond the README.

</div>

</details>

## Lessons Learned and Trade-offs
{: #lessons-learned-and-trade-offs }

<details class="project-iq" markdown="1" id="lessons-learned-and-trade-offs-q1">
<summary>What was the hardest technical problem, and how did you solve it?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Answering well with masking on. Masking means the model never sees a hidden value, so it must reason over placeholders and copy them, and the grounding check can't verify a number it can't see. Masked answers first read poorly (17 of 46 judged poor); after prompt rules that a placeholder is the value and tools that return facts directly, 3 of 46. On the multi-hop held-out set, masking-on went from 2 of 9 to 8 of 9.

Deeper: [lessons](/posts/projects/personal-assistant/lessons-learned/), [Metrics](/posts/projects/personal-assistant/10-quality-assurance/#metrics)

</div>

<div class="iq-role" data-role="developer" markdown="1">

The graph's visibility rule. A function in a row-level security policy is evaluated per row, which made a 2-hop walk on a million links time out. The fix was a set: compute the readable record keys once per statement and join, then a loose index scan for distinct neighbours. p95 went from 710 ms to 83 ms.

```bash
uv run python scripts/ci_postgres.py uv run python scripts/bench_graph.py --edges 1000000
```

The lesson: benchmark as the app role with a user set, never as the owner.

</div>

</details>

<details class="project-iq" markdown="1" id="lessons-learned-and-trade-offs-q2">
<summary>What would you do differently if you started again?</summary>

<div class="iq-role" data-role="architect" markdown="1">

I'd write the golden set before the assistant, not after: the first baseline (14 of 46) would have shaped the tools earlier. And I'd agree the deployment path with the platform before building: the hub was finished and waiting well before it went live on 2026-12-12.

I'd keep: multi-tenant from day one, masking on the server, the demo family.

</div>

<div class="iq-role" data-role="developer" markdown="1">

- Write multi-hop tools before tuning the prompt; missing hops were missing tools (L002).
- Use real schemas in test fixtures from the start (L003).
- Order every paged query by a unique key pair from the start (L006).

</div>

<div class="iq-role" data-role="devops" markdown="1">

- Ask for the deployment path early; the hub waited on the platform's tooling until 2026-12-12.
- Decide what needs a host folder before the cluster recreation: only personal-db got one; the hub's Qdrant index is derived data, kept inside the node and rebuilt by re-ingest.
- Before a first deploy, load the manifests' real configuration through the app's own settings loader ([L018](/posts/projects/personal-assistant/lessons-learned/#lesson-l018)).
- After pushing a fix for a pod that never got healthy, check which revision Argo CD's running sync is on, and end it if it's the old one ([L019](/posts/projects/personal-assistant/lessons-learned/#lesson-l019)).
- No `timeZone` on a CronJob here: schedules in UTC, the local time in a comment ([L020](/posts/projects/personal-assistant/lessons-learned/#lesson-l020)).
- Check scripts that edit plan files with real values (L007: a value with a colon broke the task file).

</div>

</details>

<details class="project-iq" markdown="1" id="lessons-learned-and-trade-offs-q3">
<summary>What technical debt exists today, and how would you pay it down?</summary>

<div class="iq-role" data-role="architect" markdown="1">

- No backups and no encryption at rest (058, 059): before real data.
- Free-text masking in answers: only structured fields are masked today.
- Conversation history: interface only.
- The rate limiter lives in the process.
- Corrections table with leak tests for *Wrong link* and *Split*.

Paying it down in privacy order: backups and encryption first, free-text masking next, features after.

Deeper: [technical debt](/posts/projects/personal-assistant/09-implementation/#technical-debt-tracking)

</div>

<div class="iq-role" data-role="developer" markdown="1">

- The flaky paged-timeline test (ordering ties).
- A test fixture still using a schema-less entity type in unit tests.
- The embedding sink is a no-op until the hub's own Qdrant is deployed.

```bash
python3 scripts/ci_postgres.py make test-db   # run it a few times to see the flaky ordering test
```

</div>

<div class="iq-role" data-role="devops" markdown="1">

- The owner's end-to-end sign-in check on the deployed hub.
- The hub's own Qdrant on the `ai` cluster.
- Backups and their restore test.
- Hub metrics and alerts (014).
- A shared rate limiter before a second replica.

```bash
gh pr list --state open
```

</div>

</details>

<details class="project-iq" markdown="1" id="lessons-learned-and-trade-offs-q4">
<summary>Where does the system go next, and how does the architecture support that?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Next: the hub runs demo-only on the `ai` cluster since 2026-12-12, so the owner's sign-in check end to end and the hub's own Qdrant come first, then backups, then the owner's own sources one at a time, then the family. After that: embeddings into the `personal` space for text questions, Google Calendar and Gmail, the corrections table, and the golden set on a schedule. The architecture supports it because each new source is just an export in the contract, each new question type a tool, and isolation and masking come with both for free.

Deeper: [roadmap](/posts/projects/personal-assistant/03-product-planning/#product-roadmap)

</div>

</details>

{% include project-nav.html %}
