---
layout: post
title: "RAG Platform: Quality Assurance"
date: 2026-12-11 00:10:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, QA, Testing]
description: "How the RAG engine is tested, from 152 unit tests to a 52-question golden set, and every before and after metric measured so far, dated."
project: rag-platform
project_step: 10
mermaid: true
image:
  path: /assets/img/projects/rag-platform/10-quality-assurance.webp
  alt: "RAG Platform: Quality Assurance - Projects hero image"
---

Every retrieval change in this project has to come with a number, and the number comes from a golden set: real
questions, each with the one post it must be answered from. It's what turned "hybrid search should help" into
"MRR@10 went from 0.768 to 0.896", and what let the reranker stay on. The dated history of those numbers is at the
end of this post, in [Metrics: before and after](#metrics-before-and-after), and every new run adds a row.

<!-- more -->

{% include project-nav.html %}

## Unit testing
{: #unit-testing }

About 150 pytest tests across both services (152 on 2026-12-11), all without a cluster: fakes for the gateway,
qdrant-client's in-memory mode for Qdrant.

| Area | What's tested |
|---|---|
| Chunking | Headings, packing, code blocks kept whole, noise lines dropped |
| Indexer | Commit, document and chunk-hash decisions; deletes; the sparse migration without embedding calls |
| Sparse | Tokenizer, BM25 weights, the two copies identical |
| Tenancy | Every way a `personal` scope can be incomplete, contradictory or for another user |
| Cache | Exact and similar hits, scopes, nothing stored on fallback, Redis down is a miss |
| Debug and tracing | Stages recorded for `ops`; nothing for `personal` |

## Integration testing
{: #integration-testing }

`rag-api`'s tests index with the real `rag-ingest` code, end to end, into an in-memory Qdrant, so the two services'
contract is tested as it runs. Two opt-in integrations use real infrastructure: a real Redis 8 for the cache's vector
search (`RAG_TEST_REDIS_URL`), and the golden set against the real embedding model, through the gateway or with
local weights (`RAG_GOLDEN_*`).

## Contract testing
{: #contract-testing }

The contract between the services is enforced by a test that fails when the shared modules (`schema`, `auth`,
`embeddings`, `sparse`) differ between them: if `rag-ingest` tokenized a word differently from `rag-api`, BM25 would
silently stop matching. The contract with callers is the design doc and the request model with unknown fields
forbidden. The hub contract (scope fields, idempotent push) is tested from the engine's side; the hub tests its own.

## End-to-end testing
{: #end-to-end-testing }

`smoke.sh` is the live end-to-end test: real tokens for each caller, then the real endpoints. Right token, 200;
each caller's token at the other service, 401; no token, 401. It changes nothing (no re-index) and prints no secret,
token or answer. Its first run looked hung, and wasn't
([L003](/posts/projects/rag-platform/lessons-learned/#lesson-l003)).

## Regression testing
{: #regression-testing }

The golden set is the regression suite for quality: 52 questions (24 `keyword`, 28 `semantic`, plus topic tags),
each written from a post read in the blog's repository, scored as recall@5 and MRR@10 overall and per tag. Today it
runs by hand before a retrieval change; Phase 8 runs it nightly against the live index and alerts on a drop below the
accepted baseline.

## Performance and load testing
{: #performance-and-load-testing }

What's measured: warm latency of `POST /query` without an answer, 40 queries per mode, against ADR 0145's gate of
1.5 s at p95 (numbers below), and cold starts of the models. What isn't: concurrent load.

> **TODO:** A load test (say, 10 concurrent callers for 5 minutes) once a consumer exists, to find where one pod of
> `rag-api` and the shared models saturate.
{: .prompt-warning }

## Security testing
{: #security-testing }

The isolation rules are unit tests: a `personal` query without a workspace is refused; a token from the wrong realm
is refused; a scope for another user is refused; a `personal` query with `debug` is a 400 before anything is
searched; a `personal` query, answered or refused, leaves nothing in Redis, logs or spans, even next to `ops`
traffic. The image gate runs SAST, dependency and Trivy scans on every build.

## Accessibility testing
{: #accessibility-testing }

Nothing to test yet: there's no UI. When the console arrives, I'd run axe on each view and check keyboard-only use of
the playground and the stage tables.

## Compatibility testing
{: #compatibility-testing }

The compatibility that matters is between versions of the index and the code. Every point carries the embedding
model, chunker and sparse versions, and a test proves that a dense-only collection from the first version gets its
sparse slot and vectors without re-embedding. Qdrant 1.19 is the minimum (for `create_vector_name`).

## User acceptance testing
{: #user-acceptance-testing }

For now I'm the user. Acceptance is the task's "Done when" checked live: a repeated question hits the cache, a
default query answers `hybrid_rerank`, the gate's numbers are met.

> **TODO:** Who accepts the portal chat and `mcp-rag` answers once they exist: a sample of real questions from
> operators, or the agents' eval cases?
{: .prompt-warning }

## Test data and test environment management
{: #test-data-and-test-environment-management }

The test data is public: the blog. The golden file names the blog's commit its questions were written against, and
each run's report records the commit, the chunk count and the models, so a score is always tied to an index. Test
environments are throwaway: an in-memory Qdrant in CI, a scratch Qdrant 1.19.1 server for offline runs with local
weights, and the live index (read-only) for gateway runs.

## Metrics: before and after
{: #metrics-before-and-after }

Every measurement so far, newest last. New runs append rows; nothing here is edited after the fact.

**Retrieval quality.** recall@5: the expected post is among the first five passages. MRR@10: the mean of 1/rank of
the expected post within the first ten.

| Date | Run | Set | Mode | recall@5 | MRR@10 |
|---|---|---|---|---|---|
| 2026-12-11 | Offline, local weights, whole blog (11,159 chunks) | 28 questions | `dense` (first version) | 0.893 | 0.768 |
| 2026-12-11 | same | 28 | `hybrid` | 1.000 | 0.896 |
| 2026-12-11 | same | 28 | `hybrid` + MiniLM-L6 on CPU | 1.000 | 0.938 |
| 2026-12-11 | same | 28 | `hybrid` + bge-reranker-v2-m3 | 1.000 | 0.982 |
| 2026-12-11 | same | 28 | `hybrid` + Qwen3-Reranker-0.6B | 1.000 | 0.982 |
| 2026-12-11 | Live, through the gateway | 52 questions | `hybrid` | 0.942 | 0.848 |
| 2026-12-11 | Live, through the gateway | 52 | `hybrid_rerank` (Qwen3-Reranker-0.6B) | 0.981 | 0.933 |
| 2026-12-12 | First nightly eval job, live index (12,168 chunks): **the baseline** | 52 | `dense` | 0.827 | 0.736 |
| 2026-12-12 | same | 52 | `hybrid` | 0.962 | 0.852 |
| 2026-12-12 | same | 52 | `hybrid_rerank` (deployed) | 0.981 | 0.933 |

```mermaid
xychart-beta
    title "MRR@10 on 28 golden questions, offline (2026-12-11)"
    x-axis ["dense", "hybrid", "+MiniLM", "+bge-v2-m3", "+Qwen3"]
    y-axis "MRR@10" 0.7 --> 1.0
    bar [0.768, 0.896, 0.938, 0.982, 0.982]
```

The 52-question set adds 24 questions to the first 28 (ADR numbers and error strings among them) and ran through the
live gateway against the live index, so its scores aren't comparable with the offline rows: compare modes within a
run, not across runs. Where the reranker helped most, per tag on the live set:

| Tag | MRR@10 `hybrid` | MRR@10 `hybrid_rerank` |
|---|---|---|
| `semantic` | 0.717 | 0.875 |
| `projects` | 0.778 | 0.944 |
| `ai` | 0.786 | 0.964 |

**Latency** (2026-12-11, warm, `POST /query` without an answer, 40 queries per mode):

| Mode | p95 | Gate |
|---|---|---|
| `hybrid` | 0.07 s | |
| `hybrid_rerank` | 0.17 s | under 1.5 s, passed |

**Indexing:**

| Date | What | Result |
|---|---|---|
| 2026-12-10 | First full index of the blog, dense | 1,173 documents, 11,160 chunks, 694 s |
| 2026-12-11 | Sparse vectors added in place (test run) | 11,159 chunks, 37 s, 0 embedding calls, dense vectors unchanged |

**Reranker serving** (2026-12-11): first call through LiteLLM from zero 73 s; weights 1.12 GiB loaded in 16.7 s;
KV cache 5.17 GiB.

**Answer cache threshold** (2026-12-11, same embedding model): three paraphrases of golden questions scored 0.943,
0.950 and 0.956 and hit at the 0.92 threshold; the two most similar *different* golden questions scored 0.880 and
missed. The margin is thin: two questions on the same topic that differ in one detail could share an answer, so
`RAG_OPS_CACHE_SIMILARITY` goes up if that's ever seen.

**The nightly eval's first run** (2026-12-12, the job in the cluster, started by hand before its first scheduled
night). Its result is now the committed baseline the nightly runs and the regression alert compare with.

| Mode | recall@5 | MRR@10 | hit@1 | MRR@10 `keyword` | MRR@10 `semantic` |
|---|---|---|---|---|---|
| `dense` | 0.827 | 0.736 | 0.692 | 0.972 | 0.533 |
| `hybrid` | 0.962 | 0.852 | 0.769 | 1.000 | 0.724 |
| `hybrid_rerank` | 0.981 | 0.933 | 0.885 | 1.000 | 0.875 |

```mermaid
xychart-beta
    title "MRR@10 on 52 golden questions, live (2026-12-12)"
    x-axis ["dense", "hybrid", "hybrid_rerank"]
    y-axis "MRR@10" 0.6 --> 1.0
    bar [0.736, 0.852, 0.933]
```

The live hybrid and rerank numbers match the previous day's manual run to the third decimal, so the job measures
what the manual run did. Keyword questions are solved by every mode past dense; the semantic ones are where each
stage earns its place.

**Faithfulness** of the deployed mode's answers, judged by the local chat model (`qwen3.6-35b-a3b`): **0.95** over
51 answers, one declined because the passages didn't hold the answer. 0.967 on keyword questions, 0.936 on
semantic ones; 14 answers scored under 1, the lowest 0.571. The run took 11 minutes, most of it the chat model
starting from zero and writing 51 answers, then 51 more passes as the judge.

**How much a number moves on its own:** a second run an hour later, with nothing changed, gave `hybrid_rerank`
MRR@10 0.920 (0.933 before), `hybrid` 0.858 (0.852) and faithfulness 0.955 (0.95): about a point of noise from the
reranker and the judge. The alert's margins (0.05 for retrieval, 0.10 for faithfulness) sit well above it.

**The forced regression:** a drill run that narrows every query to a source that doesn't exist scored 0 in every
mode; the regression alert went pending, fired five minutes later in Alertmanager and Slack (one alert per mode,
measure and tag: 18), and resolved when the next normal run pushed the usual scores.

**Haystack against the custom engine** (2026-12-13, [ADR 0149](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0149)).
I rebuilt the `ops` path in Haystack 3.5 (heading splitter, fastembed's BM25, the hybrid retriever with RRF, the same
reranker and chat model through the gateway) and indexed the blog into a scratch collection beside the live one:
1,177 posts, 12,384 chunks, 114 s. Then both engines answered the 52 questions once per mode, with the same models,
the same Qdrant and the same scoring code. The custom engine read the live index of the same blog commit.

| Mode | recall@5 custom | recall@5 Haystack | MRR@10 custom | MRR@10 Haystack | hit@1 custom | hit@1 Haystack |
|---|---|---|---|---|---|---|
| `dense` | 0.827 | 0.808 | 0.736 | 0.750 | 0.692 | 0.692 |
| `hybrid` | 0.942 | 0.942 | 0.843 | 0.865 | 0.750 | 0.808 |
| `hybrid_rerank` | 0.981 | 0.981 | 0.933 | 0.933 | 0.885 | 0.885 |

| Measure | Custom | Haystack |
|---|---|---|
| Faithfulness of the answers (`hybrid_rerank`, 50 of 52 scored) | 0.941 | 0.977 |
| Warm p50 without an answer: `dense`, `hybrid`, `hybrid_rerank` | 30, 33, 248 ms | 32, 28, 162 ms |
| Warm p50 and p95 with an answer | 3.07 s, 12.1 s | 2.60 s, 3.76 s |
| Process memory, import time | 118 MB, 0.46 s | 937 MB, 1.14 s |
| Editing one paragraph of a post | That chunk embedded again | Every chunk of the post embedded again, the old ones left behind |
| Code owned for full parity | 3,830 lines | about 3,490 (9% less) |
| Packages, installed size | 32, 111 MB | 77, 264 MB |
| Known CVEs | 0 | 0 |
| Major releases in a year | 1 | 9 across Haystack and its two integrations |

Quality and latency come out level: the reranker hides the small differences of the stages before it, the
reranker's GPU was shared during the run, and one pass of the judge moves a few points (the custom engine's two
nightly runs gave 0.950 and 0.969). What decides it is the rest: about a tenth less code instead of a third, and
every personal-space rule left to my code anyway, two of them against the framework's defaults (a runtime filter
replaces the tenant filter; the pipeline span carries the question). ADR 0149 keeps the custom engine (accepted 2026-12-13).
Haystack's `hybrid` put more posts first, with its own chunker and a stemming BM25: that's worth a measured try
inside the custom engine, not a reason to switch, so each is now a backlog measurement on a scratch collection.

**Haystack's two differences, tried one at a time** (2026-12-13). I put each behind a setting in the custom engine,
built a scratch collection beside the live one for each (the same blog commit), and asked the 52 questions three
times per mode against both, with each question's embedding shared, so only the one difference changed. The
heading chunker cuts each section into 220-word runs (11,933 chunks against 12,317, the whole blog embedded in
141 s); the stemmer stems the keyword side as fastembed's BM25 does, with the dense vectors copied unchanged.
Mean of three passes, recall@5 / MRR@10 / hit@1:

| Mode | Ours | Heading chunker | Stemming BM25 |
|---|---|---|---|
| `dense` | 0.808 / 0.734 / 0.692 | 0.788 / 0.756 / 0.712 | same vectors |
| `hybrid` | 0.942 / 0.855 / 0.782 | 0.955 / 0.877 / 0.827 | 0.942 / 0.859 / 0.795 |
| `hybrid_rerank` (deployed) | **0.981 / 0.920 / 0.865** | 0.962 / 0.910 / 0.865 | 0.981 / 0.920 / 0.865 |
| `hybrid_rerank`, `semantic` only | 0.964 / 0.875 / 0.786 | 0.929 / 0.833 / 0.750 | 0.964 / 0.875 / 0.786 |

The rule, written before the run: keep a candidate only if the deployed mode gains MRR@10 by more than the spread
between passes, recall@5 drops nowhere and no question type loses more than 0.02. The chunker is what gave Haystack
its `hybrid` lead, but behind the reranker it loses one `semantic` question from the top 10; the stemmer changes no
rank after the reranker and moves `hybrid` by less than the spread (0.011 to 0.014). Both stay off.

**Playbooks and platform skills, the `skill` set** (2026-12-15, the first run that found the documents). Phase 10
put twelve documents into `ops`: six generic playbooks, each linked to the platform skill that explains the exact
GitOps change, in the two runbook folders of the platform's GitOps repository ([ADR 0152](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0152)).
The first pair is "Pod OOMKilled" with "Raise an app's memory limit"; the other five were picked by how many alerts
reached Slack between 2026-11-28 and 2026-12-14 (2,238 firing notifications over 66 alert names): scrape target
down, CI job slow or waiting for a runner, log volume too high, model down or slow, and job failed. A skill only
explains: a wardens agent may open a *draft* pull request from it, and I merge it ("explain, then PR").

The set has 18 questions, three per pair: a symptom in the reader's words and an alert name, both expecting the
playbook, and a how-do-I change, expecting the platform skill. It is scored as a set of its own beside the 52 blog
questions, with its own baseline, so the blog's numbers above stay comparable. One manual run of the nightly job
against the index with all twelve documents:

| Mode | recall@5 | MRR@10 | hit@1 | Not in the first ten |
|---|---|---|---|---|
| `dense` | 0.611 | 0.458 | 0.333 | 6 of 18 |
| `hybrid` | 0.944 | 0.642 | 0.389 | 0 (one at rank 7) |
| `hybrid_rerank` (deployed) | **1.000** | **0.801** | **0.722** | 0 |

```mermaid
xychart-beta
    title "MRR@10 on 18 skill questions, live (2026-12-15)"
    x-axis ["dense", "hybrid", "hybrid_rerank"]
    y-axis "MRR@10" 0.4 --> 1.0
    bar [0.458, 0.642, 0.801]
```

By what the question starts from, recall@5 / MRR@10 / hit@1 (six questions each):

| Question | `dense` | `hybrid` | `hybrid_rerank` |
|---|---|---|---|
| Symptom (expects the playbook) | 0.667 / 0.417 / 0.167 | 1.000 / 0.639 / 0.333 | 1.000 / 0.764 / 0.667 |
| How do I (expects the skill) | 0.500 / 0.500 / 0.500 | 1.000 / 0.722 / 0.500 | 1.000 / 0.875 / 0.833 |
| Alert name (expects the playbook) | 0.667 / 0.458 / 0.333 | 0.833 / 0.565 / 0.333 | 1.000 / 0.764 / 0.667 |

These documents are much harder than blog posts: every mode scores lower than on the blog set, and the gap between
modes is wider. Dense alone missed a third of them outright; the keyword side brought back every how-do-I and symptom
question, but one alert-name question stayed out of the first five and four of the six weren't first; only the
reranker put every document in the first five and the right one first in most cases ([L021](/posts/projects/rag-platform/lessons-learned/#lesson-l021), [L022](/posts/projects/rag-platform/lessons-learned/#lesson-l022)).
Its scores go to Grafana under the `skill` tag, and the regression alert doesn't read them yet
([L023](/posts/projects/rag-platform/lessons-learned/#lesson-l023)).

The nightly job adds to this from now on; I'll add a row here when a number moves, not every night.

## Checklist
{: #checklist }

- [x] Unit and end-to-end tests for every isolation rule
- [x] A golden set with per-tag scores
- [x] Every retrieval change measured before and after, dated
- [x] Latency gate measured
- [ ] Baseline report committed
- [ ] Nightly eval job and alerts (Phase 8)
- [ ] Load test
- [ ] Faithfulness of answers measured, not only retrieval

{% include project-nav.html %}
