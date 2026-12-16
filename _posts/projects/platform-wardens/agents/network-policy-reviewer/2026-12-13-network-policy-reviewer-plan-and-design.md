---
layout: post
title: "Network Policy Reviewer: Plan and design"
date: 2026-12-13 09:02:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Network Policy Reviewer]
description: "The network agent that finds namespaces without a default-deny and judges whether a NetworkPolicy change is safe: its skills, design and where it is today."
project: platform-wardens
project_agent: network-policy-reviewer
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/network-policy-reviewer/network-policy-reviewer-plan-and-design.webp
  alt: "Network Policy Reviewer: Plan and design - Projects hero image"
---

NetworkPolicies are easy to get wrong in both directions: a namespace with no default-deny lets anything in, and a
new policy with a too-narrow selector quietly cuts off a database. The Network Policy Reviewer checks the clusters each
week and, on a pull request that changes a policy, works out which flows the change opens and closes. It is built on
recorded answers and isn't deployed yet.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

Two jobs. The weekly audit lists namespaces with pods but no ingress default-deny, policies that select no pods,
policies that allow all ingress (high when they sit in front of a data store), egress open to the whole internet and
selectors that match nothing. Accepted cases live in an exceptions list, each with a reason and an expiry.

The review runs when a gitops pull request changes a NetworkPolicy: on the target cluster's live labels, which flows
open and close, which pods become isolated or lose isolation, and whether a default-deny goes away. A templated or
patched policy it can't evaluate is reported as inconclusive, never as safe.

It's one of five read-only network agents in the SRE cell ([ADR-0060](/posts/projects/platform-wardens/architecture-decision-records/#adr-0060)). Each starts and stays at L0: it reads and
reports, and never changes a record, a route, a rule or a policy.

## The skills it starts with

Three playbooks from the shared SRE skills library, drawn from Google's SRE books ([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)):

- **configuration-design**: policies as configuration that should say what it means.
- **designing-for-resilience**: a deny that cuts a dependency is an outage, so the review names lost flows first.
- **security-reliability-design**: default-deny as the baseline and why exceptions expire.

They're reference only until a stage cites one, and that citation is a reviewed change.

## Intended design

The design below is built and passes its evals on recorded answers; it hasn't run against a live system.

- **Input:** the weekly schedule (Monday morning) for the audit; a gitops pull request's check run, or a person naming a pull request, for the review.
- **Output:** one finding per problem (rules NP001 to NP007) or one per review (the flow delta and rules NP101 to NP105), and a report. At L0 it posts nothing on the pull request; a comment comes only after promotion, at L1.
- **MCP tools:** the shared Kubernetes server (namespaces, NetworkPolicies and pod labels on each cluster) and GitHub's MCP server (the pull request's files and check run). It never reads a pull request's title, body or comments, a pod's spec, a Secret or a ConfigMap. Every call goes through the model gateway's MCP endpoint and the guard in front of each
  server, which checks the agent, the tool and its arguments. The agent holds no credential of its own.
- **Autonomy:** L0. Rules set every severity and outcome. The model only words a reviewed pull request's flow delta, from the computed delta with anything that looks like a token or an address removed.
- **Handoffs:** none: no agent hands off to it and it suggests no handoffs.

## Where it is today

0.2.0, built on 2026-12-13 on recorded MCP answers, with 20 eval cases that pass every floor. Its registry entry is approved. It is at the `build` stage and isn't routable before shadow.

Since 2026-12-17 it runs in shadow: deployed in the wardens cluster with its MCP grants. The 0.3.1 release that turns its weekly schedule on is still rolling out. People check every run before it's promoted.

Roadmap: [Phase 4, step 5c](/posts/projects/platform-wardens/03-product-planning/#phase-4-steps).

## What has to happen before it's built

It's built on recordings; these are the steps before it runs on live reads:

1. The Kubernetes server's read role for Namespace, NetworkPolicy and Argo CD Application.
2. The gitops workflow that runs on a policy change, and the webhook rule that starts a review from it.
3. A shadow deployment: weekly audits and real reviews checked by a person.

{% include project-agent-nav.html %}
