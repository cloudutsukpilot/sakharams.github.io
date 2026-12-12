---
layout: post
title: "Personal Assistant: Deployment and Go-Live"
date: 2026-12-11 00:13:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, Deployment, Go-Live]
description: "Personal Assistant's go-live: a first-deploy runbook prepared and not applied, two owner decisions, demo data first, and checks that prove nothing bypasses row-level security."
project: personal-assistant
project_step: 13
image:
  path: /assets/img/projects/personal-assistant/13-deployment-and-go-live.webp
  alt: "Personal Assistant: Deployment and Go-Live - Projects hero image"
---

Personal Assistant hasn't gone live, and its go-live is written down more carefully than most things that have: a
runbook from merged pull requests to a working sign-in, the owner's decisions it needs, the checks after each step
and the way back. It's prepared, not applied (2026-12-09), and blocked on one dependency: the platform-as-code
tooling that gives project repos their Argo CD applications.

<!-- more -->

{% include project-nav.html %}

## Production readiness review
{: #production-readiness-review }

The questions I'd ask before real data goes in, and where each stands on 2026-12-11:

| Question | Answer today |
|---|---|
| Can one family see another's data? | No, tested as every member of two families on every tool and route |
| Can a masked value escape? | No sensitive demo value found by the leak tests over tools, the assistant and the API |
| Is there a backup? | **No.** Task 058 (nightly dumps to the Spark) isn't built; load only the demo family until it is |
| Is it encrypted at rest? | **No.** Decided before any outside family (task 059) |
| Is it monitored? | **No.** Metrics and alerts are task 014 |
| Is the identity provider configured? | The realm script is written, not run |
| Is the public path in place? | Yes, since 2026-12-12 (task 027): the hub's public name admits only flashy's service token, and flashy's hub screens are on in production behind Cloudflare Access |

So the first deployment is a **demo-only** go-live: it proves the platform pieces work together, with data that can
be thrown away.

## Go-live checklist
{: #go-live-checklist }

- [ ] Platform-as-code tasks 088 and 089 done (the first application for the deployment repo)
- [ ] D2 done: personal-db's host folder (and the `personal` Qdrant's) mounted, in one planned recreation of `ai`
- [ ] The hub's secrets generated in OpenBao
- [ ] The Google OAuth client created; the Keycloak realm created as a trial, then for real
- [ ] The image job allowed to write to the deployment repo; the first image built and signed
- [ ] Argo CD shows both apps Synced and Healthy; Kyverno admitted every pod without exceptions
- [ ] The five database roles checked: none is superuser, none bypasses row-level security
- [ ] The demo family loaded and a few golden questions asked through the deployed API
- [ ] Before real data: backups to the Spark with a restore test

## Deployment runbook
{: #deployment-runbook }

The runbook's ten steps, in order. The owner runs the ones that need a secret, a console or `sudo`:

| Step | Who | What |
|---|---|---|
| 1 | Owner | Merge the pull requests that change nothing running |
| 2 | Owner, homelab PC | Generate the hub's secrets |
| 3 | Owner, Google console | The Google OAuth client |
| 4 | Owner, homelab PC | The realm, first as a trial |
| 5 | Owner, GitHub | Let the image job write to the deployment repo |
| 6 | Owner | Build the first image |
| 7 | | **Stop until D1 and D2 are decided** |
| 8 | Owner, homelab PC, `sudo` | personal-db's folder and the `ai` cluster |
| 9 | | Argo CD reads the deployment repo |
| 10 | Owner or a session, read-only | Check the deployment |

D1 (how Argo CD gets its first application) was decided on 2026-12-09: **wait for the platform's tooling, no
hand-wired application**. D2 (where the database's data lives) was decided the same day: **its own host folder,
with one planned recreation of `ai`**.

## Data migration plan
{: #data-migration-plan }

There's no data to migrate; data arrives through the collector. The order is the safety plan:

1. The demo family only, through `make seed-demo` against the deployed database.
2. The owner's own sources, one at a time, each after its export's secrets, the owner's consent and the collector
   entry exist, and only once backups run.
3. The family, after the family view is checked live.
4. Other families, after encryption at rest, the capacity check and the data policy.

## Smoke tests
{: #smoke-tests }

The runbook's checks, in plain terms:

```bash
# personal-db: five roles; superuser, bypass-RLS and create-role are false on every line;
# the three login roles can log in, the two group roles cannot
kubectl --context k3d-ai -n personal-hub rollout status deploy/personal-db
# the hub: every ExternalSecret synced, the migration Job complete, the API 1/1
kubectl --context k3d-ai -n personal-hub get externalsecret,job,cronjob,deploy,pod,networkpolicy
# readiness says the database answers; /v1/me without a token is 401
curl -s "https://<hub-api-host>/readyz"
curl -s -o /dev/null -w '%{http_code}\n' "https://<hub-api-host>/v1/me"
```

An ExternalSecret that isn't synced holds the whole first wave (the migration and the API never start), which is the
sign of a missing value in OpenBao.

## Monitoring and alert validation
{: #monitoring-and-alert-validation }

Nothing to validate yet: task 014 (sync, ingest and assistant metrics with alerts) isn't started. When it is, each
alert gets fired once on purpose before go-live with real data: a source whose last sync is too old (stop the
CronJob), a failing sync (revoke a source's token), and the assistant's error rate.

> **TODO:** Which alert routes to whom: the homelab's existing alert channel, or a separate one for personal data?
> Alerts must carry no personal value either way.
{: .prompt-warning }

## Support team readiness
{: #support-team-readiness }

The support team is me. Readiness means the runbooks exist (first deploy now; operations runbooks with task 014),
the plan says what's left, and the family knows who to ask. See
[Support and Maintenance](/posts/projects/personal-assistant/16-support-and-maintenance/#support-model-and-ownership).

## User and stakeholder communications
{: #user-and-stakeholder-communications }

Before anyone in the family signs in, they get the data-handling policy in plain words (task 003): what's
collected and why, who in the workspace sees what (adults see a child's records), how masking and reveal work, how
to forget or export, and that backups and the disk aren't encrypted yet. Each adult consents for themselves; an
adult consents for the child.

> **TODO:** How is the policy given to the family: a page in the app before the first sign-in, or a page on the
> sign-in host? Google's verification would also need a public privacy policy page if Calendar or Gmail access is
> published.
{: .prompt-warning }

## Cutover and rollback plan
{: #cutover-and-rollback-plan }

There's no cutover: nothing is being replaced. flashy keeps working as it is, and the hub's screens appear only when
a build sets the flag, so the rollback for the front end is a build without it (proven byte for byte). For the back
end, the rollback is deleting the application and the namespace; the one irreversible-feeling step, the `ai`
cluster's recreation, is done after a Velero backup and its other workloads come back from Argo CD with their data
on the host.

## Launch decision and sign-off
{: #launch-decision-and-sign-off }

The owner signs off three separate launches, each with its own condition:

| Launch | Condition |
|---|---|
| Demo-only deployment | Argo CD Synced and Healthy, the role check and smoke tests pass |
| The owner's own data | Backups to the Spark with a restore test; the realm with passkey step-up |
| Other families | Encryption at rest decided (059), capacity measured (056), the policy published (003) |

## Checklist
{: #checklist }

- [x] The first-deploy runbook is written, with checks and a way back
- [x] D1 and D2 are decided
- [ ] The tooling dependency is done and the demo-only deployment is live
- [ ] Backups exist before the owner's data
- [ ] Alerts exist and were fired once on purpose
- [ ] The policy is given to the family before they sign in

{% include project-nav.html %}
