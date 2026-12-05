---
layout: post
title: "Stack Author: Plan and status"
date: 2026-12-05 02:20:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Stack Author, Roadmap]
description: "Where Stack Author stands: shadow at L1, seven versions from v0 to plans read through mcp-zot, its epic phases, and what still waits on the owner."
project: platform-wardens
project_agent: stack-author
agent_page: 1
agent_page_title: "Plan and status"
image:
  path: /assets/img/projects/platform-wardens/agents/stack-author/stack-author-plan-and-status.webp
  alt: "Stack Author: Plan and status - Projects hero image"
---

Stack Author is the one warden you talk to. You describe an infrastructure change in plain words, it works out
which infra repository, stack and module that means, shows you the exact `resources.yaml` diff, and opens a draft
pull request only when you press the button. This page is where it stands on 5 December 2026: what's built, what
each version changed, and what's still open.

<!-- more -->

{% include project-agent-nav.html %}

## What it's for and who it serves

The homelab's infrastructure lives in six Terragrunt repositories (`infra-azure`, `infra-aws`, `infra-gcp`,
`infra-github`, `infra-cloudflare`, `infra-local`), built from roughly 200 modules in the shared `platform-as-code`
library. Each module has its own keys. Writing a stack entry by hand means finding the right module, reading its
README, copying the conventions of the neighbouring stacks, and hoping the plan agrees.

A form per module would have to be built and kept in step with 200 modules, and a generic form can't ask the right
follow-up question. That's the argument in the agent's why-an-agent doc, and it's why this is a model stage and not a
script: the judgment is reading a module's docs and a stack's conventions, then asking for what's missing. Everything
after the model's proposal is deterministic code.

It serves whoever needs infrastructure on the platform, today that's me, through the **Author** tab of the operator
console. The business measures it will be judged on are the time from a request to a reviewable pull request, and the
share of its pull requests whose first plan passes. Neither is measured yet: the ROI doc says so plainly, because in
shadow a person starts every conversation and reviews every pull request.

## Where it stands

| | |
|---|---|
| Lifecycle stage | `shadow` (routable, [ADR-0029](/posts/projects/platform-wardens/architecture-decision-records/#adr-0029)), but a person still starts every conversation |
| Highest autonomy | L1: a draft pull request ([ADR-0013](/posts/projects/platform-wardens/architecture-decision-records/#adr-0013)) |
| Version deployed | 0.7.0, the digest CI wrote to the gitops app on 4 December |
| `wardens` library pin | 0.13.2 (a bump to 0.14.0 is open) |
| Model | `qwen3.6-35b-a3b`, the homelab's local chat model behind LiteLLM, thinking turned off |
| Design decision | [ADR-0026](/posts/projects/platform-wardens/architecture-decision-records/#adr-0026) |

It's been in its own repository since 19 November, when the repo-per-agent plan moved every agent out of the
monorepo ([ADR-0040](/posts/projects/platform-wardens/architecture-decision-records/#adr-0040)).

## Version history

Every published version is an immutable entry in the `wardens-deploy` registry
([ADR-0042](/posts/projects/platform-wardens/architecture-decision-records/#adr-0042)). Four of them needed a
reviewer's press because a risk rule fired; [Governance and evals](/posts/projects/platform-wardens/stack-author-governance-and-evals/)
lists which.

| Version | Date | What changed |
|---|---|---|
| 0.1.0 | November | v0 in the monorepo: one Temporal workflow per conversation, five read tools, a checked diff, a draft PR on confirmation, the plan's counts posted back. Later: choices as buttons, `find_resource`, org preference profiles, a weekly refresh of the targets file |
| 0.2.0 | 2026-11-19 | Its own repository, made from the agent template, CI through `agent-ci` |
| 0.2.1 | 2026-11-20 | Fixes from a live conversation: a model that repeated the same read, and a turn that ran out of tool calls, now end with a useful next question instead of an error |
| 0.3.0 | November | GitHub through the shared GitHub MCP server; the agent's own GitHub App stopped being used (deleted on 2026-11-28). Never published as its own registry entry |
| 0.4.0 | 2026-11-27 | A dependency check and four live Azure checks in `prepare` |
| 0.5.0 | November | The dependency check for every provider, driven by a reviewed table (`config/lookups.yaml`, 88 rows) |
| 0.6.0 | 2026-11-28 | The new MCP servers granted (`azure_extras`, `entra`, `aws`, `gcp`), and the capability marked `proposalOnly` |
| 0.7.0 | 2026-12-04 | Terraform plans read from Zot through our own `mcp-zot` server, replacing the last direct call in the cluster |

The dates are the registry approvals where there was one. The others come from the changelog, which doesn't date
every version.

## The plan, phase by phase

The agent's plan lives in its repository's `epic/` folder: five phases and a backlog.

| Phase | Status | What's done | What's left |
|---|---|---|---|
| 00 From a conversation to a checked draft PR | In progress | v0, the checked exact diff, choices and cloud filtering, the weekly targets refresh, org preferences, a proposal must follow a read of every module it uses | Task 020, a "the model is waking up, try again in a few minutes" reply, is blocked on my yes or no |
| 10 Runtime on the wardens library | Done | Built on the library's stages, clients and guardrails; budgets and limits from the manifest; traces, logs and run records; advisory memory; Continue-As-New | Nothing |
| 20 Evals, the doc set and a tested runbook | In progress | 16 synthetic eval cases on the library's harness; the full agent doc set | Task 015, real conversations labelled by me and an accepted report; task 018, the runbook exercised on the cluster |
| 30 Shared MCP servers | In progress | GitHub through MCP (022) and the dependency and Azure checks (023) are built and granted; plans from Zot in 0.7.0 | `Requested-By` from the client rather than the agent, a live conversation on the current worker, Kubernetes lookups (0.8.0, a draft PR), and web search in the chat (016) |
| 40 Own repository, CI and the registry | In progress | Own repo, template answers that follow the pin, the image base with the openssl fixes | Task 017, `registry: true` in the CI call |
| Backlog | Blocked | | Task 021: port or discard an unfinished module-authoring feature from before the repo split |

Two places where the plan hasn't caught up with reality, which I'd rather say than hide. The epic still lists
"approve 0.6.0" as waiting on me, but the registry shows 0.6.0 approved on 28 November. And task 017 is open even
though the 0.4.0 and 0.7.0 entries were requested by `agent-ci` itself. Both are bookkeeping, and both need fixing
in the epic.

## Roadmap rows it maps to

| Roadmap row | Status there |
|---|---|
| [Phase 2 step 6](/posts/projects/platform-wardens/03-product-planning/#phase-2-steps): a chat that turns a request into a stack change and opens a draft PR | In progress: a conversation on the current worker is left |
| [Phase 0 step 10a](/posts/projects/platform-wardens/03-product-planning/#phase-0-steps): the MCP tool platform, done when "Stack Author reads every cloud through MCP" | Done, with 0.6.0 approved on 2026-11-28 |
| [Phase 0 step 10b](/posts/projects/platform-wardens/03-product-planning/#phase-0-steps): MCP is the only way out for every agent | In progress: 0.7.0 reads plans through `mcp-zot`; the weekly targets refresh is Stack Author's last direct client |
| [Phase 0 step 10](/posts/projects/platform-wardens/03-product-planning/#phase-0-steps): web search over MCP | Done for the platform; Stack Author dropped its unused grant on 2026-11-18 |

Stack Author wasn't in the original phase 2. It's the catalog's "environment request to PR" agent, pulled forward
because the homelab had a real need for it and it reuses drift's draft-PR path.

## What's next

In order:

1. **A conversation end to end on the current worker.** A request that ends in a draft PR with its plan result in
   the chat, on 0.7.0. That's the roadmap row's done-when, and it would also be the first live read of a plan through
   `mcp-zot`, which nothing has recorded yet.
2. **0.8.0, Kubernetes lookups.** A draft PR checks three Kubernetes kinds (a ServiceAccount, a SecretStore and an
   Argo CD AppProject) through the shared Kubernetes MCP server. It adds a server, so it needs a registry approval.
3. **Real eval cases.** At least five real conversations recorded with the live model and labelled by me, then an
   accepted report. Until then, none of the 16 cases counts toward promotion.
4. **The runbook tested on the cluster:** hold and resume with the kill switch, rollback, and the dated "Last tested"
   line.
5. **The targets refresh inside the cluster**, so the last `directAccess` entry goes.

## What waits on me

- A yes or no to the cold-start reply (task 020).
- Approving 0.8.0 in the console once it merges, then refreshing the agent's gateway key with my OpenBao sign-in.
- Labels for the real conversations, and accepting the report (task 015).
- Keeping or discarding the old module-authoring work (task 021).
- The targets refresh's own pull request, open since 23 November.

{% include project-agent-nav.html %}
