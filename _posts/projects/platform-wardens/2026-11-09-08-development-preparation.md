---
layout: post
title: "Platform Wardens: Development Preparation"
date: 2026-11-09 00:08:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Development, Workflow]
description: "Seventeen agent repositories on a versioned wardens library, a copier template with SRE skills, MCP-only external calls, and the plan kept in epic/."
project: platform-wardens
project_step: 8
image:
  path: /assets/img/projects/platform-wardens/08-development-preparation.webp
  alt: "Platform Wardens: Development Preparation - Projects hero image"
---

Platform Wardens started as one repo holding the standards, the framework and every agent. Since
2026-11-19 it's several: platform-wardens keeps the standards, the `wardens` library, the services and our
own MCP servers, each agent lives in its own `warden-<agent>` repository pinned to a released `wardens`,
and wardens-deploy holds the registry of published agents and the deploy config. On 2026-12-04 the count
of agent repositories went from six to seventeen in one evening, all rendered from the same template.
Getting ready to develop here means knowing which repo a change belongs in, the import rules CI enforces,
the one way an agent may reach anything outside itself (MCP), and where the plan lives (`epic/`).

<!-- more -->

{% include project-nav.html %}

## Repository and branching strategy
{: #repository-and-branching-strategy }

Decision [0040](/posts/projects/platform-wardens/architecture-decision-records/#adr-0040) split the
monorepo: every agent moved to its own repository and imports `wardens` as a versioned library. The
framework enforces the platform's practices through the library, a check command, a reusable CI workflow
and a template, instead of a shared folder tree.

```text
platform-wardens/            standards, the wardens library, the services
├── docs/                    design categories, decisions (docs/adr, one log for everything), runbooks
├── epic/                    the plan: EPIC.md, one folder per phase, one file per task
├── framework/               the wardens package: contracts and default config ship inside it; CHANGELOG
├── services/                wardens-services: router worker, console, webhooks, ingress, team chat
├── mcp-servers/             mcp-guard and our own read-only servers (azure-extras, aws, gcp, cloudflare,
│                            entra, github-extras, jira, zot)
├── copier.yml, templates/agent/   the agent template
└── diagrams/

warden-<agent>/              one per agent, rendered from the template (seventeen since 2026-12-04)
wardens-deploy/              registry/<agent>/<version>/, the reviewed MCP server list, the deploy config
homelab-gitops/              the wardens-agent chart, apps/<agent>, the reusable agent-ci workflow
```

Branching is short-lived branches and a pull request to `main` everywhere. In an agent repo the rule is
explicit in its `CLAUDE.md`: never commit to `main`, because a `main` run publishes the image. Each agent
repo's first commit names the platform-wardens commit it came from, and the README's "Where the agents
went" table gives the last monorepo commit that still had each agent, so older history stays one
`git show` away.

The seventeen aren't seventeen agents, and it's worth being exact about that:

| Repositories | What's in them |
|---|---|
| terraform-drift, change-correlator, cicd-triage, incident-triage, stack-author, cluster-upgrade-readiness | Built agents, deployed on `wardens` |
| `warden-log-analysis` | A real agent (its analyse stage, eval cases and pipeline, task 065), in the `build` stage, not deployed ([ADR-0055](/posts/projects/platform-wardens/architecture-decision-records/#adr-0055)) |
| metrics-analysis and nine more: alert-quality-reviewer, backup-restore-assurance, cost-capacity-analyst, k8s-troubleshooter, postmortem-drafter, rollback-advisor, security-posture, slo-reporter, terraform-plan-reviewer | Skills only: the rendered template (wardens 0.13.0) plus the SRE playbooks each will follow, in `skills/` ([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)). The workflow is the template's placeholder |

infra-github created the eleven new repositories from code, and each one's first commit is
`wardens new-agent` output, so they start on the same golden path as the agents that moved out of the
monorepo.

## Coding standards
{: #coding-standards }

The rules are written down in `docs/reference/python-standards.md` (decision 0040 rule 10), and since
the hardening phase most of them fail CI rather than waiting for review:

| Rule | Why | Enforced by |
|---|---|---|
| Agents import only names in a subpackage's `__all__` | The public API is what semantic versioning covers | import-linter, a public-API test |
| Only `wardens.durable` imports `temporalio`; only `wardens.llm` builds a model | Workflow code stays deterministic; one place for model auth, validation and cost | `lint-imports` (layer contracts) |
| Agents never import `pydantic_ai`, `httpx` or `wardens_services` | Agents stay on the SDK surface | Ruff's banned APIs in the template |
| Every external call (GitHub, clouds, Kubernetes, Jira, Zot) goes through `wardens.mcp`; a missing tool becomes our own MCP server, never a direct client | One reviewed, bounded, attributed path to every backend ([ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051), amended 2026-12-03) | check-agent's `external-access` rule (a warning today, a failure in the next major), the template's banned-import messages, every repo's `CLAUDE.md` |
| `workflow.py`: no I/O, clock, randomness or model calls | It runs as Temporal workflow code and is replayed | Review, replay tests |
| `worker.py`: no I/O at import | The Temporal sandbox re-imports it | Review |
| Acts are deterministic stages the binding guards, never model-callable tools | Autonomy enforced in code | The binding, `check-agent` |
| A value in angle brackets is unset: skip or refuse, never guess | No silent defaults | `WorkerSettings` |

Ruff (check and format, line length 120), pyright (strict for `framework/src/wardens`) and `lint-imports`
all fail the pull request. Ruff's baseline of per-file ignores only shrinks: fixing a file drops its entry,
and new code never gets one. Python 3.12 and Pydantic for every typed boundary.

The line length caught the template itself out. It renders the agent's purpose sentence into a docstring
and its package name into a comment, so a long name or purpose produces a line over 120 characters, and
the skills-only repositories failed their first CI run on E501 until each one's first pull request wrapped
those lines. A template test with a 30-character name and a 200-character purpose is in the backlog so
the next new agent doesn't need that fix.

The rule I'd expect to argue about most is the MCP one. It's stricter than the first version of
decision 0051, which allowed a declared `directAccess:` exception; on 2026-12-03 the owner removed that
door. If no MCP server has the tool, we write or extend one of our own FastMCP servers and grant it, and if
even that looks impossible, the owner decides. cicd-triage moved its GitHub reads onto MCP in its 0.8.0,
but drift, the Change Correlator, Stack Author and cluster-upgrade-readiness still have direct reads to
move, so the rule stays a warning in CI until they're done.

## Project structure
{: #project-structure }

Every agent repository is rendered from the copier template, so they all share one anatomy:

| Path | Holds |
|---|---|
| `manifest.yaml` | The source of truth: purpose, `neverDoes`, owner and reviewer, stage, identity, capabilities, schedules, tools, action catalog |
| `src/<pkg>/workflow.py`, `worker.py`, `activities.py`, `entrypoint.py` | Deterministic wiring, the Temporal binding, the I/O, the contract boundary |
| `stages/`, `tools/`, `policies/` | Domain logic, read and act tools, the agent's own gates; prompts sit next to stages as `*.prompt.md` |
| `schemas/`, `samples/`, `config/` | Input schemas, console requests, data the policies read |
| `evals/`, `gates/` | Eval cases (and `evals/accepted.json`), evidence for each lifecycle gate |
| `docs/` | A fixed set: design, model card, evaluation, data, threat model, runbook, why-an-agent, ROI, retirement, and `agent-card.md`, generated from the manifest |
| `skills/` | SRE playbooks copied from the open-source google-sre-skills collection (MIT), mapped per agent; reference for people and future stages, not yet read by any stage |
| `epic/` | The agent's own plan: phases and task files, like platform-wardens' |
| `README.md`, `CHANGELOG.md`, `CLAUDE.md` | The header restates the manifest; every change adds a changelog line |
| `Dockerfile`, `Makefile`, `apt-packages.txt`, `.copier-answers.yml`, `.github/` | Template-owned build and CI; the agent owns only its OS package list |

The split between agent-owned and template-owned files matters: tooling config, the Dockerfile, the
Makefile and CI arrive by `copier update` inside a `wardens bump` pull request, so a local edit there
conflicts with the next update. terraform-drift is still the reference for the whole path.

## Local development setup
{: #local-development-setup }

In platform-wardens:

```bash
set -a; source ~/.config/homelab/nexus.env; set +a        # packages come through the homelab Nexus proxy
uv sync                                                    # one .venv: framework, services, mcp-guard
uv run --directory framework pytest -q -m "not temporal"   # about 8 seconds without the Temporal tests
uv run --directory services pytest -q
uv run python -m wardens_services.console.app --dev-server # console :8765, Temporal :7233, UI :8233
```

In an agent repository:

```bash
make wheels          # the signed wardens wheel from Zot into .wheels/ (needs docker login)
uv sync --frozen
make check           # ruff, lint-imports, pyright, check-agent, the agent card, unit tests, eval gate
```

`make check` runs the same steps as the agent's CI, in the same order, so a green local run is a good
predictor. Without `GITHUB_WRITE_TOKEN` a worker opens no pull requests, so a local run is safe by default.

## Environment configuration
{: #environment-configuration }

Configuration is files plus environment variables, never code, and since `wardens` 0.6.0 it's split by
who owns it:

- **Framework defaults** (limits, cells, notify, the needs vocabulary) ship inside the `wardens` package.
- **Deploy config** that names agents, cells or channels (routing, entry points, ownership, webhooks,
  redaction, chat) lives only in wardens-deploy's `config/`. Since `wardens` 0.15.0 (2026-12-04) the
  reviewed MCP server list is deploy config too, `config/mcp-servers.yaml`, and the wheel no longer carries
  a copy ([ADR-0058](/posts/projects/platform-wardens/architecture-decision-records/#adr-0058)), so adding
  or re-pinning a server is a wardens-deploy pull request, not a library release. A worker reads it through
  `WARDENS_CONFIG_DIR` and refuses to start without it. Tests read template-owned copies in
  `tests/fixtures/config/`.
- **Other agents' manifests** come from one registry directory, `WARDENS_REGISTRY_DIR`, never from walking
  a folder tree.
- **An agent's own `config/`**: its scope, read by policies, never by a model.
- **Environment**: `WARDENS_LLM_*`, `WARDENS_STATE_DSN`, `WARDENS_MCP_URL` / `WARDENS_MCP_API_KEY` (an
  MCP-only LiteLLM key per agent), the OTLP endpoint, and the GitHub App keys an agent still uses until its
  calls move onto MCP.

`WorkerSettings` refuses a placeholder, so a worker with half its settings fails at start instead of
running with a guess.

## Dependency management
{: #dependency-management }

platform-wardens is one uv workspace with one `uv.lock`. Each agent repository has its own lock and pins
`wardens` in two places that must agree: `wardens==<version>` in `pyproject.toml` and
`ARG WARDENS_PY=…:<version>@sha256:…` in the Dockerfile. `check-agent`'s supply-chain rule refuses a
mismatch, and `wardens bump` moves both together.

Four supply-chain rules apply in every repo:

- **One index.** Packages install through the homelab's Nexus proxy, never straight from PyPI. Locally
  you load the Nexus account first; CI signs in through OpenBao, and image builds get the account as
  BuildKit secrets.
- **Fourteen days.** `[tool.uv] exclude-newer = "14 days"` is a rolling window, so every `uv lock` takes
  only releases at least two weeks old. An exception is a dated entry with the reason, kept for security
  fixes only (the older per-package dates were dropped on 2026-11-25 because they froze packages behind
  the window).
- **Renovate** opens the routine updates, extending the homelab's shared rules (one `extends` line in
  each repo's `renovate.json` since 2026-11-24), whose minimum release age is the same 14 days. The
  `wardens` pin itself is never Renovate's job: only `wardens bump` moves it.
- **OS packages through Nexus too.** Since 2026-11-27 every Dockerfile, the template's included, runs
  `apt-get` through the Nexus apt proxies. The base image is pinned by digest, and an `APT_REFRESH` date
  forces a fresh apt upgrade when it moves. On 2026-12-04 the Trivy gate started asking for openssl
  3.5.10, so the template, the six built agents and all of the platform's own images moved to a new
  `python:3.12-slim` digest with `APT_REFRESH` 2026-12-04 (task 085), with no Trivy ignores.

CI installs with `uv sync --frozen`, so a stale lock fails the build, and `setup-uv` installs the same uv
the runner image carries (0.13.10, pinned since 2026-11-27) so a new uv release can't change a lock
between a laptop and CI.

## Feature flags
{: #feature-flags }

There's no feature-flag service. The agent lifecycle and a few explicit switches do that job:

| Lever | Effect |
|---|---|
| `lifecycle.stage` in the manifest | Only shadow, promote and operate agents are routable |
| `lifecycle.quarantined` | Takes an agent out of routing |
| The kill switch (a ConfigMap per agent, and the state store) | Stops the agent, fails closed |
| A missing write token, or `GITHUB_APP_WRITE: "false"` | The agent reports but opens nothing |
| A channel's constraints | Caps the level and cost of anything that arrives on it |
| terraform-drift's `levelTwo` block | The L2 waiver for development and qa stacks; it ends by itself on 2026-12-21 |
| Repository variables (`WARDENS_BUMP_ENABLED`, `WARDENS_RELEASE_APP`, `WARDENS_EVALS_STATE_DB`) | Turn on the bump job, the release App and the nightly feedback read |

## Documentation standards
{: #documentation-standards }

Design docs drive the code. A framework change updates the conformance matrix (`docs/framework/README.md`)
first, then the module status table in `framework/README.md`, and `wardens docs check` fails the pull
request when they disagree, when a manifest field or reason code isn't described in the contracts
README, or when a relative link is broken. Every framework change adds a line under `## [Unreleased]` in
`framework/CHANGELOG.md`.

Each agent repository carries the fixed doc set from the template, its own `CHANGELOG.md`, a `CLAUDE.md`
with its rules, and an agent card generated from the manifest (`wardens docs agent . --check` in CI).
Decisions for the framework and every agent still go in one log, now `docs/adr/NNNN-*.md` in
platform-wardens (moved from `docs/decisions/` on 2026-11-30, numbers kept; 0058 is the latest).

The plan moved the same day. `docs/plan.md`, the sixteen plans in `docs/plans/` and the feature files
became `epic/`: `EPIC.md` with a generated Progress table, one folder per phase with its `PHASE.md`, and
one task file per pull request with a *Done when* checklist and dated comments. Each agent repository and
wardens-deploy keep their own `epic/` the same way. `CLAUDE.md` in platform-wardens, in the template and
in every `warden-*` repository carries the rules that span files, the MCP rule included. A code review
charter in `docs/reference` sets the bar a reviewer holds a solution to (folder contract, layering,
lifecycle), next to the Python standards.

## Development workflow and code review process
{: #development-workflow-and-code-review-process }

1. The step is in its phase table ([Product Planning](/posts/projects/platform-wardens/03-product-planning/#phase-steps)).
2. The work gets a task file in `epic/` (a new phase if it's large), committed as the branch's first
   commit and closed in the same PR: checks ticked, status done, the phase's PR list updated.
3. A branch and a pull request; a schema change ships with every caller, as an expansion first.
4. Run the checks locally and push once they pass: each push starts a CI run and cancels the older one,
   and the shared runners are the bottleneck.
5. For a change to a model, prompt, stage or tool, run the agent's evals before and after and say what
   changed.
6. Read the CI run before merging. On GitHub Free there are no required checks, so nothing stops a red merge
   except you.
7. Merge. In an agent repo, `main` publishes; in platform-wardens a framework change waits for the next
   release, which reaches agents through bump pull requests (see
   [CI/CD](/posts/projects/platform-wardens/12-cicd-and-release-management/#versioning-and-release-notes)).

> **TODO:** Each agent repo's `CODEOWNERS` names the reviewer's team on the manifest, evals, gates, threat
> model and CI, but GitHub Free can't require that review, and the owner may self-approve registry entries
> while being the only real reviewer. When does a second reviewer join, and does the two-person rule then
> cover every PR or only risk-raising ones?
{: .prompt-warning }

## Checklist
{: #checklist }

- [ ] `uv sync` and the framework tests pass on a fresh clone with the Nexus account loaded
- [ ] A new agent starts from `wardens new-agent`, not a copied folder
- [ ] `make check` passes in every agent repo before its PR is pushed
- [ ] No agent imports `temporalio`, `pydantic_ai`, `httpx` or `wardens_services`
- [ ] No agent calls an external system except through `wardens.mcp` (`external-access` passes)
- [ ] Every piece of work has its task file in `epic/`, closed in the PR that delivers it
- [ ] Every configuration value is set or explicitly a placeholder the code refuses
- [ ] The conformance matrix and module table match the code (`wardens docs check`)
- [ ] Each agent's card and README header match its manifest
- [ ] The review rule for non-risk-raising changes is written down

{% include project-nav.html %}
