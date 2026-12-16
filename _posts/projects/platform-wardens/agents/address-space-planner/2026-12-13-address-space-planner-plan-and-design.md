---
layout: post
title: "Address Space Planner: Plan and design"
date: 2026-12-13 09:04:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Address Space Planner]
description: "The network agent that keeps the CIDR inventory, reports overlaps and nearly-full subnets and proposes the next free range: its skills, design and where it is today."
project: platform-wardens
project_agent: address-space-planner
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/address-space-planner/address-space-planner-plan-and-design.webp
  alt: "Address Space Planner: Plan and design - Projects hero image"
---

Docker bridges, k3d pod and service ranges, Tailscale routes and the clouds' VNets and VPCs were each picked on
their own day, and nothing checks that they still don't collide. The Address Space Planner keeps that inventory,
reports overlaps and nearly-full subnets each week, and, when someone needs a new range, proposes one that fits. It is
built on recorded answers and isn't deployed yet.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

Two modes. A scan lists every CIDR in use across the homelab and the clouds and what's wrong with it: overlaps
that are routed in one connectivity domain (or only latent across domains), the same network declared twice, subnets
outside their network, nearly-full subnets, live ranges outside the declared ones and reservations that collide.

An allocation answers "I need a /24 for a new VNet in dev": the best-fit free range of that size from a named pool,
avoiding everything in use, reserved or set aside. It's advice: the range is only taken when a person adds it to the
address plan by pull request.

It's one of five read-only network agents in the SRE cell ([ADR-0060](/posts/projects/platform-wardens/architecture-decision-records/#adr-0060)). Each starts and stays at L0: it reads and
reports, and never changes a record, a route, a rule or a policy.

## The skills it starts with

Three playbooks from the shared SRE skills library, drawn from Google's SRE books ([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)):

- **capacity-planning**: fullness thresholds and planning a range before it runs out.
- **cloud-reliability**: what each cloud reserves in a subnet and why overlaps break peering later.
- **configuration-design**: the address plan as the declared intent the scan compares with.

They're reference only until a stage cites one, and that citation is a reviewed change.

## Intended design

The design below is built and passes its evals on recorded answers; it hasn't run against a live system.

- **Input:** a weekly scan, or a person asking for a range in the console or the team chat; later, Stack Author asking for a free range while it writes a new network stack.
- **Output:** one finding per issue (at most 20) or one answer with the range, alternatives and free blocks, and a report. Cloud resource ids stay in the report for people and never reach the model.
- **MCP tools:** GitHub's MCP server (the declared k3d stacks in the local infrastructure repository), the shared Kubernetes server (Node pod ranges and ServiceCIDRs) and mcp-metrics. The Tailscale server and the cloud network reads join once they're reviewed; until then those sources are gaps, and an allocation that would depend on them is refused. Every call goes through the model gateway's MCP endpoint and the guard in front of each
  server, which checks the agent, the tool and its arguments. The agent holds no credential of its own.
- **Autonomy:** L0. Overlaps, fullness and allocations are Python's `ipaddress` code. The model phrases the findings and never chooses a CIDR; text that names a range the answer doesn't is replaced by the fixed wording.
- **Handoffs:** Stack Author will ask it for a free range. The planner already accepts that; Stack Author doesn't request it yet, so the handoff is planned.

## Where it is today

0.2.0, built on 2026-12-13 on recorded MCP answers, with 15 eval cases (including a prompt injection in a VNet tag). Its registry entry is approved. It is at the `build` stage.

Since 2026-12-17 it runs in shadow (0.3.1): deployed in the wardens cluster with its MCP grants and its weekly schedule. People check every run before it's promoted.

Roadmap: [Phase 4, step 5e](/posts/projects/platform-wardens/03-product-planning/#phase-4-steps).

## What has to happen before it's built

It's built on recordings; these are the steps before it runs on live reads:

1. mcp-tailscale and the cloud network reads reviewed and granted.
2. The address plan (pools, reservations, ranges to avoid) in the deploy config.
3. Stack Author's handoff, then a shadow deployment with weekly scans checked by a person.

{% include project-agent-nav.html %}
