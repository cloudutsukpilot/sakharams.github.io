---
layout: post
title: "RAG Platform: Product Planning"
date: 2026-12-11 00:03:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, Planning, Roadmap]
description: "The RAG engine's roadmap as measured stages: first version, hybrid and cache, golden set, reranker, debug output, engine choice, console, evals and consumers."
project: rag-platform
project_step: 3
image:
  path: /assets/img/projects/rag-platform/03-product-planning.webp
  alt: "RAG Platform: Product Planning - Projects hero image"
---

The plan for this engine came out of a review on 2026-12-10 with one blunt conclusion: keep the two small services,
adopt no RAG framework or all-in-one platform yet, and add one stage at a time, each kept only if the golden set
says it helps. Then the owner (me) added a twist: measure Haystack against the custom engine before building
anything on top of it. This post is the roadmap that came out of that, and it's the source of truth for every
step's status.

<!-- more -->

{% include project-nav.html %}

## Product roadmap
{: #product-roadmap }

Phase 0 is the platform roadmap's Phase 5 steps 3 and 4 (`rag-ingest` and `rag-api`), which became this project on
2026-12-10. The rest are the phases of the engine's own plan: phases 1 to 9 are its first plan phase, and phase 10
is its second (playbooks and platform skills, planned 2026-12-14).

| Phase | Delivers | Needs | Status |
|---|---|---|---|
| 0. First version | `rag-ingest` and `rag-api` with two spaces, dense retrieval with citations, `ops` live in `ai` | Qdrant, LiteLLM, Keycloak | Done (2026-12-10) |
| 1. Hybrid and cache | BM25 sparse vectors added in place, RRF, hybrid as default; the `ops` answer cache in Redis | 0 | Done (2026-12-11) |
| 2. Golden set and baseline | About 50 `ops` questions tagged and scored per tag; the live baseline; platform docs as sources | 1 | In progress (baseline committed 2026-12-12) |
| 3. Reranker | `vllm-rerank` in `gpu` behind LiteLLM; `hybrid_rerank` the `ops` default past its gate | 2 | Done (default since 2026-12-11; two follow-ups open) |
| 4. Debug output and spans | `"debug": true` for `ops`; OpenInference spans to Phoenix, `ops` only | 1 | In progress (spans live 2026-12-14; ADR 0145 waits on the owner) |
| 5. Engine choice | Haystack rebuilt on the same Qdrant, models and set; one engine kept (ADR 0149) | 2, 3 | Done (2026-12-13: kept the custom engine, ADR 0149 accepted) |
| 6. Own project and moves | Three repositories; code, plan, workloads and secrets moved | none | In progress |
| 7. RAG console | Read-only ingest endpoints, a backend-for-frontend, the app, live traffic | 4, 5 | Done |
| 8. Evals and alerts | Nightly golden-set run and faithfulness to Mimir; quality and staleness alerts | 2 | Done (2026-12-13) |
| 9. Consumers | `mcp-rag` for the wardens agents, the portal chat, Hermes, wardens RCAs, playbooks and platform skills as sources; Keycloak in front of the Qdrant dashboard | 5 | In progress (steps 3 and 4 done 2026-12-13, step 2 on 2026-12-14) |
| 10. Playbooks and platform skills | Generic playbooks linked to platform skills that name the exact GitOps change, indexed in `ops` with their kind and clusters, scored in the golden set, a catalogue page in the console, and a wardens agent that turns a skill into a draft pull request | 2, 9 | In progress (format, six pairs and the catalogue page merged, all twelve documents reviewed and indexed, and the `skill` questions scored live by 2026-12-15; the filters' live check and the wardens draft pull request are left) |

### Phase 0 steps
{: #phase-0-steps }

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 1 | `rag-ingest` first version: source plugins (`git-markdown` with the blog first), incremental runs by commit, document and chunk hash, the `personal` push API | homelab-services (now rag-platform) | Re-index now picks up a new post | Done (2026-12-10) |
| 2 | `rag-api` first version: dense retrieval with citations and an optional answer for `ops`, the server-built `personal` filter | homelab-services (now rag-platform) | A blog question is answered with citations | Done (2026-12-10) |
| 3 | Gateway keys: one LiteLLM key per service, limited to its models, stored in OpenBao by a re-runnable script | infra-local | `configure.sh --check` passes | Done (2026-12-10) |
| 4 | Keycloak callers: audiences `rag-ingest` and `rag-api`, roles `rag-reindex` and `rag-ops-query`, one service-account caller each, and a smoke test | infra-local | `smoke.sh` passes: 200 with the right token, 401 with the wrong audience or none | Done (2026-12-10) |
| 5 | Deploy in `ai`, namespace `rag`, `ops` only; the six-hour CronJob | homelab-gitops | The first run indexes the blog and a query answers | Done (2026-12-10: 1,173 documents, 11,160 chunks, 694 s) |
| 6 | The `personal` space on in the deployment: the hub's own Qdrant and its key, a gateway key per service limited to the embedding model with message logging off, the hub realm's callers; `rag-ingest` admits the hub's collector | homelab-gitops, infra-local | Both services log `spaces: ops, personal` | Done (2026-12-12); a first real record from the hub and a query from the hub API are left to the Personal Assistant project |

### Phase 1 steps
{: #phase-1-steps }

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 1 | BM25 sparse vectors computed in the services, IDF left to Qdrant, the `sparse` slot added to the live collection | rag-platform | The first run writes every chunk's sparse vector without one embedding call | Done (2026-12-11: 11,159 sparse vectors in 37 s, 0 embeddings, in a test run) |
| 2 | Hybrid retrieval: 20 dense and 20 sparse candidates fused by RRF, the default for `ops` | rag-platform, homelab-gitops | Golden set: hybrid at least dense's | Done (2026-12-11) |
| 3 | The `ops` answer cache in Redis 8: exact, then similar at 0.92, 24 h, scoped by the index version | rag-platform, homelab-gitops | The same question asked twice hits the cache | Done (2026-12-11, checked live); a hit and a miss each have their own trace since 2026-12-14 |

### Phase 2 steps
{: #phase-2-steps }

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 1 | The golden set grown from 28 to 52 questions, tagged `keyword` or `semantic` plus topics, scored per tag (task 089) | rag-platform | `evaluate()` reports every tag | Done (2026-12-10) |
| 2 | The live baseline: the set through the gateway against the live index, per mode, the report committed | rag-platform | `golden/baseline.yaml` committed | Done (2026-12-12: the nightly job's first run, see [the metrics](/posts/projects/rag-platform/10-quality-assurance/#metrics-before-and-after)) |
| 3 | Platform ADRs, runbooks and READMEs as `ops` sources (task 090): read with the same read-only GitHub App token as the blog, the files checked for secret values and personal data first | homelab-gitops | Runbook questions join the golden set and score | In progress (2026-12-13: the sources and the token's wiring are written; they go live once I create and install the read-only App) |
| 4 | The index run reads GitHub with a read-only App's installation token and waits out a spent rate limit until its reset, inside the job's deadline (task 117) | rag-platform, infra-local, homelab-gitops | Four scheduled index runs in a row complete | In progress (2026-12-13: the code is merged; the token waits on the App, see [L014](/posts/projects/rag-platform/lessons-learned/#lesson-l014)) |

### Phase 3 steps
{: #phase-3-steps }

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 1 | `vllm-rerank` in `gpu`: Qwen3-Reranker-0.6B, scaled to zero by KEDA, named in LiteLLM, admitted by the model arbiter (task 093) | homelab-gitops, infra-local | A rerank call through LiteLLM answers from zero | Done (2026-12-11: first call from zero 73 s); left: the arbiter's size from a measured drop |
| 2 | `hybrid_rerank` as the `ops` default and its gate (task 094) | homelab-gitops | MRR@10 at least hybrid's and warm p95 under 1.5 s | Done (2026-12-11: 0.933 against 0.848, p95 0.17 s; 2026-12-12: cold fallback checked live, one query bears the rerank timeout and the next answers in 0.06 s, [L009](/posts/projects/rag-platform/lessons-learned/#lesson-l009)) |
| 3 | Fixed KV caches for the embedding model and the reranker (8 GiB and 5 GiB), as for the chat model, so a neighbour loading on the shared memory at the same moment can't fail their start (task 121) | homelab-gitops | Both start with the fixed size and answer | Done (2026-12-14: profiled sizes from the logs 7.7 to 10.1 GiB and 4.8 to 5.9 GiB; both started side by side with the fixed size and answered) |
| 4 | A cold embedding model no longer holds an `ops` query: 5 s, then the BM25 sparse vector alone while a probe wakes the model; `personal` never falls back (task 115) | rag-platform, homelab-gitops | With the embedding model at zero a query answers in seconds and names the fallback; the golden set scored on the sparse path | In progress (deployed 2026-12-14; left: the live cold query and the golden-set numbers) |

### Phase 4 steps
{: #phase-4-steps }

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 1 | `"debug": true` for `ops`: dense, sparse, fused and reranked candidates with ranks, scores and timings; refused for `personal` (task 091) | rag-platform | A debug query shows every stage; a `personal` one is a 400 | Done (2026-12-12: a live `ops` debug query showed the dense, sparse, fused and reranked stages with timings, and a cache hit with no stages) |
| 2 | OpenInference spans for `ops` to Phoenix through the OTLP gateway, the trace id in the response, "View trace" in the console and the portal chat (operators only) | rag-platform, homelab-gitops, self-service-portal | One `ops` query visible in Phoenix | In progress (live 2026-12-14: traces seen in Tempo, with the gateway's own spans of the answer under ours; the owner's look in Phoenix is left) |
| 3 | ADR 0145 accepted with the measured numbers (task 092) | homelab-gitops | The ADR's status is accepted | In progress (proposed; ADR 0149 accepted 2026-12-13, so 0145 is next for the owner) |

### Phase 5 steps
{: #phase-5-steps }

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 1 | The `ops` path in Haystack on a spike branch: a scratch collection, same models, same reranker, telemetry off (task 107) | rag-platform | The prototype answers the golden set | Done (2026-12-13) |
| 2 | Both engines scored on quality, latency, ingest, code owned, dependencies, upgrade effort, operations, two-space rules and privacy | rag-platform | The table is in ADR 0149 | Done (2026-12-13) |
| 3 | One engine kept; it must keep the `personal` push API, the server-built tenant filter and the two-Qdrant split with the same tests (a hard requirement, not a criterion) | homelab-gitops | ADR 0149 accepted | Done (2026-12-13: kept the custom engine, which keeps all three unchanged with their tests) |

### Phase 6 steps
{: #phase-6-steps }

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 1 | Register the project and create its three repositories (code, Argo CD apps, infrastructure) with CI identities (task 106) | platform-as-code, infra-github, infra-openbao | The repositories exist with their identities | Done (2026-12-10) |
| 2 | The code and its CI moved with their history; the plan moved | rag-platform | The workflows run there; nothing promotes yet | Done (2026-12-10) |
| 3 | The workloads adopted by the new Argo CD root without a restart, stateless first; builds promote digests to the new apps repository | apps-rag-platform, homelab-gitops | Argo CD history shows no sync that changed a workload | Not started |
| 4 | Its infrastructure pipeline green with its own identity and runner | infra-rag-platform | An empty pipeline run passes | Not started |

### Phase 7 steps
{: #phase-7-steps }

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 1 | Read-only `rag-ingest` endpoints: sources with their state, documents and chunks, and of `personal` only a count (task 095) | rag-platform, infra-local | The console can list a source's documents | Done (2026-12-12) |
| 2 | `rag-console`, a backend-for-frontend with its own Keycloak client; `rag-operator` and `rag-reindex` come from the groups claim (task 096) | rag-platform | No token reaches the browser | Done (2026-12-12, live in `ai` with step 3; the Evaluation view waits for Phase 8) |
| 3 | The console app, its client, a portal link and a Homarr tile (task 097) | rag-platform, infra-local, homelab-gitops, self-service-portal | An operator follows one query and starts a re-index | Done (2026-12-12): I signed in over Tailscale, followed one query (`hybrid_rerank`, no fallback, 5 passages, answered) and started a re-index, which succeeded and skipped every source as unchanged; the portal link and the Homarr tile are live. What was left became its own work: the Evaluation view with Phase 8 step 1, the health lights with step 4, the phone layout as step 5 |
| 4 | Live traffic: sources into `ops`, cache, rerank and fallbacks in real time and the Overview's health lights (task 108) | rag-platform | The view moves while queries run | Done (2026-12-14): the Live view reads the two services' own metrics every 5 s and keeps 15 minutes in memory. I watched it on my phone: a Playground question showed up in the query count and the chart within one refresh, and a repeated question answered from the cache |
| 5 | The console fits a phone: the header wraps, wide tables scroll in their own box (task 116) | rag-platform, homelab-gitops | No view scrolls sideways at 390 px | Done (2026-12-12) |

### Phase 8 steps
{: #phase-8-steps }

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 1 | Nightly eval job: the golden set against the live index and Ragas faithfulness, judged by the local chat model, to Mimir, and the console's Evaluation view (task 099) | rag-platform, apps-rag-platform | Scores appear in Grafana every morning | Done (2026-12-13: the first scheduled night ran in ten minutes and its scores matched the baseline; the console's Evaluation view reads it) |
| 2 | Alerts: a score below the accepted baseline, a source not indexed for too long (task 100) | homelab-gitops | A forced regression fires the alert | Done (2026-12-12: the drill fired it, the next run cleared it) |

### Phase 9 steps
{: #phase-9-steps }

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 1 | `mcp-rag`: the wardens agents' read tool over `ops`, behind `mcp-guard` (task 101): one search tool with a service account of its own that can only query `ops`, passages back with numbered citations and marked as untrusted reference text, and the incident triage agent citing a runbook for an alert | platform-wardens, wardens-deploy, infra-local, homelab-gitops | An agent eval case cites a runbook through it | In progress (2026-12-13: the server, its caller and the agent's runbook step are built; an eval case cites my OpenTelemetry collector crash-loop post through it. 2026-12-15: deployed, its Argo CD app Synced and Healthy; left: a live incident triage finding that cites a runbook) |
| 2 | The portal chat answers from `rag-api` with citations (task 102): an Ask the platform page whose backend asks the `ops` space with the portal's own caller (the query role only), so the token never reaches the browser; numbered citations link the sources, and "I don't know" when the docs have nothing | self-service-portal, infra-local, homelab-gitops | A portal question shows an answer with links | Done (2026-12-14): on my phone a portal question came back with an answer and numbered source links. The first question, on 2026-12-13, was asked while the chat model was scaled to zero and showed "Failed to fetch", so a cold model is now its own state: the answer model is starting, the sources found so far and a Retry |
| 3 | Hermes answers platform questions from `rag-api` (task 109): a caller of its own with the query role only, the `ops` space only, numbered source links, and "I don't know" when the docs have nothing | infra-local, homelab-gitops | A WhatsApp question gets a cited answer | Done (2026-12-13): on my phone, questions starting with `ops:` came back with an answer and numbered blog source links, and an off-topic question got "I don't know" instead of a guess |
| 4 | Keycloak sign-in in front of the Qdrant dashboard, admins only, the proxy adds the API key (task 110) | infra-local, homelab-gitops | Nobody handles the Qdrant key to open the dashboard | Done (2026-12-13): I signed in over Tailscale through Keycloak and the collections opened without anyone pasting the key; requests without a sign-in are sent to Keycloak, and services keep calling the API with their own key |
| 5 | Wardens RCAs as an `ops` source (task 103) | rag-platform | An RCA is found by a question about its incident | Not started |
| 6 | Playbooks and platform skills as `ops` sources: grown into [Phase 10](#phase-10-steps), which tracks each step | homelab-gitops, rag-platform, platform-wardens | A question about an alert is answered with its playbook and platform skill | In progress (see Phase 10) |

### Phase 10 steps
{: #phase-10-steps }

The owner's two calls on 2026-12-14 shape this phase: a platform skill is a document that explains the exact change
and a wardens agent may open a *draft* pull request from it, never merge one ("explain, then PR"); and the documents
live next to the runbooks, alerts and apps they describe, in the platform's GitOps repository.

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 1 | The format: two runbook folders, one for generic playbooks and one for platform skills, one front matter (kind, clusters and apps it applies to, alerts, the linked pair, review state), and a check that every playbook links its skills and back (task 123, ADR 0152) | homelab-gitops | The ADR is accepted and the check runs on every pull request | Done (2026-12-15) |
| 2 | The first pair: "Pod OOMKilled" and "Raise an app's memory limit", the worked example every later pair copies, linked from the OOM alerts (task 124) | homelab-gitops | Both are merged, link each other and the alert links the playbook | Done (2026-12-15) |
| 3 | Five more pairs, picked by how many alerts reached Slack in two weeks (2,238 notifications over 66 alert names): scrape target down, CI job slow or waiting for a runner, log volume too high, model down or slow, job failed (tasks 129, 131 to 135) | homelab-gitops | Each pair is merged and linked from its alerts | In progress (2026-12-15: all ten documents merged and the twelve marked reviewed; every alert links its playbook except the job-failed one, which comes from a vendored rule set and needs an override) |
| 4 | The documents as an `ops` source, their kind and clusters on every passage (task 125) | rag-platform, homelab-gitops | A run indexes the first pair with its kind and clusters | In progress (2026-12-15: the read-only GitHub App is installed and a run indexed all twelve documents; their kind and clusters on the passages are still to be checked live) |
| 5 | Optional filters by kind and cluster on `ops` queries, refused for `personal`, in the cache key; the portal chat, Hermes and `mcp-rag` show or take them (task 126) | rag-platform, self-service-portal, homelab-gitops, platform-wardens | A query for platform skills on one cluster returns only those, live | In progress (2026-12-15: the API side is merged and tested; the live check waits on step 4) |
| 6 | A Skills catalogue page in the console: every playbook and skill with its review state, clusters, alerts, the linked pair and links to view or edit it; no editing in the console (task 136) | rag-platform | The page lists every document | In progress (2026-12-15: code merged; empty until step 4 indexes the documents) |
| 7 | Golden-set questions for every pair, tagged `skill`, scored nightly (task 127) | rag-platform | The nightly run reports the `skill` tag | In progress (2026-12-15: 18 questions, three per pair, scored live and committed as their own baseline, hybrid with the reranker at recall@5 1.000 and MRR@10 0.801, [metrics](/posts/projects/rag-platform/10-quality-assurance/#metrics-before-and-after); a live chat question about an OOMKilled pod citing the pair is left) |
| 8 | A wardens agent opens a draft pull request from the memory-limit skill when a person confirms; only I merge it (task 128) | platform-wardens, wardens-deploy | A live run opens a draft pull request that I merge or close | Not started |
| 9 | This phase on the blog: the roadmap, the ADR row, the `skill` metrics and lessons (task 130) | this blog | The roadmap matches the plan | Done (2026-12-15: the roadmap and the ADR row; 2027-01-01: the `skill` metrics and lessons [L021](/posts/projects/rag-platform/lessons-learned/#lesson-l021) to [L023](/posts/projects/rag-platform/lessons-learned/#lesson-l023)) |

Later, each on its trigger (backlog): a Docling parse job when the first PDF or Office source appears (task 104),
and an `access` field with a caller-role filter before any restricted source enters `ops` (task 105).

## MVP definition
{: #mvp-definition }

The MVP was Phase 0, and I'd defend how small it was: dense retrieval with citations over one source, for one
space, behind real tokens. It skipped hybrid search, the reranker and the cache on purpose, because without a
golden set there was no way to tell whether they helped. What the MVP did *not* skip was the boundary: the
`personal` space, its push API and its server-built filter were built and tested in the first version, even though
the deployment switches it off. Retrofitting isolation into a working engine is much harder than shipping it dark.

## Release milestones
{: #release-milestones }

| Milestone | Date | What it proved |
|---|---|---|
| `ops` live in `ai` | 2026-12-10 | The pipeline runs end to end on local models: 1,173 documents, 11,160 chunks |
| Hybrid and cache live | 2026-12-11 | Keyword questions stop failing; a repeat costs no search |
| Reranker default | 2026-12-11 | MRR@10 0.848 to 0.933 on 52 live questions, p95 still 0.17 s |
| Engine measured | 2026-12-13 | Haystack matched quality and latency but owned only 9% less code and kept no privacy rule itself: keep the custom engine (accepted 2026-12-13) |
| First consumer | 2026-12-13 | Hermes answered `ops` questions on my phone with numbered source links, and "I don't know" off topic; the portal chat followed on 2026-12-14 |
| Skills scored | 2026-12-15 | Twelve playbooks and platform skills indexed; hybrid with the reranker put every expected document in the first five for all 18 `skill` questions, dense alone only 11 |

## Backlog structure
{: #backlog-structure }

The plan lives in the engine's repository as an epic: one folder per phase, one file per task (089 to 136), each with
a "Done when" checklist and dated comments, and a backlog folder for work waiting on a trigger. Task ids were kept
when the plan moved from the platform's GitOps repository, so older references still resolve. Each task names one
component of the project (ingest, retrieval API, console, models, quality, observability, deploy, docs). This post
mirrors the epic at the level of phases and steps.

## Prioritization approach
{: #prioritization-approach }

Three rules, in this order:

1. **Measure before adding.** A stage without a number doesn't ship (that's why the golden set came before the
   reranker, and the reranker only stayed after its gate).
2. **Decide the engine before building on it.** The console and the consumers waited for ADR 0149, so nothing was
   built twice; it was accepted on 2026-12-13 (custom engine kept), and they now build on it.
3. **Isolation is not negotiable.** Any change that touches `personal` keeps the push API, the tenant filter and the
   two-Qdrant split, whichever engine wins.

Within a phase, I take whatever unblocks the next measurement first.

## Budget and resource planning
{: #budget-and-resource-planning }

There's no cash budget: everything runs on hardware I already own, and the models are local. The real budget is
memory on the DGX Spark and my time.

| Resource | Budget | Used by this project |
|---|---|---|
| DGX Spark unified memory | Shared by every model | Reranker slice 0.06 (about 7 GB), scaled to zero; the embedding model is shared |
| `ai` cluster | Shared | rag-api 128 MiB request, rag-ingest 128 MiB, Qdrant up to 2 GiB, Redis up to 1.5 GiB |
| Time | One person | Weeks, not sprints |

> **TODO:** What does a month of the Spark's power cost, and how much of it is this engine's share? Without that,
> "cheap" is a claim, not a number.
{: .prompt-warning }

## Risk and dependency management
{: #risk-and-dependency-management }

| Risk | Likelihood | Mitigation |
|---|---|---|
| A bug in the shared engine leaks `personal` data | Low, high impact | Separate store, key and realm; server-built filter checked twice; tests that read logs, spans and Redis |
| Haystack wins and the console is rebuilt | Closed | ADR 0149 accepted 2026-12-13: the custom engine is kept |
| The reranker competes for GPU memory | Medium | 0.06 slice, scale to zero, the model arbiter admits it |
| Cache serves a wrong answer to a near-duplicate question | Medium | Threshold 0.92 between 0.88 (different) and 0.94 (paraphrase); raise it if it shows up |
| Workload move restarts Qdrant and costs a full re-index | Low | Stateless first, stateful last, adopt without touching |

## Change-control process
{: #change-control-process }

A new step goes into its phase's table here before any code is written, with a checkable "Done when". A change of
direction (a new model, a new store, a different engine) is an ADR in the platform's log first, then a row here. A
retrieval change also carries its golden-set numbers in the same pull request. When the notes, the epic and this
post disagree about a step, this post is fixed.

## Checklist
{: #checklist }

- [x] Every phase has a steps table with a checkable "Done when"
- [x] Statuses match the epic on 2026-12-15
- [x] The engine choice gates the console and consumers
- [x] First consumer live (2026-12-13)
- [ ] Power cost known
- [x] Phase 2 step 2's report committed
- [ ] Phase 3 follow-ups closed (arbiter size, cold fallback)

{% include project-nav.html %}
