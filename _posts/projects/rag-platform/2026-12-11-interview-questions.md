---
layout: post
title: "RAG Platform: Interview Questions"
date: 2026-12-11 00:30:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, Interview Prep, Architecture]
description: "Interview answers about RAG Platform as architect, developer, DevOps and SRE: two spaces in one engine, hybrid search, a reranker gate, local models and the gaps."
project: rag-platform
project_interview: true
image:
  path: /assets/img/projects/rag-platform/interview-questions.webp
  alt: "RAG Platform: Interview Questions - Projects hero image"
---

Every answer below is about RAG Platform as it runs on the homelab today, drawn from the code and the playbook, in
the voices of an architect, a developer, DevOps and SRE. Pick a role in the "Answer as" bar, read the answer, then
follow its Deeper links. There's no frontend and no relational database here, so those questions are answered through
what the engine has instead, and where a number hasn't been measured, the answer says so.

*RAG Platform is one retrieval engine for a homelab platform: two small Python services on local models that answer
questions about the platform's docs with citations, measured on a golden set at every step, and that serve a family
assistant's private records from a space the platform can never reach.*

<!-- more -->

{% include project-nav.html %}

{% include project-iq-roles.html %}

## Project Overview and Your Role
{: #project-overview-and-your-role }

<details class="project-iq" markdown="1" id="project-overview-and-your-role-q1">
<summary>Walk me through a frontend or backend application you designed and built end to end.</summary>

<div class="iq-role" data-role="architect" markdown="1">

I'd talk about RAG Platform, the homelab platform's one retrieval engine. Two small FastAPI services:
`rag-ingest` indexes sources into Qdrant, `rag-api` answers questions with cited passages and, for platform
documents, an answer from a local chat model. It's a backend system; its "frontend" is a JSON response that the
portal chat, an agent's MCP tool and a future console render.

End to end, I took it from README stubs to live in a day: source plugins with the blog first, incremental runs by
commit and hash, dense retrieval with citations, Keycloak tokens on every call. The next day added hybrid search
(BM25 next to the embeddings, fused by reciprocal rank), an answer cache in Redis and a reranker on the DGX Spark,
each kept only because a golden set of questions said it helped: MRR@10 0.848 to 0.933 on 52 live questions.

The design point I'd lead with is two spaces that never meet: platform docs and a family assistant's records share
one codebase but no store, key, token realm, cache or trace.

Deeper: [system diagram](/posts/projects/rag-platform/05-technical-architecture/#system-context-and-component-architecture), [roadmap](/posts/projects/rag-platform/03-product-planning/#product-roadmap).

</div>

<div class="iq-role" data-role="developer" markdown="1">

On the code side it's about 4,500 lines of Python across both services, with four modules shared by copy and
kept equal by a test. Concepts I'd walk through:

- **FastAPI and Pydantic:** one route, `POST /query`, with `extra="forbid"` on the body, so an unknown field is a
  422, not silently ignored.
- **Sync handlers:** plain `def` routes on uvicorn's thread pool, because qdrant-client and httpx calls are blocking.
- **Protocols for seams:** `Reranker`, `Answerer`, `Embedder` are protocols, so tests swap in fakes.
- **Incremental indexing:** commit, then git blob hash, then chunk hash decide what's embedded.

```python
if retrieval == HYBRID_RERANK and services.reranker is None:
    raise Refused(s.OPS, "invalid",
        error(400, "rerank_not_configured", "this deployment has no reranker; ask for dense or hybrid"))
```

```bash
uv sync --all-packages
uv run --package rag-api pytest -q services/rag-api
```

Honest gap: the duplicated modules are a test-enforced convention, not a package.

</div>

<div class="iq-role" data-role="devops" markdown="1">

From the delivery side: two images, `platform/rag-api` and `platform/rag-ingest`, built by the platform's shared
`build-image` workflow on the homelab runners, gated by SAST, dependency scans and Trivy, signed with Cosign and
pinned by digest in Git. Argo CD in the platform cluster syncs them into the `ai` k3d cluster; Kyverno refuses a pod
without a digest, a restricted security context or a memory limit.

What I'd highlight is the move: the code went to its own repository with its history on 2026-12-10, and its
workflows have a safeguard that promotes nothing until the Argo CD apps move too, so the running pods never got a
digest from two places.

```bash
kubectl --context k3d-ai -n rag get deploy,cronjob,pods
kubectl --context k3d-ai -n rag logs deploy/rag-api --tail=50
```

Gap: the workloads are still deployed from the platform's GitOps repository until Phase 6 step 3.

</div>

</details>

<details class="project-iq" markdown="1" id="project-overview-and-your-role-q2">
<summary>What business problem did it solve, and how did you know it was working?</summary>

<div class="iq-role" data-role="architect" markdown="1">

It solved "where did we write that down?" for a platform with over a thousand posts, a long ADR log and growing
runbooks, and it set up the same pipeline for a family assistant without letting the two mix. Three consumers
wanted retrieval (portal chat, wardens agents, the Personal Assistant); one engine means every improvement is paid
once.

How I knew it worked: numbers, not impressions. A golden set of 52 questions, each with the post it must come from,
scored as recall@5 and MRR@10, per tag. Hybrid fixed keyword questions that pure embeddings missed (offline recall@5
0.893 to 1.000 on the first 28); the reranker moved live MRR@10 from 0.848 to 0.933, with the `semantic` tag going
0.717 to 0.875. Warm p95 stayed at 0.17 s against a 1.5 s gate.

What I can't claim yet is business impact: there are no consumers in production, so usage numbers don't exist.

> **TODO:** Which usage measure will count as success once the portal chat and `mcp-rag` are live?
{: .prompt-warning }

Deeper: [metrics](/posts/projects/rag-platform/10-quality-assurance/#metrics-before-and-after), [KPIs](/posts/projects/rag-platform/01-vision-and-business-context/#success-metrics-and-business-kpis).

</div>

</details>

<details class="project-iq" markdown="1" id="project-overview-and-your-role-q3">
<summary>What was your role, and which architectural decisions did you own?</summary>

<div class="iq-role" data-role="architect" markdown="1">

All of it: it's a one-person project, so I was owner, architect and the only engineer. The decisions I'd name as
mine, each recorded in the platform's ADR log:

| Decision | Why |
|---|---|
| One engine, two spaces (ADR 0143) | One pipeline, with isolation built into stores, keys, realms, cache and traces |
| The index is its own state (ADR 0144) | No table that can disagree with a wiped Qdrant |
| Keycloak tokens per realm (ADR 0144) | The realm is a second wall between the spaces |
| No RAG framework, one measured stage at a time | Each stage kept only past the golden set |
| Qwen3-Reranker-0.6B over bge-reranker-v2-m3 | Same score; bge's code path crashes in the pinned vLLM build |

The one I deliberately didn't make alone is the engine itself: I wrote down the rule for switching to Haystack
before measuring it, so the comparison can't be bent toward the code I already wrote. Measured on 2026-12-13, it
kept the custom engine (ADR 0149).

Deeper: [ADRs](/posts/projects/rag-platform/05-technical-architecture/#architectural-decision-records), [governance](/posts/projects/rag-platform/17-governance-and-compliance/#decision-making-and-approval-authorities).

</div>

<div class="iq-role" data-role="developer" markdown="1">

As the developer I wrote both services and their tests, about 150 of them. The pieces I'd point at:

- `sparse.py`: BM25 without a model. Words folded and split, stop words dropped, a plural `s` removed, each word
  hashed to a 32-bit index with BLAKE2b, term weights with a fixed average length.
- `retrieval.py`: one `search()` for every mode, with explicit fallbacks.
- `cache.py`: exact hash first, then Redis vector search.
- The `personal` filter and the per-result re-check.

```python
def index_of(word: str) -> int:
    return int.from_bytes(hashlib.blake2b(word.encode(), digest_size=4).digest(), "big")
```

```bash
uv run ruff check . && uv run ruff format --check .
uv run --package rag-ingest pytest -q services/rag-ingest
```

Gap: I'm also my own reviewer, which matters most for the token and filter code.

</div>

<div class="iq-role" data-role="devops" markdown="1">

As DevOps I owned the path to production: the Dockerfiles (multi-stage, uv, pinned bases, uid 10001), the
workflows, the Argo CD apps, the host scripts for gateway keys and Keycloak callers, and the reranker's model
server on the DGX Spark (vLLM, a 0.06 GPU-memory slice, scaled to zero by KEDA).

The script I'd talk about is `configure.sh`: the first one-liner left orphaned LiteLLM keys when OpenBao refused a
write with an expired token, so the script now reads OpenBao before changing anything and has `--check`,
`--rotate` and `--models`.

```bash
host/rag/configure.sh && host/rag/configure.sh --check
host/rag/configure.sh --models      # widen a key to a new model, no restart
host/rag/smoke.sh
```

Gap: the project's own OpenBao objects aren't Terragrunt stacks yet.

</div>

</details>

<details class="project-iq" markdown="1" id="project-overview-and-your-role-q4">
<summary>Who were the users and stakeholders, and how did their needs shape the design?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Three kinds of users, and they pulled the design in different directions.

- **Operators** (me, for now) want an answer with sources they can click. That gave numbered citations, the heading
  path of each passage and an answer prompt that says "only from these passages".
- **Agents** (the wardens) read without a person in the loop. That gave an `ops`-only MCP tool behind `mcp-guard`,
  results treated as untrusted input, and a prompt that tells the model passages are reference text, not
  instructions.
- **Family members** using the Personal Assistant never see the engine. Their needs gave the strongest rules: local
  models only, no cache or traces, a filter the server builds from their token and the hub's scope.

The stakeholder that shaped the most was the one with the least visibility: the family. Building their isolation
into the first version, while the space stays off, cost a little and avoided a retrofit later.

> **TODO:** Who besides the owner's family will use the Personal Assistant, and when?
{: .prompt-warning }

Deeper: [personas](/posts/projects/rag-platform/01-vision-and-business-context/#target-users-and-personas).

</div>

</details>

## System Design and Architecture
{: #system-design-and-architecture }

<details class="project-iq" markdown="1" id="system-design-and-architecture-q1">
<summary>If you had to design this application from scratch on a whiteboard, with a frontend, a backend and a data store, how would you approach it?</summary>

<div class="iq-role" data-role="architect" markdown="1">

I'd start from the two questions that decide a RAG design: who reads which data, and how will I know retrieval is
good. Then draw it.

1. **Requirements:** two spaces with different trust; local models; latency under 1.5 s warm.
2. **Ingest:** a job that pulls sources, chunks by heading, embeds only new chunks, writes vectors and its own
   state.
3. **Store:** a vector DB with named dense and sparse vectors and tenant indexes (Qdrant), one collection per space,
   a separate instance for the private one.
4. **Query:** a stateless API: auth, cache, embed, hybrid search, rerank, answer. Each stage switchable, each with a
   fallback.
5. **Models:** behind a gateway with a key per service.
6. **Measure:** a golden set before any stage is added.

The "frontend" is the response contract; I'd sketch it early because three clients render it.

The trade-off I'd call out: building it myself rather than with a framework. Fewer moving parts and isolation in
my code, against owning more code, which is exactly what the Haystack comparison tested: full parity would have owned only
9% less code, so I kept mine (ADR 0149).

Deeper: [architecture](/posts/projects/rag-platform/05-technical-architecture/#system-context-and-component-architecture).

</div>

<div class="iq-role" data-role="developer" markdown="1">

On a whiteboard I'd show how small each box is in code:

- **Ingest:** `Source` protocol (`revision()`, `list()`, `load()`), `chunk_markdown()`, `OpsIndexer.run()`.
- **Query:** `create_app(services)` with `ops_query` and `personal_query`, `search()` in `retrieval.py`.
- **Shared:** `schema.py` (field names), `auth.py` (token checks), `embeddings.py`, `sparse.py`.

```python
class Source(Protocol):
    name: str
    space: str

    def revision(self) -> str: ...                      # a commit id
    def list(self) -> list[DocumentRef]: ...            # every document, hash known without loading
    def load(self, ref: DocumentRef) -> Document | None: ...   # None for a draft
```

A new kind of source is one plugin; a new retrieval stage is one function with a fallback.

```bash
uv run --package rag-api pytest -q services/rag-api -k hybrid
```

Gap: a sources file that names any space but `ops` is refused, so a new space needs a push API, not a plugin.

</div>

</details>

<details class="project-iq" markdown="1" id="system-design-and-architecture-q2">
<summary>What are the main components, and how are responsibilities split between them?</summary>

<div class="iq-role" data-role="architect" markdown="1">

| Component | Responsibility | Owns state? |
|---|---|---|
| `rag-ingest` | Read sources, chunk, embed, write points and the state point; the `personal` push API; Re-index now | No (the index is the state) |
| `rag-api` | Verify tokens, cache, embed the question, search, rerank, answer, debug output | No |
| Qdrant `ops` | Chunk points with dense and sparse vectors, one state point per source | Yes, rebuildable |
| Qdrant `personal` | The hub's record text, tenant-indexed per workspace | Yes, replayable from the hub |
| Redis | `ops` answer cache, 24 h | Yes, disposable |
| LiteLLM | Keys and routing to models | Config |
| vLLM on the Spark | Embeddings, reranker, chat | No |

The split I'd defend: ingestion and query are separate services because they scale and fail differently (a
one-hour batch versus millisecond requests), but they share the schema by copy so neither needs the other running.
And `rag-api` holds no state, so it's the one that would scale out.

Deeper: [components](/posts/projects/rag-platform/05-technical-architecture/#system-context-and-component-architecture), [data model](/posts/projects/rag-platform/05-technical-architecture/#data-architecture-and-data-models).

</div>

<div class="iq-role" data-role="developer" markdown="1">

Inside `rag-api`, responsibilities split by space at the top:

- `ops_query`: refuses `scope`, picks the mode, records `Stages` only when debug or tracing is on, runs the cache,
  search and answer.
- `personal_query`: requires the user token and a full scope, dense only, no cache, no tracer, no answer.
- `retrieval.py`: `search()`, `_dense`, `_hybrid`, `personal_filter`, `may_read`.

Each space is a `SpaceBackend` with its own client and embedder, so no function can take two:

```python
@dataclass(frozen=True)
class SpaceBackend:
    space: str
    client: QdrantClient
    embedder: Embedder
```

```bash
uv run --package rag-api pytest -q services/rag-api/tests/test_tenancy.py
```

Gap: `app.py` is 640 lines; the `ops` path could move to its own module.

</div>

<div class="iq-role" data-role="devops" markdown="1">

Deployment mirrors the split: in the `ai` cluster, namespace `rag`, one Deployment for `rag-api`, one Deployment
plus a CronJob (`17 */6 * * *`, `concurrencyPolicy: Forbid`, `backoffLimit: 1`, one-hour deadline) for
`rag-ingest`. Qdrant and Redis in their own apps with network policies admitting only `rag`. Models in the `gpu`
cluster on the Spark, each a KEDA `ScaledObject` from 0 to 1.

```bash
kubectl --context k3d-ai -n rag get cronjob rag-ingest-index
kubectl --context k3d-ai -n rag create job --from=cronjob/rag-ingest-index manual-run
kubectl --context k3d-gpu -n models get scaledobject
```

Gap: one replica of each service and no PodDisruptionBudget; fine for one user, not for a dependency of the
portal.

</div>

</details>

<details class="project-iq" markdown="1" id="system-design-and-architecture-q3">
<summary>Which non-functional requirements drove the architecture the most?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Isolation first, then quality, then latency, then cost.

1. **Isolation** of the `personal` space drove the biggest choices: a second Qdrant, keys per space, tokens per
   realm, no cache or traces for it, and even no sparse vectors there (Qdrant counts IDF across the collection).
2. **Measurable quality** drove the order of work: golden set first, then one stage at a time.
3. **Latency** set the reranker's gate: warm p95 under 1.5 s. Measured 0.17 s.
4. **Memory on the DGX Spark** (cost, really) forced scale-to-zero and a 0.6B reranker in a 0.06 slice.
5. **Rebuildability** let me skip backups for Qdrant and Redis.

The trade-off: scale-to-zero saves memory but makes cold starts visible to users, a minute for the embedding model
and 73 s for the reranker. I accepted it for now and logged it as a lesson.

Deeper: [NFRs](/posts/projects/rag-platform/02-requirements-gathering/#non-functional-requirements), [L006](/posts/projects/rag-platform/lessons-learned/#lesson-l006).

</div>

<div class="iq-role" data-role="sre" markdown="1">

As SRE, the NFRs I'd hold the system to are the ones I can measure:

- **Latency:** `rag_api_query_seconds` p95, warm, under 1.5 s (0.17 s measured with the reranker).
- **Correct degradation:** `rag_api_retrieval_total{fallback}`: every fallback counted, never a failed query because
  of the reranker or Redis.
- **Isolation as an SLI:** `rag_api_personal_passages_dropped_total` must stay 0.
- **Freshness:** a source's last finished run under 6 hours plus a margin.

```text
histogram_quantile(0.95, sum by (le) (rate(rag_api_query_seconds_bucket{space="ops"}[5m])))
sum by (fallback) (rate(rag_api_retrieval_total{space="ops"}[1h]))
```

Gap: no availability SLO yet, and a query after the embedding model scaled to zero waits about 75 s (the cold reranker
now costs one query, not every one).

</div>

</details>

<details class="project-iq" markdown="1" id="system-design-and-architecture-q4">
<summary>Which architectural options did you consider and reject, and why?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Three big alternatives were on the table, and the ADRs record why they lost.

| Option | Why not |
|---|---|
| A separate personal RAG stack | Strongest separation, but two pipelines and every improvement done twice |
| RAG inside the agent framework | Makes the agents own a store the portal needs, and puts personal data next to agents that act without a person |
| A RAG framework or all-in-one platform | Judged not worth it in the review; measured against Haystack on 2026-12-13 and not adopted (ADR 0149) |

Smaller ones: ingestion state in a database table (rejected: can disagree with a wiped index), "Re-index now" as a
Kubernetes Job (rejected: the portal would need rights on another cluster's API), workspaces as token claims
(rejected: a removed member keeps access until expiry), the hub passing a ready Qdrant filter (rejected: the server
couldn't tell a correct filter from a wide one), fastembed's BM25 (rejected: onnxruntime and a model download for a
tokenizer), RedisVL (rejected: embeds again and adds numpy).

Deeper: [technology selection](/posts/projects/rag-platform/05-technical-architecture/#technology-and-framework-selection).

</div>

</details>

<details class="project-iq" markdown="1" id="system-design-and-architecture-q5">
<summary>Monolith, modular monolith or microservices, what did you choose and why?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Two services, which is neither a monolith nor really microservices. I'd call it a modular pair: ingest and
query are separate deployables because they have different shapes (a batch-ish writer and a stateless reader), and
splitting them further (a cache service, a rerank service) would add network hops for no benefit at this size.

Inside each service, the space is the module boundary that matters: `ops` and `personal` paths share functions but
not objects, so the cache and tracer simply don't exist on the `personal` path.

The planned third service, `rag-console`, is separate for a security reason: it holds server-side tokens with the
re-index role, so no token reaches the browser, and it shouldn't live in the query service's process.

Trade-off: two services share four modules by copy, enforced by a test. A shared package would be cleaner and adds
versioning; at this size, copy and test won.

Deeper: [project structure](/posts/projects/rag-platform/08-development-preparation/#project-structure).

</div>

<div class="iq-role" data-role="developer" markdown="1">

In code the modularity shows as:

- Two uv workspace members, one lock file.
- Shared modules copied (`schema`, `auth`, `embeddings`, `sparse`) with a test that fails if they differ.
- Inside `rag-api`, `create_app(services)` takes a `Services` object, so tests build the app with fakes and an
  in-memory Qdrant.

```python
def create_app(services: Services) -> FastAPI:
    app = FastAPI()
    ...
    @app.post("/query")
    def query(body: QueryBody, response: Response, authorization: str | None = Header(default=None),
              x_user_token: str | None = Header(default=None)) -> dict[str, Any]: ...
```

```bash
uv run --package rag-api pytest -q services/rag-api -k shared
```

Gap: the test catches drift, but nothing stops a developer from editing one copy and then the other by hand.

</div>

<div class="iq-role" data-role="devops" markdown="1">

Operationally, two deployables means two images, two workflows, two Argo CD apps, two gateway keys and two
Keycloak audiences. That's the cost of the split, and it's small because everything is generated from the same
shared workflow and scripts.

```bash
kubectl --context k3d-ai -n rag rollout status deploy/rag-api
kubectl --context k3d-ai -n rag rollout status deploy/rag-ingest
```

The benefit shows in failure: an index run that runs out of memory (512 MiB limit) doesn't touch `rag-api`, and a
`rag-api` rollout doesn't interrupt a run.

Gap: no PodDisruptionBudget or second replica, so a node drain takes `rag-api` down briefly.

</div>

</details>

## Technology Choices
{: #technology-choices }

<details class="project-iq" markdown="1" id="technology-choices-q1">
<summary>Which technologies did you use across the stack, and why those?</summary>

<div class="iq-role" data-role="architect" markdown="1">

| Layer | Choice |
|---|---|
| Services | Python 3.12, FastAPI, Pydantic, uvicorn |
| Vector store | Qdrant 1.19.1: named dense and sparse vectors, RRF fusion, tenant payload index |
| Keyword search | Our own BM25 (`sparse.py`), IDF from Qdrant at query time |
| Cache | Redis 8.10.2 with its Query Engine, through redis-py |
| Models | vLLM on the DGX Spark: `qwen3-embedding-0.6b`, `qwen3-reranker-0.6b`, `qwen3.6-35b-a3b` |
| Gateway | LiteLLM, one virtual key per service |
| Identity | Keycloak client credentials, PyJWT |
| Secrets | OpenBao and External Secrets |
| Delivery | k3d, Argo CD, Zot, Cosign, Kyverno, ARC runners |

Why these: most were already the platform's standard (ADR 0010 for vLLM, ADR 0011 for Qdrant and Redis), so the
engine added almost nothing new to operate. Where I had a choice, I took the option with fewer transitive
dependencies.

Deeper: [technology selection](/posts/projects/rag-platform/05-technical-architecture/#technology-and-framework-selection).

</div>

<div class="iq-role" data-role="developer" markdown="1">

The libraries I actually import and why:

- **FastAPI + Pydantic:** request models with `extra="forbid"`; validation errors turned into "where and why",
  never the value.
- **qdrant-client:** `query_points` with `prefetch` and `FusionQuery(RRF)` for hybrid in one call.
- **httpx:** the gateway clients and our own OTLP/HTTP span exporter.
- **PyJWT[crypto]:** RS256 checks against JWKS.
- **redis-py:** `FT.SEARCH` KNN over the cache entries.
- **prometheus-client:** counters and a histogram.

```bash
uv tree --package rag-api --depth 1
```

Gap: no async; every handler is sync on the thread pool, which is fine at this load and worth revisiting under
concurrency.

</div>

<div class="iq-role" data-role="devops" markdown="1">

On the platform side the choices are about what's already operated: k3d clusters from Terragrunt, Argo CD,
Zot for images, Cosign signatures, Kyverno admission, External Secrets from OpenBao, Traefik with cert-manager, KEDA
for scale-to-zero. Adding the engine meant two Kustomize apps, a model server and two host scripts, not a new tool.

```bash
argocd app get rag-api
kubectl --context k3d-ai -n rag get externalsecret
kubectl --context k3d-gpu -n models get deploy vllm-rerank
```

Gap: the vLLM image is shared by every model server, so its pinned version limits which models the engine can use.

</div>

</details>

<details class="project-iq" markdown="1" id="technology-choices-q2">
<summary>How do you evaluate and choose between competing technologies?</summary>

<div class="iq-role" data-role="architect" markdown="1">

I write the rule down before I measure, then measure on my own data. For retrieval that means the golden set:
each candidate stage runs against the same questions and index, and the numbers go in the pull request.

The reranker is the clean example. Three candidates, offline on 28 questions: bge-reranker-v2-m3 and
Qwen3-Reranker-0.6B both 0.982 MRR@10, a CPU MiniLM 0.938. The tie was broken by operations, not the leaderboard:
bge runs on a vLLM code path that crashes in our pinned build, Qwen3 runs on the path our embedding server already
uses. Then a gate after deploy: MRR@10 at least hybrid's, warm p95 under 1.5 s.

For the engine itself the same method ran at a bigger scale on 2026-12-13: Haystack against the custom engine, nine
criteria, and a switching rule agreed in advance (at least as good, every isolation check kept, about a third less
code). Plus one non-negotiable: the personal push API, filter and two-Qdrant split must survive. The custom engine
was kept.

Deeper: [metrics](/posts/projects/rag-platform/10-quality-assurance/#metrics-before-and-after), [architecture review](/posts/projects/rag-platform/18-continuous-improvement/#architecture-reviews).

</div>

<div class="iq-role" data-role="developer" markdown="1">

As a developer my test for a library is: what does it bring in, and could I write the part I need in a page?

- fastembed's BM25 brought onnxruntime and a model download for what is a tokenizer, so `sparse.py` is 88 lines.
- RedisVL would embed questions again or need a custom vectorizer, and adds numpy; redis-py and one index did it.
- OpenTelemetry's SDK for a handful of spans; our exporter on httpx is enough.

```bash
uv tree --package rag-api | wc -l
uv run --package rag-api pytest -q services/rag-api -k "cache or tracing"
```

Gap: owning these pieces means owning their bugs; that's the cost the Haystack comparison put a number on (about 550 lines a framework would carry).

</div>

</details>

<details class="project-iq" markdown="1" id="technology-choices-q3">
<summary>Where did you build, and where did you buy or reuse?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Built: the two services, BM25, the cache logic, the span exporter, the `personal` filter. Reused: everything with
real depth: Qdrant, Redis, vLLM, LiteLLM, Keycloak, and the platform's delivery stack. Bought: nothing; the whole
thing runs on owned hardware with open models.

My line: build the thin glue where our rules live (two spaces, privacy, the cache scope), reuse the engines that are
hard (vector search, model serving, identity). A framework would sit in the middle, and the question is whether it
saves enough glue to be worth its dependencies and its say over where isolation is enforced. That's task 107.

The reranker decision was a reuse decision too: serving it in vLLM beside the embedding model reused a known path,
where a CPU cross-encoder inside `rag-api` would have put torch or onnxruntime in the image.

Deeper: [technology selection](/posts/projects/rag-platform/05-technical-architecture/#technology-and-framework-selection).

</div>

<div class="iq-role" data-role="devops" markdown="1">

From the DevOps side reuse is the default: the engine's CI calls the platform's shared `uv-cache` and
`build-image` workflows instead of carrying its own build logic, its secrets go through the platform's External
Secrets policy, and its model server is one more KEDA-scaled vLLM app.

```yaml
image:
  uses: <org>/homelab-gitops/.github/workflows/build-image.yaml@main
  with:
    image: rag-api
    arm64: false
    dockerfile: services/rag-api/Dockerfile
    scan-path: services/rag-api
```

Gap: shared workflows pinned to `@main` mean a change there can break this build without a change here.

</div>

</details>

## Frontend Architecture
{: #frontend-architecture }

<details class="project-iq" markdown="1" id="frontend-architecture-q1">
<summary>How is the frontend (or user-facing interface) structured, in terms of framework, routing, components and state?</summary>

<div class="iq-role" data-role="architect" markdown="1">

There's no frontend yet, and I'd say so first. The user-facing interface today is the API's response, and three
clients will render it: the portal chat inside Backstage, the wardens agents' MCP tool, and Hermes on WhatsApp.
The planned operator console, `rag-console`, is the first real UI.

How I'd structure the console: a backend-for-frontend (its own Keycloak client, so no token reaches the browser,
and a `rag-operator` role for its users) and a small app with five views: playground (ask, see answer and
passages), stages (dense, sparse, fused, reranked side by side from the debug output), sources (each with its indexed
commit), evaluation (golden-set scores over time) and live traffic. Routing per view, server state fetched from the
BFF, almost no client state.

If the interviewer insists on a classic SPA, I'd describe that console as React with a router and a query library,
because the data is all server state.

> **TODO:** Pick the console's UI stack after ADR 0149.
{: .prompt-warning }

Deeper: [information architecture](/posts/projects/rag-platform/04-user-experience-and-design/#information-architecture).

</div>

<div class="iq-role" data-role="developer" markdown="1">

As a developer, the "frontend contract" I've built is the response shape:

- `passages[]`: `title`, `url`, `heading`, `score`, `text`.
- `answer`: `text`, `model`, `citations` (passage numbers, 1-based).
- `retrieval`, `cache`, `embedding_model`, and `debug` on request.

```python
result["answer"] = {
    "text": answer.text,
    "model": answer.model,
    "citations": answer.citations,
}
```

For the console I'd keep components thin: a `PassageList` keyed by point id, a `StageTable` per stage, and the
question as URL state so a debug view can be shared.

Gap: nothing is built, so this is a plan; the engine is settled (ADR 0149), so the debug shape is the custom engine's.

</div>

</details>

<details class="project-iq" markdown="1" id="frontend-architecture-q2">
<summary>How does the user interface handle loading, errors and large data sets?</summary>

<div class="iq-role" data-role="architect" markdown="1">

The API handles the three states a UI needs, and the UI should just render them honestly:

- **Loading:** a cold model can take a minute (embedding) or more (reranker). The UI must say "warming up the model"
  instead of spinning silently; my own smoke test taught me that ([L003](/posts/projects/rag-platform/lessons-learned/#lesson-l003)).
- **Errors:** stable codes (`store_unavailable`, `rerank_not_configured`, `answer_error: model_unavailable`) map
  to sentences. Passages still come back when only the answer failed.
- **Large data:** `top_k` is small (5 by default), chunks are at most 1,500 characters, and the debug output lists
  20 candidates per stage, never chunk text. Lists in the console's source view need paging; task 095 adds a paged
  documents endpoint for that.

The design choice: degrade per stage. A failed reranker still gives the fused order, a failed chat model still gives
passages, so the UI rarely shows a blank error.

Deeper: [interaction patterns](/posts/projects/rag-platform/04-user-experience-and-design/#interaction-patterns), [resilience](/posts/projects/rag-platform/05-technical-architecture/#resilience-and-disaster-recovery).

</div>

<div class="iq-role" data-role="developer" markdown="1">

In the API code, partial failure is the normal path:

```python
except AnswerError as exc:
    # The passages still go back; the model may be starting (minutes, from zero).
    log.warning("answer failed: %s", exc)
    result["answer_error"] = "model_unavailable"
```

A client checks `answer_error` before `answer`, and `retrieval` to see whether the reranker ran. For big lists the
console would page through the BFF, never fetch a collection at once.

Gap: the response doesn't yet name a rerank fallback (`fallback: null` while the log has it), so a UI can't explain
a slow, unreranked answer.

</div>

</details>

<details class="project-iq" markdown="1" id="frontend-architecture-q3">
<summary>How do you keep the frontend fast and accessible?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Fast is mostly a backend property here: warm p95 is 0.17 s without an answer, and a cache hit skips the search. The
UI's job is not to undo that: render passages first and the answer when it arrives, and never block the page on the
chat model, which takes seconds.

Accessible: citations as real links with the post title as text, scores as numbers (not only bar lengths), tables
with headers in the stage view so a screen reader can follow a chunk's rank across columns, keyboard-only use of the
playground, contrast in both themes, and a fallback or cache hit shown in words, not only colour.

The trade-off I'd name: streaming the answer would feel faster, and I haven't built it. With answers of a few
sentences and a local model, I preferred one simple response first.

Deeper: [accessibility design](/posts/projects/rag-platform/04-user-experience-and-design/#accessibility-design).

</div>

<div class="iq-role" data-role="developer" markdown="1">

Developer view: speed comes from asking for less. `answer: false` for search-only views, `top_k` small, and the
cache honoured unless debugging (`"no_cache": true` only on demand). For accessibility, render citations from the
`citations` list rather than parsing `[n]` out of the text.

```bash
curl -s https://rag-api.ai.home.cloudutsuk.com/query -H "Authorization: Bearer $token" \
  -H 'Content-Type: application/json' -d '{"space": "ops", "query": "k3d DNS worker connections"}' \
  | jq '.cache, .retrieval, [.passages[].title]'
```

Gap: no streaming, so a long answer appears all at once.

</div>

<div class="iq-role" data-role="sre" markdown="1">

As SRE I'd measure what the user feels: `rag_api_query_seconds` p95 split by whether an answer was asked for, the
cache hit rate, and the fallback rate. Today only the first is split by space, not by answer.

```text
histogram_quantile(0.95, sum by (le) (rate(rag_api_query_seconds_bucket{space="ops"}[5m])))
sum(rate(rag_api_cache_total{result=~"hit.*"}[1h])) / sum(rate(rag_api_queries_total{space="ops"}[1h]))
```

Gap: cold-start latency isn't separated from warm latency, so one cold reranker skews the p95.

</div>

</details>

<details class="project-iq" markdown="1" id="frontend-architecture-q4">
<summary>How is the frontend built, configured per environment and served?</summary>

<div class="iq-role" data-role="architect" markdown="1">

For the clients that exist, "the frontend" is configured by environment: the gateway URL, the token issuer and
the space. For the console, the plan is a server-rendered or static app served by its own BFF in the `ai` cluster,
behind Traefik with a cert-manager certificate, tailnet only, linked from the portal and a Homarr tile, and built
and deployed exactly like the services: image in Zot, digest in Git, Argo CD sync.

The decision I'd defend: the console is its own service, not a Backstage plugin, because it holds server-side
tokens (including the re-index role) and the portal shouldn't.

Deeper: [visual design](/posts/projects/rag-platform/04-user-experience-and-design/#visual-design-and-design-system), [roadmap phase 7](/posts/projects/rag-platform/03-product-planning/#phase-7-steps).

</div>

<div class="iq-role" data-role="developer" markdown="1">

Per-environment configuration for any client of the engine is three things: the `rag-api` URL, a token with
audience `rag-api` and role `rag-ops-query`, and the space. In the services, configuration is environment variables
with `_FILE` variants for secrets.

```bash
RAG_OPS_RETRIEVAL=hybrid_rerank
RAG_RERANK_MODEL=qwen3-reranker-0.6b
RAG_RERANK_TIMEOUT_SECONDS=10
```

Gap: there's one environment, so per-environment configuration hasn't been exercised.

</div>

<div class="iq-role" data-role="devops" markdown="1">

Serving a future console would follow the same pipeline as the services: a multi-stage image, pushed to Zot,
signed, its digest committed to the apps repository, Argo CD syncs, Kyverno admits it only pinned and non-root.
The Ingress gets a certificate from cert-manager and a name like the others in `*.ai.home.cloudutsuk.com`.

```bash
kubectl --context k3d-ai -n rag get ingress
kubectl --context k3d-ai -n rag describe certificate
```

Gap: the Keycloak client for the console doesn't exist yet; it's a step in the realm script.

</div>

</details>

## Backend and API Design
{: #backend-and-api-design }

<details class="project-iq" markdown="1" id="backend-and-api-design-q1">
<summary>How do CRUD operations work in the backend, from request to persisted data?</summary>

<div class="iq-role" data-role="architect" markdown="1">

It isn't CRUD in the classic sense, and I'd reframe: the engine has a write path (ingest) and a read path
(query), and the "create, update, delete" are of index points.

- **Create/update:** a run sees a new commit, lists documents with their git blob hashes, loads only changed ones,
  chunks them, embeds only chunks whose hash isn't already there, and upserts points by a UUIDv5 id. Writing the
  same chunk twice is one point.
- **Delete:** points of chunks or documents that are gone are deleted; for `personal`, by record key or purge.
- **Read:** `POST /query`, a POST because the body carries the question, options and, for `personal`, a scope.
- **Persisted state:** a state point per source records the commit only when a run finishes.

The design choice is idempotency everywhere: a rerun, a retried push or a duplicated collector call changes nothing.

Deeper: [data validation](/posts/projects/rag-platform/07-data-and-integration/#data-validation-and-quality).

</div>

<div class="iq-role" data-role="developer" markdown="1">

The write path in code, simplified from `indexer.py`'s docstring: commit check, document hash, chunk hash.

```python
# Point ids are UUIDv5 of what identifies the chunk, so a rerun upserts the same point.
point_id(space, source, doc_id, chunk_hash, occurrence)
```

A changed post re-embeds only new chunks; the rest keep their vectors. The `personal` push is the same idea keyed by
`record_key`, with upsert, delete and purge endpoints, each idempotent.

```bash
uv run --package rag-ingest pytest -q services/rag-ingest/tests/test_indexer.py
```

Gap: there's no run history beyond the pod's memory, logs and metrics, because the index is the only state.

</div>

</details>

<details class="project-iq" markdown="1" id="backend-and-api-design-q2">
<summary>How did you design the API, in terms of style, resources, versioning, pagination and errors?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Style: a small JSON-over-HTTP RPC API, not REST resources. `POST /query` takes `space`, `query`, `top_k`,
`retrieval`, `answer`, `sources`, `debug`, `no_cache`, and for `personal` a `scope`. Ingest has
`POST /v1/ops/reindex` (202, runs in the background), `GET /v1/ops/runs/latest` and the `personal` record endpoints.

Versioning: ingest paths are versioned (`/v1/`); the index carries versions in every point. Pagination: not needed
for queries (`top_k`); the console's documents endpoint will page.

Errors: stable codes and short messages that name the field and the rule, never the value, so no question text
reaches a log or a client error report. Unknown fields are refused, and for `personal` an unknown scope field is a
403, because it might be an attempt to widen the search.

The trade-off: a POST for a read isn't cacheable by HTTP, which is fine because the cache is semantic and lives in
Redis.

Deeper: [API architecture](/posts/projects/rag-platform/05-technical-architecture/#api-and-integration-architecture).

</div>

<div class="iq-role" data-role="developer" markdown="1">

Errors are built by one helper so every response has the same shape:

```python
def error(status: int, code: str, message: str, headers: dict[str, str] | None = None) -> JSONResponse:
    ...
raise Refused(s.OPS, "invalid",
    error(400, "invalid_request", "scope and entities belong to the personal space"))
```

`Refused` carries the space and an outcome label for the metrics, so a refusal is counted the same way it's
answered. Responses set `Cache-Control: no-store`.

```bash
uv run --package rag-api pytest -q services/rag-api/tests/test_ops.py
```

Gap: there's no published OpenAPI document; FastAPI generates one, but nobody consumes it yet.

</div>

</details>

<details class="project-iq" markdown="1" id="backend-and-api-design-q3">
<summary>How is the backend structured internally, and where does background work run?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Each service is one FastAPI app built by `create_app(services)`, with the dependencies (Qdrant clients, embedders,
reranker, answerer, cache, tracer, auth) assembled at startup from settings and passed in. That makes the app a
function of its dependencies, which is what lets the tests run with fakes.

Background work lives in `rag-ingest`: the six-hour run is a CronJob running the same code as the service's
"Re-index now" endpoint, which starts a run in a thread and answers 202; one run at a time, kept in the pod's memory.
`rag-api` does no background work at all, apart from reading the index version at most every 30 seconds for the
cache scope.

Trade-off: an in-process background run means a pod restart loses the run, which is acceptable because the next run
picks up from the last recorded commit.

Deeper: [implementation](/posts/projects/rag-platform/09-implementation/#api-and-ui-implementation).

</div>

<div class="iq-role" data-role="developer" markdown="1">

Inside `rag-ingest`, "Re-index now" is a small runner that refuses a second concurrent run:

```python
@app.post("/v1/ops/reindex", status_code=202)
def reindex(body: ReindexBody, authorization: str | None = Header(default=None)) -> Any:
    ...
```

The CronJob runs `rag-ingest index`, the same indexer, as a separate process. In `rag-api`, the index version is
cached for 30 seconds by a small class with a `get()`.

```bash
uv run --package rag-ingest pytest -q services/rag-ingest/tests/test_app.py
```

A second request while a run is going gets a 409 `run_in_progress`.

Gap: as I read the code, that guard is per pod, and the CronJob is a separate process, so an endpoint run and a
CronJob run could overlap; idempotent writes make that wasteful rather than wrong.

</div>

<div class="iq-role" data-role="devops" markdown="1">

Operationally, background work is the CronJob:

```yaml
schedule: "17 */6 * * *"
concurrencyPolicy: Forbid
startingDeadlineSeconds: 1800
jobTemplate:
  spec:
    backoffLimit: 1
    ttlSecondsAfterFinished: 86400
    activeDeadlineSeconds: 3600
```

```bash
kubectl --context k3d-ai -n rag get jobs --sort-by=.metadata.creationTimestamp
kubectl --context k3d-ai -n rag logs job/<latest-job>
```

It once carried `timeZone: Etc/UTC`, which the cluster refused ([L001](/posts/projects/rag-platform/lessons-learned/#lesson-l001)).
Gap: no alert on a failed run yet (task 100).

</div>

</details>

<details class="project-iq" markdown="1" id="backend-and-api-design-q4">
<summary>How do you validate input and keep operations safe to repeat?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Validation happens at three layers, and repeat safety is designed in rather than bolted on.

- **Shape:** Pydantic models with unknown fields forbidden; `personal` scope fields all required, owner lists
  capped at 64 identifiers.
- **Meaning:** `ops` refuses a scope; `personal` refuses any mode but `dense` and refuses `debug`; a scope for
  another user than the token's subject, or one that lists an owner as both readable and restricted, is refused.
- **Result:** after a `personal` search, every point is checked again against the same rule; a point that fails is
  dropped and counted.

Repeat safety: point ids derived from content (UUIDv5), commits recorded only after a finished run, idempotent push,
delete and purge, and a cache that never stores a response that fell back or failed.

Deeper: [input validation](/posts/projects/rag-platform/06-security-and-privacy/#input-validation-and-secure-coding).

</div>

<div class="iq-role" data-role="developer" markdown="1">

The scope parser is where I'd show validation in code:

```python
unknown = sorted(set(raw) - SCOPE_FIELDS)
if unknown:
    # Not ignored: a field we don't know may be an attempt to widen the search, or a newer contract.
    raise FilterRefused("the scope has a field this service does not know")
missing = sorted(SCOPE_FIELDS - set(raw))
if missing:
    raise IncompleteFilter(f"the scope lacks {', '.join(missing)}")
if raw["user_id"] != token_user_id:
    raise FilterRefused("the scope is for another user than the token's")
```

```bash
uv run --package rag-api pytest -q services/rag-api/tests/test_tenancy.py
```

Gap: the hub is trusted for membership and who is a child; a wrong scope from the hub is a wrong answer.

</div>

<div class="iq-role" data-role="sre" markdown="1">

As SRE, repeat safety is what lets me retry without thinking: a failed index run is simply redone by the next one,
a collector that resends keys changes nothing, and a 503 from `rag-ingest` means "keep the keys and send again".

What I watch: `rag_api_personal_passages_dropped_total` must stay 0; a non-zero value means the filter and the
re-check disagree, which is a bug to page on.

```text
increase(rag_api_personal_passages_dropped_total[1d]) > 0
```

Gap: that alert isn't written yet; `personal` is off, so it can't fire today.

</div>

</details>

## Database and Data Modeling
{: #database-and-data-modeling }

<details class="project-iq" markdown="1" id="database-and-data-modeling-q1">
<summary>Which data store did you choose, and why?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Qdrant for vectors and Redis for the cache, both already chosen for the platform (ADR 0011) and both rebuildable.

Qdrant because it gives me, in one store: named dense and sparse vectors on the same point, server-side fusion by
reciprocal rank, an `idf` modifier so BM25's IDF is counted at query time, payload indexes, and a tenant index
(`is_tenant`) with one HNSW graph per workspace for `personal`. It also has a dashboard, which will go behind
Keycloak.

Redis 8 because its Query Engine does vector search over hashes, so the cache's "similar question" lookup is one
`FT.SEARCH`, with TTLs and LRU eviction built in.

No relational database at all: ingestion state lives in the index itself as a state point per source.

Trade-off: pgvector would have meant one less store, but no native sparse vectors with server-side IDF and no
per-tenant graphs.

Deeper: [technology selection](/posts/projects/rag-platform/05-technical-architecture/#technology-and-framework-selection).

</div>

<div class="iq-role" data-role="developer" markdown="1">

In code the stores are behind small objects: `SpaceStore` (ingest) and `SpaceBackend` (query) per space, and
`AnswerCache` for Redis, which refuses any space but `ops`.

{% raw %}
```python
reply = self._redis.execute_command(
    "FT.SEARCH", self.index, f"(@scope:{{{scope}}})=>[KNN 1 @vector $vec AS distance]",
    "PARAMS", "2", "vec", _pack(vector),
    "RETURN", "2", "response", "distance",
    "SORTBY", "distance", "LIMIT", "0", "1", "DIALECT", "2",
)
```
{% endraw %}

```bash
RAG_TEST_REDIS_URL=redis://localhost:6379 uv run --package rag-api pytest -q services/rag-api/tests/test_cache.py
```

Gap: cache tests against a real Redis are opt-in, so CI only covers the logic with a fake.

</div>

<div class="iq-role" data-role="devops" markdown="1">

Both run in the `ai` cluster from pinned images (Qdrant 1.19.1 unprivileged, Redis 8.10.2), on static volumes,
with network policies admitting only the `rag` namespace and secrets from OpenBao.

```bash
kubectl --context k3d-ai -n qdrant get pvc,pods
kubectl --context k3d-ai -n redis-cache exec deploy/redis-cache -- redis-cli -a "$pw" INFO memory
```

Gap: neither is backed up (by design); a Qdrant restart during the workload move would cost a full re-index.

</div>

</details>

<details class="project-iq" markdown="1" id="database-and-data-modeling-q2">
<summary>How is the data modeled, and how did the access patterns shape the model?</summary>

<div class="iq-role" data-role="architect" markdown="1">

The access patterns are few and they shaped everything:

1. "Top 20 chunks for this question, dense and keyword, inside this filter" gave named vectors on one point and
   Qdrant-side fusion.
2. "Has this document changed?" gave `doc_hash` (the git blob id) on every point and a keyword index on `doc_id`.
3. "What did the last run index?" gave a state point with no vector, so a search can never return it.
4. For `personal`, "only this workspace, only what this user may read" gave `workspace_id` as a tenant index,
   `owner_user_id`, `visibility`, `visible_to` as keyword indexes, and HNSW `m: 0` with `payload_m: 16`, so there's
   a graph per workspace and none across them.

Point ids leave the position out (space, source, document, chunk hash, occurrence), so a paragraph added at the top
of a post re-embeds one chunk, not the whole post.

Deeper: [data model](/posts/projects/rag-platform/05-technical-architecture/#data-architecture-and-data-models).

</div>

<div class="iq-role" data-role="developer" markdown="1">

Payload fields come from one module, `schema.py`, shared by both services, so the writer and reader can't name a
field differently. A chunk's hash covers the chunker version, title, headings and text; what's embedded is title,
headings and text, which gives a chunk context without overlap.

```python
def chunk_hash(*parts: str) -> str:
    digest = hashlib.sha256(CHUNKER_VERSION.encode())
    for part in parts:
        digest.update(b"\x00")
        digest.update(part.encode())
    return digest.hexdigest()
```

Gap: no chunk overlap means an answer that spans two chunks needs both retrieved.

</div>

</details>

<details class="project-iq" markdown="1" id="database-and-data-modeling-q3">
<summary>How were schema changes and data migrations handled?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Schema changes are versions written into every point, and the indexer reacts to them:

| Change | Effect |
|---|---|
| Chunker version | Every chunk hash changes, so everything is re-embedded |
| Sparse version | Every sparse vector rewritten, dense vectors kept, zero embedding calls |
| Embedding model | Full re-embed |
| New vector slot | Added in place on start (Qdrant 1.19 `create_vector_name`) |

The migration I'd describe: dense-only to hybrid on a live collection. The service added the `sparse` slot on start;
the commit check saw a new sparse version in the state point; every document was loaded again, but each unchanged
chunk kept its dense vector. In a test run: 11,159 sparse vectors in 37 seconds, zero embeddings, 200 of 200 sampled
dense vectors unchanged.

Deeper: [migrations](/posts/projects/rag-platform/07-data-and-integration/#database-schema-and-migrations).

</div>

<div class="iq-role" data-role="developer" markdown="1">

In code the migration is just the commit check including the versions:

```python
# The sparse version is part of the commit check and of every point: when it changes, every document is
# loaded again and every chunk gets a new sparse vector, while its dense vector stays.
SPARSE_VERSION = "bm25-1"
```

`test_sparse.py` covers a first-version collection getting its slot and vectors without an embedding call.

```bash
uv run --package rag-ingest pytest -q services/rag-ingest/tests/test_sparse.py
```

Gap: a new embedding model has no such shortcut; it needs a full run and a golden-set check first.

</div>

<div class="iq-role" data-role="devops" markdown="1">

Rolling out a schema change is a deploy plus a run: Argo CD syncs the new image, the service adds any new vector
slot on start, and the next six-hourly run (or a Re-index now) writes the data.

```bash
kubectl --context k3d-ai -n rag rollout status deploy/rag-ingest
kubectl --context k3d-ai -n rag create job --from=cronjob/rag-ingest-index migrate-now
```

Gap: until the run finishes, queries fall back to dense if the sparse vectors aren't there yet, which is counted
but not alerted.

</div>

</details>

<details class="project-iq" markdown="1" id="database-and-data-modeling-q4">
<summary>How do you handle data retention, backup and restore?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Retention follows the sources: `ops` points live as long as their document, cache entries 24 hours (and at once
unreachable after a re-index), `personal` points until the hub deletes or purges them.

Backup: none for Qdrant or Redis, by decision (ADR 0011), because both are rebuildable: the blog's full index took
694 seconds, and `personal` can be replayed from the hub's backed-up database through its outbox. What's backed up is
what can't be rebuilt: Git, OpenBao.

Restore drill: wipe, re-index, run the golden set. I'd be honest that it hasn't been timed since hybrid.

> **TODO:** A timed rebuild-and-score drill since hybrid.
{: .prompt-warning }

Deeper: [backup strategy](/posts/projects/rag-platform/07-data-and-integration/#backup-and-restore-strategy).

</div>

<div class="iq-role" data-role="devops" markdown="1">

The "restore" runbook is short:

```bash
kubectl --context k3d-ai -n rag create job --from=cronjob/rag-ingest-index rebuild
kubectl --context k3d-ai -n rag logs -f job/rebuild
host/rag/smoke.sh
```

Volumes are static PVs on the homelab PC; Velero covers the cluster's objects but the engine doesn't depend on it.

Gap: the first run after an empty Qdrant waits for the embedding model to wake, about a minute.

</div>

<div class="iq-role" data-role="sre" markdown="1">

As SRE: RPO for `ops` is "the sources", effectively zero; RTO is a full re-index, about 12 minutes for the blog on
the first dense run, plus model warm-up. The cache has no RPO: an empty cache is a correct cache.

What I'd monitor: time since each source's last finished run, so I know the index isn't silently behind.

Gap: that staleness alert is task 100, not built.

</div>

</details>

## Frontend, Backend and Database Communication
{: #frontend-backend-and-database-communication }

<details class="project-iq" markdown="1" id="frontend-backend-and-database-communication-q1">
<summary>How does the frontend connect to the backend?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Clients connect server to server, never from a browser with a token. The portal chat (planned) calls `rag-api`
from Backstage's backend; the agents call `mcp-rag`, which calls `rag-api`; the console will use its own
backend-for-frontend. Each caller presents a Keycloak client-credentials token: audience `rag-api`, role
`rag-ops-query`, five minutes long.

Transport is HTTPS through Traefik to `rag-api.ai.home.cloudutsuk.com`, tailnet only, with a cert-manager
certificate. Responses carry `Cache-Control: no-store`.

For the `personal` space it's the same pattern with one addition: the hub API sends its own service token, the
user's access token in `X-User-Token`, and the scope it computed.

Why no browser tokens: the console will hold the re-index role; a token in a browser is one XSS away from anyone.

Deeper: [identity](/posts/projects/rag-platform/05-technical-architecture/#identity-and-access-architecture).

</div>

<div class="iq-role" data-role="developer" markdown="1">

A caller in code is three steps: get a token, call, read `passages` and `answer`.

```bash
token=$(curl -s https://auth.cloudutsuk.com/realms/homelab/protocol/openid-connect/token \
  -d grant_type=client_credentials -d client_id=<caller> -d client_secret="$secret" | jq -r .access_token)
curl -s https://rag-api.ai.home.cloudutsuk.com/query -H "Authorization: Bearer $token" \
  -H 'Content-Type: application/json' -d '{"space": "ops", "query": "How do idle models scale to zero?"}'
```

On the server, the token is checked by `ServiceAuth` per space: RS256 by JWKS, `aud`, `exp`, `iat`, `iss`, `sub`, and
the role in realm or client roles.

Gap: the JWKS fetch has no documented cache policy that I've checked under key rotation.

</div>

<div class="iq-role" data-role="devops" markdown="1">

From DevOps, the connection is an Ingress with a certificate and a network policy that admits Traefik and the
monitoring pack only. Callers' client secrets are generated once into OpenBao and copied to each consumer's own path
with a helper script.

```bash
kubectl --context k3d-ai -n rag get ingress rag-api -o wide
kubectl --context k3d-ai -n rag get networkpolicy
host/rag/smoke.sh
```

Gap: callers inside the cluster still go out through the Ingress; there's no in-cluster Service path for them yet.

</div>

</details>

<details class="project-iq" markdown="1" id="frontend-backend-and-database-communication-q2">
<summary>Trace a single user request from the browser to the data store and back.</summary>

<div class="iq-role" data-role="architect" markdown="1">

A default `ops` query with an answer, on a cache miss:

| Hop | What happens | Typical cost |
|---|---|---|
| Caller to `rag-api` | HTTPS, token checked by JWKS | ms |
| `rag-api` to Redis | Exact lookup by hash of scope and normalised question: miss | ms |
| `rag-api` to LiteLLM to embeddings | Question embedded (cold: about a minute) | tens of ms warm |
| `rag-api` to Redis | Similar lookup, cosine 0.92 in the same scope: miss | ms |
| `rag-api` to Qdrant | 20 dense plus 20 BM25 candidates, fused by RRF | ms |
| `rag-api` to LiteLLM to reranker | 20 candidates scored, top 5 kept (cold: 73 s, falls back after 10 s) | about 0.1 s warm |
| `rag-api` to LiteLLM to chat | Answer with `[n]` citations | seconds |
| `rag-api` to Redis | Response stored with its vector, 24 h | ms |

Measured end to end without the answer: warm p95 0.17 s. On a cache hit, it stops at the second row (exact) or the
fourth (similar).

Deeper: [user flow](/posts/projects/rag-platform/04-user-experience-and-design/#user-flows).

</div>

<div class="iq-role" data-role="developer" markdown="1">

In `run_ops` the order is visible in a dozen lines:

```python
with timed("cache_exact"):
    hit = cached(lambda: cache.exact(scope, body.query), "exact")
if hit is not None:
    return {**hit, "cache": "hit"}
with timed("embed"):
    vector = embed(services.ops, body)
with timed("cache_similar"):
    hit = cached(lambda: cache.similar(scope, vector), "similar")
...
found = find(services.ops, body, vector, ops_filter(body.sources), retrieval, stages)
```

`"debug": true` returns each of those stages' milliseconds.

Gap: the debug output is built but not deployed until the app move.

</div>

<div class="iq-role" data-role="sre" markdown="1">

To trace one request as SRE: the `ops` spans in Phoenix (`rag.query`, `rag.embed`, `rag.retrieve`, `rag.rerank`,
`rag.generate`) once deployed, the log line per query (client, mode, passages, cache result), and the metrics.

```bash
kubectl --context k3d-ai -n rag logs deploy/rag-api --since=10m | grep 'query space=ops'
```

Gap: there's no request id in the log line to join it with a span; the trace id isn't logged.

</div>

</details>

<details class="project-iq" markdown="1" id="frontend-backend-and-database-communication-q3">
<summary>How does the backend connect to the data store, and how are connections, timeouts and concurrency handled?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Each store gets one client per space, created at startup, with explicit timeouts and no call at startup (the pod
must start while Qdrant is down).

- **Qdrant:** `QdrantClient(url, api_key, timeout=30, check_compatibility=False)`; one per space, so no function
  can reach two.
- **Redis:** one client for the `ops` cache; any error is a miss, never a failed query.
- **Gateway:** httpx with per-call limits: 10 s for the reranker, 120 s for the chat model.

Concurrency: handlers are sync functions on uvicorn's thread pool, so each request holds a thread while it waits on
I/O; clients are thread-safe and shared. At one replica and today's load that's plenty.

The trade-off: async would use fewer threads under load, but qdrant-client's sync API and simple code won at this
size.

Deeper: [resilience](/posts/projects/rag-platform/05-technical-architecture/#resilience-and-disaster-recovery).

</div>

<div class="iq-role" data-role="developer" markdown="1">

The client factory explains its own choice:

```python
def qdrant_client(url: str, api_key: str) -> QdrantClient:
    # No version check at start: it is a call to the server, and the pod must start while Qdrant is down.
    return QdrantClient(url=url, api_key=api_key, timeout=30, check_compatibility=False)
```

Redis errors are swallowed into a metric:

```python
except Exception as exc:
    log.warning("the answer cache could not store: %s", type(exc).__name__)
    CACHE.labels("store_error").inc()
```

Gap: no connection-pool sizing has been tuned; defaults everywhere.

</div>

<div class="iq-role" data-role="sre" markdown="1">

SRE view: every dependency has a timeout shorter than the caller's patience, except the cold reranker, whose
10 s is shorter than its start but long for a user. Signals: `rag_api_cache_total{result="error"}` for Redis,
`rag_api_retrieval_total{fallback}` for Qdrant and the reranker, 503 counts for Qdrant down.

```text
sum by (result) (rate(rag_api_cache_total[15m]))
```

Gap: no circuit breaker: every query during a reranker outage pays the timeout ([L006](/posts/projects/rag-platform/lessons-learned/#lesson-l006)).

</div>

</details>

<details class="project-iq" markdown="1" id="frontend-backend-and-database-communication-q4">
<summary>Where do you cache, and how do you keep cached data correct?</summary>

<div class="iq-role" data-role="architect" markdown="1">

One cache: whole `ops` responses in Redis, 24 hours, under a scope. Keeping it correct is the scope's job.

The scope is a hash of everything that changes a response besides the question's wording: the index version (every
source's state point: commit, models, versions, when the run finished), the embedding model and query instruction,
the mode and reranker, `top_k`, `sources`, whether an answer was asked for, the chat model. A new index run is a new
scope, so no stale answer is found again; old entries just expire.

Lookups: exact first (a hash of the normalised question, no embedding call), then similar (cosine at least 0.92 with
the embedding the search needed anyway). Not stored: fallbacks, failures, empty results. Never cached: `personal`.

The trade-off is the threshold: paraphrases scored 0.94 to 0.96, the closest different questions 0.88. 0.92 sits
between with a thin margin.

Deeper: [metrics](/posts/projects/rag-platform/10-quality-assurance/#metrics-before-and-after).

</div>

<div class="iq-role" data-role="developer" markdown="1">

Normalisation decides what "the same question" means:

```python
def normalise(question: str) -> str:
    folded = _SPACES.sub(" ", unicodedata.normalize("NFKC", question).casefold()).strip()
    return _TRAILING.sub("", folded)
```

Redis stores the scope, the vector and the response, never the question's text. The class refuses any space but
`ops`.

```bash
uv run --package rag-api pytest -q services/rag-api/tests/test_cache.py
```

Gap: two questions on the same topic that differ in one detail could share an answer above 0.92.

</div>

<div class="iq-role" data-role="sre" markdown="1">

What I'd watch: hit rate (exact and similar), store errors, Redis memory against its 1 GB cap with LRU eviction.
If a wrong cached answer were reported, the fixes are fast: raise `RAG_OPS_CACHE_SIMILARITY`, or a re-index changes
the scope; a caller can pass `"no_cache": true` while investigating.

```bash
kubectl --context k3d-ai -n redis-cache exec deploy/redis-cache -- redis-cli -a "$pw" INFO keyspace
```

Gap: hit rate on real traffic is unknown; only tests and a handful of live checks exist.

</div>

</details>

<details class="project-iq" markdown="1" id="frontend-backend-and-database-communication-q5">
<summary>Where did you use synchronous and where asynchronous communication, and why?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Synchronous for everything a user waits on: the query path is one request with sequential calls, because each
stage needs the previous one's output.

Asynchronous where nobody waits: the six-hour index run, "Re-index now" (202, then a background run), and the
`personal` collector's outbox, which pushes changed keys after each committed page and retries on 503.

Two places I chose sync on purpose where async was possible: the reranker call (a fallback beats a queue for a stage
that's optional) and answer generation (one short answer; streaming is a later improvement).

What I'd avoid: a message broker. There's one producer and one consumer per flow, and idempotent HTTP calls give me
at-least-once without another system to run.

Deeper: [event contracts](/posts/projects/rag-platform/07-data-and-integration/#event-and-messaging-contracts).

</div>

<div class="iq-role" data-role="developer" markdown="1">

In code, the async edges are the 202 endpoint and the push API's idempotency; the sync path is plain function
calls. Handlers are `def`, not `async def`, so blocking clients don't stall the event loop.

```python
@app.post("/v1/personal/records")
def upsert(body: UpsertBody, authorization: str | None = Header(default=None)) -> Any:
    ...
```

Gap: no streaming of the answer.

</div>

</details>

## Integrations and Background Processing
{: #integrations-and-background-processing }

<details class="project-iq" markdown="1" id="integrations-and-background-processing-q1">
<summary>Which external systems does the application integrate with, and how?</summary>

<div class="iq-role" data-role="architect" markdown="1">

| System | How | Auth |
|---|---|---|
| GitHub | REST API: one call for the commit, one for the tree, one per changed post | Public repository |
| LiteLLM (to vLLM on the Spark) | OpenAI-compatible `/v1/embeddings`, `/v1/rerank`, `/v1/chat/completions` | A virtual key per service, limited to its models |
| Qdrant, Redis | Their APIs inside the cluster | API key, password from OpenBao |
| Keycloak | JWKS for token checks | Public keys |
| Phoenix | OTLP/HTTP spans through the cluster's collector (`ops` only) | In-cluster |
| The Personal Assistant | It calls us: push API and queries | Hub-realm tokens |

Everything goes through one gateway for models, which is what makes "local models only" enforceable: the keys can't
name a model that isn't served at home.

Deeper: [integrations](/posts/projects/rag-platform/07-data-and-integration/#external-systems-and-third-party-integrations).

</div>

<div class="iq-role" data-role="developer" markdown="1">

The reranker client is the smallest integration and shows the pattern: one HTTP call, strict checks on the
answer, and a typed error the caller can fall back on.

```python
try:
    with _timed(stages, "rerank"):
        scores = reranker.scores(question, [rerank_text(point.payload or {}) for point in points])
except Exception as exc:  # whatever the reranker raises, the fused order still answers the question
    reason = str(exc) if isinstance(exc, RerankError) else type(exc).__name__
    log.warning("rerank failed, keeping the fused order: %s", reason)
    return Found(points[:top_k], HYBRID, fallback="fused")
```

Gap: the git source reads a public repository; private ones (the platform's ADRs and runbooks) need a read path.

</div>

</details>

<details class="project-iq" markdown="1" id="integrations-and-background-processing-q2">
<summary>How do you handle rate limits, retries and partial failures from external APIs?</summary>

<div class="iq-role" data-role="architect" markdown="1">

The rule: an optional stage never fails a query, and a run never half-records.

- **Reranker:** a timeout, error or wrong number of scores keeps the fused order, counted.
- **Hybrid:** a search Qdrant refuses is done again dense, counted.
- **Chat model:** passages still return with `answer_error`.
- **Redis:** a miss.
- **Embedding model down:** the query can't proceed, so it's a 503; for ingest, the run fails and the next one
  retries from the last recorded commit.
- **GitHub rate limits:** a run asks for the commit first, and at an unchanged commit makes no more calls.

What I don't have: retries with backoff inside a query (a retry would double the latency of a stage that's already
optional) or a circuit breaker for a cold reranker, which is why a cold one costs 10 s per query.

Deeper: [resilience](/posts/projects/rag-platform/05-technical-architecture/#resilience-and-disaster-recovery), [L006](/posts/projects/rag-platform/lessons-learned/#lesson-l006).

</div>

<div class="iq-role" data-role="developer" markdown="1">

Partial failure in the result is explicit: `Found(points, retrieval, fallback)`. The caller learns what ran from
`retrieval`, and the metric from `fallback`.

```python
except Exception as exc:  # no sparse vector in the collection yet; Qdrant down fails dense too
    log.warning("hybrid search failed in %s, searching dense: %s", backend.space, type(exc).__name__)
    points, fallback = _dense(backend, vector, filter_, top_k), True
```

Gap: the rerank fallback isn't reported in the response, only in the log and metric.

</div>

<div class="iq-role" data-role="sre" markdown="1">

As SRE I'd alert on rates, not single failures: a sustained share of `fused` fallbacks means the reranker is down
or always cold; any `dense` fallback after a migration means sparse vectors are missing.

```text
sum(rate(rag_api_retrieval_total{fallback="fused"}[30m]))
  / sum(rate(rag_api_retrieval_total{retrieval=~"hybrid.*"}[30m])) > 0.2
```

Gap: neither alert exists; only the platform's generic pod alerts do.

</div>

</details>

<details class="project-iq" markdown="1" id="integrations-and-background-processing-q3">
<summary>How are scheduled and background jobs designed and coordinated?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Scheduled work is one CronJob: every six hours at minute 17, one run at a time (`Forbid`), skipped if more than 30
minutes late, one retry, an hour's deadline. A run is safe to kill: the commit is recorded only when it finishes, so
the next one redoes what's left.

On-demand work is "Re-index now": an authenticated endpoint (role `rag-reindex`), 202 and a background run, 409 if
one is already going. ADR 0144 chose an endpoint over creating a Job from the CronJob because the console (and the
portal before it) would otherwise need rights on the `ai` cluster's Kubernetes API.

Planned: a nightly eval job (golden set against the live index, faithfulness judged by the local chat model, scores
to Mimir) and its alerts.

Deeper: [roadmap phase 8](/posts/projects/rag-platform/03-product-planning/#phase-8-steps).

</div>

<div class="iq-role" data-role="developer" markdown="1">

In code the run is the same whether the CronJob or the endpoint starts it: `rag-ingest index` calls
`run_sources(indexer, sources, force=...)`, and the endpoint calls the same through a runner that holds one run.

```bash
uv run --package rag-ingest rag-ingest index      # what the CronJob runs, with its settings
```

Gap: run history is only in logs and metrics.

</div>

<div class="iq-role" data-role="devops" markdown="1">

DevOps view:

```bash
kubectl --context k3d-ai -n rag get cronjob rag-ingest-index -o jsonpath='{.spec.schedule}'
kubectl --context k3d-ai -n rag get jobs
kubectl --context k3d-ai -n rag create job --from=cronjob/rag-ingest-index manual-$(date +%s)
```

The CronJob has no `timeZone`: the cluster refused `Etc/UTC`, and the nodes run in UTC anyway
([L001](/posts/projects/rag-platform/lessons-learned/#lesson-l001)).

Gap: a failed run isn't alerted yet.

</div>

</details>

## Security and Identity
{: #security-and-identity }

<details class="project-iq" markdown="1" id="security-and-identity-q1">
<summary>How do users authenticate, and how is authorization enforced?</summary>

<div class="iq-role" data-role="architect" markdown="1">

There are no end users at the engine, only services, so authentication is Keycloak client credentials, and
authorization is audience plus role plus space.

| Space | Realm | Audience | Role | Also |
|---|---|---|---|---|
| `ops` query | platform | `rag-api` | `rag-ops-query` | |
| `ops` re-index | platform | `rag-ingest` | `rag-reindex` | |
| `personal` write | hub | `rag-ingest` | `rag-personal-write` | client named in settings |
| `personal` query | hub | `rag-api` | `rag-personal-query` | client named, plus the user's token and scope |

The realm is the wall: a platform token is signed by a key the `personal` side doesn't know, whatever its roles. For
`personal`, the user is the verified token's `sub`, never a field of the request, and the filter is built by the
server from that and the hub's scope.

Deeper: [authentication](/posts/projects/rag-platform/06-security-and-privacy/#authentication-and-authorization).

</div>

<div class="iq-role" data-role="developer" markdown="1">

`ServiceAuth` is configured per space with an issuer, JWKS URL, audience and role, plus optional allowed client
ids (`azp`). Checks: RS256 only, `aud`, `exp`, `iat`, `iss`, `sub`, and the role in `realm_access.roles` or
`resource_access.<service>.roles`.

```python
client = service(services.ops_auth, s.OPS, authorization)
```

For `personal`, the user token is verified separately: hub issuer, the hub API's audience, an access token whose
`sub` is a user, not a service account.

```bash
uv run --package rag-api pytest -q services/rag-api -k auth
```

Gap: `auth.py` is duplicated in both services, kept equal by a test.

</div>

<div class="iq-role" data-role="devops" markdown="1">

The callers are made by `configure-realm.sh`: service account only, no redirect URI, 5-minute tokens, one audience
mapper, `fullScopeAllowed` off, one client role. Secrets generated once into OpenBao and set on the client; a
drifted client is put back on the next run.

```bash
host/rag/configure-realm.sh
host/rag/smoke.sh       # 200 with the right token, 401 wrong audience, 401 none
```

Gap: Keycloak configuration is a script, not yet Terraform like the platform plans for the realm.

</div>

</details>

<details class="project-iq" markdown="1" id="security-and-identity-q2">
<summary>How are secrets and credentials managed?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Only in OpenBao, reaching pods through External Secrets as files. Nothing in Git, nothing in images.

| Secret | Path | Made by |
|---|---|---|
| Qdrant API key | the `ai` cluster's KV | At Qdrant's deploy |
| Redis password | the `ai` cluster's KV | At Redis's deploy |
| Gateway keys (one per service) | the `ai` cluster's KV | `configure.sh` |
| Callers' client secrets | Keycloak's KV | `configure-realm.sh` |

The lesson that shaped the gateway keys: a LiteLLM key is shown once, so a script that creates one and then fails to
store it leaves an orphan. `configure.sh` reads OpenBao first, stops on anything unexpected (an expired admin token
included), never prints a key, and has `--rotate` and `--models`.

Deeper: [secrets](/posts/projects/rag-platform/06-security-and-privacy/#secrets-and-key-management), [L002](/posts/projects/rag-platform/lessons-learned/#lesson-l002).

</div>

<div class="iq-role" data-role="developer" markdown="1">

In code, every secret has a `_FILE` variant read at startup (`RAG_OPS_QDRANT_API_KEY_FILE`,
`RAG_OPS_LITELLM_API_KEY_FILE`, the Redis password), so secrets never sit in environment variables visible in
`kubectl describe`. Errors from the gateway are logged by type or status only, so a key in an error message can't
leak.

Gap: the two services read secrets the same way through duplicated settings code.

</div>

<div class="iq-role" data-role="devops" markdown="1">

```bash
kubectl --context k3d-ai -n rag get externalsecret,secret
host/rag/configure.sh --check          # each stored key lists only its own models
host/rag/configure.sh --rotate         # new keys, pods pick them up at the next refresh
```

The `--models` path widened the `rag-api` key to the reranker in place, so neither a new Secret nor a restart was
needed.

Gap: the project's own OpenBao objects (`rag-platform-*`) don't exist yet; values are hand-stored under the cluster's
path.

</div>

</details>

<details class="project-iq" markdown="1" id="security-and-identity-q3">
<summary>How is sensitive data protected, and which compliance constraints applied?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Two classes of data with opposite rules.

- `ops`: public or internal documents. Cached, traced (passage text in spans, cut at 4,000 characters), debuggable.
- `personal`: a family's records, classed per record (identity, financial, health, content, public, else masked).
  Local models only; gateway keys with message logging off; no answer written by a model (passages only, so the
  hub's assistant can mask); no cache, no sparse vectors, no spans, no debug output; no body, question or record key
  in any log. Deletes and purges are idempotent API calls.

No formal compliance regime applies to a homelab, but I designed `personal` as if one did: minimisation, local
processing, deletion on request, proof by tests that read logs, Redis and the span exporter.

> **TODO:** Which data-protection regime the Personal Assistant aims to respect.
{: .prompt-warning }

Deeper: [privacy](/posts/projects/rag-platform/06-security-and-privacy/#privacy-and-data-protection-requirements).

</div>

<div class="iq-role" data-role="devops" markdown="1">

Operationally, protection is mostly absence: the `personal` settings aren't set in the deployment, so the pod has
no address, key or client for a second Qdrant, and a `personal` query answers 503 `personal_space_disabled`. When it
goes live, its Qdrant gets its own volume, key and network policy, and nothing in the `wardens` cluster gets a path.

```bash
kubectl --context k3d-ai -n rag get deploy rag-api -o yaml | grep RAG_PERSONAL || echo "personal is off"
```

Gap: disk encryption on the homelab PC's volumes isn't confirmed.

</div>

</details>

<details class="project-iq" markdown="1" id="security-and-identity-q4">
<summary>Which threats did you design against?</summary>

<div class="iq-role" data-role="architect" markdown="1">

The threat model is mostly about one boundary.

| Threat | Control |
|---|---|
| An agent reads personal data | No grant names `personal`; no network path; platform tokens are nobody there |
| A request widens its filter | The filter is built by the server; unknown scope fields refused |
| A user reads another family's data | Token `sub` plus the hub's scope, checked in the search and again per result |
| Telemetry leaks personal text | No logs, spans, cache or debug output for `personal`, proven by tests |
| Word statistics cross workspaces | No sparse vectors in `personal` ([L004](/posts/projects/rag-platform/lessons-learned/#lesson-l004)) |
| Prompt injection in passages | The prompt says passages are not instructions; agents treat results as untrusted |
| A stolen hub service credential | Also needs a live user token, and reaches only that user's reach |

The trade-off I'd own: `rag-api` trusts the hub for membership and for who is a child. A wrong scope is a wrong
answer; the user's token limits it to that user.

Deeper: [threat model](/posts/projects/rag-platform/06-security-and-privacy/#threat-modeling).

</div>

<div class="iq-role" data-role="developer" markdown="1">

The filter in code mirrors the hub's own rule:

```text
workspace_id = scope.workspace_id
AND ( owner_user_id IN {sub} ∪ full_access_owner_ids
   OR ( visibility = workspace AND owner_user_id NOT IN restricted_owner_ids )
   OR ( visibility = members AND sub IN visible_to AND owner_user_id NOT IN restricted_owner_ids ) )
```

`may_read(payload, scope)` applies it again in Python after the search, and drops and counts a point that fails.

```bash
uv run --package rag-api pytest -q services/rag-api/tests/test_tenancy.py services/rag-api/tests/test_tracing.py
```

Gap: prompt injection is only mitigated by the prompt, not detected.

</div>

<div class="iq-role" data-role="devops" markdown="1">

DevOps controls: network policies per store, endpoints tailnet only, images non-root with read-only roots and
pinned digests, secrets from OpenBao, and a planned oauth2-proxy with Keycloak in front of the Qdrant dashboard,
admins only, adding the API key itself so nobody handles it.

```bash
kubectl --context k3d-ai -n qdrant get networkpolicy -o yaml
```

Gap: the Qdrant dashboard is reachable today with the API key; task 110 closes that.

</div>

</details>

## Performance and Scalability
{: #performance-and-scalability }

<details class="project-iq" markdown="1" id="performance-and-scalability-q1">
<summary>What load does the system handle, where are the bottlenecks, and how does it scale?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Load today is one person's questions plus a six-hourly index run, so I'd be honest: the system hasn't been load
tested. What I know is where time goes.

| Stage | Warm | Cold |
|---|---|---|
| Engine work (auth, cache, Qdrant) | milliseconds | same |
| Embedding the question | tens of ms | about a minute from zero |
| Reranking 20 candidates | about 0.1 s (p95 0.17 s vs 0.07 s without) | 73 s first start; the query falls back after 10 s |
| Answer from the chat model | seconds | minutes from zero |

So the bottleneck is the models on the DGX Spark, and especially their cold starts. Scaling: `rag-api` is stateless
and would scale out first; Qdrant has room on a 20 GiB volume; the models scale 0 to 1, and more replicas compete for
the same unified memory.

> **TODO:** A load test once a consumer exists.
{: .prompt-warning }

Deeper: [scalability](/posts/projects/rag-platform/05-technical-architecture/#scalability-and-performance-strategy).

</div>

<div class="iq-role" data-role="sre" markdown="1">

SRE view: the saturation points are the Spark's memory (the model arbiter admits a model only above a free-memory
floor) and `rag-api`'s single pod with a 1-CPU limit and sync handlers on a thread pool.

```bash
kubectl --context k3d-ai -n rag top pod
kubectl --context k3d-gpu -n models get pods -w        # watch a model scale from zero
```

```text
histogram_quantile(0.95, sum by (le) (rate(rag_api_query_seconds_bucket[5m])))
```

Gap: no HPA, PDB or second replica, and cold starts aren't separated from warm latency in the metric.

</div>

</details>

<details class="project-iq" markdown="1" id="performance-and-scalability-q2">
<summary>How would the design change at ten times the users or data?</summary>

<div class="iq-role" data-role="architect" markdown="1">

At ten times the data (say platform docs, RCAs and more blog, 100,000 chunks) Qdrant is fine: it's built for
millions of points; I'd check memory and maybe move vectors to disk with quantization. The first full index would take
about ten times longer, but incremental runs wouldn't care.

At ten times the users, three changes:

1. `rag-api` to two or more replicas with a PDB; it's stateless already.
2. Models kept warm during working hours (a longer KEDA cooldown or a minimum of one) rather than paying cold starts.
3. A fail-fast for a cold reranker instead of a 10 s wait.

The cache gets more valuable with more users asking similar things. What wouldn't change: the two-space design, the
scope-based cache invalidation and the index-as-state.

Deeper: [capacity](/posts/projects/rag-platform/11-infrastructure-and-environments/#capacity-and-quota-planning).

</div>

<div class="iq-role" data-role="devops" markdown="1">

DevOps changes for 10x: `replicas: 2`, a PodDisruptionBudget, an HPA on CPU for `rag-api`, the KEDA `ScaledObject`
of the reranker with a longer cooldown or `minReplicaCount: 1` in hours, and Qdrant's memory limit raised from 2 GiB.

```bash
kubectl --context k3d-ai -n rag scale deploy/rag-api --replicas=2
kubectl --context k3d-gpu -n models get scaledobject vllm-rerank -o yaml
```

Gap: the ingest service must stay at one replica, since a run lives in the pod's memory.

</div>

<div class="iq-role" data-role="sre" markdown="1">

SRE for 10x: define the SLO first (latency and success, fallbacks counted as success), then size to it. Watch
GPU memory on the Spark with every model loaded, and Redis's 1 GB cap with LRU eviction.

```text
sum(rate(rag_api_queries_total{space="ops"}[5m]))
```

Gap: no capacity model for the Spark when chat, embeddings, reranker and image models are wanted at once.

</div>

</details>

<details class="project-iq" markdown="1" id="performance-and-scalability-q3">
<summary>How did you measure and improve performance?</summary>

<div class="iq-role" data-role="architect" markdown="1">

I measure quality and speed the same way: a fixed set, a dated run, numbers in the pull request.

- **Quality:** recall@5 and MRR@10 on the golden set. Dense to hybrid to hybrid with a reranker moved MRR@10 from
  0.768 to 0.896 to 0.982 offline; live, 0.848 to 0.933.
- **Speed:** 40 warm queries per mode against a gate: p95 0.07 s hybrid, 0.17 s with the reranker.
- **Ingest:** 694 s for the first full index; 37 s to add sparse vectors in place with zero re-embedding.

The biggest performance improvement wasn't a speed-up, it was avoided work: incremental runs that embed only new
chunks, an index migration without re-embedding, and a cache whose exact hit skips the embedding call.

Deeper: [metrics](/posts/projects/rag-platform/10-quality-assurance/#metrics-before-and-after).

</div>

<div class="iq-role" data-role="developer" markdown="1">

The golden runs are a pytest function with variables pointing at a gateway or local weights:

```bash
export RAG_GOLDEN_BLOG_PATH=<blog checkout>
export RAG_LITELLM_URL=https://llm.ai.home.cloudutsuk.com
export RAG_GOLDEN_LITELLM_API_KEY=<key>
export RAG_GOLDEN_RERANK_MODEL=qwen3-reranker-0.6b         # also score hybrid_rerank
export RAG_GOLDEN_REPORT=services/rag-api/tests/golden/baseline.yaml
uv run --package rag-api pytest -q -s services/rag-api/tests/test_golden_blog.py
```

`evaluate()` scores every tag and writes the report: date, blog commit, chunk count, models, per-mode and per-tag
scores, missed questions. `"debug": true` gives per-stage milliseconds for a single query.

Gap: embedding the whole blog takes a few minutes per run, plus the model's start from zero, so it isn't in CI.

</div>

<div class="iq-role" data-role="sre" markdown="1">

SRE view: the latency number that matters is p95 warm without an answer, from `rag_api_query_seconds`, plus the
cold-start numbers measured by hand (73 s for the reranker from zero). I'd add a synthetic probe that asks one fixed
question every few minutes, which would also keep models warm while it runs.

Gap: no synthetic probe yet.

</div>

</details>

## Reliability and Resilience
{: #reliability-and-resilience }

<details class="project-iq" markdown="1" id="reliability-and-resilience-q1">
<summary>What are the failure modes, and how does the system degrade when a part fails?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Each dependency has a defined degraded mode, and only two failures stop a query.

| Fails | Result |
|---|---|
| Redis | A miss; query answered |
| Reranker | Fused order (after up to 10 s); counted |
| Sparse side or hybrid | Dense; counted |
| Chat model | Passages, `answer_error` |
| Embedding model | 503 (can't search without the question's vector) |
| Qdrant | 503 `store_unavailable` |
| Keycloak | 401 for new tokens |
| An index run | Next run redoes it; nothing half-recorded |

The design rule: optional stages degrade, required ones fail fast with a clear code. The one place it's weak is the
cold reranker, which degrades slowly and reports it wrongly.

Deeper: [resilience](/posts/projects/rag-platform/05-technical-architecture/#resilience-and-disaster-recovery).

</div>

<div class="iq-role" data-role="sre" markdown="1">

SRE runbook for the two hard failures:

```bash
kubectl --context k3d-ai -n qdrant get pods && kubectl --context k3d-ai -n qdrant logs deploy/qdrant --tail=50
kubectl --context k3d-gpu -n models get pods | grep -i embed
```

And for soft ones, the fallback counters:

```text
sum by (retrieval, fallback) (increase(rag_api_retrieval_total[1h]))
```

Gap: probes don't check dependencies, so Kubernetes reports `rag-api` healthy while Qdrant is down; that's on
purpose, but it means alerts must come from the query metrics.

</div>

</details>

<details class="project-iq" markdown="1" id="reliability-and-resilience-q2">
<summary>What are the availability and recovery targets, and how are backup and disaster recovery handled?</summary>

<div class="iq-role" data-role="architect" markdown="1">

No availability target is agreed yet; I'd propose 99% of `ops` queries answered (fallbacks count) under 2 s over
28 days once a consumer depends on it.

Recovery is rebuild, not restore. Qdrant and Redis aren't backed up (ADR 0011): `ops` is rebuilt from its sources
(the first full run took 694 s), Redis starts empty, and `personal` is replayed from the hub's backed-up database. RPO
is effectively zero for `ops`; RTO is a re-index plus model warm-up.

What's backed up is what can't be rebuilt: Git (code, config, golden set) and OpenBao (secrets).

> **TODO:** Agree the SLO, and time a rebuild-and-score drill since hybrid.
{: .prompt-warning }

Deeper: [backup and restore](/posts/projects/rag-platform/07-data-and-integration/#backup-and-restore-strategy).

</div>

<div class="iq-role" data-role="devops" markdown="1">

DevOps for DR: everything that defines the engine is in Git (apps, settings, sources file) and OpenBao, so a new
`ai` cluster plus an Argo CD sync plus a run rebuilds it.

```bash
argocd app sync rag-api rag-ingest
kubectl --context k3d-ai -n rag create job --from=cronjob/rag-ingest-index rebuild
host/rag/smoke.sh
```

Gap: Qdrant's static volume is on one machine; losing the homelab PC's disk means a rebuild, which is accepted.

</div>

<div class="iq-role" data-role="sre" markdown="1">

SRE: the measure of DR is "golden-set scores back to baseline", not "pods running". A rebuilt index that scores
lower is a failed recovery.

Gap: the drill hasn't been run since hybrid.

</div>

</details>

<details class="project-iq" markdown="1" id="reliability-and-resilience-q3">
<summary>How do you make jobs and deployments safe to retry?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Every write is idempotent and every run is resumable.

- Points have deterministic ids (UUIDv5 of what identifies the chunk), so a rerun upserts the same points.
- The commit is recorded only when a run finishes; a killed run is simply redone.
- The push API is idempotent; a collector resending keys is harmless; a 503 means retry.
- Deploys: images by digest, rolled by Argo CD; a retrieval stage is a setting, so "roll back" is often one line.
- The workload move is designed to be retried safely: adopt the running Applications without touching them,
  stateless first, Qdrant last.

Deeper: [rollback](/posts/projects/rag-platform/12-cicd-and-release-management/#rollback-and-roll-forward-procedures).

</div>

<div class="iq-role" data-role="developer" markdown="1">

The idempotent id in code:

```python
def point_id(*parts: str) -> str:
    """A stable id from what identifies a chunk, so writing the same chunk twice is one point."""
    return str(uuid.uuid5(_NAMESPACE, "\x00".join(parts)))
```

```bash
uv run --package rag-ingest pytest -q services/rag-ingest/tests/test_indexer.py   -k "same_commit or failed_run or paragraph_at_the_top"
```

Those three tests say it in their names: the same commit is not indexed again, a failed run is done again at the same
commit, and inserting a paragraph at the top embeds one chunk.

Gap: run history lives only in logs and metrics, so "what did the last five runs do" needs Loki.

</div>

<div class="iq-role" data-role="devops" markdown="1">

For jobs: `backoffLimit: 1`, `concurrencyPolicy: Forbid`, `startingDeadlineSeconds: 1800`, a one-hour deadline.
For deployments: digest pins in Git, Argo CD sync, Kyverno admission.

```bash
kubectl --context k3d-ai -n rag rollout undo deploy/rag-api      # emergency only; Git is the source of truth
```

Gap: `rollout undo` fights Argo CD; the real rollback is reverting the digest commit.

</div>

</details>

## Testing and Quality
{: #testing-and-quality }

<details class="project-iq" markdown="1" id="testing-and-quality-q1">
<summary>What is your testing strategy across the frontend, backend and data?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Three layers, with the golden set as the one that decides.

1. **Unit and service tests** (about 150): chunking, indexing decisions, BM25, cache, tenancy, debug and tracing,
   with fakes and an in-memory Qdrant. Every isolation rule is a test.
2. **End-to-end in CI:** `rag-api`'s tests index with the real `rag-ingest` code; a contract test keeps the shared
   modules identical.
3. **Golden set:** 52 questions, each with the post it must come from, tagged keyword or semantic plus topic, scored
   as recall@5 and MRR@10. Offline with local weights or live through the gateway.

Plus a live smoke test of the callers. There's no frontend to test and no database layer beyond Qdrant, which the
in-memory mode covers.

The trade-off: the golden set needs the cluster, so it isn't in CI; it runs before every retrieval change and nightly
from Phase 8.

Deeper: [QA](/posts/projects/rag-platform/10-quality-assurance/#unit-testing).

</div>

<div class="iq-role" data-role="developer" markdown="1">

Concepts tied to the tests:

- **Fakes over mocks:** `api_fakes.py` and `ingest_fakes.py` implement the gateway protocols.
- **In-memory Qdrant:** `QdrantClient(":memory:")` runs real filters and fusion.
- **Log-reading tests:** `caplog` asserts no question text appears.
- **Opt-in integration:** real Redis and real models behind environment variables.

```bash
uv run --package rag-api pytest -q services/rag-api -k "personal and not golden"
uv run --package rag-ingest pytest -q
```

Gap: the in-memory Qdrant doesn't cover every server behaviour (it can't test the `idf` modifier at scale).

</div>

</details>

<details class="project-iq" markdown="1" id="testing-and-quality-q2">
<summary>How do you test integrations with external systems?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Three ways, from cheap to real:

- **Fakes** of the gateway (embeddings, reranker, chat) that behave like LiteLLM, including failures, wrong counts and
  timeouts, so every fallback path is tested.
- **In-memory Qdrant** for search, filters and fusion; a **real Redis 8** when `RAG_TEST_REDIS_URL` is set.
- **The real thing**, opt-in: the golden set through the live gateway against the live index, and `smoke.sh` with real
  Keycloak tokens.

The external system I can't test from here is the Personal Assistant: the contract (scope, idempotent push) is tested
from the engine's side, and the hub tests its own side.

Deeper: [integration testing](/posts/projects/rag-platform/10-quality-assurance/#integration-testing).

</div>

<div class="iq-role" data-role="developer" markdown="1">

A failing reranker fake is how the fallback is tested: return the wrong number of scores, or raise, and assert the
fused order and the counter.

```python
if len(scores) != len(points):
    log.warning("rerank gave %d scores for %d passages: fused order", len(scores), len(points))
    return Found(points[:top_k], HYBRID, fallback="fused")
```

Gap: a reranker that's slow rather than failing (the cold case) isn't simulated, which is why the 10 s wait was found
live.

</div>

<div class="iq-role" data-role="devops" markdown="1">

Live checks:

```bash
host/rag/smoke.sh                                  # callers, audiences, 401s
host/rag/configure.sh --check                      # gateway keys and their models
curl -s https://rag-api.ai.home.cloudutsuk.com/healthz
```

Gap: no synthetic check runs on a schedule.

</div>

</details>

<details class="project-iq" markdown="1" id="testing-and-quality-q3">
<summary>Which quality gates does code pass before it merges and ships?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Before merge: Ruff (lint and format), pytest, the image built and gated (SAST, dependency scan, Trivy blocking a
fixed HIGH or CRITICAL). For any retrieval change, golden-set numbers in the pull request, before and after.

After deploy, for a stage like the reranker: a written gate (MRR@10 at least hybrid's, warm p95 under 1.5 s) checked
through the live gateway; failing it means switching the mode back.

The gate I'm proudest of isn't a tool: the rule that a stage without a number doesn't ship.

Deeper: [approval gates](/posts/projects/rag-platform/12-cicd-and-release-management/#approval-gates).

</div>

<div class="iq-role" data-role="developer" markdown="1">

```bash
uv run ruff check . && uv run ruff format --check .
uv run --package rag-ingest pytest -q services/rag-ingest
uv run --package rag-api pytest -q services/rag-api
```

The same commands run in CI from the locked workspace, offline.

Gap: no coverage threshold is enforced.

</div>

<div class="iq-role" data-role="devops" markdown="1">

CI runs `deps` (signed in, fills the uv cache through Nexus), `test` (no id-token, offline), then `image` through
the shared build workflow with `scan-path` set to the service.

```bash
gh run list --workflow rag-api.yaml --limit 5
gh run view <run-id> --log-failed
```

Gap: GitHub Free has no required reviewers on private repositories, so the gates are checks, not approvals.

</div>

</details>

## Infrastructure and Environments
{: #infrastructure-and-environments }

<details class="project-iq" markdown="1" id="infrastructure-and-environments-q1">
<summary>Where and how is the application hosted, and why there?</summary>

<div class="iq-role" data-role="architect" markdown="1">

On the homelab: the services and stores in the `ai` k3d cluster on the homelab PC, the models in the `gpu` cluster
on the DGX Spark, behind LiteLLM. Why there:

- **Privacy:** the `personal` space must use local models only; the homelab is where they are.
- **Hardware:** the Spark's 128 GB of unified memory serves embeddings, a reranker and a 35B chat model.
- **Platform:** Argo CD, Zot, Keycloak, OpenBao, Mimir, Loki and Phoenix already run there.

A cloud version exists as an earlier lab, [RAG on Cloud](/tags/rag-on-cloud/), on managed Azure services. This
project is the self-hosted successor, and the design would port: two containers, a vector store, a cache and an
OpenAI-compatible gateway.

Deeper: [hosting](/posts/projects/rag-platform/05-technical-architecture/#hosting-and-deployment-model).

</div>

<div class="iq-role" data-role="devops" markdown="1">

```bash
kubectl config get-contexts | grep -E 'k3d-(ai|gpu)'
kubectl --context k3d-ai -n rag get all
kubectl --context k3d-gpu -n models get deploy
```

Everything is Kustomize apps synced by Argo CD; models are vLLM Deployments scaled by KEDA's HTTP add-on.

Gap: the engine's apps still live in the platform's GitOps repository until Phase 6 step 3.

</div>

<div class="iq-role" data-role="sre" markdown="1">

SRE: hosting on two machines means two failure domains. If the Spark is down, queries fail at the embedding step
(503), so the engine is only as available as the Spark. If the PC is down, nothing answers.

Gap: no alert ties a Spark outage to the RAG engine's symptoms yet.

</div>

</details>

<details class="project-iq" markdown="1" id="infrastructure-and-environments-q2">
<summary>Which environments exist, and how close is local development to production?</summary>

<div class="iq-role" data-role="architect" markdown="1">

One environment, production, and I'd defend it for a homelab: a staging copy would need a second Qdrant with a
full index, a second Redis and room for models on a Spark that's already shared.

What replaces staging:

- Tests that need no cluster (fakes, in-memory Qdrant).
- Golden runs offline with a scratch Qdrant and local weights.
- Every stage behind a setting, and a query can ask for another mode, so a new stage is tried on live data without a
  deploy.

Local is close in code, not in infrastructure: CI never talks to a real model or Qdrant server.

> **TODO:** A staging copy of the `personal` space with synthetic records before it goes live?
{: .prompt-warning }

Deeper: [environments](/posts/projects/rag-platform/11-infrastructure-and-environments/#staging-environment).

</div>

<div class="iq-role" data-role="developer" markdown="1">

Local loop:

```bash
set -a; source ~/.config/homelab/nexus.env; set +a
uv sync --all-packages
uv run --package rag-api pytest -q services/rag-api
docker buildx build -f services/rag-api/Dockerfile .
```

Gap: without the Nexus credentials a local image build stops at `uv sync`.

</div>

<div class="iq-role" data-role="devops" markdown="1">

DevOps: the same image runs everywhere it runs; configuration is environment variables in the Deployment; secrets
from OpenBao. Parity issue I'd name: images are amd64 only (built on the PC), so they can't run on the Spark's arm64
without a rebuild.

Gap: no ephemeral environment per pull request.

</div>

</details>

<details class="project-iq" markdown="1" id="infrastructure-and-environments-q3">
<summary>How is the infrastructure provisioned and configured?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Layered, all from Git:

- **Clusters:** Terragrunt stacks in the platform's local-infrastructure repository (k3d clusters, Docker networks,
  Helm releases).
- **Workloads:** Kustomize apps synced by Argo CD.
- **Host setup:** re-runnable scripts for what isn't a stack yet: gateway keys, Keycloak callers, smoke test.
- **Project infrastructure:** its own repository for OpenBao objects named `rag-platform-*` as Terragrunt stacks,
  with its own CI identity; empty for now.

Configuration is environment variables in Git; secrets only in OpenBao.

Deeper: [IaC](/posts/projects/rag-platform/11-infrastructure-and-environments/#infrastructure-as-code).

</div>

<div class="iq-role" data-role="devops" markdown="1">

```bash
argocd app diff rag-api
kubectl --context k3d-ai -n rag get deploy rag-api -o jsonpath='{.spec.template.spec.containers[0].image}'
host/rag/configure-realm.sh        # safe to re-run, puts a drifted client back
```

Gap: the Keycloak callers and gateway keys are scripts; a plan/apply view of them doesn't exist yet.

</div>

</details>

## CI/CD and Deployment
{: #ci-cd-and-deployment }

<details class="project-iq" markdown="1" id="ci-cd-and-deployment-q1">
<summary>Walk me through the pipeline from commit to production.</summary>

<div class="iq-role" data-role="architect" markdown="1">

1. A pull request runs `deps` (uv cache through Nexus), `test` (Ruff, pytest offline) and `image` (built on the
   homelab PC's BuildKit, gated by SAST, dependency scans and Trivy; nothing pushed).
2. Merge to `main`.
3. Today: tests only, because of the move safeguard. After Phase 6 step 3: the image is pushed to Zot, signed with
   Cosign, and its digest committed to the project's apps repository.
4. Argo CD in the platform cluster syncs; Kyverno admits only pinned, non-root, limited pods.
5. For a retrieval change: the golden set and the stage's gate checked live, numbers into the task.

CI never deploys to the homelab; Argo CD pulls.

Deeper: [CI/CD diagram](/posts/projects/rag-platform/12-cicd-and-release-management/#build-automation).

</div>

<div class="iq-role" data-role="devops" markdown="1">

```bash
gh workflow run rag-api.yaml --ref main      # today: build, gate, push and sign, commit nowhere
gh run watch
argocd app get rag-api
kubectl --context k3d-ai -n rag rollout status deploy/rag-api
```

The safeguard is explicit in the workflow: no `gitops-path`, so the shared build workflow skips its promote job, and
the image job doesn't run on a push to `main`.

Gap: until the move, the running digests come from builds made before the code moved.

</div>

</details>

<details class="project-iq" markdown="1" id="ci-cd-and-deployment-q2">
<summary>Which deployment strategy do you use, and how do you roll back?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Rolling updates for the services (one pod, so briefly none during a roll), and for retrieval stages a feature flag
in the Deployment: switch the default mode, measure, keep or switch back. A caller can ask for another mode per
query, which works like a canary for one caller.

Rollback: revert the digest commit and Argo CD rolls back; for a stage, set `RAG_OPS_RETRIEVAL` back. The reranker's
go-live followed exactly that: deploy the model, widen the gateway key, measure the gate live, switch the default.

The trade-off: with one replica there's no zero-downtime guarantee; acceptable today, not once the portal depends on
it.

Deeper: [cutover](/posts/projects/rag-platform/13-deployment-and-go-live/#cutover-and-rollback-plan).

</div>

<div class="iq-role" data-role="devops" markdown="1">

```bash
git revert <digest-commit> && git push                  # in the apps repository
argocd app sync rag-api
kubectl --context k3d-ai -n rag set env deploy/rag-api RAG_OPS_RETRIEVAL=hybrid   # only to test; Git wins
```

Gap: `maxUnavailable` with one replica means a short gap during each rollout.

</div>

<div class="iq-role" data-role="sre" markdown="1">

SRE: I'd judge a rollout by the fallback rate and latency in the next 15 minutes, and a stage change by the next
golden run.

```text
sum by (retrieval) (rate(rag_api_retrieval_total{space="ops"}[15m]))
```

Gap: there's no automated rollback on those signals.

</div>

</details>

<details class="project-iq" markdown="1" id="ci-cd-and-deployment-q3">
<summary>How do data and schema changes ship alongside application changes?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Index changes ship as versions in code, applied by the next run.

- A new sparse version: rewrite every sparse vector, no re-embedding.
- A new vector slot: added on service start (Qdrant 1.19).
- A new chunker version or embedding model: full re-embed, so it's planned as its own step with a golden run first.

The live hybrid migration showed the pattern working: the slot was added in place and the next run wrote 11,159
sparse vectors in 37 seconds in a test, zero embedding calls. Queries in between fell back to dense and were counted,
never failed.

Deeper: [migrations](/posts/projects/rag-platform/07-data-and-integration/#database-schema-and-migrations).

</div>

<div class="iq-role" data-role="developer" markdown="1">

In code, a migration is a version bump plus tests:

```python
SPARSE_VERSION = "bm25-1"
CHUNKER_VERSION = "1"
```

The indexer compares them with the state point; `test_sparse.py` proves the dense-only to hybrid path.

Gap: there's no dry-run mode that reports how many chunks a version bump would touch.

</div>

<div class="iq-role" data-role="devops" markdown="1">

Rollout order: deploy the image (Argo CD), then trigger a run, then check.

```bash
kubectl --context k3d-ai -n rag create job --from=cronjob/rag-ingest-index after-upgrade
kubectl --context k3d-ai -n rag logs -f job/after-upgrade
```

Gap: the run's completion isn't a deployment gate; it's watched by hand.

</div>

</details>

<details class="project-iq" markdown="1" id="ci-cd-and-deployment-q4">
<summary>How do you manage configuration and versions across environments?</summary>

<div class="iq-role" data-role="architect" markdown="1">

One environment, so "across environments" is really "across components". Configuration lives in the Deployment
as environment variables, reviewed in Git; secrets in OpenBao; versions in three places: image digests in Git, the
index's versions in every point, and model names in LiteLLM's config.

The thing I watch most is consistency between ingest and query: `rag-api` must embed with the model `rag-ingest`
indexed with, so both read the same model name and version, and the response reports the embedding model it used.

Deeper: [environment configuration](/posts/projects/rag-platform/08-development-preparation/#environment-configuration).

</div>

<div class="iq-role" data-role="developer" markdown="1">

```python
result["embedding_model"] = {"name": embedder.model, "version": embedder.version}
```

Settings are one class per service, built from environment variables with `_FILE` variants.

Gap: the embedding server pins no model revision, so the "version" on every point is the model id.

</div>

<div class="iq-role" data-role="devops" markdown="1">

```bash
kubectl --context k3d-ai -n rag get deploy rag-api -o jsonpath='{range .spec.template.spec.containers[0].env[*]}{.name}={.value}{"\n"}{end}'
```

Gap: model names are repeated in the apps, LiteLLM's config and the gateway-key script; a rename touches all three.

</div>

</details>

## Monitoring and Observability
{: #monitoring-and-observability }

<details class="project-iq" markdown="1" id="monitoring-and-observability-q1">
<summary>How do you know the system is healthy in production?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Three signals, in order of trust: the query metrics, the golden set, and the fallback counters.

- **Is it answering?** `rag_api_queries_total` by space and outcome, latency from `rag_api_query_seconds`.
- **Is it answering well?** The golden set's recall@5 and MRR@10, by hand today and nightly from Phase 8.
- **Is it degrading quietly?** `rag_api_retrieval_total` by fallback (`dense`, `fused`) and
  `rag_api_cache_total{result="error"}`. A system with good fallbacks can be broken for days and still answer.
- **Is the boundary holding?** `rag_api_personal_passages_dropped_total` at 0.

Kubernetes health (pods ready) says little here on purpose: the probes don't check dependencies, so a pod stays
ready while Qdrant is down and every query answers 503 with a clear code.

Deeper: [monitoring](/posts/projects/rag-platform/14-operations-and-observability/#application-and-infrastructure-monitoring).

</div>

<div class="iq-role" data-role="devops" markdown="1">

```bash
kubectl --context k3d-ai -n rag get pods
curl -s https://rag-api.ai.home.cloudutsuk.com/healthz
host/rag/smoke.sh
argocd app get rag-api
```

The ServiceMonitor scrapes `/metrics` into Mimir; logs go to Loki through the platform's collectors.

Gap: no engine dashboard in Grafana yet.

</div>

<div class="iq-role" data-role="sre" markdown="1">

SRE queries I'd pin:

```text
sum by (outcome) (rate(rag_api_queries_total{space="ops"}[5m]))
histogram_quantile(0.95, sum by (le) (rate(rag_api_query_seconds_bucket{space="ops"}[5m])))
sum by (fallback) (rate(rag_api_retrieval_total{space="ops"}[1h]))
```

Gap: no SLO, so no error budget to judge them against.

</div>

</details>

<details class="project-iq" markdown="1" id="monitoring-and-observability-q2">
<summary>What do you log, measure and alert on?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Log: one line per query (space, client, mode, passage count, answer asked, cache result), one per run, a warning per
fallback with the reason by type. Never the question, a passage or a record key; uvicorn's access log is off so no
line escapes that rule.

Measure: queries, latency, retrieval mode and fallback, cache results, span exports, personal drops.

Trace: for `ops` only, OpenInference spans to Phoenix (`rag.query`, `rag.embed`, `rag.retrieve`, `rag.rerank`,
`rag.generate`), with passage text cut at 4,000 characters because `ops` is public or internal.

Alert, planned: quality below the baseline, a stale source, a sustained fallback rate, and any personal drop.

The asymmetry is the point: `ops` is fully observable, `personal` is counts and outcomes only.

Deeper: [tracing](/posts/projects/rag-platform/14-operations-and-observability/#distributed-tracing).

</div>

<div class="iq-role" data-role="developer" markdown="1">

The log line in code:

```python
log.info(
    "query space=ops client=%s retrieval=%s passages=%d answer=%s cache=%s",
    client, found.retrieval, len(passages), body.answer, run.cache,
)
```

Metrics are module-level prometheus-client objects, labelled by space and outcome:

```python
SECONDS = Histogram("rag_api_query_seconds", "Time to answer a query", ["space"])
```

Gap: no trace id in the log line.

</div>

<div class="iq-role" data-role="sre" markdown="1">

SRE alerting, as planned:

| Alert | Condition |
|---|---|
| Quality drop | Nightly recall@5 or MRR@10 below the accepted baseline |
| Stale source | No finished run for several schedule periods |
| Personal drop | `increase(rag_api_personal_passages_dropped_total[1d]) > 0` |

Gap: none of these exist yet; only the platform's generic pod alerts route to Slack.

</div>

</details>

<details class="project-iq" markdown="1" id="monitoring-and-observability-q3">
<summary>Walk me through how you would troubleshoot a production issue in this system.</summary>

<div class="iq-role" data-role="architect" markdown="1">

Say a user reports "the answer about k3d DNS was wrong". I'd go:

1. **Reproduce with debug:** the same question with `"debug": true` and `"no_cache": true`. The output shows the
   dense, sparse, fused and reranked candidates with ranks and scores, the mode that ran, any fallback and per-stage
   milliseconds.
2. **Locate the stage:** was the right post a candidate at all (retrieval), dropped by the reranker (rerank), or
   retrieved but misused (the answer)?
3. **Check freshness:** `GET /v1/ops/runs/latest`: is the post's commit indexed?
4. **Check the cache:** was the answer a similar hit for a different question? Raise the threshold if so.
5. **Fix and measure:** add the question to the golden set, fix, compare numbers.

For `personal` I can't look at content, so I'd reproduce with synthetic records.

Deeper: [runbooks](/posts/projects/rag-platform/14-operations-and-observability/#operational-runbooks).

</div>

<div class="iq-role" data-role="devops" markdown="1">

```bash
curl -s https://rag-api.ai.home.cloudutsuk.com/query -H "Authorization: Bearer $token" \
  -H 'Content-Type: application/json' \
  -d '{"space": "ops", "query": "k3d load balancer DNS worker connections", "debug": true, "no_cache": true}' \
  | jq '.debug.retrieval, .debug.fallback, .debug.timings_ms, [.debug.stages.reranked[]? | {rank, fused_rank, title, score}]'
kubectl --context k3d-ai -n rag logs deploy/rag-api --since=30m | grep -i 'rerank\|hybrid'
```

Gap: the debug output isn't deployed until the app move; today it's tests and code.

</div>

<div class="iq-role" data-role="sre" markdown="1">

SRE: the order of suspicion is models first (cold or down shows as fallbacks and latency), then freshness, then
the cache, then the content. A slow query with `retrieval: hybrid` is the cold reranker
([L006](/posts/projects/rag-platform/lessons-learned/#lesson-l006)).

```bash
kubectl --context k3d-gpu -n models get pods
kubectl --context k3d-gpu -n models get scaledobject
```

Gap: on a cache hit the debug output has no stages, so debugging always needs `"no_cache": true`.

</div>

</details>

## Cost, Maintenance and Support
{: #cost-maintenance-and-support }

<details class="project-iq" markdown="1" id="cost-maintenance-and-support-q1">
<summary>What drives the cost of running the system, and how do you keep it under control?</summary>

<div class="iq-role" data-role="architect" markdown="1">

There's no cloud bill: everything runs on owned hardware with open models. The real costs are memory on the DGX
Spark, electricity and my time.

| Driver | Control |
|---|---|
| Model memory on the Spark | Scale to zero after 15 idle minutes; a 0.6B reranker in a 0.06 slice; a model arbiter that admits a model only if it fits |
| Model calls | The answer cache (an exact hit skips everything, a similar hit skips the search, reranker and chat) |
| Re-embedding | Incremental runs; the hybrid migration re-embedded nothing |
| Engine pods | 20m CPU and 128 MiB requests |
| Time | No framework to upgrade; a short dependency list |

The trade-off: scale to zero saves memory and costs latency on the first query after idle.

> **TODO:** A month's electricity for the Spark and the engine's share.
{: .prompt-warning }

Deeper: [budget](/posts/projects/rag-platform/03-product-planning/#budget-and-resource-planning).

</div>

<div class="iq-role" data-role="devops" markdown="1">

DevOps levers in config:

```yaml
cooldownPeriod: 900             # KEDA: 15 minutes idle, then the reranker's slice is released
args: ["--gpu-memory-utilization", "0.06", "--max-model-len", "8192", "--enforce-eager"]
```

```bash
kubectl --context k3d-gpu -n models get scaledobject vllm-rerank -o yaml
```

Gap: the arbiter reserves an estimated 10 GB for the reranker; the measured drop isn't in yet.

</div>

<div class="iq-role" data-role="sre" markdown="1">

SRE: I'd watch the Spark's available memory with all models loaded, and the cache hit rate, which is the cost
metric that matters: every hit is model work avoided.

Gap: hit rate on real traffic is unknown.

</div>

</details>

<details class="project-iq" markdown="1" id="cost-maintenance-and-support-q2">
<summary>How is the system maintained and supported after go-live?</summary>

<div class="iq-role" data-role="architect" markdown="1">

By me, with three habits: docs change with the code, problems become lessons, and quality complaints become golden
questions.

Maintenance is mostly keeping three things in step: the models (a new embedding model means a full re-embed and a
golden run first), the lock file (Renovate, through Nexus) and the index versions. Patching is image digests and an
`APT_REFRESH` bump when Trivy asks. Support for `personal` goes through the Personal Assistant, never through the
engine's logs, which hold nothing personal.

The plan holds the work: open tasks with "Done when" checklists, and the debt list in the playbook with who pays each
item.

Deeper: [support](/posts/projects/rag-platform/16-support-and-maintenance/#support-model-and-ownership).

</div>

<div class="iq-role" data-role="devops" markdown="1">

```bash
gh pr list --label dependencies
uv lock --upgrade-package qdrant-client && uv run --package rag-api pytest -q services/rag-api
```

Base images are pinned by digest; Renovate proposes new ones; the image gate decides.

Gap: shared workflows pinned to `@main` change under the project without a pull request here.

</div>

<div class="iq-role" data-role="sre" markdown="1">

SRE support loop: an alert or report, the runbook table, the debug output, a fix, a lesson. For capacity, check
Qdrant's volume and Redis's memory as `ops` grows past the blog.

Gap: no on-call beyond me, which is fine until someone else depends on the portal chat.

</div>

</details>

## Leadership, Stakeholders and Governance
{: #leadership-stakeholders-and-governance }

<details class="project-iq" markdown="1" id="leadership-stakeholders-and-governance-q1">
<summary>How did you communicate the architecture and progress to stakeholders and executives?</summary>

<div class="iq-role" data-role="architect" markdown="1">

In writing, and with numbers. Three artefacts carry it:

- **This playbook**, with a roadmap whose phases and steps are the source of truth for status, and a metrics section
  that only ever gets new rows.
- **ADRs** in the platform's log for each decision, with the options considered.
- **The plan's tasks**, each with dated comments that say what was measured and what's left.

For a decision that needed the owner (serving a reranker on the shared Spark), I gave the options, the measured
numbers (three rerankers, MRR@10 0.982, 0.982, 0.938) and a recommendation, and recorded the choice and why it
changed (bge to Qwen3, because of the serving build).

If this were a team, I'd add a one-paragraph weekly note per phase, built from the same tables.

Deeper: [roadmap](/posts/projects/rag-platform/03-product-planning/#product-roadmap), [metrics](/posts/projects/rag-platform/10-quality-assurance/#metrics-before-and-after).

</div>

</details>

<details class="project-iq" markdown="1" id="leadership-stakeholders-and-governance-q2">
<summary>How do you document and govern architectural decisions?</summary>

<div class="iq-role" data-role="architect" markdown="1">

As MADR files in the platform's ADR log, published on this blog in the
[Cloudutsuk Platform ADR post](/posts/projects/cloudutsuk-platform/architecture-decision-records/), so there's one copy
of each decision. The engine's are 0143 (one engine, two spaces), 0144 (first version, amended for hybrid and the
cache), 0145 (reranker, debug output, console; proposed), with 0010 and 0011 underneath, and 0149 (keep the
custom engine after measuring Haystack; accepted 2026-12-13).

Governance rules I follow: an ADR before a change of direction; amendments in the ADR itself with a date; an ADR stays
proposed until its gate is measured (0145 waited for 0149, accepted 2026-12-13); and a rule for a decision written before the measurement,
so the data decides, not the author.

Deeper: [ADRs](/posts/projects/rag-platform/05-technical-architecture/#architectural-decision-records).

</div>

</details>

<details class="project-iq" markdown="1" id="leadership-stakeholders-and-governance-q3">
<summary>How did you bring other engineers onto the project?</summary>

<div class="iq-role" data-role="architect" markdown="1">

There were no other engineers, so I'd answer with what I built to make onboarding possible, and how I'd use it.

- A repository README that says what's where and how to run the tests in four commands.
- The engine contract, which is the one document to read before changing anything.
- Tests that read as rules: `test_tenancy.py` is the `personal` filter, in executable form.
- A plan where each task has its why and its "Done when", so a newcomer can pick one up.
- This playbook and the lessons log, so the expensive mistakes don't repeat.

How I'd onboard someone: a first task with a golden-set number attached (say, adding runbook questions), paired on the
first run against the gateway, then review of their first change to anything near the `personal` path, which is
where I'd most want a second pair of eyes anyway.

Deeper: [onboarding](/posts/projects/rag-platform/15-documentation-and-knowledge-transfer/#onboarding-documentation).

</div>

<div class="iq-role" data-role="developer" markdown="1">

As a developer joining, I'd start here:

```bash
uv sync --all-packages
uv run --package rag-api pytest -q services/rag-api/tests/test_tenancy.py -v
uv run --package rag-ingest pytest -q services/rag-ingest/tests/test_indexer.py -v
```

The test names read as the spec: "inserting a paragraph at the top embeds one chunk", "the state point is never a
search result", "a failed run is done again at the same commit".

Gap: there's no architecture walkthrough recording; the docs are text only.

</div>

</details>

## Lessons Learned and Trade-offs
{: #lessons-learned-and-trade-offs }

<details class="project-iq" markdown="1" id="lessons-learned-and-trade-offs-q1">
<summary>What was the hardest technical problem, and how did you solve it?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Keeping two kinds of data apart inside one engine, without making it two engines.

The hard part wasn't one control, it was that each obvious feature had a leak in it. A cache would store personal
questions. Traces would hold personal passages. A debug output would show them. Even BM25 leaked: Qdrant counts IDF
over the whole collection, so one workspace's words would change another's scores.

How I solved it: every boundary is structural, not a convention. Two Qdrant instances and keys, two token realms, a
`SpaceBackend` per space so no function takes two, the cache and tracer simply absent from the `personal` path, no
sparse vectors there at all, and a filter the server builds and checks twice. Then tests that read Redis, logs and
the span exporter after `personal` queries run next to `ops` traffic.

The trade-off: `personal` gets fewer features (dense only, no cache, no rerank, no debug). I chose that knowingly.

Deeper: [L004](/posts/projects/rag-platform/lessons-learned/#lesson-l004), [security](/posts/projects/rag-platform/06-security-and-privacy/#threat-modeling).

</div>

<div class="iq-role" data-role="developer" markdown="1">

The developer's version of the hardest problem was BM25 that stays incremental: IDF computed in the indexer makes
every point stale with every new post. The answer was to write only the term-frequency part, with a fixed average
length, and let Qdrant add IDF at query time.

```python
norm = K1 * (1 - B + B * length / AVG_LEN)
weights[index] = weights.get(index, 0.0) + round(tf * (K1 + 1) / (tf + norm), 6)
```

`AVG_LEN = 85` is fixed on purpose: the blog's mean was 86 words per chunk on 2026-12-11.

Gap: the stemming is a plural `s` only; English-specific.

</div>

</details>

<details class="project-iq" markdown="1" id="lessons-learned-and-trade-offs-q2">
<summary>What would you do differently if you started again?</summary>

<div class="iq-role" data-role="architect" markdown="1">

Three things.

1. **Test the cold path from day one.** Scale to zero is a design choice with a user-visible price: a smoke test that
   looked hung, a reranker fallback that waits 10 s. I'd have a "model at zero" test case before the first deploy.
2. **Put the project in its own repositories from the start.** The code, plan and workloads lived in shared platform
   repositories for the first version and then had to move, which needed a safeguard so nothing deployed from two
   places.
3. **Write the baseline report on the first run.** The numbers exist in task comments and this playbook; the committed
   report is still a TODO.

What I'd keep: measuring before adding, and building the `personal` isolation into the first version while it stays
off.

Deeper: [lessons](/posts/projects/rag-platform/lessons-learned/), [retrospectives](/posts/projects/rag-platform/18-continuous-improvement/#retrospectives).

</div>

<div class="iq-role" data-role="developer" markdown="1">

As a developer I'd simulate slowness, not only failure, in the fakes: the reranker fake raises or returns the
wrong count, but never just takes 10 seconds, which is the case that mattered live.

The fake I'd add with the fix for task 094 is a reranker that simply sleeps longer than
`RAG_RERANK_TIMEOUT_SECONDS`, with assertions on the wall time of the query and on `debug.fallback` being `fused`.

Gap: I'd also extract the shared modules into a package earlier.

</div>

<div class="iq-role" data-role="devops" markdown="1">

DevOps: I'd make every host script read-before-write from the first version (the gateway-key one-liner left
orphaned keys), and I'd have checked the cluster's CronJob validation before adding `timeZone`.

```bash
host/rag/configure.sh --check
kubectl --context k3d-ai -n rag get cronjob -o yaml | grep -i timezone || echo "none, as intended"
```

Gap: a lost ARC runner twice looked like a broken build; I'd add a note to the build workflow's failure output.

</div>

</details>

<details class="project-iq" markdown="1" id="lessons-learned-and-trade-offs-q3">
<summary>What technical debt exists today, and how would you pay it down?</summary>

<div class="iq-role" data-role="architect" markdown="1">

| Debt | Cost today | Pay-down |
|---|---|---|
| Cold reranker waits 10 s and reports `fallback: null` | Slow, mislabelled answers after idle | Fail fast when cold; report the fallback (task 094) |
| Four modules duplicated in both services | A test keeps them equal | A shared package if they grow |
| Workloads deployed from the platform's GitOps repository | The move safeguard | Phase 6 step 3 |
| Arbiter's reservation for the reranker is an estimate | Possible over- or under-admission on the Spark | Measure the drop (task 093) |
| Golden baseline not committed | Numbers only in comments and this playbook | Phase 2 step 2 |
| No alerts, dashboard or SLO for the engine | Problems found by hand | Phase 8 and task 100 |
| Embedding server pins no model revision | "Version" is the model id | Pin a revision |

I'd pay the first one first: it's small and it's the one a user feels.

Deeper: [debt](/posts/projects/rag-platform/09-implementation/#technical-debt-tracking).

</div>

<div class="iq-role" data-role="developer" markdown="1">

The duplicated modules, and how I'd remove them:

```bash
uv init --lib packages/rag-common
# move schema.py, auth.py, embeddings.py, sparse.py; depend on it from both services
uv sync --all-packages && uv run pytest -q
```

Gap: the images would then need the package in their build context, which the root-level Dockerfile build already
allows.

</div>

<div class="iq-role" data-role="devops" markdown="1">

DevOps debt: the promote step is off until the move, Keycloak callers and gateway keys are scripts not stacks, and
images are amd64 only.

```bash
gh workflow view rag-api.yaml
```

Gap: the move needs a change to the shared build workflow (promoting to a project's apps repository) before it can
happen.

</div>

</details>

<details class="project-iq" markdown="1" id="lessons-learned-and-trade-offs-q4">
<summary>Where does the system go next, and how does the architecture support that?</summary>

<div class="iq-role" data-role="architect" markdown="1">

The decision is made; next are the features that waited on it.

1. **Engine choice (Phase 5, done 2026-12-13):** Haystack rebuilt on the same Qdrant, models and golden set, scored
   on nine criteria; the custom engine kept in ADR 0149, with the personal push API, the tenant filter and the
   two-Qdrant split unchanged.
2. **Console (Phase 7):** follow one query through every stage, re-index from a UI, live traffic.
3. **Evals and alerts (Phase 8):** nightly golden set and faithfulness to Mimir, alerts on a drop.
4. **Consumers (Phase 9):** `mcp-rag` for the wardens agents, the portal chat, Hermes, RCAs as a source.
5. **The `personal` space** goes live with the Personal Assistant's deployment.

How the architecture supports it: the API is the stable seam (clients don't care which engine is behind it), every
stage is a setting with a fallback, sources are plugins, and the spaces are structural, so adding consumers doesn't
touch isolation.

Deeper: [roadmap](/posts/projects/rag-platform/03-product-planning/#product-roadmap), [architecture review](/posts/projects/rag-platform/18-continuous-improvement/#architecture-reviews).

</div>

</details>

{% include project-nav.html %}
