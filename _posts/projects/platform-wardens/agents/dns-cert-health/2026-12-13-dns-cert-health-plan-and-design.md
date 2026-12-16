---
layout: post
title: "DNS and Certificate Health: Plan and design"
date: 2026-12-13 09:00:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, DNS and Certificate Health]
description: "The network agent that checks every route has the right DNS record and a valid certificate and finds dangling records: its skills, design and where it is today."
project: platform-wardens
project_agent: dns-cert-health
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/dns-cert-health/dns-cert-health-plan-and-design.webp
  alt: "DNS and Certificate Health: Plan and design - Projects hero image"
---

Every app on the homelab has a route, a DNS record in one or two zones and a certificate. Each of those can drift
on its own: a record left behind after an app moves, a public CNAME pointing at a Pages project that no longer exists,
a cert-manager Certificate stuck not ready for days. DNS and Certificate Health reads all three every morning and
reports what doesn't line up. It is built on recorded answers and hasn't read a live system yet.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

For every route (Ingress, IngressRoute and HTTPRoute on each cluster, the Cloudflare tunnel routes and the Pages
custom domains) it answers four questions: is there a record in the right zone, does it point at the right place, does
the certificate served for the name cover it, chain to a trusted issuer and last at least 21 more days, and which
records have no route behind them at all. A dangling public CNAME is the one I care most about, because it's a
takeover risk. It also reports cert-manager Certificates that stay not ready, and, once the Tailscale server is
reviewed, tailnet device keys that expire soon.

It runs daily, and an alert from incident triage about a certificate can start a run scoped to that name.

It's one of five read-only network agents in the SRE cell ([ADR-0060](/posts/projects/platform-wardens/architecture-decision-records/#adr-0060)). Each starts and stays at L0: it reads and
reports, and never changes a record, a route, a rule or a policy.

## The skills it starts with

Three playbooks from the shared SRE skills library, drawn from Google's SRE books ([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)):

- **configuration-design**: how configuration drifts from intent, and why the check compares declared routes with live records.
- **effective-troubleshooting**: a problem statement and evidence for each finding, so a person can act on it.
- **monitoring-observability**: the blackbox probes and certificate-expiry metrics it reads as context.

They're reference only until a stage cites one, and that citation is a reviewed change.

## Intended design

The design below is built and passes its evals on recorded answers; it hasn't run against a live system.

- **Input:** a daily schedule, or a certificate alert handed over by incident triage (scoped to the names it names).
- **Output:** one finding per issue (`record-missing`, `record-wrong-target`, `record-dangling`, `split-dns-drift`, `cert-expiry`, `cert-name-mismatch`, `cert-issuer`, `certificate-not-ready`, `device-key-expiry`) and a report where every check is `ok`, `issue` or `not-checked`. A source it couldn't read is a gap in the report, never a clean result.
- **MCP tools:** the shared Kubernetes server (routes and Certificates), mcp-netprobe (DNS answers from the internal and a public resolver, the served certificate, the internal zone's records), mcp-cloudflare (public records, tunnel routes, Pages projects) and mcp-metrics (blackbox results). mcp-tailscale is added once it's reviewed. Every call goes through the model gateway's MCP endpoint and the guard in front of each
  server, which checks the agent, the tool and its arguments. The agent holds no credential of its own.
- **Autonomy:** L0. The checks and severities are code. The homelab model only writes the report's summary, from the decided facts, with a fixed template when the model fails.
- **Handoffs:** when a name's record and certificate are right but its probe still fails, it suggests Network Path Triage. That handoff is drawn as planned: path triage doesn't accept it yet.

## Where it is today

0.2.0, built on 2026-12-13 on recorded MCP answers, with 18 eval cases, the daily schedule and the explain stage. Its registry entry is approved. It is at the `build` stage: nothing starts it yet. Live runs wait on the wider read role of the Kubernetes server (two clusters are reported as not checked until then) and on the Tailscale server.

Since 2026-12-17 it runs in shadow (0.4): deployed in the wardens cluster with its MCP grants and its daily schedule. People check its findings before it's promoted.

Roadmap: [Phase 4, step 5a](/posts/projects/platform-wardens/03-product-planning/#phase-4-steps).

## What has to happen before it's built

It's built on recordings; these are the steps before it runs on live reads:

1. The Kubernetes server's read role for Ingress, IngressRoute, HTTPRoute and Certificate on every cluster.
2. mcp-tailscale reviewed and granted, for the device keys.
3. Its webhook and alert routing in the deploy config, then a shadow deployment with a daily run whose findings a person checks.

{% include project-agent-nav.html %}
