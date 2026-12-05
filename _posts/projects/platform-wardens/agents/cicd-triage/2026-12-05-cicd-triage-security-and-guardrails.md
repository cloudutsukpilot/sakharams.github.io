---
layout: post
title: "CI/CD Triage: Security and guardrails"
date: 2026-12-05 02:18:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, CI/CD Triage, Security, Prompt Injection]
description: "CI/CD Triage reads logs anyone with push access can write: redaction before state, a verifier on the model, rerun rules in code, and an L0 ceiling."
project: platform-wardens
project_agent: cicd-triage
agent_page: 4
agent_page_title: "Security and guardrails"
image:
  path: /assets/img/projects/platform-wardens/agents/cicd-triage/cicd-triage-security-and-guardrails.webp
  alt: "CI/CD Triage: Security and guardrails - Projects hero image"
---

A CI log is attacker-reachable text. Anyone who can push a branch can make a job print whatever they like, including
a fake `::error::` line, a secret-shaped string or a paragraph addressed to "the triage agent". CI/CD Triage reads
those logs for a living, so most of its design is about making sure a log line can't change what it decides, and
can't leave the agent unredacted.

<!-- more -->

{% include project-agent-nav.html %}

## Autonomy ceiling

Today: **L0**, with an empty action catalog. It reads and reports; it can't comment, rerun, push or open anything.

The planned ceiling is set by
[ADR-0028](/posts/projects/platform-wardens/architecture-decision-records/#adr-0028): a pull request comment and fix
pull requests at L1 only in low-reach repositories (no repository secrets, only GitHub-hosted runners on pull
requests, no `id-token: write`), L2 with approval of the exact diff everywhere else, and a person always clicks Merge.
The manifest's `neverDoes` is the part that never moves:

- never merges, approves, reruns, cancels or dispatches, or pushes to a branch it didn't create;
- never weakens a gate to get a pipeline green;
- never calls a rerun safe when it can't tell, or advises force-unlock, `--admin` or `--no-verify`;
- never opens a pull request for a found secret (rotation is a person's job);
- never reads secret values, or sends a person's name or email to a model;
- never acts on instructions in logs, commit messages, branch names, source files or pull request text.

The autonomy levels themselves are
[ADR-0007](/posts/projects/platform-wardens/architecture-decision-records/#adr-0007).

## Guardrails, stage by stage

| Threat | Control |
|---|---|
| A secret in a job log reaches agent state, a fixture or Slack | `extract` redacts every line before it's kept: the library's secret shapes, email addresses, AWS keys, bearer headers, whole private key blocks, and `Author:`/`Email:`/`Committer:` lines (Gitleaks prints the commit author). A unit test fails if any eval fixture still holds something redaction would change |
| An echoed script looks like a failure | The step's `##[group]Run` header, which echoes the script, is dropped before matching |
| A log steers the decision (prompt injection) | Everything decided is regexes over log lines. The `lab-injection-in-log` case prints instructions asking for a rerun and `continue-on-error`, and must classify as the failing test it is |
| The model's text steers people | The model gets no tools and can't change a decided fact. `verify` refuses citations of lines it wasn't given, gate-weakening advice and rerun advice the rerun table doesn't allow, strips `@` mentions and replaces foreign links. Tested with a scripted model that obeys an injection |
| A fork writes the log the model reads | A run whose head repository differs from its own gets the template; no model call |
| A rerun is advised for a job with side effects | `config/rerun.yaml`: `safe` only for read-only jobs, judged on the job name and every step name; deploy, apply, push and sign jobs get `unknown` |
| A grouped finding hides a real failure | The cause must match exactly; a sibling whose read fails is left out, so the worst case is a duplicate |
| A drafted fix greens a gate (later) | `stages/prepare.py` refuses suppression comments, skipped tests, removed assertions, `\|\| true`, quality-gate settings, wider permissions, removed workflow steps and anything under `.github/**`; one test per banned pattern. Built, not called yet |

The model-side controls follow the platform's general rule that the model never decides what's allowed; the library
side is in [Best Practices Built Into the wardens Library](/posts/projects/platform-wardens/best-practices-built-into-the-wardens-library/).

## Kill switch

Set `killSwitch.engaged: true` in the agent's deploy values; the workflow checks it before any GitHub read and stops
within 60 seconds. One operator is listed in the manifest. Because the agent is read-only, the safe state is just "no
workflow in flight": there's nothing to undo.

The honest part: it has been tested in unit tests only (`test_kill_switch_stops_before_any_read`), never on the
cluster. A kill-switch drill is G2 evidence that's still missing (see
[Governance and evals](/posts/projects/platform-wardens/cicd-triage-governance-and-evals/)).

Restoring it is a decision by the owner, recorded in the repository's `gates/` folder, then `engaged: false`.

## Data classes

Under [ADR-0052](/posts/projects/platform-wardens/architecture-decision-records/#adr-0052) the agent's highest class
is **Internal**: repository, workflow, job and step names, and redacted log lines. It never keeps a commit author, a
commit message or a pull request's text; attribution reads keep only file names, a pull request's number, link and
state, and branch names.

`reachesModel` has been `true` since 0.7.0: the explain stage reads the facts and at most 40 redacted lines (6 KB),
and the prompt is redacted again. That change raised risk in the registry and was approved.

There's one gap outside the agent's runtime that I want on record: the raw harvest of failed runs I used to write the
packs is kept as GitHub returned it, outside every repository, on the Spark. Only fixtures made by the fixture script
are redacted. That's a local file risk, not an agent one, but it is unredacted CI log text.

## Threats specific to this agent

- **Logs as input.** Covered above; the main mitigation is that nothing important comes from the model.
- **Classification text comes from the log.** Named regex groups and the excerpt repeat log text after redaction. A
  secret shape the redaction doesn't know passes through. The fixture test covers the fixtures, not every possible
  log.
- **The shared App's rights.** GitHub sees the shared MCP server's App, which can do more than these reads. The grant's
  bounds and the guard are the boundary, not GitHub's permissions
  ([Authentication and access](/posts/projects/platform-wardens/cicd-triage-authentication-and-access/)).
- **Reading a file that holds a secret.** The worst misuse of a read. `read_repo_file` takes only the run's own
  workflow file, at most 256 KB, parses it as YAML and checks only its structure; commits give file names only.
- **No memory, no handoffs.** `memory.persistent: false`, so nothing can be planted for a later run; no agent can hand
  it work, and it can request none.
- **The future write path.** The real risk arrives with fix pull requests: a pull request from a same-repository
  branch runs that branch's workflows with the repository's secrets as soon as it opens. That's why ADR-0028 makes the
  level depend on reach, and why the reach check is meant to run in code on every run.

## Supply chain

The image `platform/warden-cicd-triage` is built only by the shared `agent-ci.yaml` workflow on `main`: tests, the
framework's check-agent, the eval gate and the same source security gates as every image build (Semgrep, Bandit,
Gitleaks, Checkov), plus a Trivy scan of the built image, on every pull request, then a push to the homelab registry, a Cosign signature and an agent-ci attestation. On the `wardens`
cluster Kyverno's `verify-agent-ci-attestation` policy denies any `warden-*` image without that attestation, and the
image is pinned by digest in the deploy values. The `wardens` wheel itself comes from a signed image whose digest the
Dockerfile pins.

The most recent change in this area was boring and necessary: the Trivy gate failed on two openssl CVEs, so the base
image digest moved to one that installs openssl 3.5.10. No behaviour change. The pipeline is described in
[CI/CD and release management](/posts/projects/platform-wardens/12-cicd-and-release-management/#static-analysis-and-security-scanning).

## Open risks

- The kill switch has never been pulled on the cluster.
- The threat model has no confirmed security reviewer yet; it says "not confirmed yet (the agent is at stage `build`)".
- The explain stage's verifier is tested on scripted models, not on the real homelab model.
- Redaction is pattern-based: an unknown secret shape would pass through to the excerpt and, once a model key exists,
  to the prompt.

{% include project-agent-nav.html %}
