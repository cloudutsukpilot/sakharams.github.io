---
layout: post
title: "RAG Platform: CI/CD and Release Management"
date: 2026-12-11 00:12:00 +0530
categories: [projects, rag-platform]
tags: [Projects, RAG Platform, CI/CD, Release Management]
description: "How the RAG engine's images are built, gated, signed and promoted by digest through GitOps, and the safeguard that keeps the move between repositories safe."
project: rag-platform
project_step: 12
image:
  path: /assets/img/projects/rag-platform/12-cicd-and-release-management.webp
  alt: "RAG Platform: CI/CD and Release Management - Projects hero image"
---

The engine's pipeline has an unusual feature right now: a safeguard that makes sure it deploys nothing. The code
moved to its own repository on 2026-12-10, but the running pods still take their digests from the platform's GitOps
repository, so until the Argo CD apps move too, a build here must never commit a digest anywhere. This post is the
pipeline as it is, and as it becomes after the move.

<!-- more -->

{% include project-nav.html %}

## Build automation
{: #build-automation }

{% include flow-anim.html id="projects/rag-platform/image-pipeline" %}

Each service has its own workflow, triggered by changes to its folder, the shared `pyproject.toml`, `uv.lock` or the
workflow itself; `rag-api`'s also runs on `rag-ingest` changes, because its end-to-end tests index with it. Three
jobs: `deps` (the shared `uv-cache` workflow fills a cache through Nexus with an OpenBao sign-in), `test` (Ruff and
pytest offline on the `homelab` runners), and `image` (the platform's shared `build-image` workflow, amd64 only on
the homelab PC's BuildKit).

| Event | Today | After the app move |
|---|---|---|
| Pull request | Lint, tests, image built and gated, nothing pushed | Same |
| Push to `main` | Lint and tests only, no image | Image built, pushed, signed, digest committed to the apps repository |
| Manual run from `main` | Image built, gated, pushed and signed, committed nowhere | Rarely needed |

## Automated test execution
{: #automated-test-execution }

pytest runs on every pull request and every push to `main`, offline from the cache, with a 15-minute timeout. The
test job runs the pull request's code, so it has no `id-token` permission: only the `deps` job signs in. The golden
set isn't part of CI, because it needs the model gateway; it runs by hand today and nightly from Phase 8.

## Static analysis and security scanning
{: #static-analysis-and-security-scanning }

Ruff for lint and format. The shared image gate runs SAST and a dependency scan on the service's own path
(`scan-path`), and Trivy on the built image; a HIGH or CRITICAL with a fix available blocks the build. When Debian
ships a fix, the Dockerfile's `APT_REFRESH` date goes up, which re-runs its `apt-get upgrade` layer instead of
reusing a stale one from cache.

## Artifact and container management
{: #artifact-and-container-management }

Images are `platform/rag-api` and `platform/rag-ingest` in the homelab's Zot registry, tagged with the commit and
signed with Cosign. They kept their names through the repository move, so the running digests stayed valid. The
Dockerfiles are multi-stage: `uv sync --frozen --no-dev` in a build stage, then a slim runtime with only the virtual
environment, uid 10001, both base images pinned by digest.

## Deployment automation
{: #deployment-automation }

CI never deploys to the homelab. A `main` build commits the image digest to Git, and Argo CD in the `platform`
cluster pulls it. Today that Git is the platform's GitOps repository (`apps/rag-api`, `apps/rag-ingest`), where the
digests committed by the builds before the code moved stay pinned; after Phase 6 step 3 it's the project's own apps repository, and the
build workflow promotes there. The move adopts the running Applications without touching them: stateless apps first,
Redis and Qdrant last.

## Database deployment strategy
{: #database-deployment-strategy }

There's no schema to migrate in the usual sense. Index changes ship as versions (chunker, sparse, embedding model)
in the code, and the next six-hour run (or Re-index now) applies them. The sparse migration showed the pattern: the
collection got its new vector slot on service start, and the run wrote the vectors in place without re-embedding.
A change that would force a full re-embed (a new embedding model) is planned as its own step, because it takes the
index's quality down until the run finishes.

## Approval gates
{: #approval-gates }

GitHub Free gives private repositories no environment approvals, so the gates are the ones that run: tests, the image
gate, and for retrieval changes the golden-set numbers in the pull request. Reranker-style stages have a gate of their
own written in an ADR (ADR 0145: MRR@10 at least hybrid's, warm p95 under 1.5 s), checked after deploy; failing it
means switching the mode back, not a rollback of the image.

## Versioning and release notes
{: #versioning-and-release-notes }

Images are versioned by commit; there are no semver releases of the services, since nothing outside the platform
installs them. The index carries its own versions: `embedding_model_version`, `CHUNKER_VERSION`, `SPARSE_VERSION`
(`bm25-1`). Release notes are the pull request descriptions and the task comments in the plan, and the playbook's
roadmap tables record what went live when.

## Rollback and roll-forward procedures
{: #rollback-and-roll-forward-procedures }

| Problem | Move |
|---|---|
| A bad image | Revert the digest commit; Argo CD rolls back |
| A retrieval stage hurts | Set `RAG_OPS_RETRIEVAL` back (for example to `hybrid`); a caller can also ask per query |
| Cache serving stale or wrong answers | Raise the similarity threshold, or set `"no_cache": true` while investigating; a re-index changes the scope |
| A bad index | Re-index; with a version bump, the next run rewrites what changed |

Roll forward is the default: a fix in a new commit is usually smaller than unpicking an index.

## Release calendar
{: #release-calendar }

No calendar: changes go out when they pass. The one rhythm is the six-hour index run at minute 17, so a new post is
searchable within six hours, or at once with Re-index now.

## Checklist
{: #checklist }

- [x] Builds gated by tests and scans; packages only through Nexus
- [x] Images signed and pinned by digest
- [x] Safeguard keeps the repository move from deploying anything early
- [ ] Builds promote to the project's apps repository (Phase 6 step 3)
- [ ] Golden set in a scheduled pipeline (Phase 8)

{% include project-nav.html %}
