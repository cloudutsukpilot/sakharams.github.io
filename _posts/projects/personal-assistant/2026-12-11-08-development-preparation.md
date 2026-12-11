---
layout: post
title: "Personal Assistant: Development Preparation"
date: 2026-12-11 00:08:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, Development, Engineering]
description: "How Personal Assistant is set up to be worked on: two repos, uv and Make, a real Postgres in tests without Docker, flags that keep merged code switched off."
project: personal-assistant
project_step: 8
image:
  path: /assets/img/projects/personal-assistant/08-development-preparation.webp
  alt: "Personal Assistant: Development Preparation - Projects hero image"
---

The rule I set for Personal Assistant's development setup was that a test touching privacy must run against a real
Postgres, not a mock, because row-level security is the whole design and a mock can't prove it. The catch: the
homelab's CI runners have no Docker daemon and no `make`. So a good part of this area is about getting a real
Postgres 17 into every test run without either.

<!-- more -->

{% include project-nav.html %}

## Repository and branching strategy
{: #repository-and-branching-strategy }

| Repo | Holds |
|---|---|
| personal-hub | The contract, personal-db's migrations, the collector, the graph, the MCP tools, the assistant, redaction, the hub API, the demo family, the docs, the ADRs and the plan (`epic/`) |
| apps-personal-hub | The deployment: Argo CD apps and charts for the `ai` cluster |
| flashy | The front end (the hub's screens behind a build flag) |
| The source apps | Each one's own export, in its own repo |

Branching is trunk-based: short branches, one pull request per piece of work, squash-merged to `main` once CI is
green. A pull request that changes behaviour updates the plan's task file, the docs and the ADRs in the same change.
A push to `main` of apps-personal-hub would be a deploy once Argo CD syncs it, which is exactly why nothing points
at it yet.

## Coding standards
{: #coding-standards }

- **ruff** for lint and format (`ruff check`, `ruff format --check`), enforced in CI.
- **Typed, bounded tool arguments**: every tool says its longest window and most rows.
- **Fixed SQL with bound parameters**, never string-built queries; the user setting is a bound parameter too.
- **Money as integers** of the minor unit, everywhere.
- **Nothing personal in a log line**: counts, codes, names of things and durations. Messages from the validator or
  exceptions aren't copied, because they can quote a record.
- **Migrations are append-only**: the next number, never an edit to an applied one.

## Project structure
{: #project-structure }

```text
contract/                    the record contract v1: JSON Schemas, examples, the guide for app developers
src/personal_hub/
  contract/                  validator, typed loaders, effective_privacy
  db/                        migrations (numbered SQL), runner, user_session, upsert_record
  collector/                 sources file, export client, sync, sinks, CLI
  graph/                     resolution, link rules, the builder
  mcp/                       the personal-data MCP server: token check, tools, annotation, masking, audit
  assistant/                 model client and allowlist, tool loop, citations, grounding, golden scorer
  redaction/                 masking, field tokens, reveal, settings
  api/                       the hub API (FastAPI)
  demo/                      the demo family: generator, answers, sensitive values, export server
tests/                       unit tests; tests/db/ needs a Postgres
scripts/                     what CI needs where the runners lack make and Docker
docs/, epic/                 architecture, ADRs, runbooks; the plan and its progress
```

## Local development setup
{: #local-development-setup }

```bash
set -a; source ~/.config/homelab/nexus.env; set +a   # packages come through the homelab's Nexus proxy
make install             # uv sync: .venv with the package and its dev tools
make lint                # ruff check and ruff format --check
make test                # pytest (the database tests are skipped, with the reason)
make test-db             # the personal-db tests on a real Postgres 17
make validate-contract   # the contract's schemas and examples
make seed-demo           # the demo family into ./demo-out; with two database URLs set, loaded into a hub
make api                 # the hub API on 127.0.0.1:8080
```

`make test-db` uses a throwaway server if `PERSONAL_DB_TEST_URL` is set, and otherwise starts Postgres 17 itself from
pinned binaries in a temporary directory, on 127.0.0.1 only, with no Docker, and stops it afterwards. The tests
create and drop their own databases and roles.

The virtual environment belongs to the machine that created it (the repos live on one machine and are shared over
NFS with the other), so each machine keeps its own.

## Environment configuration
{: #environment-configuration }

Everything is environment variables, read once at startup; there's no config file with secrets.

| Variable | For |
|---|---|
| `PERSONAL_DB_URL`, `PERSONAL_DB_COLLECTOR_URL`, `PERSONAL_DB_OWNER_URL` | One login role each: app, collector, schema owner |
| `PERSONAL_HUB_API_JWT_ISSUER` / `_AUDIENCE` / `_JWKS_URL` | Token verification for the API (the MCP server has its own audience) |
| `PERSONAL_HUB_REDACTION_KEY` | Field tokens and pseudonyms; from the secret store only |
| `PERSONAL_HUB_GATEWAY_URL`, `PERSONAL_HUB_GATEWAY_KEY` | The model gateway |
| `PERSONAL_HUB_COLLECTOR_CONFIG` | The sources file (names of variables, never values) |
| `PERSONAL_HUB_ENVIRONMENT` | `development` unlocks the dev CLI and transcripts; refused elsewhere |

## Dependency management
{: #dependency-management }

uv with a lock file whose URLs point at the homelab's Nexus. `uv lock` accepts only releases at least 14 days old,
a cheap defence against a poisoned new release. Every dependency must ship a wheel (`psycopg[binary]`, not
`psycopg`) because CI installs offline and builds nothing but this package. The calendar reader added one runtime
dependency (`python-dateutil`) on 2026-12-10 for recurrence rules.

## Feature flags
{: #feature-flags }

Three kinds of "merged but off", each deliberate:

| Flag | Default | Why |
|---|---|---|
| `VITE_HUB_ENABLED` in flashy | Unset (off) | The flag-off build is byte for byte the build without the hub; a test builds both ways and compares |
| The apps' export settings (`HUB_EXPORT_TOKEN` and friends) | Unset: the export answers 404 | An export merged into a live app exposes nothing until its secrets exist |
| `PERSONAL_HUB_MCP_REDACTION`, `PERSONAL_HUB_ASSISTANT_REDACTION` | `on` | `off` only for evaluations over the invented family on an instance only trusted callers reach |

The byte-for-byte test on flashy is the one I'd recommend to anyone shipping a hidden feature in a live app: it
proves the flag really removes the code, not just the button.

## Documentation standards
{: #documentation-standards }

- Docs ship with the code: a pull request that changes behaviour updates the repo's README and the relevant doc
  (architecture, API, assistant, redaction, knowledge graph) in the same change.
- Decisions are ADRs in MADR form (front matter, Context, Decision, Considered options, Consequences), superseded
  rather than edited.
- Every number in a doc is dated and comes from a run ("2026-12-10, `qwen3.6-35b-a3b`, one run each").
- The held-out evaluation set is reported **as counts only**, never which question failed (owner, 2026-12-11),
  because tuning reads the docs.
- This playbook is updated with every phase: step tables, ADR sync, lessons and the Metrics section.

## Development workflow and code review process
{: #development-workflow-and-code-review-process }

1. Find the task in `epic/` (or add it to the right phase), and set it in progress with a dated comment.
2. Branch, build, test locally with `make test` and `make test-db`.
3. Open a pull request; CI runs lint, unit tests, the strict contract validator, the database tests (leak tests
   included) and gitleaks.
4. Update the task's checklist, the phase's PR list and "what is left", and render the plan's Progress table.
5. Squash-merge when green.

> **TODO:** Who reviews pull requests besides CI? On a one-person project the review is mostly the test suite and
> the leak tests; say whether a second reviewer is wanted before outside families are invited.
{: .prompt-warning }

## Checklist
{: #checklist }

- [x] `make install`, `make test` and `make test-db` work on a fresh machine without Docker
- [x] Every dependency is locked, at least 14 days old and available as a wheel
- [x] Merged-but-off is enforced by tests (flashy's byte-for-byte build, 404 exports)
- [x] Docs and the plan change in the same pull request as the code
- [ ] A review rule beyond CI is decided
- [ ] The dev CLI and transcripts stay refused outside development (re-checked when deployed)

{% include project-nav.html %}
