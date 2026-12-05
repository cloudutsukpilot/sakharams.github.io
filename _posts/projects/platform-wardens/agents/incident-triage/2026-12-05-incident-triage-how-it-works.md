---
layout: post
title: "Incident Triage: How it works"
date: 2026-12-05 02:11:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Incident Triage, Alertmanager, Temporal]
description: "One alert's path from Alertmanager through the receiver, a routing rule and the router to Incident Triage's two-step workflow, with the real code."
project: platform-wardens
project_agent: incident-triage
agent_page: 2
agent_page_title: "How it works"
mermaid: true
image:
  path: /assets/img/projects/platform-wardens/agents/incident-triage/incident-triage-how-it-works.webp
  alt: "Incident Triage: How it works - Projects hero image"
---

Most of what happens to an alert happens before Incident Triage sees it. Alertmanager, the alert receiver, a routing
rule and the router's incident workflow do the interesting work; the agent's own workflow is two steps long. This page
follows the named test alert all the way through, then shows the code that runs at the end.

<!-- more -->

{% include project-agent-nav.html %}

## The trigger: Alertmanager, then a rule

Mimir's Alertmanager has a route that sends every warning and critical alert (except `Watchdog`) to the Wardens
receiver, with `continue: true`. A second route sends the same alerts to Slack, so people see every alert whatever
happens on the Wardens side. That second route was a lesson: from 2026-11-05 to 2026-11-28 Slack got nothing, because
the top-level receiver only gets alerts no child route matched.

```yaml
routes:
  - matchers: ['alertname!="Watchdog"', 'severity!~"none|info"']
    receiver: wardens
    continue: true
  - matchers: ['alertname!="Watchdog"', 'severity!~"none|info"']
    receiver: slack
# the wardens receiver: a webhook, send_resolved: false, max_alerts: 20, bearer token from OpenBao
```

The receiver (`wardens-alerts`) checks the bearer token, keeps only firing groups and relays each one to the ingress
bus ([ADR-0030](/posts/projects/platform-wardens/architecture-decision-records/#adr-0030)). The ingress consumer then
applies the routing rules from wardens-deploy `config/routing.yaml`. There's one rule today:

{% raw %}
```yaml
alertLabels: [alertname, severity, cluster, namespace, service, job]
rules:
  - id: routing-test
    match: {alertname: WardensRoutingTest}
    capability: alert.triage
    goal: "Triage {alertname} on {cluster}"
    inputs: {alertname: "{alertname}", severity: "{severity}", cluster: "{cluster}", startsAt: "{startsAt}"}
```
{% endraw %}

Rules are code, not a model: the first rule whose patterns full-match the allowlisted labels decides. An alert no rule
matches would go to the classifier, but the classifier's confidence threshold is still a placeholder, so today every
unmatched alert escalates as a log line and a metric. Nothing else starts.

## One run, step by step

This is the path the test alert takes, as the routing test in the cluster's README describes it. The router and the
incident workflow are covered in depth in
[How Temporal works in Wardens](/posts/projects/platform-wardens/how-temporal-works-in-wardens/).

```mermaid
sequenceDiagram
    autonumber
    participant AM as Alertmanager (mon)
    participant RX as wardens-alerts receiver
    participant BUS as Ingress bus and consumer
    participant R as wardens.incident (router queue)
    participant T as incident-triage.task (agent queue)
    participant S as Slack
    AM->>S: the alert, as always (own route)
    AM->>RX: POST firing group, bearer token
    RX->>BUS: alert_group: group key, allowlisted labels, startsAt
    RX-->>AM: 202
    BUS->>BUS: rule routing-test matches WardensRoutingTest
    BUS->>R: start incident, id from group key + earliest startsAt
    R->>T: child workflow, task alert.triage
    T->>T: validate task against the input schema
    T->>T: activity kill_switch_engaged? no
    T->>T: activity emit: one finding, inconclusive
    T-->>R: finding
    T->>S: "Alert reached triage", audience sre
```

The workflow id is derived from the group key and the group's earliest `startsAt`. Alertmanager repeats a firing
group every few hours; Temporal refuses a second start with the same id, so a repeat notification starts nothing. A new
firing episode has a new start time, so it's a new incident.

## The agent's stages

| Step | Kind | What it does |
|---|---|---|
| `read_task` | deterministic | The binding validates the task against `schemas/alert_triage.input.json`; this maps it to typed inputs |
| `kill_switch_engaged` | deterministic | Reads the file kill switch (15 s timeout) |
| `emit` | deterministic | One `finding`; the binding validates it against the artifact and finding contracts before it leaves the worker |
| notification | deterministic | One Slack message per run, or a `run-failed` message to `sre-oncall` |

The whole workflow, unabridged:

```python
async def run(task: TaskContext, acts: Activities) -> RunOutcome:
    if await acts.kill_switch_engaged():
        return RunOutcome(stopped="kill switch engaged")
    now = await acts.now()
    artifacts = await acts.emit(
        EmitRequest(alert=task.inputs, task_id=task.task_id, correlation_id=task.correlation_id, now=now)
    )
    return RunOutcome(alert=task.inputs, artifacts=tuple(artifacts))
```

It never imports Temporal. The library's `AgentBinding` turns it into two workflows: a child task workflow the router
starts, and a standalone one for direct console requests. Timeouts and retries come from the manifest's `limits`
(300 s per run, 60 s per activity), not from the code.

## Inputs and outputs

**In:** four strings from the alert's labels, each capped at 200 characters, with `additionalProperties: false`.

```json
"required": ["alertname", "severity", "cluster", "startsAt"]
```

Annotations never get this far. The receiver reads only allowlisted labels, because annotations can carry log lines
and other text an attacker can influence.

**Out:** one finding whose content is honest about how little it knows:

```python
"summary": (
    f"{alert.alertname} ({alert.severity}) on {alert.cluster} reached triage. "
    f"It has been firing since {started}. Nothing has looked into it yet."
),
"outcome": "inconclusive",
"severity": SEVERITY.get(alert.severity, "medium"),   # critical, warning→medium, info/none→info
"confidence": 0.0,
```

The artifact id is a UUIDv5 of the correlation id, cluster, alert name and start time, and the clock is passed in, so
a retried activity produces an identical finding. The Slack message says plainly that the agent doesn't diagnose yet,
so nobody waits for one.

## MCP tools

The manifest grants exactly one tool: `web_search-searxng_web_search` from the `mcp:web-search` server (SearXNG behind
`mcp-guard`), pinned to a reviewed server entry and a SHA-256 of the tool definition. No stage calls it. It's there so
the MCP gateway has an agent with a real grant to smoke-check end to end. When the other agents dropped grants no
stage used, this one kept its own for that reason (step 10 of the
[Phase 0 steps](/posts/projects/platform-wardens/03-product-planning/#phase-0-steps)). How the agent's key
reaches the tool is on [Authentication and access](/posts/projects/platform-wardens/incident-triage-authentication-and-access/).

## SRE skills

The repository carries six playbooks from google-sre-skills under `skills/`: incident management, emergency response,
effective troubleshooting, cascading failures, crisis management and security incident response, plus an
incident-state template. They are reference only.
[ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057) says no code loads them; using
one in a future diagnosis prompt is a reviewed, evaluated change like any other.

## What isn't built

> **Planned.** Roadmap [Phase 1 step 6](/posts/projects/platform-wardens/03-product-planning/#phase-1-steps) and
> [ADR-0056](/posts/projects/platform-wardens/architecture-decision-records/#adr-0056): a diagnosis that calls the Log
> analysis and Metrics analysis agents and the Change Correlator as child tasks, reads the cluster through the
> Kubernetes MCP server, and cites what they return. None of this runs today.
{: .prompt-info }

Today, after `emit` there is nothing. The finding cites only its own input, which is why the library's
`toolOutputUse` measure fails every eval case (see
[Governance and evals](/posts/projects/platform-wardens/incident-triage-governance-and-evals/)).

{% include project-agent-nav.html %}
