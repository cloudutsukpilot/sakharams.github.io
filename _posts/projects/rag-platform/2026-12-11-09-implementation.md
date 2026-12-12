---
layout: post
title: "RAG Platform: Implementation"
date: 2026-12-11 00:09:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, Implementation]
description: "How the RAG engine was built stage by stage: the first version, hybrid search with BM25 in our own code, the answer cache, the reranker and the debug output."
project: rag-platform
project_step: 9
image:
  path: /assets/img/projects/rag-platform/09-implementation.webp
  alt: "RAG Platform: Implementation - Projects hero image"
---

The engine went from README stubs to a live service with hybrid search, a reranker and a cache in about two days,
and the speed came from saying no: no framework, no new database, no stage without a number. This post is how each
piece was built and what it pulled in.

<!-- more -->

{% include project-nav.html %}

## Sprint or iteration planning
{: #sprint-or-iteration-planning }

No sprints. The plan is in weeks for one person, and each task is small enough for one pull request. The review of
2026-12-10 set the order: baseline and hybrid in week 1, debug output in week 2, rerank and the engine choice in
weeks 3 and 4, console in weeks 4 to 6, evals in weeks 6 and 7, consumers from week 8. Reality ran ahead on the
early weeks: hybrid, cache and the reranker were all live by 2026-12-11, because their code had been written and
measured alongside the first version.

## Feature development
{: #feature-development }

| Feature | Built as | Pulled in |
|---|---|---|
| Incremental ingest | Commit, then document hash, then chunk hash; the state point | Nothing: qdrant-client and httpx |
| Dense retrieval with citations | `search()` over one `SpaceBackend` | The query instruction of the embedding model |
| Hybrid | `sparse.py` (88 lines, same file in both services), Qdrant prefetch plus RRF | Qdrant's `idf` modifier, no new package |
| Answer cache | `cache.py`: exact hash, then Redis vector search | redis-py on Redis 8's Query Engine |
| Reranker | `GatewayReranker` on LiteLLM's `/v1/rerank` | A model server in `gpu`, no new package |
| Debug output and spans | One `Stages` record of what an `ops` query did | Our own OTLP/HTTP client on httpx |

The hybrid query is a single Qdrant call:

```python
backend.client.query_points(
    backend.collection,
    prefetch=[
        q.Prefetch(query=vector, using="dense", filter=filter_, limit=depth),
        q.Prefetch(query=q.SparseVector(indices=indices, values=values),
                   using="sparse", filter=filter_, limit=depth),
    ],
    query=q.FusionQuery(fusion=q.Fusion.RRF),
    query_filter=filter_, limit=limit, with_payload=True,
)
```

## API and UI implementation
{: #api-and-ui-implementation }

`rag-api` is one FastAPI app with one real route, `POST /query`, split inside into `ops_query` and
`personal_query`, which share no state: the cache, the tracer and the debug record exist only on the `ops` path.
The reranker is called with the 20 fused candidates and must return exactly 20 scores; anything else (an error, a
timeout, a wrong count) keeps the fused order.

The UI is `rag-console` (Phase 7, live since 2026-12-12): a small FastAPI backend-for-frontend and one static
page. It signs the operator in through Keycloak, keeps the session server-side with only a random id in the
cookie, and calls `rag-api` and `rag-ingest` with its own service token. The page has a playground that shows one
`ops` query through every stage, the sources with "Re-index now", the runs and a health overview.

## Database and infrastructure implementation
{: #database-and-infrastructure-implementation }

Qdrant and Redis were already deployed in `ai` as Phase 5 step 2 of the platform roadmap, each on a static volume
with a network policy that admits only the `rag` namespace. The engine added the collection layout (named vectors,
payload indexes, the tenant index for `personal`), the CronJob for the six-hour run, and the reranker's model
server in `gpu`: Qwen3-Reranker-0.6B on vLLM, a 0.06 GPU-memory slice, scaled to zero by KEDA after 15 idle
minutes. The CronJob first carried a `timeZone` the cluster refused
([L001](/posts/projects/rag-platform/lessons-learned/#lesson-l001)).

## Integration development
{: #integration-development }

- **Keycloak:** `configure-realm.sh` adds the audiences, roles and two service-account callers; `smoke.sh` proves
  them end to end. The smoke test first looked hung while the embedding model started from zero
  ([L003](/posts/projects/rag-platform/lessons-learned/#lesson-l003)).
- **LiteLLM:** `configure.sh` makes one key per service, limited to its models, stored in OpenBao
  ([L002](/posts/projects/rag-platform/lessons-learned/#lesson-l002)).
- **vLLM:** the reranker was meant to be bge-reranker-v2-m3; it runs on a code path that crashes in the pinned
  build, so Qwen3-Reranker went in with the same score
  ([L005](/posts/projects/rag-platform/lessons-learned/#lesson-l005)).
- **Personal Assistant:** the push API and the scope contract are built and tested; they switch on with the hub's
  own deployment.

## Technical debt tracking
{: #technical-debt-tracking }

| Debt | Why it exists | Paid by |
|---|---|---|
| Four modules duplicated in both services | No internal package to version | A shared package if they grow |
| A cold reranker holds a query for 10 s and reports `fallback: null` | The timeout covers cold starts too | Paid 2026-12-12 (task 094): a cooldown after a failure and `fallback: fused` in the response, checked live ([L006](/posts/projects/rag-platform/lessons-learned/#lesson-l006), [L009](/posts/projects/rag-platform/lessons-learned/#lesson-l009)) |
| The model arbiter's size for the reranker is an estimate (10 GB) | Not measured from a real memory drop yet | Task 093 |
| Golden-set baseline report not committed | The run needs the cluster | Phase 2 step 2 |
| Workloads still deployed from the platform's GitOps repository | Waiting for build-image to promote to a project's apps repository | Phase 6 step 3 |
| A query after the embedding model scaled to zero waits about 75 s | Scale to zero saves GPU memory; the reranker's fallback can't cover the embedding step | Task 115: keep the query embedding warm or fall back to BM25 alone ([L003](/posts/projects/rag-platform/lessons-learned/#lesson-l003)) |
| The embedding server pins no model revision | So the "version" on every point is the model id | A pinned revision |

## Code reviews
{: #code-reviews }

Every change is a pull request with a task behind it, and retrieval changes carry their golden-set numbers. With one
person, review is a checklist: does the `personal` path stay untouched, does a new stage have a fallback and a
metric, is the doc updated in the same change. The tests that read logs, Redis and spans for personal text are the
reviewer I trust most.

## Developer documentation
{: #developer-documentation }

`docs/rag-engine.md` is the contract: spaces, collections, payloads, search modes, the cache, the debug output, who
may call, and the hub contract with its alternatives not taken. The service READMEs carry settings, output shapes and
the golden-set instructions. The Argo CD app READMEs say what the first sync creates and what must exist first.

## Checklist
{: #checklist }

- [x] Each stage built behind a setting with a fallback
- [x] No new framework; redis-py is the only package a later stage added
- [x] Debt listed with who pays it
- [x] Cold reranker fallback fixed
- [ ] Arbiter size measured
- [ ] Baseline report committed

{% include project-nav.html %}
