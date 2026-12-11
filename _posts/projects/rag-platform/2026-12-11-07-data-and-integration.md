---
layout: post
title: "RAG Platform: Data and Integration"
date: 2026-12-11 00:07:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, Data, Integration]
description: "What the RAG engine stores, who owns it, how an incremental run decides what to embed, and why the index is its own state with no database beside it."
project: rag-platform
project_step: 7
image:
  path: /assets/img/projects/rag-platform/07-data-and-integration.webp
  alt: "RAG Platform: Data and Integration - Projects hero image"
---

The first full index of the blog took 694 seconds and wrote 11,160 chunks. Every run after that should cost almost
nothing, and the reason is a data decision: a chunk is identified by its own text, so an edited paragraph changes
one chunk, and the index records its own state instead of keeping a table beside it that could disagree.

<!-- more -->

{% include project-nav.html %}

## Data ownership and classification
{: #data-ownership-and-classification }

| Data | Owner | Class | Where |
|---|---|---|---|
| Blog posts | The blog (public) | Public | `ops` collection |
| Later: ADRs, runbooks, READMEs, wardens RCAs | The platform | Internal | `ops` collection (tasks 090, 103) |
| Family records' text | The Personal Assistant's database | Identity, financial, health, content, public, else masked | `personal` collection, its own Qdrant |
| Cached `ops` responses | The engine | Internal, derived | Redis, 24 hours |
| Golden set | The engine | Public (questions about public posts) | The engine's repository |

The engine never owns personal data: the hub is the source of truth and the engine holds a derived, searchable
copy that a purge removes. Every `ops` source is public or internal today; a restricted one needs an `access` field
and a caller-role filter first (task 105).

## Data retention and deletion
{: #data-retention-and-deletion }

- `ops` points live as long as their document: a post deleted, renamed or turned into a draft loses all its points on
  the next run.
- Cache entries expire after 24 hours, and a new index version makes old entries unreachable at once. Redis also
  evicts least recently used entries under its 1 GB cap.
- `personal` points are deleted by key or purged by person or workspace through the push API, idempotently.
- Nothing is archived. Both stores are rebuildable, so retention is "as long as the source says so".

> **TODO:** The retention the Personal Assistant promises its users, so the purge path can be tested against it.
{: .prompt-warning }

## Database schema and migrations
{: #database-schema-and-migrations }

There's no relational database. The "schema" is the collection's vector config and payload indexes, and migrations
are versions written into every point:

| Version | Raised when | What the next run does |
|---|---|---|
| `CHUNKER_VERSION` | Splitting rules change | Re-embeds everything (it's part of every chunk hash) |
| `SPARSE_VERSION` (`bm25-1`) | Tokenizer or BM25 parameters change | Rewrites every sparse vector, dense vectors kept, no embedding calls |
| Embedding model and version | The model changes | Re-embeds everything |

The hybrid migration is the example I'm proudest of: the live collection got its `sparse` slot in place (Qdrant
1.19's `create_vector_name`), and the first run of the new version wrote 11,159 sparse vectors in 37 seconds in a
test, with zero embedding calls and every dense vector unchanged (200 of 200 sampled).

## Data validation and quality
{: #data-validation-and-quality }

{% include flow-anim.html id="projects/rag-platform/indexing-run" %}

What keeps the index correct:

- Point ids are UUIDv5 of space, source, document, chunk hash and occurrence, so a rerun can't duplicate a chunk.
- The commit is recorded only when a run finishes; a run that failed half-way is redone by the next one.
- `rag-api` reads the state points as the index version, at most every 30 seconds.
- The golden set is the quality check of the data as a whole: if a chunking change hurts recall, it shows.

The sparse side has its own quality rule: the average length in BM25 is fixed at 85 words (the blog's mean was 86 on
2026-12-11) instead of recomputed, because a moving average would make every point stale on every run.

## Import and export requirements
{: #import-and-export-requirements }

Import is pull or push. Pull sources implement three methods (`revision()`, `list()` with hashes known without
loading, `load()`); the first plugin, `git-markdown`, reads a local checkout or a public GitHub repository over the
API. PDF and Office files wait for a Docling parse job that writes Markdown first (task 104). Push is the
`personal` API only.

Export isn't a feature: an index is rebuilt from its sources, never exported. For `personal`, "export my data"
belongs to the hub, which has the originals.

## External systems and third-party integrations
{: #external-systems-and-third-party-integrations }

| System | Used for | Failure behaviour |
|---|---|---|
| GitHub API | Reading the blog's tree and changed posts | The run fails and the next one retries |
| LiteLLM | Embeddings, rerank, chat (local vLLM behind it) | Embedding failure is a 503; rerank falls back to fused; chat gives passages without an answer |
| Qdrant | Vectors and state | 503 `store_unavailable` |
| Redis | Answer cache | A miss |
| Keycloak | Token keys (JWKS) | Calls refused with 401 |
| OTLP collector to Phoenix | `ops` spans (built, deploys with the app move) | Spans dropped, query unaffected |

## Event and messaging contracts
{: #event-and-messaging-contracts }

There's no message broker. The one asynchronous contract is the hub's outbox: after each committed page, the
collector gets the keys of changed and deleted records, sends upserts and deletes, and keeps a key until
`rag-ingest` accepts it. Every call is idempotent, so sending twice is safe; a 503 means "keep it and try again".
Re-index now is an HTTP call that returns 202 and runs in the background, one run at a time.

## Backup and restore strategy
{: #backup-and-restore-strategy }

None for the engine's stores, on purpose (ADR 0011): Qdrant and Redis are rebuildable. Restore for `ops` is a full
re-index (about 12 minutes for the blog on the first run), for Redis an empty cache. What is backed up is what can't
be rebuilt: the sources (Git), the secrets (OpenBao) and the configuration (Git).

The `personal` space follows the same rule, because the hub's database is backed up and its collector can replay.

> **TODO:** Has a full rebuild of `ops` from an empty Qdrant been timed since hybrid? The 694 s figure is the dense
> first run.
{: .prompt-warning }

## Data migration and reconciliation
{: #data-migration-and-reconciliation }

Two migrations so far, both without downtime: dense-only to hybrid (sparse slot added in place, no re-embedding),
and the planned move of Qdrant and Redis to the project's own Argo CD repository, which adopts the running
workloads without touching them, stateful last, because a Qdrant restart costs a full re-index. Reconciliation is
built in: each run compares the source's hashes with the points' hashes and fixes the difference.

## Checklist
{: #checklist }

- [x] Every store's owner and class written down
- [x] Versions in every point make migrations explicit
- [x] Runs are idempotent and resumable
- [x] Hybrid migration done in place with no re-embedding
- [ ] A timed full rebuild of `ops` since hybrid
- [ ] Retention for the `personal` space agreed with the hub
- [ ] Platform docs added as `ops` sources (task 090)

{% include project-nav.html %}
