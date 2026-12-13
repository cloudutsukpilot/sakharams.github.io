---
layout: post
title: "Cloud Config Auditor: Plan and design"
date: 2026-12-13 10:03:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Cloud Config Auditor]
description: "The security agent that maps each failed CIS benchmark check in Azure, AWS and GCP to the Terraform that manages the resource and proposes the change as a diff: its skills, design and where it is today."
project: platform-wardens
project_agent: cloud-config-auditor
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/cloud-config-auditor/cloud-config-auditor-plan-and-design.webp
  alt: "Cloud Config Auditor: Plan and design - Projects hero image"
---

A configuration scanner tells you which CIS check failed on which resource. It doesn't tell you which Terraform file
manages that resource or what to change in it, and a fix made in the console comes undone at the next apply. Cloud
Config Auditor closes that gap on paper: for each failed check it finds the code and proposes the change as a diff a
person reviews. It is built on recorded answers and hasn't read a live system yet.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

Each week, after a scheduled Prowler scan of Azure, AWS and GCP against the CIS benchmarks, it reads the failed
checks, plus its own checks of the Cloudflare zones (managed WAF, minimum TLS version, HSTS). For each open check it
decides one kind of fix:

- **diff**: the resource is found in Terraform and lacks the setting; the finding carries the unified diff of that one file;
- **import**: no Terraform manages the resource; the finding carries an import block, then the settings;
- **recurring**: the code already holds the fix and the check fails anyway, which is drift, so it suggests Terraform Drift;
- **manual**: the fix is a value a person must choose (a CIDR, a ruleset);
- **unmapped**: no reviewed mapping for the check yet, so it goes to the DevOps reviewer to map.

Severity is Prowler's, raised one step for a production resource. Change Correlator can also ask it to audit one
resource after a cloud change. What the internet can reach is the Exposure Auditor's to judge, and NetworkPolicy the
Network Policy Reviewer's; this agent cites them and doesn't overlap.

It's one of five read-only security agents in a new security cell ([ADR-0063](/posts/projects/platform-wardens/architecture-decision-records/#adr-0063)). Each starts at L0: it reads metadata and
reports, never changes a role, a credential, an image, a workflow or a cloud setting, and never reads a secret's value.

## The skills it starts with

Three playbooks from the shared SRE skills library, drawn from Google's SRE books ([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)):

- **cloud-reliability**: shared responsibility, and which settings are ours to own in each cloud.
- **configuration-design**: code as the one source of a setting, so a fix lands in Terraform and not the console.
- **security-reliability-design**: secure defaults, and when a compensating control makes a failed check acceptable.

They're reference only until a stage cites one, and that citation is a reviewed change.

## Intended design

The design below is built and passes its evals on recorded answers; it hasn't run against a live system.

- **Input:** a weekly schedule after the scan, one resource handed over by Change Correlator after a cloud change, or a person in the console.
- **Output:** one finding per open check, with the diff or import block in its evidence, or one `no-issue` finding.
- **MCP tools:** the scan's results from mcp-security-findings, zone settings from mcp-cloudflare, one resource's tags and properties from the Azure, AWS and GCP servers, and code search in the infrastructure repositories through the GitHub server. The change is computed in memory; it never writes a file. Every call goes through the model gateway's MCP endpoint and the guard in front of each
  server, which checks the agent, the tool and its arguments. The agent holds no credential of its own.
- **Autonomy:** L0. The attribute and value come from a mapping of CIS checks to Terraform attributes that the DevOps team (the Terraform owners) reviews, so a wrong value is wrong the same way every week and visible in review. The homelab model writes only the rationale and side effects in plain words; it can add "check by hand" with a reason, but never drop a finding, change a value or pick the kind of fix.
- **Accepted risks:** an entry in the reviewed accepted-risk list in the deploy config drops a check until its expiry date; an expired one is open again and says so.
- **Handoffs:** it suggests `terraform.drift.explain` for a recurring check, which Terraform Drift accepts. It accepts an audit of one resource from Change Correlator, which is drawn as planned until the correlator lists it.

After promotion it will comment on Terraform pull requests with the finding and the diff (L1). Its own fix pull
request is not planned: the change stays a proposal a person applies.

## Where it is today

0.2.1, built on 2026-12-13 on recorded MCP answers, with 13 synthetic eval cases. It is at the `build` stage: it has
no registry entry or deployment yet, so nothing starts it.

Roadmap: [Phase 4, step 6d](/posts/projects/platform-wardens/03-product-planning/#phase-4-steps).

## What has to happen before it's built

It's built on recordings; these are the steps before it runs on live reads:

1. The weekly scan running with its read-only audit role in each cloud, and its results reviewed through the findings server.
2. The accepted-risk list in the deploy config, and the CIS-to-Terraform mapping reviewed by DevOps.
3. Real, owner-confirmed eval cases, a registry approval and a shadow deployment.

{% include project-agent-nav.html %}
