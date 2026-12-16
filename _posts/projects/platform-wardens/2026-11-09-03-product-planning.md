---
layout: post
title: "Platform Wardens: Product Planning"
date: 2026-11-09 00:03:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Planning, Roadmap]
description: "Platform Wardens' roadmap: six phases from foundations to the first gated actions, a step table per phase with what's done, the MVP and how the plan changes."
project: platform-wardens
project_step: 3
image:
  path: /assets/img/projects/platform-wardens/03-product-planning.webp
  alt: "Platform Wardens: Product Planning - Projects hero image"
---

Platform Wardens has a plan written for a big Azure estate and three teams, and it's being built first
on one homelab by one person. This post keeps both honest: the phases come from the target plan, and
each phase's step table records what has actually been built on the homelab, with dates. The step that
matters most is the one nobody gets to skip: an agent earns each autonomy level with evidence, so the
roadmap is paced by evaluation gates, not by features.

<!-- more -->

{% include project-nav.html %}

## Product roadmap
{: #product-roadmap }

The target plan has six phases. Durations are indicative (about 56 weeks end to end for three teams,
each with an owner and two builders); a phase ends when its gate evidence is in, not on a date. Every
agent climbs the same lifecycle one gate at a time: Qualify (G0), Specify (G1), Build (G2), Shadow on
live inputs at L0 (G3), Promote (G4), then Operate. An agent that's new in phase *N* usually reaches
the shadow stage in *N* and is promoted in *N+1*, which is why every phase has both new and promote
work.

| Phase | Delivers | Depends on | Status |
|---|---|---|---|
| 0. Foundations | Standards and decision log, contracts, the `wardens` framework (registry, routing, handoff, durable execution, guardrails, model access, state, telemetry, notify, eval) as a versioned library with one repository per agent, a cluster to run it on, the operator console, the first shared read-only tool server, an activity inventory per domain | none | In progress (started 2026-10-23; the homelab cluster since 2026-11-01; the library split done 2026-11-20; the MCP tool platform live 2026-11-27, and MCP the only way out for every agent since the owner's rule of 2026-12-03) |
| 1. First agent per domain | Terraform drift (DevOps), incident triage (SRE), SQL blocking or a storage agent (DBA), and the shared evidence agents they all call (change correlation, log investigation), all in the shadow stage | 0 | In progress (drift and change correlation in shadow since 2026-11-01, drift's draft PRs since 2026-11-15; a minimal incident triage since 2026-11-05; the Correlator on AWS 2026-11-29; the log analysis agent's repository and pipeline 2026-12-04, in the `build` stage) |
| 2. Second agents and handoffs | CI/CD failure triage, a second SRE and DBA agent, handoffs between domains, routing for alerts and chat; phase 1 agents promoted to L1 | 1 | In progress (started early: CI/CD triage and routing 2026-11-05, team chat in Slack live 2026-11-19, `/wardens run` acting as the person who asked 2026-12-04; CI/CD triage's webhook trigger merged 2026-12-04, the agent still in `build`) |
| 3. Complete the portfolio | Cluster upgrade readiness, capacity and cost, job failure analysis; kill-switch drills and an access review in the operate stage | 2 | In progress (cluster upgrade readiness built ahead of plan, 2026-11-03, deployed in shadow 2026-11-20; a skills-only repository for capacity and cost since 2026-12-04) |
| 4. Expand each domain | Security finding triage, lifecycle cleanup, backup and restore, query performance; the L2 design approved | 3 | In progress (the L2 design for DevOps's first actions, [ADR-0047](/posts/projects/platform-wardens/architecture-decision-records/#adr-0047), 2026-11-21; skills-only repositories for security posture and backup assurance since 2026-12-04) |
| 5. First gated actions (L2) | The approval workflow and just-in-time write access in production; the first L2 action per domain | 4 | In progress (started early under an owner waiver: approve-then-act for every agent, and drift's merge and revert apply on development stacks, live 2026-11-23) |

The homelab deployment is part of the Cloudutsuk Platform playbook too: its
[Phase 6](/posts/projects/cloudutsuk-platform/03-product-planning/#phase-6-steps) builds the `wardens`
cluster and hosts these agents. Steps below that are done there say "Platform step N" and link to it,
so each piece of work has one row of record.

> **TODO:** Is the Azure target (AKS, self-hosted Temporal, Foundry behind APIM) still the plan after
> the homelab, or has the homelab become the product? It changes whether phases 4 and 5 keep their
> Azure components in [Infrastructure](/posts/projects/platform-wardens/11-infrastructure-and-environments/#environment-parity).
{: .prompt-warning }

### Phase steps
{: #phase-steps }

These tables are the public roadmap of the build: one row per step, with what it does, where, how I'll
know it's done and where it stands. A step is added to its phase **before** work on it starts, and its
status changes when the work lands. Numbers are never reused or renumbered (a step slotted in later gets a
letter); lessons, ADRs and commits refer to "Wardens Phase N, step M". Phases 3 to 5 are refined when they
start.

Three things changed how I work through these tables in the second half of November. Since 2026-11-20
every agent lives in its own `warden-<agent>` repository and imports `wardens` as a released library, so
a framework step now ends with a `wardens` release and a bump pull request in each agent repository, and
the *Repos* column names the agent's repository rather than a folder. Phase 5 started before phase 4
finished: decision 0047 waived the evidence floors for drift's two L2 actions on development and qa stacks,
so the approval workflow was built for real three weeks after drift went into shadow. And on 2026-11-29 the
framework repository moved its plan into an `epic/` folder: one phase folder per feature, one task file per
pull request with its own *Done when* checklist, and decisions as ADRs in `docs/adr`. The detail (which
check is ticked, which PR did it) now lives in those task files; a row here is the one-line summary, and I
only call it Done when its *Done when* is checked there or in the live system. The
[backlog structure](#backlog-structure) below has the layout.

### Phase 0 steps
{: #phase-0-steps }

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 1 | Adopt the reference standard as the conformance baseline: 27 design categories, each with its questions, and a decision log | `platform-wardens` | Every category has a page and a row in the conformance matrix | Done (2026-10-23) |
| 2 | Contracts first: JSON Schemas (draft 2020-12, A2A-shaped) for task, message, artifact, finding, proposed action, change event, run record and the agent manifest, with the cross-field rules | `platform-wardens` | Every record validates with `additionalProperties: false`, and the registry refuses an invalid manifest | Done (by 2026-11-01) |
| 3 | The `wardens` framework core: registry from manifests, routing by capability, handoff checks, Temporal workflows and the approval wait, guardrails with a fail-closed kill switch and hash-chained audit, model access with a cost ceiling, run records over OTLP, notifications, the eval harness | `platform-wardens` | Framework tests pass against a local Temporal, and terraform-drift runs end to end on it | Done (by 2026-11-01; the open items per module are tracked in the framework README) |
| 4 | A cluster to run it on: the `wardens` k3d cluster, Temporal on its own Postgres, a workload identity per agent, the deployment standard and the shared `wardens-agent` chart | `infra-local`, `homelab-gitops`, `infra-azure` | A test workflow completes and a pod gets an Entra token with no stored secret | Done (2026-11-02: Platform steps [7 to 10 and 12](/posts/projects/cloudutsuk-platform/03-product-planning/#phase-6-steps)) |
| 5 | The framework ready for a homelab: model provider from configuration (LiteLLM by default), Slack next to Teams, a configurable approval token issuer, GitHub App tokens | `platform-wardens` | Framework and drift tests pass against LiteLLM and a Slack webhook | Done (by 2026-11-19: drift's incidents run on the local models through LiteLLM and post to Slack, checked end to end with team chat. Platform step 11) |
| 6 | The operator console and the approval endpoint behind sign-in | `platform-wardens`, `homelab-gitops`, `infra-local` | An approval request opens the endpoint and the decision reaches the waiting workflow | Done (2026-11-22: a drift revert's approval was decided and the waiting workflow ran the apply; the console's Approvals page decides registry entries and level 2 actions. Platform steps 13a and 13c) |
| 6a | The console as a daily tool on a phone: a **Home** tab (approvals waiting, executions and success rate, failures, p95 run time, model cost, tool calls, per agent, over 24 hours, 7 or 30 days) with recent executions; an **Approvals** list for registry entries and level 2 actions, "Waiting for you" first, with a count in the sidebar; installable as an app (PWA) that shows its version and updates itself from the profile menu; chat that shows an ended conversation and a sent message's status | `platform-wardens`, `homelab-gitops` | On a phone, the installed app opens, shows Home, and an approval can be decided from it | Done (2026-11-24: PWA 2026-11-21, version and update 2026-11-22, Home and level 2 approvals 2026-11-22, chat fixes 2026-11-24; released in `wardens` 0.10.0) |
| 6b | Approvals that read well and leave a trail: the approval request page inside the console's layout (chips for lists, no sideways scrolling, stacks on a phone), a "Recently decided" list of the last 14 days under the pending ones, and approval requests for registry entries already on `main` | `platform-wardens`, `homelab-gitops` | A request opens inside the console, is decided there, and shows under "Recently decided" | Done (2026-12-04: entries on `main` 2026-11-28 in `wardens` 0.12.3; the page in the layout and "Recently decided" checked live at 1280 and 390 px) |
| 7 | A state store that outlives Temporal: run records, artifacts, dedupe claims, kill switch, audit log and memory on Postgres | `platform-wardens`, `homelab-gitops` | A run record survives a worker pod being replaced, and a kill switch from the console stops a run within 60 seconds | In progress (2026-11-05: run records stored; the rest built, not all wired. Platform step 22) |
| 8 | Observability: dashboards and alert rules for fleet, agent, model cost and Temporal; run and schedule metrics; a realistic price for self-hosted models | `platform-wardens`, `homelab-gitops` | A finished run shows on every dashboard, and a test denial fires the guardrail alert with its runbook | In progress (2026-11-04: live in `mon`. Platform steps 17 to 19) |
| 9 | An event bus at the front door: webhooks check and publish, one consumer starts runs at its own pace, with a dead-letter hub | `platform-wardens`, `homelab-gitops`, `infra-local` | A burst of 1,000 alerts and 5,000 GitHub events loses nothing and every expected run starts within 5 minutes | In progress (2026-11-06: both webhooks relay through the bus; console sends take the same path since 2026-11-16, Slack since 2026-11-19; the load test is next. Platform step 33) |
| 10 | The first shared tool server: web search over MCP behind the model gateway and a guard that checks each agent's grants | `platform-wardens`, `homelab-gitops`, `infra-local` | A granted tool works and is logged with the run's trace id; an ungranted one is refused twice | Done (2026-11-06: live and checked; 2026-11-18: drift and Stack Author dropped grants no stage used, incident triage keeps its grant. Platform step 34) |
| 10a | The MCP tool platform ([ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051)): MCP grants in the manifest (patterns for reads only), a `wardens.mcp` client, reviewed server entries with pinned tools, our own read-only servers (`mcp-azure-extras`, `mcp-entra`, `mcp-cloudflare`, `mcp-aws` with the awslabs `mcp-aws-api`, `mcp-gcp`) next to the reviewed GitHub and Azure servers, and `mcp-guard` with argument bounds, a GitHub App upstream token, live reload of its allow lists and a health check; a grant that adds a server or an act needs an approval | `platform-wardens`, `wardens-deploy`, `homelab-gitops`, `infra-local`, `infra-azure`, `infra-aws`, `infra-gcp` | Each server's `tools/list` matches its pins and answers 401 without a token, a live read through each answers, and Stack Author reads every cloud through MCP | Done (2026-11-28: `wardens` 0.11.0 to 0.12.2, `mcp-guard` 0.2.3 with all eight servers healthy 2026-11-27, Stack Author 0.6.0 approved under the new rule 2026-11-28) |
| 10b | MCP is the only way out, for every agent (the owner's rule of 2026-12-03, an amendment to ADR-0051): no `directAccess` exceptions; a tool no server offers becomes our own MCP server (`mcp-github-extras`, `mcp-jira`, `mcp-zot`, a bounded `cloudtrail_lookup` on `mcp-aws`) or a reviewed one (`kubernetes-mcp-server`, read-only on every cluster); check-agent's `external-access` rule becomes a failure in a major release | `platform-wardens`, `warden-*`, `wardens-deploy`, `homelab-gitops`, `infra-local` | No agent imports a direct client or declares `directAccess`, and `external-access` fails in a major `wardens` release | In progress (2026-12-05: CI/CD triage reads GitHub through MCP since 0.8.0, and Stack Author 0.7.0 reads plans through `mcp-zot`, deployed on 2026-12-05 with its own Zot account (its live check is left); the Kubernetes server reads all six clusters and refuses Secrets; `mcp-github-extras` and `mcp-jira` are deployed, their reads through the gateway wait on an agent's grant; the Correlator, drift's remaining GitHub calls and cluster upgrade readiness are left; `mcp-guard` is at 0.5.0) |
| 10c | The reviewed MCP server list lives in `wardens-deploy`, not in the wheel ([ADR-0058](/posts/projects/platform-wardens/architecture-decision-records/#adr-0058)): `wardens registry check` refuses an allow list that disagrees with it and a changed granted tool without an approval, and the console raises an approval request for a change to it | `platform-wardens`, `wardens-deploy` | Every pod and the console read the list from deploy config, and the wheel no longer ships a copy | Done (2026-12-04: `wardens` 0.14.0 read it from `wardens-deploy`, 0.15.0 dropped the packaged copy) |
| 10d | Data-plane reads, secrets and PHI per person ([ADR-0052](/posts/projects/platform-wardens/architecture-decision-records/#adr-0052)): every MCP tool gets a plane and data classes, least-privilege identities per plane, the person behind a call reaches the guard, and a PHI read is allowed only for a person in an Entra group checked live | `platform-wardens`, `infra-azure`, `infra-aws`, `infra-gcp`, `homelab-gitops` | A synthetic PHI resource is read only for an entitled person, and every agent passes the data-class rule | In progress (2026-11-28: decided, and the AWS server's identity narrowed to view-only with a data-read deny; nothing else is built, and the PHI group and its consent wait on the owner) |
| 11 | An activity inventory per domain: what the work is, how often, how long, how risky, which data, whether a runbook exists | `platform-wardens` | Each domain's inventory scores its activities, and phase 1's agents come from the top of the list | Not started |
| 12 | The console's incident view: one correlation id as a flow or timeline of every step, from the event to the outcome; console sends take the ingress path; viewer, editor and admin roles ([ADR-0038](/posts/projects/platform-wardens/architecture-decision-records/#adr-0038)) | `platform-wardens`, `homelab-gitops` | A run sent from the console opens at once and looks exactly like one started by an alert | Done (2026-11-16; the plan's close-out is left) |
| 13 | One repository per agent, `wardens` as a versioned library ([ADR-0040](/posts/projects/platform-wardens/architecture-decision-records/#adr-0040)): the framework finds nothing by repo layout, the router gets its own image and is the only host of the incident workflow, two distributions (`wardens` and `wardens-services`), releases to the registry, `agent-ci` with attested images that Kyverno admits, the copier template with `wardens new-agent` and `wardens bump`, and all six agents moved out | `platform-wardens`, `warden-*`, `wardens-deploy`, `homelab-gitops`, `infra-github` | Every agent builds, tests and deploys from its own repository on a supported `wardens` release, and the plan's success criteria are measured | Done (2026-11-20: phases 0 to 9 closed, six agents on `wardens` 0.6.0, every success criterion met; the six built agents are on 0.12.3 to 0.14.0 now, and the latest release is 0.15.0, 2026-12-04) |
| 14 | `wardens-deploy`, the versioned registry: a published version never changes, contract checks per version pair, and a risk-raising entry waits for a reviewer's approval ([ADR-0042](/posts/projects/platform-wardens/architecture-decision-records/#adr-0042)); CI asks for that approval and a sync commits it after the reviewer presses Approve ([ADR-0048](/posts/projects/platform-wardens/architecture-decision-records/#adr-0048)) | `platform-wardens`, `wardens-deploy`, `homelab-gitops` | A risk-raising entry reaches every pod with nothing manual but the reviewer's press | Done (2026-11-22: terraform-drift 0.3.0 was the first entry through it) |
| 14a | The console starts the approvals sync right after an approval, with its own GitHub App, instead of waiting for a late cron ([ADR-0049](/posts/projects/platform-wardens/architecture-decision-records/#adr-0049)) | `platform-wardens`, `homelab-gitops`, `infra-local` | After Approve, the sync starts within a minute and merges the entry | In progress (2026-11-24: built and deployed; approvals since then have been merged by the sync, Stack Author 0.6.0's after a fix on 2026-11-28 to use the wheel its branch pins, but the "within a minute" check isn't recorded yet) |
| 15 | Evals that keep their history: each agent's accepted report beside its code and in the console's inspector ([ADR-0039](/posts/projects/platform-wardens/architecture-decision-records/#adr-0039)); a nightly run of every agent repository, live, with people's verdicts on production runs read through a read-only console endpoint ([ADR-0043](/posts/projects/platform-wardens/architecture-decision-records/#adr-0043), [0044](/posts/projects/platform-wardens/architecture-decision-records/#adr-0044), [0046](/posts/projects/platform-wardens/architecture-decision-records/#adr-0046)) | `platform-wardens`, `homelab-gitops` | Every agent has a nightly result and its gauges reach the eval alerts | In progress (2026-11-20: the nightly runs all six repositories, four pass; owner-confirmed labels and the first accepted reports are left, and labelling the eval cases is on the owner's list) |
| 16 | Platform images kept patched and reproducible: a base with the openssl 3.5.10 fixes for every agent and the platform's own images (router, console, wheel, MCP servers), apt through the Nexus proxies, `uv` resolving only packages at least 14 days old (homelab ADR 0125), Renovate on the homelab's shared rules, and a timeout on every CI job | `platform-wardens`, `warden-*`, `wardens-deploy`, `homelab-gitops` | Every image's main build passes the Trivy image gate, and the redeployed pods are healthy | Done (2026-12-04: the base in the template and every agent repository; apt proxies 2026-11-27; `uv` and Renovate 2026-11-24; CI timeouts 2026-11-28) |
| 17 | SRE playbooks as skills in the agent repositories ([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)): each built agent gets its mapped skills, and ten agents from the catalog get a repository from the template that holds skills only | `platform-wardens`, `warden-*`, `infra-github` | Every built agent has its `skills/` with the upstream commit and licence, and the ten skills-only repositories pass CI | Done (2026-12-04: the six built agents' skills PRs merged, the ten repositories created with their first commit on `wardens` 0.13.0) |

> **TODO:** Step 11 was written for three teams. On the homelab, is the inventory the author's own
> operations work (drift, alerts, CI failures, upgrades), or is it skipped until there's a team? The
> [vision post](/posts/projects/platform-wardens/01-vision-and-business-context/#stakeholders-sponsors-and-decision-makers)
> depends on the answer.
{: .prompt-warning }

### Phase 1 steps
{: #phase-1-steps }

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 1 | Terraform drift explains drift between Azure and a stack's `resources.yaml` and recommends codify, revert or investigate, in shadow; started by a drift scan that finds drift (no schedule since 2026-11-09) | `warden-terraform-drift`, `homelab-gitops` | A run posts findings to Slack and writes a run record | Done (2026-11-19: a scoped scan's incident opened its thread in the devops channel; every infra-* repository is in scope since 2026-11-10. Platform step 13) |
| 2 | A drift scan that finds drift starts the drift agent at once, through the GitHub App's signed webhook | `platform-wardens`, `homelab-gitops`, `infra-local` | A drifted scan starts the incident within minutes; a clean scan, or one where stacks only failed to plan, starts nothing; an unsigned request gets 401 | Done (2026-11-10: the agent's only automatic start, checked end to end. Platform steps 13b and 13d) |
| 2a | CI jobs identified by id, not by name ([ADR-0050](/posts/projects/platform-wardens/architecture-decision-records/#adr-0050)): each scan pushes a run record and one record per stack job to Zot with the API's job id, the webhook's `workflow_run` rules read the scan's record to start drift, and drift reads its stacks from the job records | `platform-wardens`, `platform-as-code`, `warden-terraform-drift`, `wardens-deploy` | A drifted and a clean scan start the right task from the records, drift's own-PR rule starts from `workflow_run`, and the job-name bridge is removed | In progress (2026-11-29: the drift and clean paths checked live on scheduled scans, drift 0.4.x reads the records; the own-PR rule's live check at drift's next draft PR and removing the bridge are left) |
| 3 | Drift opens draft PRs after clean shadow runs (a draft PR counts as L1, decision 0013) | `warden-terraform-drift`, `homelab-gitops` | A drifted `infra-azure` stack gets a draft PR on its `resources.yaml` | Done (2026-11-15: the remove PR for a deleted DNS stack, citing its ticket; codify PRs since. Platform step 14) |
| 3a | Deletion decisions: a resource deleted outside Terraform becomes a remove-from-code or restore draft PR, decided from the ticket's intent ([ADR-0037](/posts/projects/platform-wardens/architecture-decision-records/#adr-0037)) | `warden-terraform-drift` | A deleted resource with a ticket that says "remove" gets a remove PR | Done (2026-11-15; linking a person's PR that already removes the entry isn't built) |
| 4 | Change Correlator: who changed or deleted a cloud resource, when and with which client; drift hands each stack's drift to it | `warden-change-correlator`, `homelab-gitops`, `infra-azure` | A drift finding for a portal deletion is followed by who, when and how | Done (2026-11-02. Platform step 15) |
| 4a | The Correlator for GitHub on the Free plan: the events API and a recorded webhook log ([ADR-0034](/posts/projects/platform-wardens/architecture-decision-records/#adr-0034)), then organisation-level objects (teams, members, property definitions) | `warden-change-correlator`, `platform-wardens`, `homelab-gitops` | A drifted GitHub setting is followed by who changed it and when | Done (2026-11-11; organisation events added 2026-11-22) |
| 4b | The Correlator for AWS: CloudTrail event history through a federated read-only role ([ADR-0035](/posts/projects/platform-wardens/architecture-decision-records/#adr-0035)); then GCP and Cloudflare | `warden-change-correlator`, `infra-aws` | A test change on an AWS stack is followed by who, when and how | Done (2026-11-29: the Correlator's pod assumes its own role, allowed only to look up CloudTrail events, and named the author of a test tag on the `hello-world` VPC; GCP and Cloudflare moved to step 4d) |
| 4c | Jira tickets as change evidence: candidates found by rules, ranked by the model ([ADR-0036](/posts/projects/platform-wardens/architecture-decision-records/#adr-0036)); a ticket that doesn't refer to the drifted resource adds nothing (the amendment of 2026-11-24) | `warden-change-correlator`, `warden-terraform-drift` | A drift finding names the ticket that covers it, or says the ticket holds no evidence | Done (2026-11-15; amendment live 2026-11-24) |
| 4d | The Correlator for GCP and Cloudflare, each with its decision | `warden-change-correlator`, `infra-gcp`, `infra-cloudflare` | A test change on a GCP and a Cloudflare stack is followed by who, when and how | Planned |
| 4e | Drift eval cases from AWS and GCP: a temporary test tag drifts a `hello-world` stack on each, and the harvest keeps the case | `warden-terraform-drift`, `infra-aws`, `infra-gcp` | drift has at least one harvested case for each, and the tag is removed | Done (2026-11-30; the owner confirmed both cases' labels 2026-12-02) |
| 5 | Incident triage reached by an alert: the Alertmanager webhook, rules from alert labels, a minimal L0 agent | `warden-incident-triage`, `homelab-gitops`, `infra-local` | A test alert reaches the agent and Slack; another alert starts nothing | In progress (2026-11-05: the route works; 2026-11-19: the first agent in its own repository, the pilot of Phase 0 step 13. Platform steps 1 and 32) |
| 6 | Incident triage that investigates: read-only access to every cluster with short-lived tokens, RAG and `mon` tools, an eval suite from injected faults | `platform-wardens`, `homelab-gitops` | An RCA cites the right doc and metrics, and the evals pass | Not started (the read path exists since 2026-12-04: the shared Kubernetes MCP server reads every cluster read-only; the agent isn't granted it yet. Platform steps 2 to 4) |
| 7 | A shared evidence agent that domain agents call through child tasks: the Log analysis agent ([ADR-0055](/posts/projects/platform-wardens/architecture-decision-records/#adr-0055)), error patterns, spikes and first occurrences in Azure Log Analytics, CloudWatch Logs, Cloud Logging and GitHub Actions logs, with redacted examples; deterministic stages, a local model only for the explanation, and a budget of 3 USD a month for its test log sources | `warden-log-analysis`, `platform-wardens`, `homelab-gitops`, `infra-azure`, `infra-aws`, `infra-gcp` | A spec that follows the framework, then a shadow run on `wardens` with handoffs from other agents | In progress (2026-12-03: decision and specification; 2026-12-04: its repository with the source adapters, redaction, clustering and ranking running on recorded query results, in the `build` stage. The log MCP servers, test log sources, the explanation stage and evals, and the shadow run are next. Platform step 20) |
| 7a | A metrics analysis agent, separate from logs ([ADR-0056](/posts/projects/platform-wardens/architecture-decision-records/#adr-0056)): anomalies, saturation and change points for a scope and a window in Azure Monitor, CloudWatch, Cloud Monitoring and Mimir, with the same contract shape; incident triage calls it and the Log analysis agent as child tasks | `warden-metrics-analysis`, `platform-wardens` | A spec that follows the framework, then a shadow run | Planned (2026-12-03: decided, in the backlog until the Log analysis agent reaches shadow; 2026-12-04: a skills-only repository at the `qualify` stage, with a registry entry 0.1.0) |
| 8 | A DBA agent: SQL blocking migrated onto the framework, or a storage agent | `platform-wardens` | The agent passes G2 and runs in shadow | Not started |

> **TODO:** The homelab has no SQL Server. Does phase 1's DBA agent wait for one (a lab cluster with
> SQL Server, or Postgres in its place), or does it move to a later phase?
{: .prompt-warning }

### Phase 2 steps
{: #phase-2-steps }

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 1 | CI/CD triage, decisions: scope, stage, tool packs, and a fix PR's level set by what opening it can reach (decisions 0027, 0028) | `platform-wardens`, `homelab-gitops` | The decisions are merged | Done (2026-11-05. Platform step 23) |
| 2 | A failure lab: a repository with seeded faults in six build tools, for real logs and a safe first target | `infra-github`, a lab repo | Every seeded fault gives a real failed run | Done (2026-11-05. Platform step 26) |
| 3 | CI/CD triage, investigation: a deterministic core, an explanation stage, `workflow_run` on the webhook | `warden-cicd-triage` | Failed step and category meet their floors on real cases, offline | In progress (2026-11-05: the core and 42 real eval cases; 2026-11-20: its own GitHub App and a worker on `wardens`; 59 eval cases now; 2026-12-03: 0.8.0 reads GitHub through MCP (approved in the registry), 0.8.1 published with no risk change; still in the `build` stage, so not routable. Platform step 27) |
| 3a | The webhook starts an agent for any failed run of an in-scope repository, not only a named drift scan: the run as task data, its own workflow id per run attempt (a re-run is a new incident, a redelivery a duplicate), and a second GitHub App's secret accepted on the same path | `platform-wardens`, `wardens-deploy`, `homelab-gitops` | A failed run matches and a successful one doesn't, and drift's three deployed rules start exactly what they started before | Done (2026-12-04: merged, rolled out and checked live with a scoped drift scan; CI/CD triage's own rule comes with its shadow stage) |
| 4 | CI/CD triage in shadow, then PR comments and fix PRs at L1 where opening reaches no secrets | `platform-wardens`, `homelab-gitops` | Two weeks and 30 reviewed failures meet the floors; a lab fix reaches verified and a person merges it | Planned (Platform steps 28, 29) |
| 5 | Routing beyond rules: a classifier on the local model for what no rule knows and for chat, below its threshold a person decides (decision 0029) | `platform-wardens` | The classifier's threshold is set from the routing evals, and chat's Auto proposes an agent | In progress (2026-11-05: 40 labelled requests; the threshold waits for a run against the real model) |
| 6 | Stack Author: a chat that turns a request into a terragrunt stack change and opens a draft PR on the person's button (decision 0026) | `warden-stack-author`, `homelab-gitops`, `infra-local` | A request ends in a draft PR with the plan's result in the conversation | In progress (2026-11-05; in shadow from its own repository since 2026-11-19; a conversation on the current worker is left. Platform steps 21, 21a) |
| 7 | Promote drift to L1 and the Change Correlator past G3 (it stays L0) | `warden-terraform-drift`, `warden-change-correlator` | Their G3 evidence is in and the manifests say so | Not started (drift's 30 cases wait for owner-confirmed labels; only the AWS and GCP cases from Phase 1 step 4e are confirmed so far) |
| 8 | Team chat in Slack: one private channel per domain cell, incident threads and request threads as durable sessions, follow-up questions to the agent, Slack users linked to Keycloak accounts ([ADR-0041](/posts/projects/platform-wardens/architecture-decision-records/#adr-0041)) | `platform-wardens`, `wardens-deploy`, `homelab-gitops`, `infra-local` | A drift incident opens its thread in the devops channel and a linked person's follow-up gets an answer that names the run it read | In progress (C0 to C6 live 2026-11-19 and 2026-11-20; Slack confirms a link since 2026-11-22; C7, request threads and level 1 confirmation from chat, and C8, the security tests and end-to-end check, are planned) |
| 8a | `/wardens run` from Slack starts an act as the person who asked (on behalf of, an amendment to ADR-0051): every reviewed MCP server declares how it delegates, the console seals the person's own GitHub token with OpenBao transit so only the GitHub guard can open it, the act runs on a level 1 chat-act channel (plain chat stays level 0), and the token is revoked after the act; `mcp-guard` asks for the person's token only when the arguments match (drift's rescan, for example, only for a plan) | `platform-wardens`, `wardens-deploy`, `homelab-gitops`, `warden-terraform-drift` | An act asked for in Slack reaches GitHub as the person, and is refused for a person without the right | In progress (2026-12-04: `mcp-guard` 0.4.0 and `wardens` 0.13.0 live, the sealed token round trip checked, drift 0.5.0's "rescan this stack" approved; 2026-12-05: `mcp-guard` 0.5.0; the end-to-end act from Slack isn't recorded yet) |
| 9 | A second SRE agent: the Kubernetes troubleshooter, for crash loops, OOM kills, pending pods, failed rollouts and probe failures, recommending a fix, restart or rollback | `warden-k8s-troubleshooter` | The agent passes G2 and runs in shadow | Planned (2026-12-04: a skills-only repository at the `qualify` stage; 2026-12-05: a registry entry 0.1.0; not built) |

Stack Author wasn't in the original phase 2. It's the catalog's "environment request to PR" agent,
pulled forward because the homelab had a real need for it and it reuses drift's draft-PR path. Team chat
is the "routing for chat" half of this phase, and it came first because the L2 approvals in phase 5 needed
its Slack-to-Keycloak link to know who pressed a button. Step 8a follows from the same link: once Slack
knows who you are, an act you ask for can run as you instead of borrowing the server's wider identity.

### Phase 3 steps
{: #phase-3-steps }

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 1 | Cluster Upgrade Readiness: removed APIs in use, node skew, fail-closed webhooks and backups, with an ordered upgrade plan; provider-neutral, k3s first (decision 0017) | `warden-cluster-upgrade-readiness`, `homelab-gitops` | A weekly run reports each cluster's blockers and plan | In progress (2026-11-03: runs locally against the k3d clusters; 2026-11-20: 0.3.0 deployed in shadow with a weekly schedule, reading only its own cluster; since 2026-12-04 the shared Kubernetes MCP server can read all six clusters, and moving the agent onto it, with a new registry entry, is left. Platform step 16) |
| 2 | Capacity and cost analyst: explains cost and capacity trends for cloud, Kubernetes and database resources and recommends rightsizing for a person to apply | `warden-cost-capacity-analyst`, `platform-wardens` | A spec that follows the framework | Planned (2026-12-04: a skills-only repository at the `qualify` stage, with a registry entry 0.1.0; not built. Platform step 20) |
| 3 | Kill-switch drills and an access review in the operate stage | `platform-wardens`, `homelab-gitops` | A drill stops a run in time and the review is recorded | Not started |

### Phase 4 steps
{: #phase-4-steps }

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 1 | The L2 design: the first L2 action per domain, the just-in-time write mechanism and the approvers per action | `platform-wardens` | The design is an accepted decision | In progress (2026-11-21: [ADR-0047](/posts/projects/platform-wardens/architecture-decision-records/#adr-0047) sets DevOps's first two L2 actions and their approvers; SRE's and DBA's, and just-in-time write access, are open) |
| 2 | Security finding triage: the security posture agent summarises vulnerability, policy and patch findings by owner and proposes the order to fix them | `warden-security-posture` | The agent passes G2 and runs in shadow | Planned (2026-12-04: a skills-only repository at the `qualify` stage; 2026-12-05: a registry entry 0.1.0; not built) |
| 3 | Backup and restore: the backup restore assurance agent investigates backup gaps and failed restore tests and recommends a fix with the evidence (DBA) | `warden-backup-restore-assurance` | The agent passes G2 and runs in shadow | Planned (2026-12-04: a skills-only repository at the `qualify` stage; 2026-12-05: a registry entry 0.1.0; not built) |
| 4a | SRE: the SLO reporter explains error-budget burn for a service, links it to incidents and changes, and flags services at risk | `warden-slo-reporter` | The agent passes G2 and runs in shadow | Planned (2026-12-04: a skills-only repository at the `qualify` stage; a registry entry 0.1.0; not built) |
| 4b | SRE: the alert quality reviewer reports noisy, flapping and never-actioned alerts each week, with threshold or routing changes for a person to approve | `warden-alert-quality-reviewer` | The agent passes G2 and runs in shadow | Planned (2026-12-04: a skills-only repository at the `qualify` stage; a registry entry 0.1.0; not built) |
| 4c | SRE: the postmortem drafter drafts blameless postmortems, on-call handovers and weekly ops reports from run records and tickets | `warden-postmortem-drafter` | The agent passes G2 and runs in shadow | Planned (2026-12-04: a skills-only repository at the `qualify` stage; a registry entry 0.1.0; not built) |
| 4d | SRE: the rollback advisor recommends whether to roll a release back when it correlates with a regression | `warden-rollback-advisor` | The agent passes G2 and runs in shadow | Planned (2026-12-04: a skills-only repository at the `qualify` stage; a registry entry 0.1.0; not built) |
| 4e | DevOps: the Terraform plan reviewer summarises a PR's plan (destroys, replacements, blast radius, policy issues) for the human reviewer | `warden-terraform-plan-reviewer` | The agent passes G2 and runs in shadow | Planned (2026-12-04: a skills-only repository at the `qualify` stage; a registry entry 0.1.0; not built) |
| 5a | Network: DNS and certificate health checks every day that each route has the right record and a valid certificate, and finds dangling records ([ADR-0060](/posts/projects/platform-wardens/architecture-decision-records/#adr-0060)) | `warden-dns-cert-health` | The agent passes G2 and runs in shadow | Shadow, L0 (2026-12-17: deployed in shadow with its MCP grants, people check every run; built 2026-12-13 on recorded MCP answers) |
| 5b | Network: path triage names the first broken hop when a URL or service can't be reached ([ADR-0060](/posts/projects/platform-wardens/architecture-decision-records/#adr-0060)) | `warden-network-path-triage` | The agent passes G2 and runs in shadow | Shadow, L0 (2026-12-17: deployed in shadow with its MCP grants, people check every run; built 2026-12-13 on recorded MCP answers) |
| 5c | Network: the NetworkPolicy reviewer reports namespaces without a default-deny each week and the flows a policy pull request opens and closes ([ADR-0060](/posts/projects/platform-wardens/architecture-decision-records/#adr-0060)) | `warden-network-policy-reviewer` | The agent passes G2 and runs in shadow | Shadow, L0 (2026-12-17: deployed in shadow with its MCP grants, people check every run; built 2026-12-13 on recorded MCP answers) |
| 5d | Network: the exposure auditor lists what the internet can reach and checks it against the intended-exposure list ([ADR-0060](/posts/projects/platform-wardens/architecture-decision-records/#adr-0060)) | `warden-exposure-auditor` | The agent passes G2 and runs in shadow | Shadow, L0 (2026-12-17: deployed in shadow with its MCP grants, people check every run; built 2026-12-13 on recorded MCP answers) |
| 5e | Network: the address space planner keeps the CIDR inventory, reports overlaps and nearly-full subnets, and proposes the next free range ([ADR-0060](/posts/projects/platform-wardens/architecture-decision-records/#adr-0060)) | `warden-address-space-planner` | The agent passes G2 and runs in shadow | Shadow, L0 (2026-12-17: deployed in shadow with its MCP grants, people check every run; built 2026-12-13 on recorded MCP answers) |
| 6a | Security: the identity access reviewer lists who holds privileged access across the identity provider, the clouds, Kubernetes and GitHub each month and recommends what to remove, narrow or make eligible ([ADR-0063](/posts/projects/platform-wardens/architecture-decision-records/#adr-0063)) | `warden-identity-access-reviewer` | The agent passes G2 and runs in shadow | Build, L0 (2026-12-13: 0.2.0 built on recorded MCP answers; registry entry not yet approved; not deployed) |
| 6b | Security: secrets hygiene finds credentials that expire soon, are too old or have leaked, from their metadata only, with the rotation steps ([ADR-0063](/posts/projects/platform-wardens/architecture-decision-records/#adr-0063)) | `warden-secrets-hygiene` | The agent passes G2 and runs in shadow | Build, L0 (2026-12-13: 0.2.0 built on recorded MCP answers; registry entry not yet approved; not deployed) |
| 6c | Security: the supply chain guard checks every running image is from our registry, pinned, signed and attested, and reviews workflow and Dockerfile pull requests ([ADR-0063](/posts/projects/platform-wardens/architecture-decision-records/#adr-0063)) | `warden-supply-chain-guard` | The agent passes G2 and runs in shadow | Build, L0 (2026-12-13: 0.2.1 built on recorded MCP answers; registry entry not yet approved; not deployed) |
| 6d | Security: the cloud config auditor maps each failed CIS benchmark check to the Terraform that manages the resource and proposes the change as a diff ([ADR-0063](/posts/projects/platform-wardens/architecture-decision-records/#adr-0063)) | `warden-cloud-config-auditor` | The agent passes G2 and runs in shadow | Build, L0 (2026-12-13: 0.2.1 built on recorded MCP answers; registry entry not yet approved; not deployed) |
| 6e | Security: security signal triage decides whether a security event is expected, needs review or is urgent, with the containment step a person takes ([ADR-0063](/posts/projects/platform-wardens/architecture-decision-records/#adr-0063)) | `warden-security-signal-triage` | The agent passes G2 and runs in shadow | Build, L0 (2026-12-13: 0.2.1 built on recorded MCP answers; registry entry not yet approved; not deployed) |

Steps 2 to 4 are repositories, not agents. On 2026-12-04 the SRE skills work (Phase 0 step 17) gave ten
catalog agents a repository from the template with their playbooks as skills, so the know-how is in place
when each one is built. None of them runs; the workflow in each is still the template's placeholder. Step 4 first held
the five that no phase's *Delivers* names in one row; on 2026-12-05 I placed them in this phase as one step per
agent and domain (4a to 4e), since each expands its domain the way security and backup do.

Steps 5a to 5e are the five read-only network agents, each in its own repository at L0. Unlike the catalog agents above,
they are built: on 2026-12-13 each passed its evals on recorded MCP answers. None reads a live system yet; that waits
on the Tailscale server, the cloud network reads and the wider Kubernetes read role, then a shadow deployment each.

Steps 6a to 6e are the five read-only security agents, each in its own repository at L0 in a new security cell
([ADR-0063](/posts/projects/platform-wardens/architecture-decision-records/#adr-0063)). Like the network agents, they
were built on 2026-12-13 and pass their evals on recorded MCP answers. Every check is deterministic code, the homelab
model only words the result, and no agent ever reads a secret's value. Their findings are planned to feed the security
posture agent's weekly ranking (step 2), so an owner sees one list. None reads a live system yet; that waits on review
of their MCP reads, a registry approval each and then a shadow deployment.

> **TODO:** In what order are the ten skills-only agents built (Phase 1 step 7a, Phase 2 step 9, Phase 3
> step 2 and Phase 4 steps 2 to 4e)?
{: .prompt-warning }

### Phase 5 steps
{: #phase-5-steps }

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 1 | A CI/CD fix PR opened after approval where opening reaches secrets | `warden-cicd-triage`, `homelab-gitops`, `infra-local` | An approved fix opens, its pipeline tests it and a person merges it | Planned (Platform step 30) |
| 2 | Approve then act, for every agent: the framework's ceiling goes to L2; a level 2 action is handed to its own workflow on the router, which posts a card with Approve and Deny buttons and what will change, accepts a press only from a Slack user linked to a member of the action's approver groups, waits up to 24 hours (expiry denies) and calls the agent's act once ([ADR-0047](/posts/projects/platform-wardens/architecture-decision-records/#adr-0047)) | `platform-wardens`, `wardens-deploy`, `homelab-gitops` | A test agent's level 2 action runs only after an approval, and is refused on a changed summary | Done (2026-11-22: `wardens` 0.9.0 and 0.9.1) |
| 3 | terraform-drift's first L2 actions, on development and qa stacks under an owner waiver until 2026-12-20 or 30 approved runs: `merge_drift_pr` (merge its own drift PR, which runs the apply) and `apply_stack_revert` (dispatch the stack's apply for a revert); production stays L1 | `warden-terraform-drift`, `wardens-deploy`, `homelab-gitops` | Approved in Slack, a development revert is applied and a development merge is made; a production stack gets no approval request | Done (2026-11-23: a revert applied 2026-11-22, a codify PR merged 2026-11-23; follow-ups checked live 2026-11-24; no stack has a qa environment yet, so level 2 runs on development stacks only) |

## MVP definition
{: #mvp-definition }

The MVP is **one agent that a person trusts enough to read every morning**, running on the real
framework, not a demo. That means terraform-drift at L1 on the homelab, with everything the framework
promises around it:

| In the MVP | Why it has to be there |
|---|---|
| An event-started run of terraform-drift, and the schedule path in the framework's tests | Proves both entry points (reactive and proactive) |
| A handoff to the Change Correlator | Proves child tasks, narrowing limits and one message per incident |
| Guardrails at submission, tool call and emit, and the kill switch | Autonomy enforced in code is the product; without it this is a script |
| A run record per run, a trace per incident, the dashboards | "Observable by default" is a design rule, not a phase |
| A draft PR as the recommendation | The L1 output people act on |

Out of the MVP, on purpose: L2 actions, the Azure target, every agent beyond the first domain's, and
long-term memory. Picture adding the approval workflow before anyone has watched drift's findings for
a few weeks: you'd be building the gate before you know what should go through it. That's roughly how it
played out: I'd read drift's findings for three weeks before the approval workflow went in, and by then I
knew exactly what should go through it (its own PR's merge, and one stack's apply) and what shouldn't
(anything in production).

The MVP's list hasn't changed, but how drift reaches the outside world has: since 2026-12-03 every read and
act goes through an MCP server behind `mcp-guard`, and drift is one of the agents still moving across
(Phase 0 step 10b). I'd count that as part of the MVP now, because an agent that people trust has to be one
whose every call shows up in the guard's log.

> **TODO:** How many clean shadow runs (Platform step 14 says "two or three") make drift's MVP done,
> and who scores them?
{: .prompt-warning }

## Release milestones
{: #release-milestones }

Milestones follow the lifecycle gates, not versions. The framework is released as `wardens` (the first
release, 0.2.0, on 2026-11-18; 0.10.0 on 2026-11-25; 0.15.0 on 2026-12-04, after ten more releases in ten days while
the MCP tool platform went in), and each agent has its own version, `CHANGELOG.md`
and registry entries, so "release" can mean three things: a framework release, an agent version that
reaches the registry, and an agent's stage or level changing in its manifest. Only the last one is a
milestone.

| Milestone | Means | Evidence |
|---|---|---|
| M0. Framework on a cluster | Phase 0 steps 3 and 4 | Done 2026-11-02 |
| M1. First agent in shadow | drift and the Change Correlator routable, schedules live | Done 2026-11-01 |
| M2. First L1 output delivered | drift opens a draft PR on a drifted stack | Done 2026-11-15 (Phase 1 step 3) |
| M3. First promotion | An agent passes G3 and G4 with at least 30 eval cases per action | Phase 2 step 7 |
| M4. Two domains composed | An alert in one domain hands off to an agent in another | Phase 2 |
| M5. First L2 action | An approved action runs, and its result is reported | Done 2026-11-22, ahead of plan and under a waiver: a development revert approved in Slack and applied (Phase 5 step 3) |

## Backlog structure
{: #backlog-structure }

There are three levels, and each lives where the work is done:

1. **Phases and steps** (this post): the public roadmap, one line per step, for what gets built and in
   what order.
2. **The `epic/` folder** in each repository, in the portfolio-map format (`portfolio-epic/v1`), which
   replaced the framework's `docs/plan.md`, its 16 plans in `docs/plans/` and its feature files on
   2026-11-29. `epic/EPIC.md` is the repository's epic, with a Progress table generated from the phases and
   a *Waiting on the owner* list. Each feature is a phase folder (`epic/NN-slug/PHASE.md`, numbered 00 to 80
   in steps of 5: the event bus, the MCP tool platform, the drift agent, the console, the registry, team
   chat, data-plane access, the log analysis agent, the SRE skills and so on), and each pull request's worth
   of work is a task file in it (`NNN-slug.md`) with a status, an area such as "AI - MCP servers", a
   *Done when* checklist and dated comments. Ideas for later sit in `epic/backlog/` (the metrics analysis
   agent waits there). Each built agent's repository and `wardens-deploy` have their own `epic/` the same way; the skills-only repositories don't yet.
3. **Pull requests**, one per task, in whichever repository the change lives (the framework, an agent
   repository, `wardens-deploy`, the gitops repo), which name their task.

Decisions sit beside the plan, not in it: since the same move they're ADRs in `docs/adr` (0001 to 0058 so
far), and a phase links the ones it depends on.

Each agent also keeps its gate evidence in its own folder (`gates/`, `evals/scenarios/`, `docs/`
with why-an-agent, runbook, threat model, ROI and retirement), so the backlog for "promote drift" is
the gaps in that folder, not a ticket.

## Prioritization approach
{: #prioritization-approach }

The plan scores each activity before it becomes an agent, and starts with the highest scores:

| Criterion | Favours starting when |
|---|---|
| Frequency × time per occurrence | High: much toil removed |
| Risk of being wrong at L0/L1 | Low: a person still decides |
| Read access to the data | Already available through a planned tool server |
| Known-good outcomes | Past tickets or incidents give at least 30 evaluation cases |
| Runbook exists | Yes: it becomes the instructions |
| Shared by more than one domain | Yes: build it once as a common agent |

Two rules sit on top. Anything with no judgment in it is a function or a workflow, not an agent
(certificate expiry, "did the backup succeed?"). And a capability two domains need is built as one
common agent before either domain agent grows it. That's why the Change Correlator came before any
SRE agent: "what changed?" is the first question in every domain.

## Budget and resource planning
{: #budget-and-resource-planning }

On the homelab the money is mostly the power bill: models run locally behind LiteLLM, Temporal and
both Postgres databases run in the `wardens` cluster, and the only cloud spend is the Azure
subscription the agents read. Model cost is still tracked as if it were real: each local model is
priced at what the same calls would cost on the production model in Microsoft Foundry, so the cost
ceiling per run, the dashboards and the ROI show a believable figure. Workers refuse a model with no
price.

The target plan assumes each team commits an agent owner and two builders for the whole plan, with one
platform engineer leading the Azure work in phase 0.

The first agent with a cloud budget of its own is the Log analysis agent: the owner set 3 USD a month for
its test log sources in Azure, AWS and GCP, and it uses the local model for its explanation stage.

> **TODO:** What is the monthly budget for the Azure target (AKS, Foundry tokens, Postgres, Data
> Explorer for audit), and who funds it? Nothing in the repo sets one.
{: .prompt-warning }

## Risk and dependency management
{: #risk-and-dependency-management }

| Risk or dependency | Effect | What's done about it |
|---|---|---|
| The model is wrong and sounds sure | A bad recommendation looks credible | Deterministic stages decide the recommendation kind; the model writes the rationale only, validated, falling back to "unknown" |
| Retrieved content tries to instruct the agent | Prompt injection through a plan, a commit or a log | Retrieved content is data; injection scenarios are in the eval sets |
| Temporal or its database is down | No runs | The ingress consumer waits and the bus keeps the events; run records fall back to a local file |
| One person builds and reviews | No independent review, which the standard requires | A second account reviews; the owner and reviewer differ in every manifest |
| The homelab itself | Power, disks, one host | The platform's backups (Velero, nightly dumps) and its own alerts |
| Upstream tools change | Pydantic AI, Temporal SDK, LiteLLM versions | Pinned in `uv.lock`, replay tests for running workflows |
| An approved action does something other than what was shown | An approver presses Approve on one plan and a different one is applied | The card's change summary hash is bound into the approval; before acting, the agent re-checks the PR's head SHA (or `main` and the plan) and the kill switch, and does nothing if any differ |
| A merge's apply fails | The cloud is half changed | The run reports the apply's conclusion and never retries an apply by itself; production isn't in the waiver |
| A framework release breaks agents | Seventeen agent repositories (seven built, ten skills-only) fail at once | `wardens release check` compares contracts and check-agent rules with the last release and every agent that pins it; a bump PR per agent, merged within minutes so far; the agents don't all pin the same release (0.12.3 to 0.14.0 today) |
| One MCP server's identity holds every granted agent's permissions | A compromised or confused call reaches more than the agent needs | The server is reachable only through `mcp-guard`; exact-name allow lists in LiteLLM and in the guard; argument bounds per grant; the model never calls an act tool; a grant that adds a server or an act, or changes the reviewed list, waits for an approval in the console |
| An act asked for in Slack borrows a wider identity | A person gets something done they couldn't do themselves | The act runs with the person's own GitHub token, sealed so only the GitHub guard can open it, and only when the call's arguments match the declared case; the token is revoked after the act, and GitHub's 8-hour expiry is the backstop |
| A read returns secrets or patient data | Sensitive data lands in a log, memory or a chat thread | Decided in ADR-0052 (planes, data classes, a PHI entitlement per person checked live), not built yet, so for now it rests on which servers and tools an agent is granted |
| A vulnerable or brand-new dependency reaches an image | A CVE ships, or a hijacked package version is pulled the day it's published | A patched base image for every agent and platform image with a Trivy gate on `main`, apt through the Nexus proxies, `uv` taking only packages at least 14 days old, Renovate on shared rules |

Dependencies on the Cloudutsuk Platform: the `mon` cluster for telemetry, the `ai` cluster for models,
OpenBao for secrets, Argo CD for deploys. Those are listed per step in its *Repos* column.

## Change-control process
{: #change-control-process }

1. New work that fits a phase gets a row in that phase's table first, with a checkable *Done when*.
2. Work that fits no phase is a roadmap change: it's written up as an ADR in `docs/adr/` with the
   options considered, then a phase folder in `epic/` and the phase table here change.
3. A change to an agent's model, prompt, tools or policy re-runs its eval suite before it's merged.
4. A schema change goes in the same PR as every caller.
5. A change to autonomy (a new action, a higher level) needs its own decision and gate evidence;
   nothing raises a level by editing a manifest alone. That's enforced now: the registry entry for such a
   manifest is risk-raising and waits for a cell reviewer's approval. The one exception to "gate
   evidence" is an owner waiver, which has to name its scope and its end in the decision and the
   manifest, as decision 0047 does.

## Checklist
{: #checklist }

- [ ] Every phase in the roadmap has a step table, and every step has a checkable *Done when*
- [ ] The MVP (drift at L1 with handoff, guardrails and a draft PR) is agreed
- [ ] Phase 0 step 11 (activity inventory) is decided for a one-person homelab
- [ ] The DBA agent's home (SQL Server lab or a later phase) is decided
- [ ] The Azure target's budget and owner are recorded
- [ ] Drift's L2 waiver is reviewed before 2026-12-20, and phase 5 step 3 is gated as written after it
- [ ] Phase 0 step 14a's live check is recorded at the next registry approval
- [ ] No agent declares `directAccess`, and check-agent's `external-access` rule fails in a major release (Phase 0 step 10b)
- [ ] An act asked for with `/wardens run` is checked end to end, allowed for the person and refused for someone without the right (Phase 2 step 8a)
- [ ] Decisions that changed the plan are in the [ADR log](/posts/projects/platform-wardens/architecture-decision-records/)

{% include project-nav.html %}
