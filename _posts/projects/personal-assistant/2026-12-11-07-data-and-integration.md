---
layout: post
title: "Personal Assistant: Data and Integration"
date: 2026-12-11 00:07:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, Data, Integration]
description: "Personal Assistant's data: one record contract for every app, a cursor-based collector with tombstones, privacy classes per field, forget, retention and backups."
project: personal-assistant
project_step: 7
image:
  path: /assets/img/projects/personal-assistant/07-data-and-integration.webp
  alt: "Personal Assistant: Data and Integration - Projects hero image"
---

Personal Assistant doesn't integrate with apps; the apps integrate with it. Each one exports its own records in one
contract (the key, the owner, the visibility, a privacy class per field, the people and companies it names), and the
hub has exactly one way in: a collector that pulls those exports by cursor. That inversion is only possible because
I own every source app, and it's what keeps the hub small.

<!-- more -->

{% include project-nav.html %}

## Data ownership and classification
{: #data-ownership-and-classification }

**Ownership** is per record: every record has a `workspace_id`, an `owner_user_id` and a `visibility`
(`private`, `workspace`, or named `members`). A child's records belong to the child and are visible to the
workspace's adults whatever their visibility says.

**Classification** is per field, declared by the app in the record's `privacy` map:

| Class | Examples | Shown as (default) |
|---|---|---|
| `identity` | Names, email, phone, address, employer | A placeholder or a stable pseudonym such as `Person KQTM` |
| `financial` | Amounts, account and card numbers, UPI handles | `₹•••` |
| `health` | Metrics, conditions, lab values | Hidden |
| `content` | Mail, chat, note text | Hidden |
| `public` | Categories, dates, app names, counts | Shown |
| (none) | A field the app forgot to classify | Hidden: unclassified means masked, never public |

A class on a field covers its nested fields; a longer path overrides it. A computed value takes the strictest class
of its inputs. The validator warns on an unclassified field and fails on it with `--strict`, which is how CI runs it.

**Documents** (bills, warranty cards, manuals, policy papers, claim papers, statements, vehicle papers, scans of
identity documents) are the one kind of data the hub keeps
as files, and they are split in two (ADRs 0021 and 0022):

| Part | Lives in | Guarded by |
|---|---|---|
| The bytes | One bucket in the hub's own Garage on the `ai` cluster, named by workspace id and document id, with the file's SHA-256 | The hub API, which holds the only key |
| The metadata (workspace, owner, visibility, the record it belongs to, kind, label, content type, size, SHA-256) | personal-db, next to the records | The records' row-level security |
| What the apps keep | A document id and its metadata in their own D1, never the bytes | The app, and the hub for the file itself |

Nothing on Cloudflare (R2, D1, KV) or in the browser's cache holds a document's bytes. A download starts from the
metadata row: if the caller can't read it, the API never asks Garage for the object.

## Data retention and deletion
{: #data-retention-and-deletion }

- **Retention** is each person's choice per app: keep 1, 3 or 7 years, or for ever (the default). The collector's
  `retention` command applies it through the same function as a forget.
- **Forget** (`POST /v1/forget`) removes a person's rows for an app or for everything in **one transaction**: the
  rows, an outbox delete per record for the graph and the vectors, a mark in `hub.forgotten_ranges`, and one audit
  event of counts. A whole-app forget also withdraws the consent to collect.
- **No role may delete a record.** Forgetting goes through the schema owner's functions, which check the caller
  with the same rules as the policies.
- **Documents are forgotten with their record**, across two stores: the metadata rows go in the forget's
  transaction, and the object's delete goes through the outbox as a delete sink, retried until the object is gone.
  For a short time an object can outlive its row, but nothing can read it then, because every read starts from the
  row.
- **Forgotten stays forgotten:** the collector skips anything a mark covers, so a later sync doesn't bring it back
  (it counts as `forgotten` in the run's result).
- **Removing a member** takes two calls and a ten-minute, single-use token, and forgets their rows first.
- Apps keep tombstones for at least 90 days; the job-hunter and taskboard exports prune theirs after 180.

## Database schema and migrations
{: #database-schema-and-migrations }

The schema is `hub`, built by numbered SQL migrations applied as the schema owner, each in one transaction, recorded
in `hub.schema_migrations`. Running `migrate` again applies nothing, and an applied migration is never edited.

| Tables | Holds |
|---|---|
| `users`, `workspaces`, `members`, `invites` | People and families; no email, phone or date of birth stored |
| `consents`, `redaction_settings`, `retention_settings` | Per-person choices; a child's set by an adult |
| `records` | The contract's record, raw, keyed by `(workspace_id, source, entity, id)` |
| `source_cursors`, `sync_requests`, `sync_outbox` | The collector's position, "sync now" requests, keys waiting for the sinks |
| `entities`, `entity_aliases`, `mentions`, `edges`, `entity_merges` | The knowledge graph (migration 0008) |
| `audit_events`, `forgotten_ranges`, `member_removals` | Append-only audit, forget marks, pending removals |

A trigger refuses the owner role for a child in any workspace, for every role including a superuser. Views per
domain give typed columns: a value of the wrong type reads as `NULL` rather than failing the query.

## Data validation and quality
{: #data-validation-and-quality }

The contract is the quality gate. JSON Schemas (draft 2020-12) for each entity with a `data` schema (`job`,
`job_application`, `task`, `meeting`, `calendar_event`, `transaction`, since 2026-12-10 `note`, `contact` and
`lesson`, and since 2026-12-16 the warranty and insurance trackers' `product`, `warranty`, `insurance_policy`,
`premium`, `claim` and `document`, then the other trackers' `subscription`, `subscription_price`,
`subscription_payment`, `investment_account`, `holding`, `valuation`, `investment_movement`, `vehicle`,
`vehicle_service`, `vehicle_log` and `personal_document`), with examples that must pass. The apply contract, which
carries an accepted suggestion to a tracker, allows only single values in its fields, with one exception since
2026-12-24: a `statement` carries its lines as a list. A device in the home
inventory is a `product` with more fields (IMEI and MAC addresses, room, who uses it, its state and wipe checklist),
not an entity of its own. A ref of kind `record` points at another app's record by its exact key (source, entity,
id), which is how a warranty names its purchase in expense-tracker, a subscription payment or a fill-up its
transaction, and a vehicle its motor policy. Sensitive ids such as policy, account, folio, registration and document
numbers, serial numbers, IMEI and MAC addresses, and holder and nominee names must be classed `identity` or the
record fails. An identity document's full number is optional, so it can stay on the homelab with only its last four
characters in the app. An entity without a schema passes with a warning
([lesson L003](/posts/projects/personal-assistant/lessons-learned/#lesson-l003) is about what that did to the tests).

Each app's export ships **recorded pages** in its own tests, and the hub syncs those same pages through the collector
in its tests, so a change on either side that breaks the contract fails CI on that side.

The demo family is the other half of quality: generated deterministically (the same arguments always write the same
bytes, checked by SHA-256), with known answers for 67 questions and the list of every value that must stay masked.

## Import and export requirements
{: #import-and-export-requirements }

**Import** is the collector, one run per source (one member's connection to one app):

{% include flow-anim.html id="projects/personal-assistant/collector-sync" %}

A run reports `ok`, `partial` (stopped at its page limit), `skipped` (`no-consent`, `busy`) or `failed` with a reason
code (`no-token`, `no-header`, `http-error`, `contract-errors`, `mismatch`, `cursor-stuck`, …).

**Export** is the person's own data, unmasked, as JSON Lines (`/v1/export`), after the same passkey step-up as a
reveal, audited, at most once an hour.

## External systems and third-party integrations
{: #external-systems-and-third-party-integrations }

| App | Export | Entities | Reached through | Off until |
|---|---|---|---|---|
| expense-tracker | `/api/hub/export` | `transaction` | A Cloudflare Access service token, then the app's own bearer token | Its secrets and an Access policy for the export path |
| taskboard | `/api/hub/export` | `task`, `meeting`, `note` | Its tailnet name; the app's bearer token | Its secrets in OpenBao |
| job-hunter | `/hub/export` | `job` (only with an application), `job_application`, `contact` | Its tailnet name; the app's bearer token | Its secrets and its deletions migration on its database |
| The learning app | `/api/hub/export` | `lesson` (a child's) | Access service token, then the app's bearer token | Its secrets and an Access policy |
| Calendars | Published calendar links read as `calendar_event` records | `calendar_event` | Planned: a source the collector can pull | The owner's decisions (task 016) |

Every export answers 404 until its settings exist, so merging one changed nothing in production. For an app behind
Cloudflare Access the owner chose two checks (2026-12-10): Access lets the collector through with a service token,
and the app then checks its own bearer token. Neither replaces the other.

The hub also **writes** to one app. An accepted bank or card statement goes to expense-tracker's hub apply route as
a single operation, keyed by its suggestion id so a retry writes once (ADR 0033). The route is behind its own
Cloudflare Access application, which admits only the hub's service token, and then the app's bearer token. Like the
exports, it answers 404 until every setting it needs is in place. The other trackers are modules of My Hub and are
written through My Hub's own apply routes.

Later: Gmail per user (the hub is the only Gmail reader and passes bank alerts to expense-tracker, ADR 0010) and
WhatsApp through an unofficial bridge each user accepts the risk of.

## Event and messaging contracts
{: #event-and-messaging-contracts }

There's no message broker. The "events" are rows:

- **The outbox** (`hub.sync_outbox`): after a commit, the graph sink and the embedding sink get the keys of changed
  and deleted records, and the document sink the documents to delete from Garage. A sink that fails keeps its keys; the next run hands them over first. A row holds a key and
  `upsert` or `delete`, never a value.
- **Sync requests** (`hub.sync_requests`): a person's "sync now", one waiting request per source, finished by the
  collector with its outcome and reason.
- **The answer stream**: server-sent events from `/v1/ask`, typed (`started`, `tool_call_started`,
  `tool_call_finished`, `answer_delta`, `final`).

Postgres rows were the right choice at this size: they're transactional with the data they describe, and they
survive a restart of either process.

## Backup and restore strategy
{: #backup-and-restore-strategy }

Planned in task 058 and not running yet: a nightly `pg_dump` of personal-db copied to the DGX Spark, 14 copies, a
folder readable only by the backup user, a restore test, and personal-db excluded from the Velero backups that go to
Azure (ADR 0008). Until task 058 there is **no backup of personal-db at all**, which is acceptable only because it
holds no real data yet: it runs since 2026-12-12 with no source
connected.

Documents are worse off, because they can't be collected again. Uploads don't wait for backups (my decision on
2026-12-16): until the nightly backup covers the Garage bucket as well as personal-db, the apps show "Documents are
not backed up yet" on their upload screens. The bucket is not in the platform's Velero backups either, which go to
the platform's own store with the platform's keys (ADR 0011). What does wait is storage: Garage runs on a volume
inside the `ai` node until its data moves to a host folder at the next planned recreation of the cluster, and no
upload opens before that, because a recreation would empty the volume.

> **TODO:** Is the restore test a monthly manual check, or an automated job that restores into a throwaway
> database and recomputes some of the demo answers?
{: .prompt-warning }

## Data migration and reconciliation
{: #data-migration-and-reconciliation }

There's no legacy data to migrate: each app's history arrives through its export, from the beginning of its cursor.
Reconciliation is built into the collector instead:

- An older version never replaces a newer one; the same or an older `updated_at` is `unchanged`.
- A tombstone for a record the hub never had is ignored and not stored.
- Running a sync twice writes nothing, not even `ingested_at`.
- The demo family has a snapshot from a week earlier, so tests can sync twice and check the updates, deletions and
  new records between them, and recompute eleven answers in SQL as each member.

A statement brings its own reconciliation. Before it's offered, the hub checks that a bank account's opening balance
plus credits minus debits equals its closing balance (for a card: previous balance plus debits minus credits equals
the total due), and that the lines add up to any printed totals. When it's applied, expense-tracker matches each
line by its bank reference against the transactions it already has from bank alert mails, counts those as already
there instead of adding them twice, and flags near-duplicates for a person to look at. My Hub shows the three
counts: added, already there, flagged.

Two duplicate cases are handled differently on purpose. Uploading the same document twice is matched by its sha256
within the workspace, so the second upload finds the first document instead of being read again (Read again on the
earlier suggestion is how to have it re-read). The same card charge, though, can arrive as two HDFC mails, a card
spend alert and an e-mandate confirmation, with no bank reference in either, so there's no key to join them on:
Expenses keeps both and flags the second as a near duplicate for a person to decide
([L051](/posts/projects/personal-assistant/lessons-learned/#lesson-l051)).

The one migration in sight is expense-tracker's own: tenant columns on every user-owned table before it serves more
than one family (task 057, done 2026-12-10).

## Checklist
{: #checklist }

- [x] Every app's export is validated by one contract, with recorded pages on both sides
- [x] Every field has a privacy class, and unclassified means masked
- [x] Forget is one transaction and later syncs respect it
- [x] A repeat sync writes nothing
- [ ] Each app's export switched on with its secrets and collector entry
- [ ] Calendars through a source the collector can pull
- [ ] Nightly backups to the Spark with a tested restore
- [x] Documents' bytes in the hub's own Garage, their metadata under row-level security
- [ ] Documents backed up, and Garage's data on a host folder before the first upload
- [ ] Embeddings into the `personal` space from the outbox

{% include project-nav.html %}
