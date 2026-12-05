---
layout: post
title: "The Contracts in Platform Wardens: Fifteen Schemas, Consent on Both Ends and Checks per Version Pair"
date: 2026-12-05 00:40:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, JSON Schema, Contracts, A2A, Versioning]
description: "Every JSON Schema that Platform Wardens agents exchange, the rules JSON Schema can't express, handoff consent, and how a contract change ships."
mermaid: true
image:
  path: /assets/img/projects/platform-wardens/the-contracts-in-wardens.webp
  alt: "The Contracts in Platform Wardens: Fifteen Schemas, Consent on Both Ends and Checks per Version Pair - Projects hero image"
---

Platform Wardens agents never call each other. They don't import each other's code either, and since the split into
one repository per agent they don't even share a repository. What they share is a folder of JSON Schemas inside the
`wardens` library and a registry of manifests in a deploy repository. That folder decides what a task, a finding or an
approval may look like, and a record that doesn't fit is refused before anything acts on it. This post walks through
every contract in that folder and the rules JSON Schema can't express, and then follows a contract change from a pull
request to every agent that pins the library.

<!-- more -->

## Why contracts and not conventions

The early decision was to shape everything agents exchange on the A2A data model: a task goes in, messages flow while it
runs, artifacts come out
([ADR-0008](/posts/projects/platform-wardens/architecture-decision-records/#adr-0008)). The schemas are JSON Schema
draft 2020-12, shipped as package data in the `wardens` wheel, and they're the single source of truth: the Python and
TypeScript types are generated from them, not the other way round.

The part I'd stress is *who* validates. An agent doesn't. `wardens.contracts` checks what goes in and out on its
behalf: the binding validates every task before the agent's code maps it, and every artifact an activity emits. A
`ContractError` is never retried and fails the run, so nothing invalid leaves the worker, and a `check-agent` rule
refuses an agent that builds its own validator from a contract path.

## Every contract in the repo

There are fifteen schema files today. One holds shared definitions; the other fourteen are records.

| Contract | What it carries | `schemaVersion` |
|---|---|---|
| `common` | Shared definitions: ids, principal (agent, person or framework, never a shared account), autonomy level 0 to 4, task state, reversibility, parts, verification, and for team chat a conversation reference and the message a principal came from | n/a |
| `task` | A unit of work: capability, goal, inputs, context references, constraints (deadline, highest autonomy level, cost limit, hop budget), requester, state and state history. A handoff is a task with a `parentTaskId` | yes |
| `message` | Data exchanged while a task runs: `progress`, `input-request`, `input-response` or `cancel`. Never instructions for another agent's model | yes |
| `artifact` | A typed output (`finding`, `proposed-action` or `report`), produced by a named principal, with its verification record | yes |
| `finding` | Artifact content for a diagnosis: summary, outcome, severity, confidence, subject, evidence, suggested handoffs and what the agent couldn't check (`needs`) | via its artifact |
| `proposed-action` | Artifact content for an action: catalog action, target, full parameters, level, reversibility, rollback, post-check, blast radius, idempotency key and expiry | via its artifact |
| `change-event` | One change to a cloud resource as the Change Correlator reports it: source, operation, kind, status, actor, client, time | no |
| `run-record` | The people-readable record of one run: trigger, inputs read, evidence, actions, decisions, output, cost per model call and tool call, final state | yes |
| `agent-manifest` | The agent specification: purpose, what it never does, owner and reviewer, capabilities, tools, MCP grants, action catalog, models, cost ceiling, limits, evaluation, kill switch, data classification and docs | yes |
| `eval-case` | One case of an agent's eval set: input, fixture, expected outcome, allowed and forbidden tool calls, step budget, who labelled it | yes |
| `eval-report` | The last accepted eval run, committed beside the code that produced it: metrics, verdicts against the manifest's thresholds, promotion blockers | yes |
| `ask-input` | The data of a team-chat follow-up question: the question and up to 20 earlier turns, by message id and text hash | no |
| `approval` | A signed approval record for a registry entry, a chat action or an MCP server list change | major 1 only |
| `incident-view` | A read model of one incident for the console's flow and timeline. Nothing decides on it | yes |
| `ingress-event` | The CloudEvents 1.0 envelope on the ingress hub: an alert, a GitHub job or run, a console send, or a chat event | its own `schemaversion: "1.0"` |

The `schemaVersion` column matters more than it looks. The envelopes (task, message, artifact, run record) carry it;
the content schemas (finding, proposed action) inherit it from the artifact that wraps them. The approval contract is
the only one that pins its major version in the pattern itself (`^1\.\d+\.\d+$`), because a record that is signed
today has to verify tomorrow, and a silent format change would make old signatures meaningless.

## Shapes worth a closer look

A few of these schemas do more than list fields.

**The task's constraints only narrow.** `maxAutonomyLevel`, `costLimitUsd`, `deadline` and `hopBudget` are required on
every task, and a child task can never get more than its parent had. A handoff can't escalate past the caller, and
`hopBudget` stops a ring of agents handing work round in a circle.

**The artifact picks its content schema by type.** Content is inline or by reference, never both (a `oneOf` over
`content` and `contentRef`). Then an `if`/`then` pair says that a `finding` artifact's content must be a finding and a
`proposed-action` artifact must carry inline content that is a proposed action. So one schema validates the envelope
and what's inside it.

**A finding can't be empty, and it can't fail quietly.** `evidence` has `minItems: 1`, and every item points at the raw
evidence (`ref`) instead of copying it. `outcome` is one of `issue-found`, `no-issue`, `inconclusive` or
`stage-failed`, and the description is blunt about the last one: it says what failed, because "a silent empty result is
not allowed".

**A proposed action is what the approver sees.** The parameters in it are exactly what runs. The approval binds to
`idempotencyKey` and expires at `expiresAt`, and the action carries both halves of the reversibility test (can the
system change be undone, and can its consequence be undone), because both must be reversible for an action to qualify
for level 3 ([ADR-0007](/posts/projects/platform-wardens/architecture-decision-records/#adr-0007)). A `rollback`
with a `tested` flag is required; decision 0007 wants it `true` for level 2.

**A change event records correlation, not proof**, in the schema's own words. `matchedBy` says whether the event was
about the resource or a parent whose deletion cascaded to it
([ADR-0016](/posts/projects/platform-wardens/architecture-decision-records/#adr-0016)).

## Two real examples

The first is a finding artifact from the registry how-to in the platform repository. The ids and the evidence link in
it are synthetic; the shape is exactly what terraform-drift emits. Trimmed:

```json
{
  "schemaVersion": "1.0.0",
  "type": "finding",
  "producedBy": { "kind": "agent", "id": "terraform-drift", "version": "0.1.0" },
  "content": {
    "summary": "The storage account's tags differ from the IaC configuration.",
    "outcome": "issue-found",
    "severity": "medium",
    "confidence": 1.0,
    "evidence": [{ "source": "download_plan_artifacts", "ref": "https://example.invalid/drift-scan/123#storage",
                   "observedAt": "2026-11-05T12:55:00Z" }],
    "suggestedHandoffs": [{
      "capability": "change.correlate",
      "reason": "Who changed, deleted or already created the 1 resource(s) in environments/dev/storage ...",
      "inputs": { "resources": [{ "resourceId": "/subscriptions/.../storageAccounts/stlogs",
                                  "change": "updated", "attributes": ["tags"] }] }
    }]
  },
  "verification": { "method": "deterministic", "outcome": "passed" }
}
```

The routing signal is `suggestedHandoffs[0].capability`, not the summary or the severity. And `inputs` there has to be
valid against the *other* agent's input schema, which is where the registry's contract checks come in below.

The second is a real approval record: the one a reviewer signed for cicd-triage 0.8.0 on 2026-12-03, as it sits in
the deploy repository. I've dropped the approver, the request id and most of the signature, and cut the hashes:

```json
{
  "schemaVersion": "1.0.0",
  "kind": "registry",
  "agent": "cicd-triage",
  "version": "0.8.0",
  "cell": "devops",
  "previousVersion": "0.6.0",
  "entryHash": "sha256:09525f3d30df...",
  "riskItems": [
    { "rule": "limits_relaxed", "path": "limits.run.runTimeoutSeconds",
      "before": 600, "after": 1200, "detail": "rises more than 20%" },
    { "rule": "classification_raised", "path": "dataClassification.reachesModel",
      "before": false, "after": true, "detail": "data at the highest class may reach a model" }
  ],
  "decision": "approved",
  "requester": { "id": "agent-ci:<org>/warden-cicd-triage" },
  "signature": { "algorithm": "ecdsa-p256-sha256", "keyName": "wardens-approval", "value": "vault:v1:MEUC..." }
}
```

The record has four risk items; I kept two. `entryHash` is the SHA-256 of the manifest as canonical JSON, so the
approval covers that exact manifest and nothing else. The companion post on
[approving a registry entry](/posts/projects/platform-wardens/from-agent-change-to-approved-registry-entry/) follows
how it got there.

## `additionalProperties: false`, everywhere

Every object in every schema refuses fields it doesn't declare. People push back on this first, because it makes
adding a field a schema change. That's the point: an undeclared field is either a typo, which should fail, or a new
idea, which should be reviewed as a contract change rather than become a convention one producer uses and no consumer
checks.

## What JSON Schema can't say

Some rules span several fields or several files. Those live in code (`wardens.runtime.manifest_rules`), and the
registry and `wardens check-agent` apply the same function, so an agent that passes its own CI is one the registry
accepts. A selection:

- `owner` differs from `reviewer`.
- Every `actionCatalog[].tool` names an `act` tool, and every action targets only systems the ownership map gives the
  agent's domain ([ADR-0011](/posts/projects/platform-wardens/architecture-decision-records/#adr-0011)).
- A task's `maxAutonomyLevel` never exceeds the requester's.
- Promotion requires `evaluation.caseCount >= 30`.
- `acceptsHandoffs.from: any` only when the agent has no actions at all.
- A `proposalOnly` capability reaches only draft pull requests.

`check-agent` adds rules about the repository around the manifest, such as at most 13 tools, every sample valid
against its capability's input schema, and the `wardens` pin agreeing with the wheel digest in the Dockerfile. Every
agent repository's CI runs it, blocking.

## Handoff consent: both ends have to agree

A finding can *suggest* a handoff. Whether it happens is the framework's call, and it needs consent written into both
manifests ([ADR-0040](/posts/projects/platform-wardens/architecture-decision-records/#adr-0040), rule 11). The source
lists what it may ask for; the target lists who may ask. Here are the two halves as they're published today, trimmed:

```yaml
# terraform-drift 0.5.0
handoffs:
  mayRequest: [change.correlate]    # who made the drifted change; wardens.handoff checks consent

# change-correlator, capability change.correlate
acceptsHandoffs: { from: any }      # read-only and shared: no actions, so any source may ask
```

The correlator can say `any` only because it has no action catalog. An agent that acts has to name its source
capabilities, which is why terraform-drift's own capabilities say `acceptsHandoffs: { from: [] }`: nobody hands work
to it. A suggestion outside `mayRequest` is refused at run time as `not_requested`, and `check-agent` catches it
earlier by reading the `suggestedHandoffs` in the agent's code, samples and eval outputs. Need-routed requests may
also use a pattern such as `secrets.*`
([ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051)).

## Contract checks between version pairs

Schemas catch a bad record when it's sent. I wanted to catch a bad *pair* of agents before either is deployed. That's
`wardens.registry.contracts`, run by `wardens registry check` in the deploy repository's CI
([ADR-0042](/posts/projects/platform-wardens/architecture-decision-records/#adr-0042)).

For every declared handoff (a source's `mayRequest` and a target that consents), and for each agent's two newest
versions (the deployed one and the one a rollback returns to), it checks:

1. Consent holds as the router would decide it, including the data classification the target is cleared for.
2. The source's capability declares `finding` among its output types.
3. The source's entry carries at least one **producer sample**: a `suggestedHandoffs` entry with `inputs` in a JSON
   file under its `samples/`, by convention `samples/handoffs/*.json`. Every one of them must validate against the
   consumer's input schema.

terraform-drift 0.5.0 carries two such samples, one for an Azure stack and one for GitHub and AWS stacks. If the
correlator tightens its input schema, its new entry fails CI against drift's samples before it can be deployed, not at
the next drift incident. A `mayRequest` nobody consents to is only a warning (the router would refuse it as
`not_accepted`), and need-routed pairs are checked for consent only, since the target's intake builds those inputs.

Why only two versions? Older ones can't run any more, and would fail checks for nothing.

## Versioning: expand, then contract

Every record carries `schemaVersion` and `correlationId`. Underneath that, the rule is expand then contract
([ADR-0040](/posts/projects/platform-wardens/architecture-decision-records/#adr-0040), rule 2), and
`wardens release check` enforces it on every framework change by comparing the schemas with the last `wardens-v*`
release:

- An **expansion** passes and is listed: a new optional property, a dropped `required`, a new enum value, a looser
  bound or type. Producers start emitting it only once every consumer runs a release that accepts it.
- A **tightening** is a contract step: a removed or renamed property, a new `required`, a removed enum value, a
  narrower bound, a new or changed `pattern`, `format` or `$ref`, or anything the check can't prove accepts the same
  payloads. It fails unless `framework/CHANGELOG.md` names it as `<schema>#<pointer>` and the release is a major
  version over the last one, even below 1.0.

The 0.14.0 changelog shows the expansion case: it lists
`ingress-event.schema.json#/$defs/workflowRun/properties/run/properties/runAttempt` as a new optional field, so a re-run
of a workflow becomes its own event. Since `wardens` is at 0.15.0, the first contract step will have to ship as 1.0.0.
The same check treats a new or stricter `check-agent` FAIL rule that fails an existing agent as breaking too
([ADR-0043](/posts/projects/platform-wardens/architecture-decision-records/#adr-0043)).

## How a contract change is released

```mermaid
flowchart LR
    PR[Framework PR:<br/>schema + every caller] --> RC{wardens release check}
    RC -->|expansion| CL[Listed in CHANGELOG]
    RC -->|tightening, undeclared| X[Fails]
    RC -->|tightening, declared, major| CL
    CL --> REL[Release PR:<br/>Unreleased becomes the version]
    REL --> WH[Signed wardens-py image<br/>and wardens-v tag]
    WH --> BUMP[wardens bump --open-pr<br/>in each agent repo]
    WH --> TOOLS[Deploy repo's tools/ pin]
    BUMP --> CI[agent-ci: check-agent,<br/>tests, evals]
    TOOLS --> REG[wardens registry check<br/>with the new rules]
```

In order:

1. **The schema changes in the same PR as every caller**, and the change re-runs every agent's evals.
2. **The PR adds a line under `Unreleased`.** A release PR renames that section to the version and its date; merging
   it publishes the wheel image `wardens-py:<version>`, signed, and tags `wardens-v<version>`
   ([Versioning and release notes](/posts/projects/platform-wardens/12-cicd-and-release-management/#versioning-and-release-notes)).
3. **`wardens bump` opens a pull request in each agent repository.** It sets the pin and the wheel digest together,
   runs `copier update` to the release's template and applies the migrations of every release it crosses. A major bump
   is refused without `--allow-major`, and prints the breaking changes first.
4. **The deploy repository moves its own pin** in `tools/`, so new rules reach the registry only when that pin moves.

Contract testing across repositories is summarised in the playbook's
[Contract testing](/posts/projects/platform-wardens/10-quality-assurance/#contract-testing) section, and the edge
events in [Event and messaging contracts](/posts/projects/platform-wardens/07-data-and-integration/#event-and-messaging-contracts).

## What isn't done yet

- **No external A2A caller yet.** The manifest is shaped so its public subset can be published as an A2A agent card,
  but how those cards are signed is still open, waiting for the first caller from outside.
- **The major-version path is untested on a real tightening.** A contract step now forces 1.0.0 and `wardens` is
  still below it, so no tightening has gone through the release check and its migrations yet.
- **Some `check-agent` rules only warn.** Part of the eval-dataset rules and `external-access` (every external call
  through MCP) run in report mode; `external-access` becomes a failure only in a major release.
- **The contracts README is behind.** Its table doesn't list `change-event`, although the schema ships beside the
  others.
- **Some rules live only in descriptions.** A proposed action's `rollback.tested` is required but not tied to level 2
  by the schema; the description says what decision 0007 expects.
