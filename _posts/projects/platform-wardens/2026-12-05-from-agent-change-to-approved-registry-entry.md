---
layout: post
title: "From an Agent Change to an Approved Registry Entry: How Platform Wardens Ships an Agent Version"
date: 2026-12-05 00:50:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, CI/CD, Supply Chain, Approvals, Argo CD, Kyverno]
description: "What happens to an agent change in Platform Wardens: agent-ci, a signed image, a registry entry, the risk rules, one reviewer press and the rollout."
mermaid: true
image:
  path: /assets/img/projects/platform-wardens/from-agent-change-to-approved-registry-entry.webp
  alt: "From an Agent Change to an Approved Registry Entry: How Platform Wardens Ships an Agent Version - Projects hero image"
---

On 2026-12-03 the CI/CD triage agent moved its GitHub reads onto the shared GitHub MCP server. It was a read-only,
level 0 agent before the change and still was after it, yet that version waited for a reviewer's signature, while the
fix that followed hours later went straight to the registry with nobody asked. The difference is a function that
compares two manifests and fifteen rules about what makes an agent riskier. This post follows a change to an agent's
code or manifest from its pull request to a running pod, using cicd-triage's own versions as the examples.

<!-- more -->

## The path at a glance

Three repositories are involved, plus the console. The agent's own repository holds its code and `manifest.yaml`. A
shared workflow, `agent-ci.yaml` in the GitOps repository, is the only way an agent image is published. And a deploy
repository, `wardens-deploy`, holds the versioned registry the router and every pod read
([ADR-0042](/posts/projects/platform-wardens/architecture-decision-records/#adr-0042)).

```mermaid
sequenceDiagram
    autonumber
    participant Dev as Agent repo PR
    participant CI as agent-ci (main)
    participant Zot as Zot registry
    participant Git as GitOps repo
    participant Dep as wardens-deploy
    participant Con as Console
    participant Rev as Reviewer
    participant Argo as Argo CD + Kyverno
    Dev->>CI: merge to main
    CI->>CI: check-agent, tests, replay, eval gate
    CI->>Zot: push image, sign SBOMs, agent-ci attestation
    CI->>Git: promote: commit the digest
    CI->>Dep: registry publish (wardens-deploy's wardens pin)
    alt entry raises no risk
        Dep->>Dep: commit on main
    else entry raises risk
        Dep->>Dep: pull request registry/agent/version
        CI->>Con: POST the current and new manifests (OIDC)
        Rev->>Con: Approve on the Approvals page
        Con->>Con: sign approval.json (transit key)
        Con->>Dep: dispatch approvals-sync
        Dep->>Con: read decided approvals (OIDC)
        Dep->>Dep: write record, verify, check, merge
    end
    Argo->>Git: sync the new digest
    Argo->>Argo: Kyverno admits only an attested image
    Argo->>Dep: registry ConfigMaps follow main
```

## The pull request: everything before a build

On a pull request, agent-ci runs four jobs, arranged so that no agent code runs in a job that can ask for an OIDC
token:

- **wheel** reads the `wardens-py` digest the Dockerfile pins, verifies its Cosign signature, copies the wheel out and
  checks `pyproject.toml` pins the same version. It reads files only.
- **test** (no token) runs `uv sync --frozen` offline against that wheel, ruff, `wardens check-agent`, the unit tests,
  the replay tests (recorded workflow histories against today's code) and the deterministic eval tier,
  `wardens eval run --gate`, with the test model and then the recorded one. Model evals run nightly and before a
  promotion, not here.
- **gates** runs the source security gates.
- **image** builds on BuildKit and scans with Trivy, with an SBOM per platform. On a pull request it builds and scans
  only.

The `check-agent` result matters later, because it ends up in the attestation Kyverno reads. The contracts side of it
(the manifest schema, the cross-field rules, samples against input schemas) is in
[the companion post on contracts](/posts/projects/platform-wardens/the-contracts-in-wardens/).

## On main: build, sign, attest

After the merge, the image job runs again with the OpenBao role `agent-ci`, which is bound to `agent-ci.yaml` at
`refs/heads/main` and to `warden-*` repositories. It pushes the image to Zot, signs and attests the SBOMs with the
transit key `cosign`, then writes the **agent-ci attestation** with its own transit key, also called `agent-ci`, which
only that role may use. The attestation names the agent and version from the manifest, the commit and run, the
`wardens` version and wheel, and the test job's results: check-agent, replay, and the eval reports' SHA-256.

I'm careful about what that signature proves. The results are what the test job reported, and the test job runs the
agent's own code. What the signature proves is that this workflow built this image from this commit after that job
passed. Anything built elsewhere, from any Dockerfile with any labels, has no such attestation.

## One run, two outputs

Two jobs follow the image, both on main only:

- **promote** commits the new digest into the agent's values file in the GitOps repository, through the writer App.
  That's the deploy: Argo CD tracks `main`.
- **registry** runs `wardens registry publish` with the `wardens` version that **wardens-deploy** pins, not the agent's.
  The job holds a write credential to the deploy repository, so the publishing code is the version that repository's
  CI checks with, and the agent's checkout is read as data only: YAML and JSON, no agent code.

The publish copies the manifest, `schemas/`, `samples/` and `evals/accepted.json` to `registry/<agent>/<version>/`,
writes `source.json` (repository, commit, run and image digest) and regenerates `mcp/`, the MCP allow lists and gateway
grants, from the whole registry. **A version never changes.** An entry already there with other content is refused
(raise the manifest's version), and the same content is `unchanged`, so a re-run publishes nothing.

Then the risk check decides how it lands: a plain commit on `main`, or a pull request on `registry/<agent>/<version>`
that needs an approval record before it merges. It fails closed: a `wardens` without the risk function publishes every
entry as a pull request.

## What raises risk

`wardens.registry.diff.risk_diff` compares the new manifest with the agent's last *accepted* entry. Each rule is one
kind of risk item:

| Rule | Raised when |
|---|---|
| `autonomy_raised` | an action's `level` goes up |
| `act_action_added` | the action catalog gains an action |
| `act_target_changed` | an action moves to another tool, or an act tool's `scope` changes |
| `act_tool_added` | a new granted act tool, a read tool turned act, or `granted: false` turned true |
| `credential_widened` | a tool's credential goes up (server, agent, person), on-behalf-of-user auth, or the identity's client id or provider changes |
| `bounds_widened` | a bound relaxes: lost, a new enum value, a changed pattern, a lower minimum, a higher maximum or `maxPerHour` |
| `budget_raised` | a cost ceiling, the chat budget or an action's budget rises more than 20 %, or is removed |
| `limits_relaxed` | a value under `limits` (or chat `maxTurns`) rises more than 20 %, or is removed |
| `classification_raised` | `dataClassification.highest` goes up, or `reachesModel` turns true |
| `handoff_widened` | `acceptsHandoffs.from` gains a source or becomes `any`, or `mayRequest` gains a capability |
| `chat_act_capability` | `acceptsChat` appears or widens on an agent with act actions |
| `chat_level1_confirm` | people may confirm level 1 actions from a chat thread |
| `mcp_server_added` | the agent gets a tool on an MCP server it had none on |
| `mcp_act_added` | an MCP grant newly gives an act tool, or a `sensitive` read |
| `mcp_act_widened` | an MCP grant's bounds on an existing act tool relax |

What isn't on the list is as deliberate. Lowering anything, rewording prose (except an act tool's scope), and more read
tools on an MCP server the agent already calls publish on their own. Turning team chat on isn't risk-raising either:
a chat `ask` is read-only and level 0, and the binding refuses any tool that isn't a read. The MCP server list itself is
reviewed separately: a change to a tool some agent is granted needs its own signed record in wardens-deploy
([ADR-0058](/posts/projects/platform-wardens/architecture-decision-records/#adr-0058)).

The 20 % threshold is the part I'd defend hardest. Comparing against the last *accepted* entry, not the last
published one, means five raises of 15 % can't creep past the threshold one at a time.

## A real example: cicd-triage 0.8.0

cicd-triage 0.7.0 added the explain stage, the first time redacted log lines reach a model, and doubled the run
timeout. That entry raised two items and was waiting for its approval when 0.8.0 was published the same day. 0.8.0
moved every GitHub read onto the shared GitHub MCP server
([ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051)). Its publish commit listed four
items, and they're the clearest illustration of "against the last accepted entry" I have, because the baseline was
0.6.0, not 0.7.0:

```text
Previous version: 0.6.0.

Raises risk (needs an approval record, decision 0040 rule 5):
- credential_widened at identity.provider: the agent's identity provider changed
- limits_relaxed at limits.run.runTimeoutSeconds: rises more than 20%
- classification_raised at dataClassification.reachesModel: data at the highest class may reach a model
- mcp_server_added at mcp[github]: the agent may call the github MCP server (actions_get, actions_list,
  get_commit, get_file_contents, get_job_logs, list_pull_requests, pull_request_read, search_repositories),
  which it had no tool on before
```

None of these is about autonomy. The agent has an empty action catalog and is still in the `build` stage. But it now
sends Internal data to a model and reaches GitHub through a different identity, and those are exactly the changes a
reviewer should see before they're routable. The manifest part that raised `mcp_server_added`, trimmed:

```yaml
mcp:
  - server: github
    tools: [actions_get, actions_list, get_job_logs, get_commit, pull_request_read,
            list_pull_requests, get_file_contents, search_repositories]
    bounds:
      owner: { enum: [cloudutsukpilot] }
      query: { pattern: "repo:cloudutsukpilot/[A-Za-z0-9._-]+" }
```

## The request and the press

When the publish opens a risk-raising pull request, agent-ci also sends the agent's current entry and the new manifest
to the console's machine route, `POST /api/registry-approvals`, with a GitHub Actions OIDC token
([ADR-0048](/posts/projects/platform-wardens/architecture-decision-records/#adr-0048)). The console checks the
token's issuer, audience and workflow (`agent-ci.yaml` at `main`), and that the caller is the agent's own repository.
Then it computes the risk items itself, instead of trusting the ones CI sent.

The requester is the workflow, `agent-ci:<org>/warden-<name>`, not a person, so any member of the cell's reviewer group
approves it the usual way and the rule "approver is not requester" holds without a self-approval. The Approvals page
lists pending requests with "Waiting for you" first, the header shows a count, and each request shows its risk items
with before, after and one sentence. Asking twice for the same entry hash returns the same request.

On Approve, the console signs the record with the OpenBao transit key `wardens-approval` (ECDSA P-256, never
exported). What's signed is the record without its signature, as canonical JSON, and anyone can verify it offline with
the public key the deploy repository keeps in `keys/`. cicd-triage 0.8.0's request came from agent-ci and was approved
on 2026-12-03; its record is the second example in the contracts post.

Self-approval exists for an owner working alone: it's allowed with a written reason, the record says
`selfApproved: true`, and `WARDENS_APPROVAL_TWO_PERSON=true` turns it off for when a second reviewer joins. The
playbook's [Approval gates](/posts/projects/platform-wardens/12-cicd-and-release-management/#approval-gates) explains
why the gate lives in this publish path and not in GitHub settings: the org stays on GitHub Free on purpose.

## approvals-sync: from the press to main

The press is meant to be the last manual step. Right after an approval, the console dispatches
`approvals-sync.yaml` in the deploy repository with its own small GitHub App (Actions write on that one repository)
([ADR-0049](/posts/projects/platform-wardens/architecture-decision-records/#adr-0049)). The dispatch is best-effort
and waits at most 15 seconds; a five-minute cron stays as the fallback, because GitHub's scheduled runs once lagged by
hours.

The sync reads the decided approvals from the console with its own OIDC token, and for each entry still waiting it
writes `approval.json` beside the entry, runs `wardens registry verify-approval` and `wardens registry check` on the
result, commits, and squash-merges the pull request. A record that doesn't verify isn't committed and the run fails
with why. Since the merge uses the repository's own `GITHUB_TOKEN`, which starts no other workflow, the sync runs the
checks itself before merging. cicd-triage 0.7.0 went this way: approved in the console, committed and merged by the
sync on 2026-12-03. For 0.8.0 the signed record reached `main` as its own approvals-sync commit.

The record binds to the entry hash, so a record for a different manifest than the one in the pull request fails, and
the router treats an unapproved risk-raising version as not routable.

## Rollout: Argo CD, the registry and Kyverno

The digest commit and the registry entry reach the cluster on two tracks:

- **The image.** Argo CD syncs the new digest. On the `wardens` cluster, Kyverno's `verify-agent-ci-attestation`
  policy, in Deny mode since 2026-11-19, checks every new pod using a `platform/warden-*` image: the agent-ci
  attestation must be signed with the `agent-ci` key, name `agent-ci.yaml` at `main` and a `warden-*` repository, and
  carry a check-agent result of `pass`.
- **The registry.** wardens-deploy's root Helm chart renders the registry and config as ConfigMaps, a second source of
  each agent's Argo CD app. A sidecar copies them into a fresh tree and swaps a symlink, so pods follow a newly
  published entry within about two minutes, and the router reloads its registry when the directory changes.

The router checks each worker against the entry for the version the worker reports, so a rolled-back image is checked
against its own manifest. If there's no entry for that version yet, it uses the newest entry and logs the fallback.

## Three kinds of change

**Code only.** cicd-triage 0.8.1 fixed how the command line names its live session, so the MCP guard accepts its calls.
The manifest changed only in `version`. Nothing raised risk, and the entry landed as a direct commit on wardens-deploy
`main`, with no approval record.

**A manifest change that raises risk.** cicd-triage 0.8.0, above: a pull request, an approval request, a reviewer's
press, and approvals-sync.

**A `wardens` bump.** On 2026-12-04, cicd-triage's bump to `wardens` 0.14.0 changed `.copier-answers.yml`, the
Dockerfile, `pyproject.toml` and `uv.lock`, and not the manifest. agent-ci still built, attested and promoted a new
image. The registry entry for 0.8.1 had the same content, though, so the publish had nothing new to write (`unchanged`), and no new
cicd-triage entry appeared in wardens-deploy. `source.json` isn't counted as content, so it still names the build that
first published that version.

A bump of the *deploy repository's* pin is different: a new `wardens` there can carry a new risk rule that refuses an
entry already on `main`. That happened when the `mcp_server_added` rule arrived and refused stack-author 0.6.0. Such an
entry now counts as *waiting*, a warning in CI instead of a failure, so the pin bump can land; a workflow,
`approval-requests.yaml`, asks the console for the approval, and the sync writes the record straight to `main` after the
press. Until then the router refuses that version.

## What isn't done yet

- **"Merged within a minute" isn't confirmed live.** The console's dispatch is built; checking it end to end at the
  next registry approval is still open.
- **An agent's first entry needs no approval.** The lowest version is the baseline, and whether a first entry should
  need one too is an open owner decision.
- **One reviewer.** Self-approval is on by default because there's one real reviewer today. Two-person approval is a
  switch, not yet thrown.
- **Nothing holds a risk-raising image back.** Promote and publish run side by side, so a new image can roll out
  while its entry waits; the router then checks the worker against the newest entry it holds. New MCP
  grants only take effect once the entry merges, since `mcp/` is generated from the registry on `main`.
- **Routing evals against the real model are manual** (`wardens registry routing-eval`); CI checks only that the
  routing cases fit the registry.
