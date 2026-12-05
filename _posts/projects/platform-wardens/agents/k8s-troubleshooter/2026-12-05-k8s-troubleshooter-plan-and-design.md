---
layout: post
title: "Kubernetes Troubleshooter: Plan and design"
date: 2026-12-05 02:36:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Kubernetes Troubleshooter]
description: "The planned agent that diagnoses crash loops, OOM kills, pending pods and failed rollouts, its SRE skills, intended design and what it still lacks."
project: platform-wardens
project_agent: k8s-troubleshooter
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/k8s-troubleshooter/k8s-troubleshooter-plan-and-design.webp
  alt: "Kubernetes Troubleshooter: Plan and design - Projects hero image"
---

A pod in `CrashLoopBackOff` at night usually ends the same way: someone reads events, logs and the last rollout, and
picks between a fix, a restart and a rollback. The Kubernetes Troubleshooter is meant to do that reading and hand the
person a diagnosis with its evidence. It exists today as a repository and a set of playbooks; nothing below is built.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

The manifest's purpose: diagnose a failing Kubernetes workload (crash loops, OOM kills, pending pods, failed rollouts,
probe failures) and recommend a fix, restart or rollback.

The people it serves are whoever is on call for the homelab clusters, in the SRE domain. I see two triggers. The main
one is a handoff from incident triage, once triage has decided an alert is about a workload rather than a pipeline or
a database. The other is a person asking from the console about a namespace and a workload.

## The skills it starts with

Three playbooks from a shared SRE skills library, drawn from Google's SRE books
([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)):

- **effective-troubleshooting**: a problem statement, a hypothesis tree and divide-and-conquer, with the evidence logged.
- **cascading-failures**: retry storms, latency spirals and shared fate, for when one failing pod is a symptom.
- **handling-overload**: load shedding, throttling and graceful degradation, for the cases where "restart it" makes
  things worse.

They're reference only until a stage cites one, and that citation is a reviewed change.

## Intended design

This is planned, not built.

- **Input:** a cluster, a namespace and a workload, plus the alert or symptom that brought it here. The schema today
  is the template's single `subject` field.
- **Output:** a diagnosis with the evidence behind it and one recommendation: fix, restart or rollback.
- **MCP tools:** the shared Kubernetes MCP server exists and reads all six homelab clusters, read-only: nodes, pods,
  deployments, statefulsets, PodDisruptionBudgets, admission webhooks and EndpointSlices. That covers pending pods,
  rollout status and restart counts. It deliberately doesn't serve pod logs, Secrets, ConfigMaps or exec, and events
  aren't in its read set. A troubleshooter needs logs and events, so either the Log analysis agent supplies the logs
  or a new read tool is added behind the guard. Memory pressure before an OOM kill would come from Metrics Analysis.
- **Autonomy:** L0 to start; the project goal sets L2 as the target, so a restart or rollback would one day run after
  a named approver sees the parameters. That needs the L2 design for SRE, which is still open.
- **Handoffs:** called by incident triage. It would most likely ask Log analysis and Metrics Analysis for evidence,
  and the Rollback Advisor when a release lines up with the failure.

## Where it is today

Created on 2026-12-04 from the agent template (wardens 0.13.0), at the `qualify` stage. The repository has the
manifest with its purpose and one capability, `k8s.troubleshoot`, the template's placeholder workflow (read the
input, emit one `inconclusive` finding), two synthetic eval cases, the doc skeletons and the `skills/` folder.

Decision 0057 planned no registry entry for a skills-only repository, and its README says so; the registry does hold
an approved 0.1.0 entry for it, made from the template's manifest. Nothing is deployed.

Roadmap: [Phase 2, step 9](/posts/projects/platform-wardens/03-product-planning/#phase-2-steps), "a second SRE
agent", planned and not built.

## What has to happen before it's built

1. **G0:** a written why-an-agent (the doc is still the template's questions), a business measure and an intake entry.
2. **G1:** its own phase and specification, a confirmed threat model, an eval set and its identity. Fault injection
   on a lab cluster is the obvious source of cases, the same way incident triage got its evals.
3. **The log and event gap:** decide whether logs come through the Log analysis agent or a new read tool, and how
   events are read.
4. **G2:** eval thresholds met on historical cases, kill switch tested, cost measured; 30 real cases before shadow.

> **TODO:** Does the troubleshooter get logs only through the Log analysis agent, or its own bounded log tool on the
> Kubernetes server?
{: .prompt-warning }

{% include project-agent-nav.html %}
