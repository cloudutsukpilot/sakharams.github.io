---
layout: post
title: "CI/CD Triage: Plan and status"
date: 2026-12-05 02:15:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, CI/CD Triage, GitHub Actions, Roadmap]
description: "Why the CI/CD Triage agent exists, where it stands at 0.8.1 in the build stage, its seven epic phases and what waits on the owner before shadow."
project: platform-wardens
project_agent: cicd-triage
agent_page: 1
agent_page_title: "Plan and status"
image:
  path: /assets/img/projects/platform-wardens/agents/cicd-triage/cicd-triage-plan-and-status.webp
  alt: "CI/CD Triage: Plan and status - Projects hero image"
---

Every failed GitHub Actions run in the org ends the same way: someone opens the job log, scrolls past a few
thousand lines of setup and guesses whether a rerun will help. CI/CD Triage does that first read for them. It's
the DevOps cell's second agent, it has been deployed on the `wardens` cluster since 2026-11-20, and it still
isn't allowed to run on its own. This page says why, and what's left before it is.

<!-- more -->

{% include project-agent-nav.html %}

## What it's for

For one failed, timed-out or startup-failed run in a private repository of the org, the agent says:

- which step failed, in which pipeline stage and with which tool;
- the log lines that show the cause (at most five, redacted);
- whether a rerun helps: `safe`, `pointless` or `unknown`;
- who should act: the change in the repository itself, a central reusable workflow, the platform (credentials,
  runners, registries, network) or nobody conclusively;
- which of our CI standards the failed workflow breaks, where that explains the failure;
- and, when several runs of one push fail for the same reason, which one speaks for all of them.

The longer purpose in its manifest ends with "and proposes a fix as a pull request that a person merges". That last
part isn't built. Today it explains; it never touches a repository.

It isn't for Argo CD sync or rollout failures (that's Incident Triage), drift scan findings (Terraform Drift) or
public repositories. The decisions behind the scope are
[ADR-0027](/posts/projects/platform-wardens/architecture-decision-records/#adr-0027) (code decides, the model
explains, knowledge lives in pattern packs) and
[ADR-0028](/posts/projects/platform-wardens/architecture-decision-records/#adr-0028) (a fix pull request's level
depends on what opening it can reach, and a person always merges).

## Who it serves

The owner team is DevOps and the reviewer team is SRE. The readers are the maintainers of whichever repository
failed: the finding goes to the DevOps cell, and a Slack message goes out for medium severity and above. Run
failures of the agent itself go to SRE on-call. Both currently land in the shared wardens Slack channel.

## Where it stands

| | |
|---|---|
| Version | 0.8.1 (2026-12-04), on `wardens` 0.14.0 |
| Lifecycle stage | `build`: deployed, not routable |
| Autonomy | L0, empty action catalog |
| Deployed | Yes, `apps/cicd-triage` on the `wardens` cluster |
| Model | Declared (explain stage), not configured on the cluster |
| Eval set | 59 cases, all passing, none owner-confirmed |

"Deployed but not routable" is the odd part. The worker pod runs and picks up work from Temporal, but every start
goes through the incident workflow, the console's Send included, and that workflow refuses an agent before `shadow`.
So right now the only way to see it work is the CLI, on a recorded run or a live run URL. I've written more about
that path in [How it works](/posts/projects/platform-wardens/cicd-triage-how-it-works/).

## Version history

Each version is a registry entry in the deploy repository. A published version never changes; a new one gets a new
number.

| Version | Date | What changed |
|---|---|---|
| 0.1.0 | 2026-11 (in the monorepo) | Deterministic core on recorded runs, 25 pattern packs, 59 eval cases, the whole doc set |
| 0.2.0 | 2026-11-19 | Its own repository from the agent template; behaviour unchanged |
| 0.3.0 to 0.3.2 | 2026-11-20 | The Temporal worker and live GitHub reads; deployed on `wardens` at stage `build` |
| 0.4.0 | 2026-12-03 | Attribution: who should act |
| 0.5.0 | 2026-12-03 | Grouping: one voice per cause on a push |
| 0.6.0 | 2026-12-03 | Standards deviations against the reusable-workflows catalog |
| 0.7.0 | 2026-12-03 | The explain stage (model, then a verifier, template on any failure) |
| 0.8.0 | 2026-12-03 | Every GitHub read through the shared GitHub MCP server; its own GitHub App retired |
| 0.8.1 | 2026-12-04 | The CLI's live mode names its session so mcp-guard accepts its calls |

0.7.0 and 0.8.0 raised risk and went through an approval in the console; 0.8.1 raised nothing and was published
directly. The details are on [Governance and evals](/posts/projects/platform-wardens/cicd-triage-governance-and-evals/).
Since 0.8.1 there's an unreleased image-base change (a newer openssl the Trivy gate asked for) and the `wardens` 0.14.0
bump; both are deployed under the same version, with no change in behaviour.

## The plan, phase by phase

The agent's repository keeps its plan in an `epic/` folder: one folder per phase, one file per task.

| # | Phase | Status | What is left |
|---|---|---|---|
| 1 | Triage a failed run from its log (locate, extract, classify, packs, CLI) | Done | New packs as new failures appear |
| 2 | Live GitHub reads and the worker on the cluster | In progress | A live run through MCP on the cluster |
| 3 | Evals, the agent doc set and shadow | In progress | Owner-confirmed labels, then a shadow run |
| 4 | Own repository, manifest and CI | Done | Nothing |
| 5 | Explain the failure (attribution, standards, grouping, a model stage) | In progress | The live with/without-model comparison |
| 6 | Trigger on every failed workflow run | In progress | The agent's own webhook rule, with shadow |
| 7 | Comments and fix pull requests by reach | In progress | `draft_fix` in shadow, then the catalogued actions |

Of the 21 tasks, the open ones are 013 (explain stage, waiting on the live comparison), 014 (the `workflow_run`
trigger), 016 (owner labels and shadow), 017 (fix pull requests; only the `prepare` checks are built) and 020 (the
live MCP run on the cluster).

## How it maps to the roadmap

On the public roadmap the agent is spread over
[Phase 2 steps](/posts/projects/platform-wardens/03-product-planning/#phase-2-steps) 1 to 4 and
[Phase 5 step](/posts/projects/platform-wardens/03-product-planning/#phase-5-steps) 1:

- **Phase 2, step 1** (decisions 0027 and 0028): done 2026-11-05.
- **Phase 2, step 2** (the failure lab, a repository of seeded faults in six build tools): done 2026-11-05. Its 17
  faults are the synthetic part of the eval set.
- **Phase 2, step 3** (the investigation: deterministic core, explain stage, `workflow_run`): in progress. Everything
  except the trigger and the live model comparison is built.
- **Phase 2, step 3a** (the webhook can start an agent for any failed run): done 2026-12-04 in the shared receiver.
  CI/CD Triage's own rule is held back until the agent reaches `shadow`.
- **Phase 2, step 4** (shadow, then comments and L1 fix pull requests in low-reach repositories): planned.
- **Phase 5, step 1** (a fix pull request after approval where opening reaches secrets): planned.

## What waits on the owner

This is the honest bottleneck. The code for the next stage is mostly there; the decisions aren't mine to take.

1. **Eval labels.** Every one of the 59 labels was drafted from the run's evidence by Claude, not confirmed. The
   framework's `eval-dataset` rule wants at least five owner-confirmed real cases, one prompt-injection case and one
   no-action case before `shadow`. A review list of 13 cases covering all three is ready; the answer it needs is
   "confirm all except X".
2. **The stage change.** After the labels, a draft pull request moves the manifest to `shadow`, and the new registry
   entry needs an approval in the console.
3. **A LiteLLM key for the model stage.** Without one the deployed worker has no model, so every explanation is the
   fixed template. The key goes in OpenBao; then ten live cases are compared with and without the model and the
   reviewer decides whether the explain stage stays.
4. **The webhook side.** Later, the GitHub App gets the `workflow_run` event and a webhook secret.

## What's next

Once it's in `shadow`, the `workflow_run` rule turns on and every failed run in scope starts a triage. Shadow is the
held-out test I don't have today: the packs were written from the same harvested logs as the eval cases, so the
current 59 of 59 shows coverage, not accuracy on failures it hasn't seen. The roadmap's exit for shadow is two
weeks and 30 reviewed failures meeting the floors.

After that come the actions of ADR-0028: a comment with the finding, then fix pull requests whose level depends on
the target repository's reach. The deterministic checks a drafted fix must pass are already written and tested
(`stages/prepare.py`), but nothing calls them yet.

{% include project-agent-nav.html %}
