---
layout: post
title: "Personal Assistant: CI/CD and Release Management"
date: 2026-12-11 00:12:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, CI/CD, Release]
description: "Personal Assistant's pipeline: lint, tests, a strict contract check, leak tests on a real Postgres and gitleaks on homelab runners; the signed image and GitOps path still to come."
project: personal-assistant
project_step: 12
image:
  path: /assets/img/projects/personal-assistant/12-cicd-and-release-management.webp
  alt: "Personal Assistant: CI/CD and Release Management - Projects hero image"
---

Personal Assistant's CI does one thing very carefully: it proves on every pull request that no family can see
another's data and no masked value escapes, on a real Postgres. What it doesn't do yet is build an image, and that's
deliberate: the platform's image workflow pushes and promotes on `main`, and there's nowhere for the hub to be
promoted to until its deployment exists.

<!-- more -->

{% include project-nav.html %}

## Build automation
{: #build-automation }

One workflow runs on every pull request and every commit on `main`, on the homelab's self-hosted runners. It deploys
nothing.

{% include flow-anim.html id="projects/personal-assistant/ci-pipeline" %}

| Job | Runs |
|---|---|
| `deps` | Downloads the locked packages once through Nexus into a uv cache; the jobs below install offline from it |
| `checks` | `make lint`, `make test`, `make validate-contract` (strict: a warning fails too) |
| `db-tests` | `make test-db` against a throwaway Postgres 17 started in the job |
| `secrets (gitleaks)` | gitleaks over the branch's history |

The runners have no `make` and no Docker daemon, so two small scripts stand in: one runs a Makefile target's recipe
lines when `make` is missing (so recipes stay plain commands), and one starts Postgres 17 from pinned binaries, runs
a command and stops it.

## Automated test execution
{: #automated-test-execution }

Everything in [Quality Assurance](/posts/projects/personal-assistant/10-quality-assurance/#unit-testing) runs on
every pull request except two things: the golden run with a real model (it needs the model gateway, and CI never
sends anything to a model) and the graph benchmark. The database job includes all three leak tests, so a change that
leaks a demo value through a tool, an assistant event or an API response can't merge.

> **TODO:** Task 025 wants the golden set on a weekly schedule with its scores as metrics. Should that run as a
> CronJob on the `ai` cluster against a demo-only hub, or as a scheduled workflow on a runner that can reach the
> gateway?
{: .prompt-warning }

## Static analysis and security scanning
{: #static-analysis-and-security-scanning }

- **ruff** check and format on every pull request.
- **The contract validator in strict mode**: a field without a privacy class fails the build, not just warns.
- **gitleaks** over the branch's history; exceptions go in a file in the repo.
- **Not yet:** an image scan and signature, which come with the image job.

## Artifact and container management
{: #artifact-and-container-management }

One `Dockerfile` builds one image for the API, the MCP server, the collector and the migrations. The image job
(prepared, on hold) uses the platform's reusable build workflow: build on `main`, push to the homelab's Zot registry,
sign with Cosign, and commit the digest to the deployment repo. Images are only ever referred to by digest,
which Kyverno enforces on the cluster.

## Deployment automation
{: #deployment-automation }

The platform's rule applies: **CI never deploys to the homelab.** `main` builds push to Zot and commit the digest to
GitOps; Argo CD in the `platform` cluster pulls and syncs to `ai`. The migration Job runs as an Argo CD sync hook
before the API's new pods.

Today the chain stops at the first link: the image job's pull request is on hold until platform-as-code tasks 088
and 089 give project repos their Argo CD applications, and until then a merge to the deployment repo deploys nothing.

## Database deployment strategy
{: #database-deployment-strategy }

- Migrations are numbered SQL files, each applied in one transaction and recorded; running them again applies
  nothing, and an applied file is never edited.
- They run as the **schema owner**, the only role allowed to create and alter, from a Job that's an Argo CD sync hook,
  so the API never starts against a schema it doesn't know.
- They're additive by habit (new tables, columns, views, functions). The graph arrived as one migration (0008)
  without touching the existing tables.
- The same migrations run in every CI database job, so a migration that fails on an empty database fails the build.

> **TODO:** What's the rule for a migration that must drop or rename something once real data exists:
> expand-and-contract over two releases, or a maintenance window?
{: .prompt-warning }

## Approval gates
{: #approval-gates }

The gates are the checks: all four jobs green before a squash merge. Decisions that change privacy or scope are
approved by the owner before the work, and recorded in the plan with a date. The first deployment has explicit
owner steps in its runbook (the decisions D1 and D2, the secrets, the Google OAuth client, the realm script, one
`sudo` command on the homelab PC), and nothing in CI can take them.

## Versioning and release notes
{: #versioning-and-release-notes }

The hub isn't versioned with release numbers yet: every merge to `main` is the release, identified by its commit
and, once the image job runs, by its image digest. The release notes are the plan: each phase lists its merged pull
requests and what's left, and each task file has dated comments for what changed.

## Rollback and roll-forward procedures
{: #rollback-and-roll-forward-procedures }

- **Code:** revert the digest commit in the deployment repo; Argo CD syncs the previous image.
- **Schema:** roll forward. Migrations are additive, so the previous image runs against the newer schema; a broken
  migration is fixed by the next number, never by editing it.
- **The first deployment** has its checks and a way back written into its runbook for its steps, before anything is
  applied.
- **Data:** the nightly dump to the Spark, once task 058 exists.

## Release calendar
{: #release-calendar }

There's no calendar: changes merge when green. The only scheduled change is the one-off recreation of the `ai`
cluster for personal-db's host folder, which the owner will do at a quiet hour after a backup, because it briefly
takes the model gateway down for everyone on the homelab.

## Checklist
{: #checklist }

- [x] Lint, unit tests, the strict contract check, database and leak tests and gitleaks run on every pull request
- [x] CI installs offline from a locked, Nexus-backed cache
- [x] CI deploys nothing
- [ ] The image job: build, push to Zot, sign, digest to GitOps
- [ ] An image scan with a blocking threshold
- [ ] The golden set on a schedule
- [ ] A written rule for destructive migrations

{% include project-nav.html %}
