---
layout: post
title: "Platform Wardens: Governance and Compliance"
date: 2026-11-09 00:17:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Governance, Compliance]
description: "Governance in Platform Wardens is mostly code: gates as files, approved registry entries and MCP list changes, PHI entitlement per person, and evidence from every run."
project: platform-wardens
project_step: 17
image:
  path: /assets/img/projects/platform-wardens/17-governance-and-compliance.webp
  alt: "Platform Wardens: Governance and Compliance - Projects hero image"
---

Governance for agents has a reputation for being a committee that slows things down. In Platform
Wardens most of it is a file in the right folder: a gate decision is a markdown file merged with the
manifest change it allows, an agent's level lives in its action catalog, and the evidence is the run
records and eval results the framework already produces. The committee still exists; it just reads
files instead of slides, and since November most of its decisions are a button: a reviewer's
**Approve** on a registry entry, or an approver's **Approve** on a Slack card.

<!-- more -->

{% include project-nav.html %}

## Project governance
{: #project-governance }

The project conforms to a reference standard for multi-agent systems
([ADR-0006](/posts/projects/platform-wardens/architecture-decision-records/#adr-0006)), tracked category by
category in a conformance matrix. Changes to the plan go through the change-control process in
[Product Planning](/posts/projects/platform-wardens/03-product-planning/#change-control-process); changes
to the design go through a numbered decision record (up to 0058 so far, every one from 0050 on accepted
by the owner). The owner's choices on open questions
are recorded as decisions too, sometimes several in one record
([ADR-0043](/posts/projects/platform-wardens/architecture-decision-records/#adr-0043) holds six from one
day), so "why is it like this?" always has a page.

With one repository per agent ([ADR-0040](/posts/projects/platform-wardens/architecture-decision-records/#adr-0040)),
governance is also split by repository. The framework repo governs the library and its releases, each
agent repository is owned by its domain cell, and `wardens-deploy` is where an agent's published version
meets the platform's rules: a published version never changes, and every entry's contracts are checked
against the agents it talks to.

## Decision-making and approval authorities
{: #decision-making-and-approval-authorities }

| Decision | Who decides | On what |
|---|---|---|
| A lifecycle gate (G0 to G4) | The sponsor | Evidence from the owner, confirmed by the independent reviewer |
| Waiving a gate's evidence floors | The sponsor, by a decision record that names the scope and the end, written into the manifest and the eval report | Why waiting is worse (drift's L2 on development and qa, until 2026-12-20 or 30 approved runs, [ADR-0047](/posts/projects/platform-wardens/architecture-decision-records/#adr-0047)) |
| Lowering a level (demotion) | Any owner, reviewer or the framework owner | No gate needed |
| An L2 action | A member of the action's approver group (a Keycloak group), pressing in Slack from a linked account or in the console; self-approval only where the request allows it, recorded as `selfApproved` | What will change, bound to the summary's hash and the action's idempotency key |
| A risk-raising registry entry (a higher level, a new acting tool, a wider credential, a bigger budget) | A reviewer of the agent's cell, in the console; the requester is the agent's CI workflow, so the owner can approve without self-approval ([ADR-0048](/posts/projects/platform-wardens/architecture-decision-records/#adr-0048)) | The current and new manifests and the risk items the console computes |
| A change to the reviewed MCP server list that alters a tool some agent is granted (its definition, kind, credential, delegation or `sensitive` flag) | A reviewer, in the console, the same signed record as a registry entry ([ADR-0058](/posts/projects/platform-wardens/architecture-decision-records/#adr-0058)); a new server or a tool nobody is granted needs only PR review | The entry as it is now against `main`'s, and its risk items |
| An act a person starts from Slack (`/wardens run`) | Nobody else: it runs as that person, with their own GitHub token sealed for the one act, on the `chat-act` channel capped at level 1, so GitHub decides with the person's own rights (the live test with an account that lacks them is still to run) ([ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051) amendment) | The person's own permissions; since mcp-guard 0.5.0 the person's token is required only for the calls whose arguments match the reviewed condition |
| The kill switch | The operators named in the manifest | Anything that looks wrong |
| A framework or design change | Framework owner, via a decision record | The options considered |
| A `wardens` release | Framework owner, by merging the release PR; a tag is never pushed by hand | The release check: contracts and check-agent rules against the last release and every agent that pins it |

## Audit requirements
{: #audit-requirements }

Every task state change is recorded with a timestamp and the identity that caused it; every act-tool call
with its full (redacted) parameters; every approval names its approver; level changes, quarantine and
the kill switch are audit events too, and so are approval presses, refused presses and self-approvals.
An action doesn't run unless its pre-action audit event is persisted. The log is append-only and
hash-chained, with the chain's daily head kept in `mon`. Registry approvals leave a second trail outside
the cluster: the signed `approval.json` is committed beside the entry it approves, and `wardens-deploy` CI
verifies it against that entry's hash. See
[Audit logging](/posts/projects/platform-wardens/06-security-and-privacy/#audit-logging).

## Access reviews
{: #access-reviews }

At Specify, the identity is requested with its roles listed per tool, and the effective permissions are
reviewed as a whole (one tool's scope can look fine and the union can still be too much). In Operate,
access and permissions are reviewed quarterly. At retirement, the identity is revoked and the revocation
confirmed.

Chat access has a daily review of its own: a job compares each cell channel's members with the cell's
Keycloak groups and reports guests, other apps' bots, unlinked members and people in none of the groups;
a disabled Keycloak account revokes its Slack link at once. That matters more since a Slack button can
approve a level 2 action.

> **TODO:** No quarterly review has happened yet (the first agents went into shadow on 2026-11-01).
> When is the first one, and where is it recorded? The `sre` cell's named reviewer isn't an org member
> yet, which the first review should settle.
{: .prompt-warning }

## License management
{: #license-management }

The stack is open source: Temporal and Pydantic AI (MIT), OpenTelemetry (Apache 2.0), LiteLLM's open
core, SearXNG (AGPL 3.0) behind its MCP server, and the vendor MCP servers run unmodified behind the
guard. The SRE playbooks in every agent's `skills/` come from google-sre-skills under MIT, and each
`skills/` folder carries that licence file next to the copies. Running SearXNG unmodified as an internal service doesn't
trigger the AGPL's network clause the way modifying and serving it would.

> **TODO:** Is the dependency list's licence checked automatically (the SBOM is generated on every build),
> and are there any copyleft packages inside the agent images themselves?
{: .prompt-warning }

## Compliance reporting
{: #compliance-reporting }

The standard's monthly measures report per agent in Operate (runs, agreement with people, false actions,
cost, toil absorbed) is the compliance report: it's what a review body reads to keep, promote or demote
an agent. On the homelab, the dashboards hold the same numbers live.

## Data governance
{: #data-governance }

Every manifest declares its data classification and whether data may reach a model; redaction before the
model and before telemetry is code, tested per tool; run records reference inputs rather than copying
them; memory items carry classification, source, expiry and a review flag. External regulatory
obligations override the framework.

The bigger decision of this period is
[ADR-0052](/posts/projects/platform-wardens/architecture-decision-records/#adr-0052) (accepted
2026-11-28), on whose behalf an agent reads what. Every reviewed tool will declare its plane (control or
data) and its data classes, from public to `secret` and `phi`. A pattern grant only reaches control-plane
tools at `internal` or below; anything else is granted by name, with a reason and a console approval. A
secret's value never reaches anyone through an agent. PHI is read only for a person who is in an Entra ID
group, checked live in Microsoft Graph at each read by a dedicated least-privilege app, refused when Graph
can't answer, and only by a model approved for PHI, of which there are none today. No system holds PHI
yet either, which is why this is the right time to decide it.

It's decided, not built. Phase 65 has six phases of work ahead, and the first owner step (creating the
Entra group and consenting to the checking app) waits until its phase 3 starts. Only the AWS identity has
been narrowed already (`ViewOnlyAccess`, with a deny on data reads except one bounded CloudTrail lookup the
owner allowed for the Change Correlator). See [Data and Integration](/posts/projects/platform-wardens/07-data-and-integration/#data-ownership-and-classification).

## Vendor and third-party management
{: #vendor-and-third-party-management }

| Third party | Managed by |
|---|---|
| Model providers | Reached only through the gateway; each model priced and versioned; a change is a re-evaluation ([ADR-0018](/posts/projects/platform-wardens/architecture-decision-records/#adr-0018)) |
| MCP servers | A reviewed list, kept in wardens-deploy since 2026-12-04; tool definitions pinned by hash; the server reaches its backend with its own identity ([ADR-0031](/posts/projects/platform-wardens/architecture-decision-records/#adr-0031)) |
| A provider's own MCP server | Used only where it passes our acceptance test ([ADR-0016](/posts/projects/platform-wardens/architecture-decision-records/#adr-0016)): GitHub's, Microsoft's Azure server and the containers project's Kubernetes server so far, each pinned by digest and run read-only where it allows. Where it lacks a read we need, we write a small server of our own instead of a direct call |
| Externally built agents | Held to the same manifest, identity and evaluation rules as our own |

## Policy enforcement
{: #policy-enforcement }

Policies are code, not prompts: the four guardrail points, the agents' `policies/` (drift's
`level_two.py` enforces the waiver's environments and dates), the registry's cross-field rules,
`wardens check-agent`'s rules in every agent's CI, the risk gate on registry entries, Kyverno on the
cluster (digest-pinned images, restricted security context, requests and limits, and no `warden-*` image
without an `agent-ci` attestation), `mcp-guard`'s allow lists and argument bounds generated from the
registry, the image gates in CI. A new or stricter check-agent rule that the
last release's agents fail is a breaking change: it ships in a major version with a migration that
`wardens bump` applies, or as a warning first. A model may tighten a policy gate, never loosen it. Whether the
guardrail rules move to OPA once there are more of them and more owners is an open question; v1 keeps
them in Python, with tests.

## Evidence collection
{: #evidence-collection }

Evidence is collected as a side effect of running: the run record (evidence, decisions, cost), the trace,
the audit chain, the eval report, the nightly eval gauges, and for each registry entry a `source.json`
naming the repository, commit, CI run and image digest that published it. What the gates add is where
it's filed: `gates/0N-*.md` in the agent's repository, merged in the same PR as the manifest change. The proposed control-evidence rule
([ADR-0024](/posts/projects/platform-wardens/architecture-decision-records/#adr-0024)) makes a test count as
evidence only if it names the exact denial, has an allowed twin, and fails when the control is removed.

## Checklist
{: #checklist }

- [ ] Every gate decision is a file in `gates/`, merged with its manifest change
- [ ] Every manifest names an owner and a reviewer from different teams
- [ ] The first quarterly access review is scheduled
- [ ] Licences in the agent images are checked from the SBOM
- [ ] Every third party is reached through the gateway or the reviewed MCP list
- [ ] Proposed decisions the build has proven are moved to accepted (team chat's 0041 is still Proposed)
- [ ] Every risk-raising registry entry has a verified approval record beside it
- [ ] Drift's waiver is reviewed before it ends (2026-12-20, or 30 approved runs), with its approved-run count
- [ ] Every change to a granted MCP tool has a verified approval record in wardens-deploy
- [ ] ADR-0052's Entra group and checking app exist before any data-plane grant

{% include project-nav.html %}
