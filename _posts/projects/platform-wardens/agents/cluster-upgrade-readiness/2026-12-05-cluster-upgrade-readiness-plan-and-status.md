---
layout: post
title: "Cluster Upgrade Readiness: Plan and status"
date: 2026-12-05 02:25:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Cluster Upgrade Readiness, Kubernetes, Roadmap]
description: "Cluster Upgrade Readiness is in shadow at L0, reads only its own cluster weekly, and has a move to MCP, the other five clusters and an eval harness still to do."
project: platform-wardens
project_agent: cluster-upgrade-readiness
agent_page: 1
agent_page_title: "Plan and status"
image:
  path: /assets/img/projects/platform-wardens/agents/cluster-upgrade-readiness/cluster-upgrade-readiness-plan-and-status.webp
  alt: "Cluster Upgrade Readiness: Plan and status - Projects hero image"
---

Cluster Upgrade Readiness answers one question before an upgrade: what would block or break it, and in what order to
do it. It has no model and never writes anything; it reads, checks against published rules, and writes a report. This
page is where it stands on 5 December 2026.

<!-- more -->

{% include project-agent-nav.html %}

## What it's for and who it serves

An upgrade usually fails for reasons you could have known the week before: an API removed in the target that some
client still calls, a kubelet too far behind, an admission webhook with `failurePolicy: Fail` and no backend, a drain
that can't finish, a backup that isn't good. Finding those by hand on every cluster means reading metrics, release
channels and object status before each upgrade, and in practice nobody does it on time.

It serves the platform team, which on the homelab is me, before an upgrade of any of the six k3d clusters (`core`,
`platform`, `mon`, `ai`, `wardens` and `gpu`). It's built provider-neutral: k3s and k3d first, with AKS, EKS and GKE as
small adapters later ([ADR-0017](/posts/projects/platform-wardens/architecture-decision-records/#adr-0017)).

Is it even an agent? Its own why-an-agent doc says it's a workflow, step 2 in
[ADR-0009](/posts/projects/platform-wardens/architecture-decision-records/#adr-0009)'s order of preference: fixed checks
and a fixed plan order, no model. It runs on the wardens platform because it gets the schedule, the kill switch, the
run records, the registry and the console for free. I think that's the right call, and I'd rather it stayed
model-free for anything that decides a blocker.

The first run that justified it was a local one on 2 November: all five clusters it could reach were on
v1.35.5+k3s1 with stable at v1.36.5+k3s1, and `platform` and `ai` were blocked because their newest Velero backup was
`PartiallyFailed` and the last `Completed` one was three weeks old. Nobody had noticed.

## Where it stands

| | |
|---|---|
| Lifecycle stage | `shadow`: routable, so a person can ask for an assessment in the console; people read every report |
| Highest autonomy | L0: findings and a report, an empty action catalog |
| Version deployed | 0.3.0 on the `wardens` cluster since 20 November (the image has been rebuilt since for the base image and library bumps) |
| `wardens` library pin | 0.12.3 (a bump to 0.14.0 is open) |
| Model | None |
| Reads | Only the `wardens` cluster, with its own 15-minute service account token |

## Version history

| Version | Date | What changed |
|---|---|---|
| 0.1.0 | 2026-11-03 | v0 in the monorepo: the generic checks, the k3d backup check, the k3s adapter, the ordered plan, a local CLI |
| 0.2.0 | 2026-11-19 | Its own repository on the agent template, CI through `agent-ci`; no change in behaviour |
| 0.3.0 | 2026-11-20 | A Temporal worker on `wardens`: a weekly schedule (Monday 06:00 IST), console requests, a Slack digest per run |
| 0.3.1 | Draft | The weekly schedule reads all six clusters ([homelab ADR 0117](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0117), option A) |
| 0.4.0 | Open PR | Cluster and channel reads through `wardens.mcp` instead of `kubectl` and a direct HTTP client |

0.1.0's date is the roadmap's "runs locally against the k3d clusters"; 0.3.0's is its registry approval.

## The plan, phase by phase

| Phase | Status | What's left |
|---|---|---|
| 00 Readiness checks and an ordered plan | Done | Nothing |
| 10 Framework contracts, library tools, the in-cluster worker | In progress | A weekly run seen producing a report per cluster without an operator; a replay test with the first workflow change |
| 20 Own repository, CI and the deploy | Done | Nothing |
| 30 Evals and the agent doc set | In progress | The eval harness, 5 real cases, a prompt-injection and a no-action case, my labels |
| 40 Managed clusters and chart compatibility | To do | AKS, EKS, GKE adapters; each chart's `kubeVersion` against the target |
| 50 Read every homelab cluster | To do | Trust for a second short-lived token on the other five clusters, and 0.3.1 |

One thing the epic doesn't track yet: the 0.4.0 move to MCP (task 017 in its PR) isn't a task file on `main`.

## Roadmap rows it maps to

| Roadmap row | Status there |
|---|---|
| [Phase 3 step 1](/posts/projects/platform-wardens/03-product-planning/#phase-3-steps): removed APIs, node skew, fail-closed webhooks and backups, with an ordered plan, done when "a weekly run reports each cluster's blockers and plan" | In progress: deployed in shadow reading only its own cluster; moving onto the shared Kubernetes MCP server, with a new registry entry, is left |
| [Phase 0 step 10b](/posts/projects/platform-wardens/03-product-planning/#phase-0-steps): MCP is the only way out | In progress: Cluster Upgrade Readiness is one of the three agents left with direct clients |

It was built ahead of plan: phase 3 is "complete the portfolio", and this agent ran locally on 3 November.

## What's next

1. **0.4.0, reads through MCP.** The open PR swaps `kubectl` for the shared Kubernetes MCP server's `resources_list`,
   bounded to the six homelab contexts and the kinds the checks read, and the k3s channels page for web search's
   `web_url_read`, bounded to one URL. No kubeconfig, no `kubectl` in the image. It was checked live against
   `k3d-wardens`. One loss: the server has no `/metrics` tool, so the deprecated-API check reports "not checked" until a
   Grafana MCP server can serve `apiserver_requested_deprecated_apis` from Mimir.
2. **All six clusters.** Once 0.4.0 is live, the Kubernetes server already reads every cluster, which may make the
   0.3.1 draft's second-token route unnecessary. I'd decide that after 0.4.0 runs.
3. **An eval harness and real cases**, starting with the 2 November fleet.
4. **A weekly report seen** in the run records, which closes phase 10.

## What waits on me

- Approving 0.4.0 in the console after it merges (two new grants), then `mcp-keys.sh cluster-upgrade-readiness` with
  my OpenBao sign-in, and the gitops change that gives the pod its MCP URL and key.
- If the 0.3.1 route stays: installing the token trust on each cluster and restarting gpu, ai, mon, platform and core
  (sudo on the hosts), and rerunning a failed apply in `infra-local`.
- Labels for the first eval cases.

{% include project-agent-nav.html %}
