---
layout: post
title: "RAG Platform: Development Preparation"
date: 2026-12-11 00:08:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, Development]
description: "One uv workspace, two services, three repositories and a plan in epic files: how the RAG engine's code is laid out and worked on."
project: rag-platform
project_step: 8
image:
  path: /assets/img/projects/rag-platform/08-development-preparation.webp
  alt: "RAG Platform: Development Preparation - Projects hero image"
---

The engine started as two folders in the platform's shared services repository and became a project of its own on
2026-12-10, with its code moved across with its full history. Setting up development here is mostly about keeping
two services that share three modules honest with each other, and about tests that work without a GPU.

<!-- more -->

{% include project-nav.html %}

## Repository and branching strategy
{: #repository-and-branching-strategy }

| Repository | Holds |
|---|---|
| Code | `services/rag-ingest`, `services/rag-api`, later `services/rag-console`, the engine's design doc, the plan |
| Apps | The Argo CD apps (`rag-api`, `rag-ingest`, later `qdrant`, `redis-cache`, `rag-console`) |
| Infra | Its OpenBao objects and, later, Keycloak clients and runner images, as Terragrunt stacks |

Trunk-based: short branches, one pull request per task, squash or merge commits onto `main`. The model servers,
LiteLLM, Phoenix and the clusters stay in the shared platform repositories, and the ADRs stay in the platform's log.

## Coding standards
{: #coding-standards }

Ruff for lint and format, enforced in CI. Python 3.12 with type hints throughout and `from __future__ import
annotations`. A few house rules visible in the code:

- Docstrings explain *why* (the module header of `sparse.py` explains every BM25 choice).
- Errors are reported by type or status, never with the value, so nothing private reaches a log.
- Settings come from environment variables and `_FILE` variants for secrets; a service refuses to start on a
  half-configured space or when the `personal` Qdrant URL equals the `ops` one.

## Project structure
{: #project-structure }

```text
services/
  rag-ingest/src/rag_ingest/  app.py indexer.py chunking.py sparse.py store.py personal.py
                              sources/git_markdown.py auth.py embeddings.py schema.py settings.py
  rag-api/src/rag_api/        app.py retrieval.py cache.py answer.py tracing.py sparse.py
                              auth.py embeddings.py schema.py settings.py
  */tests/                    fakes, in-memory Qdrant, golden/blog.yaml
docs/rag-engine.md            the contract between the services and with their callers
epic/                         the plan: one phase folder, one file per task
```

`schema`, `auth`, `embeddings` and `sparse` exist in both services and are kept identical by a test, not by a
shared package. That's a deliberate debt: two small services, one image each, no internal library to version.

## Local development setup
{: #local-development-setup }

```bash
set -a; source ~/.config/homelab/nexus.env; set +a     # packages come only through the Nexus proxy
uv sync --all-packages
uv run ruff check . && uv run ruff format --check .
uv run --package rag-ingest pytest -q services/rag-ingest
uv run --package rag-api pytest -q services/rag-api     # also indexes with rag-ingest, end to end
```

The tests need no cluster: fakes for the gateway and qdrant-client's in-memory mode. A real Redis 8
(`RAG_TEST_REDIS_URL`) and the golden set against the model gateway (`RAG_GOLDEN_*`) are opt-in. Nexus refusing the
homelab PC's downloads once moved the golden run to the Spark
([L008](/posts/projects/rag-platform/lessons-learned/#lesson-l008)).

## Environment configuration
{: #environment-configuration }

Everything is an environment variable, set in the Deployment: the gateway URL and model names, the Qdrant URL, the
token issuer, the retrieval mode (`RAG_OPS_RETRIEVAL: hybrid_rerank`), the reranker's name and its 10-second
timeout, the cache's Redis, TTL and similarity. Secrets come as files mounted from Secrets that External Secrets
fills from OpenBao. The `personal` settings are all absent in the deployment, so the space is off and a query
answers 503 `personal_space_disabled`.

## Dependency management
{: #dependency-management }

One uv workspace with one `uv.lock` for both services. The lock file holds Nexus URLs, so CI installs offline from a
cache that a signed-in job fills, and the build never reaches PyPI directly. The dependency list is short on
purpose: FastAPI, uvicorn, Pydantic, qdrant-client, httpx, PyJWT, redis-py, prometheus-client. The spans client is
our own on httpx, so OpenTelemetry's SDK didn't enter the lock file. Renovate proposes updates.

## Feature flags
{: #feature-flags }

The engine's flags are settings, and each one exists because a stage had to be switchable:

| Flag | Effect |
|---|---|
| `RAG_OPS_RETRIEVAL` | `dense`, `hybrid` or `hybrid_rerank` as the default; a query may ask for another |
| `RAG_RERANK_MODEL` | Unset means no reranker; `hybrid_rerank` is then a 400 |
| Cache settings | Unset means no cache; `"no_cache": true` skips it per query |
| `RAG_OTLP_ENDPOINT` | Spans on or off for `ops` |
| `RAG_PERSONAL_*` | All or nothing: the `personal` space exists only when every setting is present |

## Documentation standards
{: #documentation-standards }

The design doc (`docs/rag-engine.md`) is the contract and changes in the same pull request as the code. Each
service has a README with its settings and output shapes; the Argo CD app READMEs say what the first sync creates.
Decisions go to the platform's ADR log; this playbook follows each phase.

## Development workflow and code review process
{: #development-workflow-and-code-review-process }

A task file first (what, why, done when), then a branch, then a pull request whose description carries the
golden-set numbers when retrieval changed. CI must be green: Ruff, pytest, and the image built and gated. I review
my own work against the task's checklist; there's no second reviewer, which is the honest gap of a one-person
project.

> **TODO:** Is there anyone who could review changes to the `personal` filter and the token checks before the
> space goes live? Those two files deserve a second pair of eyes.
{: .prompt-warning }

## Checklist
{: #checklist }

- [x] Three repositories, code moved with history
- [x] One workspace and lock file, packages through Nexus only
- [x] Tests run without a cluster
- [x] Every stage behind a setting
- [ ] A shared package instead of duplicated modules, if they grow
- [ ] A second reviewer for the `personal` filter and token checks

{% include project-nav.html %}
