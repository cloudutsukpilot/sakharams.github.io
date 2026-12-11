---
layout: post
title: "Personal Assistant: Governance and Compliance"
date: 2026-12-11 00:17:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, Governance, Compliance]
description: "Governing a family data hub: dated owner decisions, ADRs, consent as data, DPDP's rules applied in the schema, and evidence that comes from tests."
project: personal-assistant
project_step: 17
image:
  path: /assets/img/projects/personal-assistant/17-governance-and-compliance.webp
  alt: "Personal Assistant: Governance and Compliance - Projects hero image"
---

Governance on a personal project sounds like overkill until you remember who the data belongs to. Personal Assistant
holds other people's data (a partner's, a child's, eventually other families'), so decisions about it are written
down with a date, consent is a row in the database rather than a checkbox in a form, and the evidence that the rules
hold is a test run, not a promise.

<!-- more -->

{% include project-nav.html %}

## Project governance
{: #project-governance }

One owner, one plan. The plan is the epic in the project's repo, with a Progress table rendered from the phases, a
*Waiting on the owner* section, and a comment on each task for every request and decision. Two plan reviews on
2026-12-09 set the shape (multi-tenant from the start, flashy as the front end, backups on the homelab, the first
slice); later calls are recorded as they're made.

## Decision-making and approval authorities
{: #decision-making-and-approval-authorities }

| Decision | Who | Recorded as |
|---|---|---|
| Architecture and anything that changes privacy | Owner | An ADR (twelve so far) |
| Scope and order of work | Owner | The plan, with a dated comment |
| How the assistant is scored | Owner | The assistant doc and the plan (for example 2026-12-11: the strict citation rule stays; held-out results as counts only) |
| What a family shares | Each adult | Visibility on records, consents |
| A child's consent and settings | The workspace's adults | `consents` and settings rows with `given_by` / `updated_by` |
| Inviting an outside family | Owner, after tasks 003, 056 and 059 | — |

## Audit requirements
{: #audit-requirements }

Every action that touches personal data leaves an audit event: tool calls, questions, syncs, reveals, forgets,
membership changes, consents. The table is append-only for every role. Events hold who, what, which target and a
scope, never a value. A workspace's owner reads the workspace-scoped events (membership, invites, consent), and
nobody but the actor reads the rest, so the audit trail itself doesn't become a way for one member to watch another.

## Access reviews
{: #access-reviews }

Access is mostly structural, which makes reviews short:

- Database roles: five, none superuser, none bypassing row-level security (checked by the deployment's smoke test).
- Members and roles per workspace: listed by the API to the owner.
- OpenBao paths: each process has its own Secret.
- Keycloak: invite-only, the owner lets each person into the realm.

> **TODO:** How often are workspace members, Keycloak users and OpenBao access reviewed once families are invited:
> quarterly, or when someone leaves a family?
{: .prompt-warning }

## License management
{: #license-management }

The hub is the owner's own code in a private repo. Its dependencies are open-source Python packages (FastAPI, the
`mcp` package, psycopg, python-dateutil and others) and Postgres; the models are open-weight models served locally.

> **TODO:** Have the local models' licences been checked for this use (a family assistant, possibly for other
> families)? Record the model, its licence and any use restriction in an ADR or the data policy.
{: .prompt-warning }

## Compliance reporting
{: #compliance-reporting }

The applicable law is **India's DPDP Act 2023**. What's built against it, and what isn't:

| DPDP obligation | Status |
|---|---|
| Consent per purpose, withdrawable | Built: `consents` per user, purpose and source; collection checks it every run |
| Verifiable parental consent for a child | Built in the model: an adult gives the child's consent, a child can't |
| Deletion on request | Built: forget, retention, member removal; deletes propagate to the graph and vectors |
| Breach notification | Not designed (task 003's policy) |
| A notice of what's collected and why | Task 003's policy, in progress |

## Data governance
{: #data-governance }

- **One contract** decides what a record is, and every field carries a privacy class declared by the app that owns it.
- **Isolation from the platform** (ADR 0011): personal data has its own Keycloak realm, its own Qdrant and its own
  databases; the platform's agents can read the shared systems graph (planned) but never personal data. Personal
  edges may point at systems; nothing points back.
- **Local models only**, and only the invented demo family's data has ever been sent to a model.
- **Work data** is always private to its person and never in the family view or insights.

## Vendor and third-party management
{: #vendor-and-third-party-management }

| Third party | What it sees | Note |
|---|---|---|
| Cloudflare | Two apps' data at rest (D1), answers in transit through the tunnel | ADR 0009 |
| Google | Sign-in; later Calendar and Gmail tokens | Verification and a yearly assessment past 100 Gmail users |
| WhatsApp (unofficial bridge) | Planned: chats | A number can be banned; each user accepts the risk |
| Microsoft Azure | Nothing personal: personal-db is excluded from the platform's Velero backups | ADR 0008 |

## Policy enforcement
{: #policy-enforcement }

Policies are enforced by machines wherever possible: row-level security in Postgres for who sees what; Kyverno on the
cluster for digest-pinned images, restricted security contexts and resource limits; the strict validator for
unclassified fields; gitleaks for secrets; the model allowlist checked before and after every call; and the leak
tests in CI for masking. The policies that can't be automated (the data policy, consent wording) are task 003.

## Evidence collection
{: #evidence-collection }

The evidence for each rule is a test that runs in CI or a dated run recorded in the docs:

| Rule | Evidence |
|---|---|
| Families can't see each other | Database tests as every member of two families, every tool and route |
| Masked values don't escape | Three leak tests, every pull request |
| Answers are grounded | Golden runs, dated, with model and mode ([Metrics](/posts/projects/personal-assistant/10-quality-assurance/#metrics)) |
| No role bypasses row-level security | The deployment's role check |
| Decisions were made by the owner | Dated comments in the plan, ADRs |

## Checklist
{: #checklist }

- [x] Every privacy-relevant decision is an ADR or a dated owner comment
- [x] Consent, parental consent and deletion are built into the schema
- [x] Every rule has evidence from a test or a dated run
- [ ] The data-handling policy with breach notification (task 003)
- [ ] Model licences recorded
- [ ] An access review rhythm

{% include project-nav.html %}
