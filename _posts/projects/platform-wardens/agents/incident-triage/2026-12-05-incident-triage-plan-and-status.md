---
layout: post
title: "Incident Triage: Plan and status"
date: 2026-12-05 02:10:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Incident Triage, Roadmap]
description: "Where Incident Triage stands: an L0 shadow agent that records a routed alert as a finding, what's done, what's open and what waits on the owner."
project: platform-wardens
project_agent: incident-triage
agent_page: 1
agent_page_title: "Plan and status"
image:
  path: /assets/img/projects/platform-wardens/agents/incident-triage/incident-triage-plan-and-status.webp
  alt: "Incident Triage: Plan and status - Projects hero image"
---

Incident Triage is the smallest agent in the fleet, on purpose. Today it does one thing: when routing sends it a
firing alert, it records that the alert arrived as a finding and posts one Slack message saying nobody has looked into
it yet. It doesn't diagnose anything. This page says why it was built that way, what's finished, and what has to happen
before it earns the name "triage".

<!-- more -->

{% include project-agent-nav.html %}

## What it's for

The agent exists to prove a path, not to answer a question. Before it, every Wardens task named its capability in
advance: a drift scan, a GitHub webhook, a person in the console. Alerts were different. Alertmanager only talked to
Slack, and the router had nothing to route. [ADR-0029](/posts/projects/platform-wardens/architecture-decision-records/#adr-0029)
decided that alerts are routed by rules first, then a classifier, then a person, and asked for a minimal agent at the
end of that route so a real alert could be followed end to end without acting on production alerts.

So v0 is a target. A named test alert, `WardensRoutingTest`, goes from Mimir's Alertmanager through the alert receiver,
a routing rule and the router's incident workflow, and arrives here. If a finding shows up in the console and a message
shows up in Slack, the route works.

Later, this is where a firing alert gets its first diagnosis. The manifest already says who it's for: owner team
`devops`, reviewer team `sre`, domain `sre`, and the finding goes to the SRE audience.

## Stage and autonomy level

| | Today |
|---|---|
| Lifecycle stage | `shadow`: routable, and people check every run |
| Highest autonomy level | L0, findings only; the action catalog is empty |
| Model | None (`models: []`); every step is deterministic |
| Tools a stage calls | None. One MCP read is granted for the gateway's smoke check (see [How it works](/posts/projects/platform-wardens/incident-triage-how-it-works/)) |
| What reaches it | Only the rule `routing-test`, which matches `WardensRoutingTest`, plus direct requests from the console |

The levels are the ones in [ADR-0007](/posts/projects/platform-wardens/architecture-decision-records/#adr-0007).
L0 is the ceiling until diagnosis exists, and even the planned diagnosis stays L0.

## Version history

| Version | When | What changed |
|---|---|---|
| 0.1.0 | 2026-11-05 | v0 in the platform-wardens monorepo: records a routed alert as one finding and one notification, no model, no tools. The route was checked live the same day |
| 0.2.0 | 2026-11-19 | Its own repository, made from the agent template: the first agent moved out of the monorepo, the pilot of [ADR-0040](/posts/projects/platform-wardens/architecture-decision-records/#adr-0040). No change in behaviour |

Since 0.2.0 the agent's version hasn't moved, because its behaviour hasn't. What has moved is the library underneath:
`wardens bump` pull requests took the pin from 0.4.0 to 0.14.0, each running `copier update` so the template's fixes
arrive with the library. The latest change, on 2026-12-04, moved the image base so it installs the openssl fix the
Trivy gate asked for. The same day the [SRE skills](#whats-next) were copied in.

## Work in its epic

The repository tracks its own work in `epic/`, five phases and eighteen numbered tasks (some numbers were never used).

| Phase | Status | What's done | What's left |
|---|---|---|---|
| Record a routed alert (v0) | Done | One finding and one message per routed alert; inputs and findings validated by the library; limits, budget, memory and handoffs declared in the manifest; JSON logs and a span per step; the MCP web-search grant | Nothing |
| Kill switch and its drill | In progress | The workflow checks the kill switch before it emits | A drill on the live worker; the runbook still says "Last tested: not recorded" |
| Evals and the agent doc set | In progress | Two synthetic eval cases run through the real workflow; the full doc set and a generated agent card | Real, owner-confirmed cases and an accepted report |
| Own repository, CI and the wardens pin | In progress | Own repo from the template, CI that signs, attests and promotes the digest, the openssl base image | CI's `registry: true`, so a `main` build publishes the registry entry |
| Diagnose an alert | To do | Nothing | Everything: cluster access, RAG and `mon` tools, a diagnosis stage |

## On the roadmap

Two rows in [Phase 1 steps](/posts/projects/platform-wardens/03-product-planning/#phase-1-steps) belong to this agent,
and one more depends on it.

- **Step 5, incident triage reached by an alert.** In progress. The route has worked since 2026-11-05, and the agent
  became the first one in its own repository on 2026-11-19. What keeps it "in progress" is the open work above.
- **Step 6, incident triage that investigates.** Not started. Read-only access to every cluster with short-lived
  tokens, RAG and `mon` tools, and an eval suite built from injected faults. The read path exists since 2026-12-04: the
  shared Kubernetes MCP server reads every cluster read-only. This agent isn't granted it yet.
- **Step 7a, a metrics analysis agent.** Planned.
  [ADR-0056](/posts/projects/platform-wardens/architecture-decision-records/#adr-0056) splits evidence into a Log
  analysis agent and a Metrics analysis agent, and says incident triage calls both, plus the Change Correlator, as child
  tasks and puts their findings together.

## What's next

> **Planned, not built.** Everything in this section is design intent from the roadmap and ADR-0056. None of it runs
> today.
{: .prompt-info }

The diagnosis is a new design, not a small change to v0. I'd rather throw v0's single `emit` step away than bolt a
model onto it. The pieces, in the order the epic lists them:

1. **Read-only cluster access.** Pods, events and recent changes on the cluster the alert came from, through the
   Kubernetes MCP server and declared in the manifest. Every external call goes through `wardens.mcp`
   ([ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051)).
2. **Evidence from the other agents.** Instead of querying logs and metrics itself, triage asks Log analysis and
   Metrics analysis for the alert's scope and window, and the Change Correlator for what changed. Both analysis agents
   share one contract shape, so triage can line up a metric's change point with a log pattern's first occurrence.
3. **RAG over runbooks and past incidents.**
4. **A diagnosis stage.** A finding that says what probably caused the alert, with evidence and a confidence, still
   at L0. A model may join here, advisory only.
5. **Production alerts.** A routing rule for real alerts in wardens-deploy, not just the test alert.

The six SRE playbooks now in `skills/` (incident management, emergency response, effective troubleshooting, cascading
failures, crisis management, security incident response) are reference for that design.
[ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057) keeps them out of the code until a
stage uses one, reviewed and evaluated like any other change.

## Waiting on the owner

- **Confirm the eval labels and accept a report.** The two cases are written by the agent's author and marked
  `ownerConfirmed: false`; nothing counts toward promotion until the owner confirms them and accepts a report. More in
  [Governance and evals](/posts/projects/platform-wardens/incident-triage-governance-and-evals/).
- **Decide when to start the diagnosis design.** The epic puts it after real eval cases exist.

{% include project-agent-nav.html %}
