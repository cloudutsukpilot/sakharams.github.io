---
layout: post
title: "Change Correlator: How it works"
date: 2026-12-05 02:06:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Change Correlator, Audit Logs, Architecture]
description: "How the Change Correlator finds who changed a resource: provider audit sources, a deterministic match with a parent cascade, a model only for Jira tickets."
project: platform-wardens
project_agent: change-correlator
agent_page: 2
agent_page_title: "How it works"
mermaid: true
image:
  path: /assets/img/projects/platform-wardens/agents/change-correlator/change-correlator-how-it-works.webp
  alt: "Change Correlator: How it works - Projects hero image"
---

Most of the Change Correlator is lookups and rules. It takes a list of resources and what was seen for each
(deleted, updated, created, or about to be created by a plan), reads the provider's audit trail for them, and
returns one finding per resource with the recorded change that explains it. A model appears in exactly one place:
reading Jira ticket text to say whether a ticket asked for the change. This page walks through the sources, the
matching rules, and one real deletion.

<!-- more -->

{% include project-agent-nav.html %}

## What starts it

| Start | How | Task |
|---|---|---|
| Terraform Drift's finding suggests `change.correlate` | The router's incident workflow starts it as a child task, after checking consent and the hop budget | `change-correlator.task` |
| An operator | A console sample, or `worker submit` with a request file | `change-correlator` |
| A person on their laptop | `uv run change-correlator request.json --mask`, the same stages without Temporal | none |

There's no schedule, no webhook of its own, and team chat is off for this agent. In practice nearly every run is a
child of a drift incident; the [Temporal post](/posts/projects/platform-wardens/how-temporal-works-in-wardens/#one-incident-end-to-end)
shows where it sits in that incident.

## The input

The capability takes a list of resources, an optional window and an optional `context` that drift fills in so
ticket keys can be found in the stack's history. Trimmed, with placeholders for the ids:

```json
{"resources": [
   {"resourceId": "/subscriptions/<sub>/resourceGroups/<rg>/providers/Microsoft.CognitiveServices/accounts/<acct>",
    "change": "deleted", "label": "azurerm_cognitive_account.this[\"<acct>\"]"},
   {"resourceId": "/subscriptions/<sub>/resourceGroups/<rg>", "change": "deleted"}],
 "windowEnd": "<when the drift scan started>",
 "context": {"repository": "cloudutsukpilot/infra-azure", "path": "environments/azure/development/<stack>"}}
```

Ids are per provider: Azure resource ids, `github:<org>[/<repo>][#<kind>[/<name>]]` for GitHub, ARNs for AWS. The
input schema checks each pattern, and an id with quotes in it is refused before it can reach a filter.

## The stages

| Stage | Who decides | What happens |
|---|---|---|
| Kill switch | Code | Stops before any read |
| Fetch | Code | One read per resource group, repository or resource, per source (below). A failing source marks only its own resources `source-error` |
| Normalise | Code | Events with a final status become change events, de-duplicated by operation id. The actor becomes a person, a named pipeline (from `config/actors.yaml`) or a workload; the client (portal, CLI, PowerShell, an SDK) comes from the token's application id or the user agent |
| Explain | Code | **Deleted:** the resource's own earliest successful delete, else the nearest parent's (deployment, account, resource group). **Updated:** writes and property changes, newest first. **Created:** the earliest write. **Planned create:** first, does it already exist? |
| Ticket candidates | Code | Up to 10 Jira tickets per resource whose text really names the resource, updated from 30 days before the change, plus ticket keys found in the stack folder's commits and PRs |
| Rank tickets | **Model** | Per candidate: `covers`, `related` or `unrelated`; intent `remove`, `keep` or `unclear`; an exact quote |
| Summarise, emit | Code | One finding per resource, and a digest grouped by correlation id: one line per operation |

The rule I care most about is the one that's easy to get wrong: a deletion is explained by the resource's *own*
delete if there is one, and only otherwise by a parent's, and the finding says which (`matchedBy: resource` or
`parent`). Deleting a resource group deletes everything in it with no event per child, so without the cascade most
deletions would be "not found". With it, the answer is honest about being inferred.

## The sources

| Provider | Source | Tool | Reach |
|---|---|---|---|
| Azure | Activity Log, administrative events | `get_activity_log` | One query per resource group (so deleted resources and the group itself are found), 90 days |
| Azure | Resource Graph `resourcechanges` | `get_resource_changes` | Property-level changes of one updated resource, 14 days |
| Azure | ARM GET by id, provider registration state | (inside `correlate`) | Whether a planned create already exists |
| GitHub | Repository events feed | `get_github_events` | About 90 days and 300 events; visibility made public, collaborators, the repository's creation |
| GitHub | The recorded webhook log | `get_github_change_log` | Settings, renames, custom property values, rulesets, branch protection, teams and org members, kept 400 days |
| AWS | CloudTrail event history | `lookup_cloudtrail_events` | Management events of one resource by name, in its region, 90 days |
| Jira | Search and issue reads | `search_jira` | Configured projects only, 30 days before the change |
| GitHub | A stack folder's commits and PRs | `get_stack_commits` | At most 30 commits, for ticket keys |

GitHub is the awkward one. The org audit log needs Enterprise Cloud and the org is on Free
([ADR-0034](/posts/projects/platform-wardens/architecture-decision-records/#adr-0034)), so the console's webhook
receiver records a whitelisted summary of every change event the App receives, and the correlator merges that log
with the events feed. A change both saw is one event. Some things simply have no event in either: environments,
most merge settings, a deleted repository. For those the answer is "not found", with the reason.

## Jira, and the one model call

The model sees the resource's name and type, the kind of change, the date, and the candidates' text with emails,
mentions, GUIDs and Atlassian account ids removed. It never sees who made the change. It has to name every candidate
exactly once and quote each ticket exactly, or the answer is retried and then dropped. On any failure the rule
matches stand as `related` with intent `unclear`, and the evidence says "matched by rules only". It can't add a
ticket that rules didn't find. Since 0.3.1, a ticket it judges unrelated adds nothing to the answer
([ADR-0036](/posts/projects/platform-wardens/architecture-decision-records/#adr-0036)).

Each kept ticket becomes one evidence item on the finding, in a format a person can check in one click:

```text
<key> [<status>] <match> intent=<intent> by=<name|id|commit> (<model|rules>): "<quote>" | <summary>
```

## Outputs and the handoff back

One `finding` per resource: the recorded change (actor, time, client, operation, correlation id, `matchedBy`), an
`azure-existence` evidence item for planned creates (`exists`, `absent` or `unknown`), and the ticket evidence.
Only `covers` tickets go into the change event's `tickets`. It requests no handoff of its own; drift's end-of-incident
steps read these findings for imports and deletion decisions, and the incident message shows them to people.

## One real run: a deleted Foundry stack

On 2026-11-01 a drift scan found eight resources of a development Microsoft Foundry stack deleted outside Terraform:
the resource group, the account, its project, a model deployment and four role assignments. The correlator's answer,
reproduced since by its eval case through the real workflow:

```mermaid
sequenceDiagram
    autonumber
    participant D as terraform-drift
    participant R as Router (incident)
    participant C as change-correlator
    participant A as Azure Activity Log
    participant S as Slack
    D-->>R: finding: 8 resources deleted, suggests change.correlate
    R->>R: consent and hop budget checked
    R->>C: child task with 8 Azure ids
    C->>C: kill switch, group ids by resource group
    C->>A: one query for the resource group, 90 days
    A-->>C: administrative events, final status
    C->>C: normalise: one operation, a person, Azure portal
    C->>C: explain: account and role assignments by own delete
    C->>C: explain: model deployment by its parent's delete
    C-->>R: 8 findings, matchedBy resource or parent
    R->>S: Who · when rows in the incident message
```

The digest read "One operation by `<person>` in the Azure portal on 2026-11-01 15:52 UTC explains 8 resource(s)".
That's the shape of a good answer: one operation, named client, and the cascade visible rather than hidden. Jira
wasn't part of the agent yet on that date.

## What it doesn't do

It doesn't read data-plane logs or resource contents, doesn't claim a cause, and doesn't call any MCP server yet:
every source above is a direct client with the agent's own identity, which the
[authentication page](/posts/projects/platform-wardens/change-correlator-authentication-and-access/) lists.

{% include project-agent-nav.html %}
