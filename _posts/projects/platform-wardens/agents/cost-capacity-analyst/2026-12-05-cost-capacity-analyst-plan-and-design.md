---
layout: post
title: "Cost and Capacity Analyst: Plan and design"
date: 2026-12-05 02:37:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Cost and Capacity Analyst]
description: "The planned agent that explains cost and capacity trends across cloud, Kubernetes and databases and recommends rightsizing for a person to apply."
project: platform-wardens
project_agent: cost-capacity-analyst
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/cost-capacity-analyst/cost-capacity-analyst-plan-and-design.webp
  alt: "Cost and Capacity Analyst: Plan and design - Projects hero image"
---

"Why did the bill go up?" and "will this node pool hold?" are the same question from two sides: what we use against
what we pay for. The Cost and Capacity Analyst is meant to answer both, in plain words, and suggest a rightsizing that
a person decides on. It's a repository and a set of playbooks today; the design below is a plan.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

From the manifest: it explains cost and capacity trends for cloud, Kubernetes and database resources, and recommends
rightsizing for a person to apply.

It's a common area across all three domains. DevOps looks at cloud spend and idle resources, SRE at node and pod
capacity, DBA at database size, file growth and compute tier. The agent sits in the DevOps domain. I'd expect a
scheduled report to be its first shape (a weekly summary is the lowest rung of the project's complexity ladder), with
on-demand questions from the console after that.

## The skills it starts with

Three playbooks from a shared SRE skills library, drawn from Google's SRE books
([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)):

- **capacity-planning**: demand forecasting, uncertainty, failure domains and efficiency.
- **load-management**: load balancing and traffic shaping, for capacity that's unevenly used rather than short.
- **seasonal-peak-readiness**: proven against forecast volume and go/no-go criteria for a known peak.

None of them is loaded by code. A stage that uses one will cite it in a reviewed change.

## Intended design

Planned, not built.

- **Input:** a scope (a subscription, a cluster, a database) and a period. The schema today is the template's
  `subject`.
- **Output:** findings that explain a trend, and rightsizing recommendations with the numbers behind them.
- **MCP tools:** cost is the gap. None of the reviewed MCP servers reads billing or cost data today. Capacity is
  partly there: the Azure extras server runs Resource Graph queries, the Kubernetes server reads nodes and pods
  (requests and limits are in the specs), but usage over time lives in Mimir, which no MCP server serves yet. Metrics
  Analysis needs the same Mimir route, so I'd build it once and grant it to both.
- **Autonomy:** L0 to start, L1 as the target in the project goal: a typed recommendation, never the resize itself.
- **Handoffs:** it could ask Metrics Analysis for usage trends rather than read metrics itself. Nothing is decided
  about who calls it; a person or a schedule is the likely start.

## Where it is today

Created on 2026-12-04 from the agent template (wardens 0.13.0), at the `qualify` stage. The repository has the
manifest with its purpose and one capability, `capacity.analyse`, the template's placeholder workflow (read the
input, emit one `inconclusive` finding), two synthetic eval cases, the doc skeletons and the `skills/` folder.

Decision 0057 planned no registry entry for a skills-only repository, and the README says it has none; the registry
holds an approved 0.1.0 entry for it, made from the template's manifest. Nothing is deployed.

Roadmap: [Phase 3, step 2](/posts/projects/platform-wardens/03-product-planning/#phase-3-steps), whose done-when is
"a spec that follows the framework". Planned, not built.

## What has to happen before it's built

1. **G0:** the why-an-agent case, which matters here more than most: a fixed-query cost report is a function, not an
   agent, so the case has to rest on the explaining part.
2. **G1:** its own phase and specification, the threat model, the eval set and its identity.
3. **MCP routes:** a cost source per cloud and the shared Mimir route.
4. **G2:** eval thresholds on historical cases, kill switch tested, cost measured; 30 real cases before shadow.

The homelab's cloud spend is small by design, which makes realistic eval cases harder to come by.

> **TODO:** Which scope comes first: Azure spend, homelab cluster capacity or database growth?
{: .prompt-warning }

{% include project-agent-nav.html %}
