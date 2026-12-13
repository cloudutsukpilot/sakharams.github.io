---
layout: post
title: "RAG Platform: Governance and Compliance"
date: 2026-12-11 00:17:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, Governance, Compliance]
description: "How decisions about the RAG engine are made and recorded, who may read which space, and the evidence that the two spaces stay apart."
project: rag-platform
project_step: 17
image:
  path: /assets/img/projects/rag-platform/17-governance-and-compliance.webp
  alt: "RAG Platform: Governance and Compliance - Projects hero image"
---

Governance for a one-person project sounds like overkill until you remember the `personal` space will hold a family's
health and financial records. Then the questions get concrete: who decided the filter rule, where is that written,
and how would I prove the platform never read a record? This post answers those, briefly.

<!-- more -->

{% include project-nav.html %}

## Project governance
{: #project-governance }

One owner, one plan, one ADR log. The plan (an epic with one file per task) is the record of what's being done and
why; this playbook mirrors it phase by phase; the platform's ADR log holds the decisions. A change of direction goes
through an ADR first, then the plan, then the code.

## Decision-making and approval authorities
{: #decision-making-and-approval-authorities }

| Decision | Who | Recorded in |
|---|---|---|
| Architecture (spaces, stores, tokens) | Owner | ADRs 0143, 0144 |
| A new model on the DGX Spark | Owner | ADR 0145 and the task (Qwen3-Reranker chosen 2026-12-11) |
| A retrieval stage staying on | The gate, then the owner | Task comments with the numbers |
| The engine itself (custom or Haystack) | Owner, after measurement, by a rule written in advance | ADR 0149 |
| Who may read `personal` records | The Personal Assistant's rules | The hub's own ADRs; the engine enforces |

## Audit requirements
{: #audit-requirements }

For `ops`: one log line per query naming the client, which is enough to know which service asked. For `personal`:
which client asked and the outcome, without content. The hub keeps its own audit of user actions.

> **TODO:** What must be auditable for the `personal` space before it goes live: per-query records of which user
> searched which workspace, kept where and for how long?
{: .prompt-warning }

## Access reviews
{: #access-reviews }

What to review, and how small it is today:

- Keycloak clients with the `rag-api` or `rag-ingest` audience: two callers today.
- LiteLLM keys: two, each limited to its models (`configure.sh --check` verifies).
- OpenBao policies that read the RAG secrets: the `ai` cluster's External Secrets.
- MCP grants naming `ops` (none yet) and a guarantee that none names `personal`.

> **TODO:** How often to review these: quarterly, or at every new consumer?
{: .prompt-warning }

## License management
{: #license-management }

| Component | License |
|---|---|
| Qdrant | Apache 2.0 |
| Redis 8 | Tri-licensed (AGPLv3 among the options); used unmodified, internally |
| vLLM, LiteLLM, FastAPI, qdrant-client, httpx | Apache 2.0 or MIT |
| Qwen3 embedding and reranker models | Apache 2.0 |
| The chat model | See the model card |
| Haystack (measured, not adopted: ADR 0149) | Apache 2.0 |

> **TODO:** Confirm the chat model's license from its model card and record it here.
{: .prompt-warning }

## Compliance reporting
{: #compliance-reporting }

There's no regulator to report to. The useful report is the evidence list below, produced on demand: tests passing,
`configure.sh --check` clean, `smoke.sh` clean, and `rag_api_personal_passages_dropped_total` at 0.

## Data governance
{: #data-governance }

Data classes are fixed per space: `ops` is public or internal only, until an `access` field and a caller-role filter
exist (task 105); `personal` carries a privacy class per record (identity, financial, health, content, public, else
masked) set by the hub. The engine never decides who may read a personal record; it applies the hub's rule.

## Vendor and third-party management
{: #vendor-and-third-party-management }

No paid vendors and no cloud APIs. Third parties are open-source projects and model publishers; the risk is their
release cadence, not their contracts. Packages arrive only through the Nexus proxy, images only from pinned digests.
Haystack would have been the biggest new third party; its telemetry was off and its egress denied during the
comparison so a call home would show up as a failure. It was not adopted (ADR 0149, 2026-12-13).

## Policy enforcement
{: #policy-enforcement }

Kyverno enforces the cluster rules (digest-pinned images, restricted security context, read-only root, memory
limits). The engine enforces its own: a refused start when `personal` is half-configured or shares the `ops` Qdrant
URL, refused requests for anything outside the space's rules, and no `directAccess` exceptions for agents: they will
reach `ops` only through `mcp-rag` behind `mcp-guard`.

## Evidence collection
{: #evidence-collection }

| Claim | Evidence |
|---|---|
| A `personal` query leaves nothing in Redis, logs or spans | `test_cache.py`, `test_tracing.py`, `test_tenancy.py` in CI |
| Platform tokens can't read `personal` | Tests of the verifier per realm |
| Each key is limited to its models | `configure.sh --check` |
| Callers work and nobody else does | `smoke.sh` |
| Quality didn't regress | Golden-set reports with date, commit and models |

## Checklist
{: #checklist }

- [x] Decisions and their owners written down
- [x] Evidence for every isolation claim
- [x] Licenses listed
- [ ] Audit needs for `personal` agreed
- [ ] Access review cadence set
- [ ] Chat model license confirmed

{% include project-nav.html %}
