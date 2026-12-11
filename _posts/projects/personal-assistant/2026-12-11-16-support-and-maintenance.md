---
layout: post
title: "Personal Assistant: Support and Maintenance"
date: 2026-12-11 00:16:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, Support, Maintenance]
description: "Keeping Personal Assistant running for a family: one owner, self-service forget and export, golden runs as the regression gate, and backups that must be restored to count."
project: personal-assistant
project_step: 16
image:
  path: /assets/img/projects/personal-assistant/16-support-and-maintenance.webp
  alt: "Personal Assistant: Support and Maintenance - Projects hero image"
---

Supporting Personal Assistant means supporting a family's trust more than a service. If a sync stops for a day,
nobody minds; if an answer shows Ravi's private payment to Mira, the project is over. So maintenance here is weighted
towards the things that keep privacy true over time: leak tests on every change, golden runs after every change to
the assistant, and restores that are actually tried.

<!-- more -->

{% include project-nav.html %}

## Support model and ownership
{: #support-model-and-ownership }

| What | Owner |
|---|---|
| The hub (code, deployment, data) | Me |
| Each source app's export | Me, in each app's repo |
| The platform it runs on (cluster, identity, secrets, models, GitOps) | The homelab platform, also me, with its own runbooks |
| A family's own data, consent and forget | Each person, self-service in the app |
| A child's consent and settings | The adults of the child's workspace |

Self-service is the support model's backbone: forget, export, retention and masking settings are things a person
does in the app, not requests to the operator.

## Service-level objectives
{: #service-level-objectives }

No SLOs are agreed. The ones I'd propose once the hub is deployed, because they match what a person feels:

| SLI | Proposed objective |
|---|---|
| Sources synced within two intervals (12 hours) | 99% of sources, over 30 days |
| Questions answered without an error | 99%, over 30 days |
| Golden set, masking on, right after reveal | No drop of more than one question between runs |

> **TODO:** Agree the SLOs (or decide that a family hub on one homelab doesn't need formal ones), and the answer
> latency objective.
{: .prompt-warning }

## Incident response
{: #incident-response }

Availability incidents follow the homelab's usual path. **Privacy incidents** have their own: switch off the exposure
first (the screens' flag, or the API scaled to zero), read the audit table to find exactly which reveals and tool calls
happened, tell the affected people, fix, and add the leak test that would have caught it. The audit table records
who revealed which field of which record, never the value, so the investigation itself doesn't spread the data.

## Bug triage
{: #bug-triage }

Bugs are triaged by what they risk, in this order:

1. **Privacy** (wrong person sees a value, a value in a log): stop everything else.
2. **Wrong answers** (a number not supported by the records, a citation to the wrong record): next, with a new golden
   question if the set didn't catch it.
3. **Missing data** (a source stale or failing): next.
4. **Everything else** (screens, wording, speed).

Each lands as a task in the plan's right phase, with a dated comment.

## Patch and upgrade management
{: #patch-and-upgrade-management }

Once the image job runs, the hub's image is rebuilt from `main` and signed, and every update arrives as a pull request
that goes through the same CI, leak tests included. Postgres minor
upgrades are an image change; a major upgrade (17 to 18) is a dump and restore with a test first, which is another
reason the backup task matters.

## Dependency updates
{: #dependency-updates }

Python packages are locked and come through Nexus; `uv lock` only takes releases at least 14 days old, so an update is
never a same-day release. Every update runs the full CI including the leak tests and the contract validator. A change
to the local chat model is the dependency update that matters most, and it's treated as one: the golden set is run
on the new model before it becomes the default, as it was when `gemma-4-26b-a4b` was compared with
`qwen3.6-35b-a3b` (35 against 44 of 46).

## Security remediation
{: #security-remediation }

gitleaks blocks a secret in a pull request. An image scan will block on the image job. A dependency with a known
vulnerability is updated through a pull request like any other. For a secret that leaked anyway: rotate it in OpenBao
(the pods pick it up through External Secrets), and for the redaction key, rotating it invalidates every field token
and handle at once, which is harmless because they last 15 minutes and are tied to one session.

## Performance optimization
{: #performance-optimization }

Performance work has been driven by measurement: the graph's 2-hop walk went from p95 710 ms to 83 ms after a loose
index scan, and before that from timing out to working after the visibility rule became a set comparison. The next
candidates are known: `path_between` over three hops when two things are far apart, and `entity_timeline` for an
entity with tens of thousands of records. A summary table of links per pair is the next step if real data needs it.

## Backup verification
{: #backup-verification }

A backup that hasn't been restored isn't a backup. Task 058's *Done when* includes a restore test from last night's
dump, and the demo family makes the check meaningful: restore into a throwaway database, then recompute some of the
known answers in SQL as each member, the same way the seed test already does.

## Disaster recovery testing
{: #disaster-recovery-testing }

The disaster worth rehearsing is losing the homelab PC. Records can be collected again from the apps (they keep
their own data), so the recovery is: rebuild the cluster from code, restore personal-db from the Spark, let the
collector catch up from the restored cursors. Manual entries, lab reports and graph corrections exist only in the
backup.

> **TODO:** When is the first full DR rehearsal, and is it on the real cluster or a throwaway one?
{: .prompt-warning }

## Technical debt management
{: #technical-debt-management }

Debt is tracked per phase as "what is left" and in each doc's *Left* section, and paid down when a phase is touched
again. The current list is in
[Implementation](/posts/projects/personal-assistant/09-implementation/#technical-debt-tracking). The rule I follow:
debt that weakens privacy (free-text masking in answers, the corrections table's leak tests) is paid before new
features; debt that only costs speed waits for real data to prove it matters.

## Checklist
{: #checklist }

- [x] Forget, export, retention and masking settings are self-service
- [x] A model change is gated by the golden set
- [x] Privacy bugs have their own incident path
- [ ] SLOs agreed or explicitly declined
- [ ] Backups with a restore test that recomputes known answers
- [ ] A DR rehearsal

{% include project-nav.html %}
