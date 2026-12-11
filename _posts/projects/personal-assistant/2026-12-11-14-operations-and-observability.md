---
layout: post
title: "Personal Assistant: Operations and Observability"
date: 2026-12-11 00:14:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, Operations, Observability]
description: "Observing a system full of personal data without copying any of it: counts-only logs and audit events, health checks, and the metrics still to build."
project: personal-assistant
project_step: 14
image:
  path: /assets/img/projects/personal-assistant/14-operations-and-observability.webp
  alt: "Personal Assistant: Operations and Observability - Projects hero image"
---

Observability is awkward for Personal Assistant because the usual instinct (log the request, trace the query, keep
the answer for debugging) is exactly what it must never do. Every signal it emits is designed to say *what happened
and how much* without saying *what the data was*: counts, codes, names of tools and sources, durations. The metrics
and alerts themselves aren't built yet; this post is the design they'll follow.

<!-- more -->

{% include project-nav.html %}

## Application and infrastructure monitoring
{: #application-and-infrastructure-monitoring }

The homelab already monitors its clusters (metrics, logs and traces flow to the `mon` cluster), so the hub's pods,
its Postgres and the `ai` node are covered from day one by the platform. What the hub adds (task 014, not started):

| Signal | Why |
|---|---|
| Last successful sync per source | A source that silently stops is the most likely failure |
| Sync outcomes by status and reason | `failed` with `no-token` vs `contract-errors` mean different fixes |
| Outbox depth per sink | A growing outbox means the graph or embeddings fell behind |
| Questions, answer latency, `grounded` rate, "not found" rate | The assistant's health as a person feels it |
| Reveals per minute | An unusual spike is worth a look |

## Logging and log retention
{: #logging-and-log-retention }

One JSON line per event, with no personal value:

- **API:** one line per request with the route template, the status, the duration and the user id. Never a path, a
  query, a question, an answer, a token or a value.
- **Collector:** one line per source run with counts per entity, the status and the reason; it doesn't name the
  workspace or the member, and doesn't copy validator messages or response bodies (they can quote a record).
- **Assistant:** one line per question with tool names, counts, codes and durations.

The audit table is the durable record (append-only); logs go to the platform's log store with its retention.

> **TODO:** What retention should the hub's logs and audit events have? The audit table keeps everything today;
> DPDP's deletion on request may need audit events about a forgotten person to be trimmed after some time.
{: .prompt-warning }

## Metrics and dashboards
{: #metrics-and-dashboards }

Planned with task 014: one dashboard with each source's last sync, the outbox, sync outcomes, the assistant's
latency and grounded rate, and (from task 025) the golden set's scores as metrics, so a regression in answer quality
shows up the same way a latency regression does. The dashboard is provisioned from code like the platform's others.

## Distributed tracing
{: #distributed-tracing }

Tracing is where a personal-data system leaks most easily, because spans love attributes. The rule from the
architecture: **nothing personal goes into traces, logs or the answer cache**. Spans can carry tool names, row counts
and durations; never arguments, questions or results. The request id that every error already carries is the
correlation id. There's no answer cache on the `personal` space at all.

## Health checks
{: #health-checks }

`/healthz` (the process is up) and `/readyz` (the database answers) are the only routes without a token. Kubernetes
probes use them. The collector has its own status view, which is the first thing to run when a source looks stale:

```bash
uv run python -m personal_hub.collector status --json
# per source: consent, token set (yes/no, never a value), headers set, cursor, synced_at,
# live records and waiting outbox entries
```

## Alerting and escalation
{: #alerting-and-escalation }

Alert on what the person would notice:

- a source not synced for more than two of its intervals;
- every sync of a source failing;
- the assistant's error rate or latency over a threshold;
- the outbox growing for an hour.

Escalation is short (it's me), so alerts go to the homelab's existing alert channel, with the source's name and a
reason code and nothing else.

> **TODO:** The thresholds (how stale is stale, what latency is too slow) need real numbers from the deployed hub.
{: .prompt-warning }

## Availability and performance targets
{: #availability-and-performance-targets }

Measured targets so far are about the graph: a 2-hop walk under 200 ms at p95 on a million links, met (83 ms). The
assistant's median on the golden runs is about 9 seconds per question with the default local model, which is the
starting point for an answer-latency target. A model that hasn't been used for a while can take minutes to load:
the first questions to a cold model ran out of their 120 s budget once.

> **TODO:** An availability target for the family (the homelab is one site) and an answer-latency target. See
> [Requirements](/posts/projects/personal-assistant/02-requirements-gathering/#non-functional-requirements).
{: .prompt-warning }

## Operational runbooks
{: #operational-runbooks }

Written: the first deployment. To write with task 014, one per alert:

| Runbook | First steps |
|---|---|
| A source is stale | `collector status`; check its token and headers are set; run one `sync --source <name>`; read the reason code |
| A sync fails with `contract-errors` | The app changed its export; run its recorded pages through the validator; fix on the app's side |
| The outbox is growing | Check the sink's target (Qdrant, the graph builder); `collector graph` hands waiting keys to the graph |
| Answers are slow | Is the model cold or the GPU busy? The gateway's metrics first |
| A person asks to be forgotten | `POST /v1/forget` by them, or the operator's `collector forget --user … --dry-run` first |

## Incident and problem management
{: #incident-and-problem-management }

Two kinds of incident: availability (the hub is down or stale), handled like any homelab service; and **privacy**
(a value shown to the wrong person, a leak in a log), which is a different class. For a privacy incident the steps
are: stop the leak (switch the flag off, scale the API to zero), find what was exposed from the audit table (which
reveals happened, which tools were called), tell the people affected, and add a leak test that would have caught it.
Every real problem also becomes a lesson in the
[lessons log](/posts/projects/personal-assistant/lessons-learned/).

## Capacity and cost monitoring
{: #capacity-and-cost-monitoring }

Cost is power and hardware already paid for; capacity is the GPU host. The signals to watch are the gateway's queue
and latency, the assistant's rate-limit refusals (429s) per user, and the database's size and the graph's link count
(the benchmark's slowest call was an entity with tens of thousands of records).

## Checklist
{: #checklist }

- [x] Logs and audit events are designed and tested to hold no personal value
- [x] Health and readiness checks exist
- [x] The collector has a status command that never prints a secret
- [ ] Metrics and a dashboard (task 014)
- [ ] Alerts, each fired once on purpose, each with a runbook
- [ ] Golden scores as metrics
- [ ] A retention rule for logs and audit events

{% include project-nav.html %}
