---
layout: post
title: "RAG Platform: Technical Architecture"
date: 2026-12-11 00:05:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, Architecture]
description: "Two small FastAPI services, Qdrant, Redis and local models behind LiteLLM: how the RAG engine is built, why, and the ADRs behind each choice."
project: rag-platform
project_step: 5
mermaid: true
image:
  path: /assets/img/projects/rag-platform/05-technical-architecture.webp
  alt: "RAG Platform: Technical Architecture - Projects hero image"
---

The whole engine is two small Python services and two stores, and the interesting part is what isn't in it: no RAG
framework, no vector database as a service, no model outside the homelab. Every stage (hybrid search, the reranker,
the cache) went in as a few hundred lines with a golden-set number next to it. The decision that shapes everything
else is ADR 0143: one engine, two spaces, and the spaces never share a store, a key, a token realm or a cache.

<!-- more -->

{% include project-nav.html %}

## System context and component architecture
{: #system-context-and-component-architecture }

{% include flow-anim.html id="projects/rag-platform/system-architecture" %}

The diagram is the `ops` space as it runs today. The `personal` space has the same two services but its own Qdrant,
its own gateway keys and a different Keycloak realm; it's drawn in
[Security and Privacy](/posts/projects/rag-platform/06-security-and-privacy/#authentication-and-authorization).

| Component | Runs in | Does |
|---|---|---|
| `rag-ingest` | `ai`, namespace `rag`, one pod plus a CronJob | Source plugins, chunking, embedding, Qdrant writes, "Re-index now", the `personal` push API |
| `rag-api` | `ai`, namespace `rag`, one pod | Hybrid search, rerank, citations, the `ops` answer, the cache, the `personal` filter, the debug output |
| Qdrant 1.19.1 | `ai`, its own namespace | Collection `ops` (dense and sparse vectors, a state point per source) |
| Redis 8.10.2 | `ai` (`redis-cache`) | The `ops` answer cache, with its Query Engine for vector search |
| LiteLLM | `ai` | The model gateway: one virtual key per service, limited to its models |
| vLLM | `gpu` on the DGX Spark | `qwen3-embedding-0.6b`, `qwen3-reranker-0.6b`, `qwen3.6-35b-a3b`, all scaled to zero when idle |
| `rag-console` | `ai`, namespace `rag`, one pod (live 2026-12-12) | An operator's view of one query through every stage, sources and runs, "Re-index now"; signs in through Keycloak and keeps every token server-side |

## Technology and framework selection
{: #technology-and-framework-selection }

| Need | Chosen | Over | Why |
|---|---|---|---|
| Services | Python 3.12, FastAPI, Pydantic | A RAG framework (LangChain, LlamaIndex) | The pipeline is short; owning it keeps the two-space rules in our code |
| Vector store | Qdrant | pgvector, a hosted store | Named dense and sparse vectors, RRF fusion, tenant payload indexes, a dashboard (ADR 0011) |
| Keyword side | Our own BM25 (`sparse.py`), IDF in Qdrant | fastembed's BM25 model | A tokenizer doesn't need onnxruntime and a model download at run time |
| Cache | redis-py on Redis 8's Query Engine | RedisVL `SemanticCache` | An exact lookup before any embedding, and no numpy in the image (ADR 0011, amended) |
| Models | vLLM behind LiteLLM, local only | Any cloud API | Personal data must never leave the homelab (ADR 0143) |
| Reranker | Qwen3-Reranker-0.6B | bge-reranker-v2-m3 | Same MRR@10 offline (0.982), and bge's code path crashes in the pinned vLLM build ([L005](/posts/projects/rag-platform/lessons-learned/#lesson-l005)) |
| Tokens | Keycloak client credentials, PyJWT | Static bearer keys | Short-lived and attributable (platform ADR 0029) |

The one framework question was whether Haystack would replace the custom engine. It was measured side by side on
2026-12-13, against a rule written before measuring: at least as good on quality and latency, every two-space and
privacy check kept, and about a third less code to own. Haystack matched the quality and the latency, but full
parity would own only 9% less code, and every personal-space rule would still be ours, two of them against
Haystack's defaults. ADR 0149 keeps the custom engine (accepted 2026-12-13); the numbers are in
[Quality Assurance](/posts/projects/rag-platform/10-quality-assurance/#metrics-before-and-after).

## API and integration architecture
{: #api-and-integration-architecture }

| Service | Endpoint | Who may call |
|---|---|---|
| `rag-api` | `POST /query` (`space`, `query`, `top_k`, `retrieval`, `answer`, `sources`, `debug`, `no_cache`) | `ops`: audience `rag-api`, role `rag-ops-query` |
| `rag-ingest` | `POST /v1/ops/reindex`, `GET /v1/ops/runs/latest` | audience `rag-ingest`, role `rag-reindex` |
| `rag-ingest` | `POST /v1/personal/records`, `/records/delete`, `/purge` | hub realm, role `rag-personal-write`, named collector clients only |
| both | `/healthz`, `/readyz`, `/metrics` | in-cluster |

```bash
curl -s https://rag-api.ai.home.cloudutsuk.com/query \
  -H "Authorization: Bearer $token" -H 'Content-Type: application/json' \
  -d '{"space": "ops", "query": "How do idle models scale to zero?", "answer": true}' \
  | jq '.retrieval, .cache, .answer.text, [.passages[] | {title, url, score}]'
```

Integration outward is HTTP only: GitHub's API for the blog, LiteLLM's OpenAI-compatible `/v1/embeddings`,
`/v1/rerank` and `/v1/chat/completions`, Qdrant's API, Redis, and OTLP/HTTP for spans. The endpoint is tailnet only.

## Data architecture and data models
{: #data-architecture-and-data-models }

One collection per space, named after it. Every point has two named vectors (`dense`, cosine, 1024 dimensions, and
`sparse`, BM25 weights with Qdrant's `idf` modifier) and a payload. Point ids are UUIDv5 of what identifies the
chunk, so writing a chunk twice is one point.

```mermaid
erDiagram
    SOURCE ||--o{ DOCUMENT : lists
    SOURCE ||--|| STATE_POINT : "last run"
    DOCUMENT ||--o{ CHUNK_POINT : "split into"
    SOURCE {
        string name "blog"
        string type "git-markdown"
    }
    STATE_POINT {
        string commit
        string embedding_model
        string chunker_version
        string sparse_version
        datetime finished_at
    }
    DOCUMENT {
        string doc_id "path in the source"
        string doc_hash "git blob id"
        string url
    }
    CHUNK_POINT {
        uuid id "UUIDv5"
        vector dense "1024, cosine"
        sparse_vector sparse "BM25, idf in Qdrant"
        string title
        string heading
        string text
        string chunk_hash
        string commit
    }
```

The `personal` collection has the same vectors (the sparse one stays empty) and a different payload:
`workspace_id` (a tenant index, one HNSW graph per workspace and none across them), `owner_user_id`, `visibility`,
`visible_to`, the record key and the text's privacy class. There's no ingestion table anywhere: the index is its own
state (ADR 0144), so a wiped Qdrant can't leave a database believing it's indexed.

## Identity and access architecture
{: #identity-and-access-architecture }

Every call carries a Keycloak access token: RS256, checked against the realm's JWKS, the service as audience, not
expired, and a role. The realms are the wall between the spaces: a platform token is signed by a key the `personal`
side doesn't know, whatever roles it carries.

| Caller | Realm | Token |
|---|---|---|
| `rag-ops-query-caller` (and later the portal, `mcp-rag`, Hermes) | platform | 5-minute client credentials, audience `rag-api`, role `rag-ops-query` |
| `rag-reindex-caller` | platform | audience `rag-ingest`, role `rag-reindex` |
| The hub's collector | hub | role `rag-personal-write`, client named in settings |
| The hub API | hub | role `rag-personal-query`, plus the user's own token and the scope |

Each service also holds its own LiteLLM virtual key, read from OpenBao through External Secrets. Details and the
`personal` filter are in [Security and Privacy](/posts/projects/rag-platform/06-security-and-privacy/#authentication-and-authorization).

## Hosting and deployment model
{: #hosting-and-deployment-model }

The engine and its stores run in the `ai` k3d cluster on the homelab PC; the models run in the `gpu` cluster on the
DGX Spark. Argo CD in the `platform` cluster syncs both from Git. Images are built on the homelab's ARC runners,
pushed to Zot as `platform/rag-api` and `platform/rag-ingest`, signed, and pinned by digest; Kyverno refuses
anything else. Today the Argo CD apps still live in the platform's GitOps repository; the move to the project's own
apps repository is Phase 6 step 3 ([CI/CD](/posts/projects/rag-platform/12-cicd-and-release-management/#deployment-automation)).

## Scalability and performance strategy
{: #scalability-and-performance-strategy }

The engine is light; the models are where time goes. Measured on 2026-12-11, 40 warm queries without an answer:

| Mode | p95 |
|---|---|
| `hybrid` | 0.07 s |
| `hybrid_rerank` | 0.17 s |

So the reranker costs about 0.1 s warm, against a gate of 1.5 s. Cold is another story: the reranker's first start
from zero took 73 s and the embedding model about a minute. The cache is the main lever: a repeat or a paraphrase
needs no search, and an exact repeat no embedding either. One pod of each service is enough for one person; I'd
scale `rag-api` horizontally before anything else, since it holds no state.

> **TODO:** What load should `rag-api` handle once the portal chat and the agents use it? No load test exists yet.
{: .prompt-warning }

## Resilience and disaster recovery
{: #resilience-and-disaster-recovery }

Every dependency has a degraded mode rather than a failure:

| Fails | What happens |
|---|---|
| Redis | A miss, counted as `error`; the query still answers |
| Reranker (cold or down) | The fused order answers; counted as fallback `fused` and named in the response; after a failure the reranker is skipped for a cooldown, so only one query waits the timeout ([L006](/posts/projects/rag-platform/lessons-learned/#lesson-l006)) |
| Hybrid refused by Qdrant | Done again dense; fallback `dense` |
| Chat model | Passages come back with `answer_error: model_unavailable` |
| Qdrant | 503 `store_unavailable` |
| An index run | The next run does it again; the commit is recorded only when a run finishes |

Neither Qdrant nor Redis is backed up (ADR 0011): both are rebuildable. Recovery for `ops` is a full re-index, about
12 minutes for the blog (694 s on the first run). The `personal` space is the exception: its source of truth is the
hub's database, and the collector's outbox can replay it.

## Architectural decision records
{: #architectural-decision-records }

The engine's decisions are in the Cloudutsuk Platform's ADR log, published in
[its ADR post](/posts/projects/cloudutsuk-platform/architecture-decision-records/). These are the ones that shape
this project:

| ADR | Decision | Status |
|---|---|---|
| [0010](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0010) | Local LLM serving with vLLM on the DGX; model choice and memory budget | Accepted |
| [0011](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0011) | Qdrant for vectors and Redis for the semantic cache (amended: one collection per space, redis-py instead of RedisVL) | Accepted |
| [0051](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0051) | Scale idle model servers to zero with KEDA | Accepted |
| [0143](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0143) | One RAG engine for the platform, with an ops space and a personal space | Accepted |
| [0144](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0144) | First version: state in the index, tokens per realm, a server-built personal filter (amended: hybrid, rerank client, `ops` cache) | Accepted |
| [0145](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0145) | A reranker on the gpu cluster, an `ops` debug output and an operator console | Proposed |
| [0149](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0149) | Keep the custom engine after measuring Haystack against it (planned as 0146) | Accepted |
| [0152](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0152) | Playbooks and platform skills: two kinds of runbook document in two folders, with one front matter | Accepted |

ADR 0149 settled the engine on 2026-12-13, so ADR 0145 can now be accepted; it stays proposed until I accept it,
although its reranker part is live: the reranker passed the gate the ADR set for it.

## Checklist
{: #checklist }

- [x] System diagram of the live `ops` space
- [x] Every store, model and service named with where it runs
- [x] Degraded mode for each dependency written down
- [x] ADRs linked from one table
- [ ] Load target and a load test
- [x] ADR 0149 written and accepted (2026-12-13: keep the custom engine)
- [ ] ADR 0145 accepted with the measured numbers
- [ ] The `personal` space's second Qdrant placed and sized

{% include project-nav.html %}
