---
layout: post
title: "Network Path Triage: Plan and design"
date: 2026-12-13 09:01:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Network Path Triage]
description: "The network agent that finds the first broken hop when a URL or service can't be reached: its skills, design and where it is today."
project: platform-wardens
project_agent: network-path-triage
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/network-path-triage/network-path-triage-plan-and-design.webp
  alt: "Network Path Triage: Plan and design - Projects hero image"
---

"It doesn't load" is the vaguest alert there is. The request goes through DNS, a certificate, Cloudflare's edge, a
tunnel, an Access policy, Traefik, an Ingress and finally the pods, and any of those can be the one that broke. Network
Path Triage walks that path in order and names the first hop that fails, with the evidence and how sure it is. It is
built on recorded answers and hasn't walked a live path yet.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

Given a URL, a host and port, or the target of a blackbox alert under cloudutsuk.com, it works out which kind of
path the request takes (public, internal, labs, tailnet or cloud), walks the hops in order and stops at the first one
that's broken. The answer is the hop, its cause, a confidence, the vantage point it measured from and the next check a
person should make.

The vantage point matters: every probe leaves from the wardens cluster, so the agent says "reachable from the homelab",
never "reachable from the internet", unless it actually measured that. It refuses names outside the domain before any
read.

It's one of five read-only network agents in the SRE cell ([ADR-0060](/posts/projects/platform-wardens/architecture-decision-records/#adr-0060)). Each starts and stays at L0: it reads and
reports, and never changes a record, a route, a rule or a policy.

## The skills it starts with

Three playbooks from the shared SRE skills library, drawn from Google's SRE books ([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)):

- **effective-troubleshooting**: divide and conquer along the path, with the evidence of each hop logged.
- **cascading-failures**: for when the broken hop is a symptom of something further down.
- **monitoring-observability**: reading the blackbox probes and error rates that started the run.

They're reference only until a stage cites one, and that citation is a reviewed change.

## Intended design

The design below is built and passes its evals on recorded answers; it hasn't run against a live system.

- **Input:** a URL or a host and port from a person in the console or Slack, or a blackbox alert that incident triage hands over.
- **Output:** a finding with one status per hop, the first broken hop, its cause, the confidence, the vantage and the next check, plus a report.
- **MCP tools:** mcp-netprobe (DNS, TLS, TCP and one HTTP HEAD), mcp-cloudflare (Access apps, tunnels and their routes), the shared Kubernetes server (Ingress, Services, pod readiness) and mcp-metrics. The Tailscale server and the cloud network reads join once they're reviewed. Every call goes through the model gateway's MCP endpoint and the guard in front of each
  server, which checks the agent, the tool and its arguments. The agent holds no credential of its own.
- **Autonomy:** L0. The path, the reads, the broken hop and the confidence are code. The model only explains the verdict in plain words, gets the redacted verdict and nothing else, and falls back to the fixed summary on any failure.
- **Handoffs:** incident triage will hand it blackbox alerts; it can suggest the Kubernetes Troubleshooter when the pods behind the route aren't Ready, and DNS and Certificate Health when the broken hop is a record or a certificate. All three are planned: the other side doesn't list them yet.

## Where it is today

0.2.0, built on 2026-12-13 on recorded MCP answers, with 21 eval cases (an expired certificate, a tunnel down, an Access app blocking a webhook, pods not ready, a cloud security group blocking 443 and more). Its registry entry is approved. It is at the `build` stage and has no schedule: people and alerts start it once it's deployed.

Since 2026-12-17 it runs in shadow (0.4.1): deployed in the wardens cluster with its MCP grants, and it walks every hop of a path live. It still has no schedule: alerts and people start it. People check every run before it's promoted.

Roadmap: [Phase 4, step 5b](/posts/projects/platform-wardens/03-product-planning/#phase-4-steps).

## What has to happen before it's built

It's built on recordings; these are the steps before it runs on live reads:

1. mcp-tailscale and the cloud network reads reviewed, and the Kubernetes server's network read role, so every path kind can be walked live.
2. incident triage's handoff to it, and the Kubernetes Troubleshooter accepting its handoff.
3. A shadow deployment, with real alerts triaged and checked by a person.

{% include project-agent-nav.html %}
