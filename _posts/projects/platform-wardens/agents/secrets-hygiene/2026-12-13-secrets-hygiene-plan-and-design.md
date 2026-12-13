---
layout: post
title: "Secrets Hygiene: Plan and design"
date: 2026-12-13 10:01:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Secrets Hygiene]
description: "The security agent that finds credentials that expire soon, are too old or have leaked, from their metadata only, and gives the rotation steps: its skills, design and where it is today."
project: platform-wardens
project_agent: secrets-hygiene
agent_page: 1
agent_page_title: "Plan and design"
image:
  path: /assets/img/projects/platform-wardens/agents/secrets-hygiene/secrets-hygiene-plan-and-design.webp
  alt: "Secrets Hygiene: Plan and design - Projects hero image"
---

An expiring app secret is usually found the day a service stops authenticating, and a leaked one when someone happens
to read the alert. Secrets Hygiene checks every credential the platform can see the metadata of, every morning, and
handles a secret scanning alert as soon as it arrives, with the rotation steps for each. It never reads a secret's
value. It is built on recorded answers and hasn't read a live system yet.

<!-- more -->

{% include project-agent-nav.html %}

## What it will do

The daily audit reads credential metadata (type, owner, created, expires, last used, live versions) for Entra app
passwords and certificates, GitHub deploy keys and OpenBao KV secrets, with cloud access keys added once their reads
are reviewed. Fixed rules flag a credential that:

- expires within 30 days (critical within 7), or has expired and is still the only one in use;
- is older than its own rotation period, or 90 days when it declares none;
- hasn't been used for 90 days;
- has more live versions than it needs once the newest has settled in;
- (in OpenBao) declares no rotation period at all.

For a GitHub secret scanning alert it reports the secret's type, the file, line and commit, whether GitHub says it is
still valid, the system it belongs to and the rotation steps. A leak that is still valid pages SRE on call; the rest go
to the security channel.

Every finding carries ordered rotation steps (issue, store, update each consumer, verify, revoke), with the GitOps
files that use the credential found by code search, so the person rotating it knows what else must change.

It's one of five read-only security agents in a new security cell ([ADR-0063](/posts/projects/platform-wardens/architecture-decision-records/#adr-0063)). Each starts at L0: it reads metadata and
reports, never changes a role, a credential, an image, a workflow or a cloud setting, and never reads a secret's value.

## The skills it starts with

Three playbooks from the shared SRE skills library, drawn from Google's SRE books ([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)):

- **security-reliability-design**: rotation as a routine, so a leak is handled by a step people have practised.
- **security-incident-response**: what a person does with a leaked credential, in order: contain, rotate, verify.
- **configuration-design**: the rotation period as declared metadata the audit holds each secret to.

They're reference only until a stage cites one, and that citation is a reviewed change.

## Intended design

The design below is built and passes its evals on recorded answers; it hasn't run against a live system.

- **Input:** a daily schedule, a GitHub secret scanning alert (from routing, or handed over by Security Signal Triage) or a person in the console.
- **Output:** one finding per flagged credential and one report; a source it couldn't read is a gap, never a clean result.
- **Metadata only:** a credential is known by its name or id, type, owner and dates. A leaked secret is named by its type and location; the findings server drops the alert's secret field before the agent sees it, and the agent's tests check that no granted tool returns a value.
- **MCP tools:** credential metadata from mcp-entra, deploy keys from mcp-github-extras, KV metadata from mcp-openbao (whose policy denies every data path), one alert at a time from mcp-security-findings, and code search in the GitOps repository through the GitHub server. Every call goes through the model gateway's MCP endpoint and the guard in front of each
  server, which checks the agent, the tool and its arguments. The agent holds no credential of its own.
- **Autonomy:** L0. Which credential is flagged, its severity, whether it pages and the rotation steps are all code. The homelab model only writes why each flag matters, checked against the evidence, with a fixed template when it fails.
- **Accepted risks:** an entry in the reviewed accepted-risk list in the deploy config drops a finding until its expiry date.
- **Handoffs:** it requests none. `security.secrets.leak` accepts a handoff from Security Signal Triage only. TLS certificate expiry is DNS and Certificate Health's, not this agent's.

Disabling or revoking a leaked credential that is still valid, after a person approves, is planned as a later L2
action through approve-then-act. It isn't granted.

## Where it is today

0.2.0, built on 2026-12-13 on recorded MCP answers, with 13 synthetic eval cases. It is at the `build` stage: it has
no registry entry or deployment yet, so nothing starts it.

Roadmap: [Phase 4, step 6b](/posts/projects/platform-wardens/03-product-planning/#phase-4-steps).

## What has to happen before it's built

It's built on recordings; these are the steps before it runs on live reads:

1. The cloud access key reads reviewed and granted.
2. The accepted-risk list and the shared ownership map in the deploy config.
3. A registry approval and a shadow deployment with a daily run whose findings I check, then real eval cases from it.

{% include project-agent-nav.html %}
