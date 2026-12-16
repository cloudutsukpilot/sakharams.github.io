---
layout: post
title: "Exposure Auditor: Plan and design"
date: 2026-12-13 09:03:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Exposure Auditor]
description: "The network agent that lists what the internet can reach and checks each item against the intended-exposure list: its skills, design and where it is today."
project: platform-wardens
project_agent: exposure-auditor
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/exposure-auditor/exposure-auditor-plan-and-design.webp
  alt: "Exposure Auditor: Plan and design - Projects hero image"
---

Something becomes public in many ways: a DNS record, a tunnel route without an Access app, a Pages project, a cloud
security rule open to any source, a Tailscale Funnel. The Exposure Auditor builds the full list every day and compares
it with what I said should be public. It is built on recorded answers and stays at the `qualify` stage until it has
its live reads.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

It reads everything the internet can reach: Cloudflare DNS, tunnel routes with the Access app and decision that
covers each, Pages domains, the rules open to any source, public addresses and internet load balancers in Azure, AWS
and GCP, and Tailscale Funnel. It compares that with an intended-exposure list I keep in the deploy config: what is
exposed without being on the list, what is on the list but weaker than intended (an Access app that bypasses where the
list says admins only), and list entries whose resource is gone or whose review date has passed.

For a name the list says is gated, it sends one HTTP HEAD to check the gate is really there. Nothing else is probed.

It's one of five read-only network agents in the SRE cell ([ADR-0060](/posts/projects/platform-wardens/architecture-decision-records/#adr-0060)). Each starts and stays at L0: it reads and
reports, and never changes a record, a route, a rule or a policy.

## The skills it starts with

Three playbooks from the shared SRE skills library, drawn from Google's SRE books ([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)):

- **configuration-design**: the intended-exposure list as the declared intent the audit compares with.
- **security-incident-response**: what a person does with an unexpected exposure, in order.
- **security-reliability-design**: least exposure, and why an exception has a review date.

They're reference only until a stage cites one, and that citation is a reviewed change.

## Intended design

The design below is built and passes its evals on recorded answers; it hasn't run against a live system.

- **Input:** a daily schedule, a run after an infrastructure apply (a webhook rule still to add) or a person in the console.
- **Output:** one finding per issue and a report. The full inventory is a confidential report kept in the console; a channel post lists finding subjects only.
- **MCP tools:** none granted yet. Once the Tailscale server and the cloud network reads are reviewed it gets bounded reads from mcp-cloudflare, the AWS, GCP and Azure servers, mcp-tailscale and mcp-netprobe (HEAD only, on gated names). Every call goes through the model gateway's MCP endpoint and the guard in front of each
  server, which checks the agent, the tool and its arguments. The agent holds no credential of its own.
- **Autonomy:** L0. Reading, comparing and classifying are code. The model writes a summary that cites finding ids, never sees the inventory and can't change a finding.
- **Handoffs:** for an exposure in Azure or AWS it suggests the Change Correlator, to find who opened it. Both manifests allow that today; it runs once the auditor is deployed.

## Where it is today

0.2.0, built on 2026-12-13 on recorded MCP answers, with 16 eval cases. Its registry entry is approved. It stays at the `qualify` stage: the reads are wired through MCP but the manifest grants nothing until its servers are reviewed, and the stage moves to `build` with the live release.

Since 2026-12-17 it runs in shadow (0.3.1): deployed in the wardens cluster with its MCP grants (the Tailscale and cloud network reads included) and its daily schedule. Its first live audit didn't finish yet, a fix is in progress. People check every run before it's promoted.

Roadmap: [Phase 4, step 5d](/posts/projects/platform-wardens/03-product-planning/#phase-4-steps).

## What has to happen before it's built

It's built on recordings; these are the steps before it runs on live reads:

1. mcp-tailscale and the cloud network reads reviewed and deployed, then its bounded grants.
2. The intended-exposure list filled in and reviewed by me.
3. The webhook rule that runs it after an apply, then a shadow deployment.

{% include project-agent-nav.html %}
