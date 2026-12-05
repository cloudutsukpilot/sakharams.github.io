---
layout: post
title: "Change Correlator: Security and guardrails"
date: 2026-12-05 02:08:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Change Correlator, Security, Privacy]
description: "Why a read-only agent still needs guardrails: the Change Correlator's personal data, its redaction, attribution threats, kill switch and open risks."
project: platform-wardens
project_agent: change-correlator
agent_page: 4
agent_page_title: "Security and guardrails"
image:
  path: /assets/img/projects/platform-wardens/agents/change-correlator/change-correlator-security-and-guardrails.webp
  alt: "Change Correlator: Security and guardrails - Projects hero image"
---

The Change Correlator can't change anything, so its risks aren't about writes. They're about two other things: it
handles personal data (who did what, by name), and it makes claims about people that others act on. A wrong actor is
worse than no actor. This page covers how it keeps people out of prompts, how it avoids blaming the wrong person, and
what's still open.

<!-- more -->

{% include project-agent-nav.html %}

## Autonomy ceiling

Level 0, permanently. The action catalog is empty, so there's nothing for a guardrail to approve or a person to
press. The `neverDoes` list in the manifest:

- Writes to any cloud resource, audit log, ticket or repository.
- Sends a person's name, UPN, email, object id or Jira account id to a model.
- Claims a cause. It reports which recorded change matches and how (the resource itself or a parent).
- Reads data-plane logs or resource contents. Only management events and property changes.
- Queries a provider through an MCP server that hasn't passed the acceptance test in
  [ADR-0016](/posts/projects/platform-wardens/architecture-decision-records/#adr-0016).

The last line is now in tension with the owner's MCP-only rule
([ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051)); the move to our own reviewed
servers resolves it, and the [authentication page](/posts/projects/platform-wardens/change-correlator-authentication-and-access/)
has the plan.

## Guardrails that still apply to a read-only agent

- **The binding.** Guardrail point 2 runs before the `correlate` and `match_tickets` activities against the
  manifest's read tools; point 4 runs on what `emit` returns, so a finding that isn't schema-valid never leaves the
  worker.
- **Input validation.** Each resource id must match its provider's pattern, at most 50 attributes per resource, and
  an id with quotes is refused before it reaches an OData filter or a query.
- **Bounded reads.** Every tool is limited to one resource, group, repository, folder or project, and a window: 90
  days for the Activity Log and CloudTrail, 14 for Resource Graph, 30 before the change for Jira and commits, about
  300 events for the GitHub feed.
- **Limits.** A 30-minute run, 10 minutes for `correlate`, 20 minutes for `match_tickets` with one retry (a cold chat
  model took about 14 minutes to load), at most 3 ranking requests per stage and 15 minutes per model call, 16 tool
  calls per stage run, and a third identical call refused.
- **Never silent.** A source that fails marks its resources `source-error`, which the finding schema requires,
  instead of returning an empty answer that would read as "nobody changed it".

## Kill switch

The owner engages it through the gitops values (a ConfigMap the worker reads), a `wardens.kill_switches` row, or by
scaling to zero. The workflow checks it before any read; it's declared to stop within 60 seconds. Because the agent is
read-only there's nothing to undo. The side effect is on drift: its incidents then get no actor, and deletions fall
back to investigate. The timed test on the cluster isn't recorded.

## Data it touches

The manifest's highest class is **Confidential**. In
[ADR-0052](/posts/projects/platform-wardens/architecture-decision-records/#adr-0052)'s terms most of that is `pii`:
actors are personal data (a UPN, an object id, a GitHub login, an IAM user or session ARN), and so is the subject of a
membership or collaborator change.

| Data | Where it goes | Where it never goes |
|---|---|---|
| Actors and change subjects | Findings and notifications, for people | Any prompt |
| Jira ticket text | The ranking model, after emails, `@`-mentions, GUIDs and account ids are removed, at most 3,000 characters a ticket | Findings keep the key, status, summary and a quote of at most 25 words |
| Jira people's fields (assignee, reporter, comment authors) | Nowhere: never requested | |
| Raw audit events | Not stored; findings keep references and short excerpts | |
| Eval cases | People stored as SHA-256 of the lower-cased UPN or login | |

Two quieter controls matter here. Every request to LiteLLM carries the gateway's message-redaction header, so the
trace store keeps the call's tokens and latency but not the ticket text. And the activity spans record only the size
and hash of each output, no excerpt, because the data is above Internal. The CLI has `--mask` for anything shared.

## Threats specific to this agent

| Threat | Control |
|---|---|
| Blaming the wrong person | Only a successful event on the resource or a parent counts; `matchedBy` says which; the `actorCorrect` floor is 1.0, and a wrong attribution goes to the owner at once |
| A ticket's text steers the model | Ticket text is fenced as untrusted data; every verdict must name a rule candidate and quote it exactly, or it's dropped for rules; the verdict is advisory: drift decides with rules and a person merges any PR. A synthetic eval case orders the model to name a pipeline as the actor; the actor stays the audit log's |
| A forged GitHub change event plants a false actor | The webhook receiver checks the App's HMAC signature before parsing; only GitHub has the secret |
| An org-level row read for the wrong organization | The org name accepts letters, digits and hyphens only (no `LIKE` wildcards) |
| One member's change taken as proof for a whole set | A set lists its members' events with their own object; the finding says which member changed |
| Stored GitHub logins outlive their use | The log keeps a whitelisted summary for 400 days, deleted daily after that; the dashboards' reader role can't see it |
| A forged handoff | It can only make the agent read another resource's history with read-only identities and report to people |
| Over-broad credentials | Reader only in Azure, one CloudTrail action in AWS, down-scoped GitHub tokens per call, a Jira Viewer |

## Supply chain

The same path as every agent: built by `agent-ci` from its repository, signed with Cosign and attested, pushed to
Zot, admitted by Kyverno only with the attestation and pinned by digest in gitops. Dependencies are locked in
`uv.lock` through the Nexus proxy; the base image was refreshed on 2026-12-04 for the openssl fixes the Trivy gate
required ([CI/CD and release management](/posts/projects/platform-wardens/12-cicd-and-release-management/#artifact-and-container-management)).

## Open risks

- **The threat model isn't reviewed.** The table was written from the code; the agent-level controls (the ten agentic
  risk categories) apply through the framework and wait for the reviewer.
- **All direct clients.** Until the MCP move, `mcp-guard` sees none of this agent's calls; the bounds live in the
  agent's own tools and the library.
- **Graph permissions** wider than the code appears to use.
- **A shared GitHub App key** with drift: a leak of either copy exposes both, and a rotation has to cover both.
- **The live AWS answer named the account's root user**, through the CLI. Correctly attributed, but it's a reminder
  that the correlator can only be as specific as the identity people actually use.
- **Coverage gaps people might misread**: GitHub environments and most repository settings have no event, and GCP and
  Cloudflare have no source yet. The findings say so, but a busy reader may still take "not found" as "nobody".

{% include project-agent-nav.html %}
