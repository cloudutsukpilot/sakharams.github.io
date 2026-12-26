---
layout: post
title: "Personal Assistant: Implementation"
date: 2026-12-11 00:09:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, Implementation, Development]
description: "How Personal Assistant was built in its first three days: the order of the pieces, what each one does in code, and the debt it left."
project: personal-assistant
project_step: 9
image:
  path: /assets/img/projects/personal-assistant/09-implementation.webp
  alt: "Personal Assistant: Implementation - Projects hero image"
---

Personal Assistant went from a reviewed plan on 2026-12-09 to a contract, a store with row-level security, a
collector, a knowledge graph, an assistant with eighteen tools, a hub API and the first screens by 2026-12-11. That
speed was only safe because the order was right: the parts that decide who sees what were built and tested first,
and everything after them inherits those guarantees instead of reimplementing them.

<!-- more -->

{% include project-nav.html %}

## Sprint or iteration planning
{: #sprint-or-iteration-planning }

There are no sprints; the plan's first slice is the iteration, built as a thin line end to end and then widened.
The order the pieces actually landed in:

| Day | Landed |
|---|---|
| 2026-12-09 | Plan and two reviews; the record contract v1 and project scaffold; CI; personal-db with row-level security; the demo family; the collector; the MCP server's first nine tools; the assistant's tool loop; server-side masking and reveal; the hub API; the first-deploy runbook; flashy's sign-in, Ask and the eye behind the flag |
| 2026-12-10 | Masked answers that read well; forget, export and retention; the collector's extra headers; "order without amounts"; the knowledge graph (schema, builder, four tools); expense-tracker's tenant columns and export; multi-hop answers |
| 2026-12-11 | Timeline, family and entity API and screens (flag off); every remaining app export; the published-calendar reader; the RAG explorer folded into the RAG Platform plan |
| 2026-12-13 | Links read from text by the local model (each cites its note), automatic entity resolution with a split that stays split, and the evals for both; "Wrong link" and "Split" on the entity page |

## Feature development
{: #feature-development }

The features, each in a sentence and with what makes it interesting:

- **Contract and validator:** typed loaders and `effective_privacy`, which turns a record's privacy map into the
  class of every field, nested paths included.
- **Collector:** consent, cursor, fetch, check, ownership, write, sinks; idempotent by design, with extra request
  headers for apps behind Access.
- **Knowledge graph:** resolution by exact keys only (member id, email, phone, domain, account number, URL); people
  and accounts are never matched by name. A merge is a row counted from the records that assert it, and what is "one
  thing" is decided per reader (ADR 0012), so one member's private fact can't merge two things for another.
- **Links from text:** a nightly stage asks the local chat model for the people, places and organisations a note names
  and how they link, as JSON. Every link must quote the note, both ends must be named in it, and a family tie between
  two members is dropped (the workspace already knows those). Each kept link cites its note and disappears with it.
  On 16 invented notes kept apart from tuning: precision 0.94, recall 0.82.
- **Entity resolution:** two entries of one member's data are joined when their names match by words, or when their
  name embeddings are close and the local model, shown both entries' context, says they are the same. Two members'
  private entries are never joined. A member can split a wrong join, and it stays split on every later run. In a probe
  with the real model, 5 of 5 true pairs were joined and 0 wrong.
- **Assistant:** at most six model calls, citations built by the server from the tool results, a grounding check on
  every number, date and time.
- **Redaction:** masks, pseudonyms, field tokens, reveal, per-user settings, and placeholders that work as filters.
- **Hub API:** the identity from the token, the database deciding, everything masked, one error shape.
- **Bank alerts:** the payee is read from every shape HDFC words its alerts in (a VPA with or without a bracketed
  name, "towards" on card spends, the short "Sent Rs … To NAME On" form, e-mandates), never a VPA, a masked number or
  an account, after stripping zero-width characters and soft hyphens. expense-tracker reads the payee from the stored
  alert text too when none is sent, and a counts-only backfill filled the older rows
  ([L049](/posts/projects/personal-assistant/lessons-learned/#lesson-l049)).
- **Statements:** each line is held to the statement contract while it's read, so one bad line can't fail the whole
  statement: an OCR digit run of 13 or more digits is not an amount, an impossible model line is dropped, and a line
  that still fails is counted unread and the statement marked not reconciled ([L048](/posts/projects/personal-assistant/lessons-learned/#lesson-l048)).
- **Savings in expense-tracker:** every expense has a nature, Must (mandatory), Need or Want (avoidable), taken from
  the transaction itself, else its category, else the category's group. The Savings screen splits a period's spend
  that way and shows "could have saved" as the Want total, by category, merchant and month, and the Dashboard has an
  "Avoidable this month" tile. A transaction's own nature can override its category's (2026-12-26).

## API and UI implementation
{: #api-and-ui-implementation }

The API is a thin FastAPI layer: a pure ASGI layer verifies the token in front of every route but the health checks;
each route opens `user_session(<sub>)`, calls the same function the MCP tool uses, and passes the result through
`mask_result` with the caller's own settings. The token's session id goes into every field token, so a token copied
to another session is invalid.

```python
# The end of the timeline route (abridged): the caller comes from the verified token (Depends(current)),
# the query is the tool's own, and the read runs as the caller and leaves masked.
arguments = {"start": start, "end": end, "entities": names, "limit": limit}
narrowed = {"sources": apps, "owner": owner, "workspace_id": workspace_id, "shared": shared, "cursor": cursor}
work = queries.timeline_page(tz, **arguments, **narrowed)
with hub.db.session(caller.user_id, read_only=True) as session:
    return hub.masker.read(session, caller, work, tool="timeline", arguments=arguments)
```

The UI is flashy's: the Ask view reads the event stream and draws text as plain text; the timeline pages on the
hub's cursor; the entity page draws a 1–2 link neighbourhood in SVG with no library. More in
[User Experience and Design](/posts/projects/personal-assistant/04-user-experience-and-design/#information-architecture).

My Hub, the app where each person manages their hub, is React with Tailwind CSS v4 and shadcn/ui since its redesign
(2026-12-26), in six pull requests: the shell and tokens, a page kit, three groups of pages, then the old stylesheet
removed and Tailwind's preflight turned on. Two details took real time:

- **CSP and Radix.** My Hub's policy is `style-src 'self'`, which refuses the `<style>` element Radix injects for its
  dialog's scroll lock, so the lock is a rule in the app's own stylesheet on the attribute Radix sets on the body
  ([L052](/posts/projects/personal-assistant/lessons-learned/#lesson-l052)).
- **Token renewals.** Keycloak rotates refresh tokens, so when several requests renewed at once only the first won,
  and the sign-in layer deleted the session on a loser's refusal. A refused renewal now waits for the winner's tokens
  and keeps a session whose access token still works ([L047](/posts/projects/personal-assistant/lessons-learned/#lesson-l047)).

## Database and infrastructure implementation
{: #database-and-infrastructure-implementation }

The database carries the design: forced row-level security on every table, `hub.can_read` for records,
`hub.read_scope()` for the graph (a set evaluated once per statement, which is what made 2-hop walks fast), and
`SECURITY DEFINER` functions as the only way to forget. The schema owner itself reads no record: its policies on the
data tables hold only while a transaction-local flag is on, which the forget functions switch on and off around
their own statements.

Infrastructure is written but not applied: two kustomize apps in the deployment repo for the `ai` cluster
(personal-db and the hub), default-deny network policies, one ExternalSecret per process, and host scripts that
write the database and redaction secrets to OpenBao and create the Keycloak realm.

## Integration development
{: #integration-development }

Each source app got its export in its own pull request, all following the same pattern: order by
`(updated_at, entity, id)`, an opaque base64url cursor, rows changed in the last 2 seconds left for the next call (so
a slow write doesn't fall behind the cursor), a table of deletions filled by triggers, and recorded sample pages that
pass the hub's validator with `--strict`.

Two of those small integrations cost real time: the learning app's deploy split its SQL on every semicolon and would
have broken its new triggers ([L004](/posts/projects/personal-assistant/lessons-learned/#lesson-l004)), and
job-hunter's deletions migration picked the same timestamp as another branch's
([L005](/posts/projects/personal-assistant/lessons-learned/#lesson-l005)).

## Technical debt tracking
{: #technical-debt-tracking }

Debt is tracked as "what is left" on each phase and in the docs' *Left* sections, not in a separate list:

| Debt | Where it's tracked |
|---|---|
| Conversation history (the loop is single-turn) | Assistant, task 024 |
| The rate limit and queue are in process, not shared between replicas | Task 024, with the deployment |
| A judge for text answers; the golden set on a schedule; scores as metrics | Task 025 |
| Personal details inside free text in answers aren't masked yet | Task 032 |
| The paged timeline test is flaky on ties | [L006](/posts/projects/personal-assistant/lessons-learned/#lesson-l006) |
| The plan helper breaks values with `:` or `#` | [L007](/posts/projects/personal-assistant/lessons-learned/#lesson-l007) |
| Per-user time zones | User settings |
| My Hub's app icon is still the old blue one after the redesign | My Hub's redesign notes |

## Code reviews
{: #code-reviews }

Every change goes through a pull request and CI before it merges. On a one-person project the review that matters
most is the one the tests do, so the tests are written to catch the mistakes a reviewer would: isolation between two
families for every tool and route, leak checks that search every body and event, and evaluations that compare exact
numbers and cited records rather than "looks right".

Decisions that change scope or privacy are asked of the owner and recorded with a date before they're built (the
strict citation rule, counts-only held-out results, waiting for the deployment tooling, two checks for apps behind
Access).

## Developer documentation
{: #developer-documentation }

The repo's docs are written for the next person to change the code:

| Doc | Covers |
|---|---|
| Architecture | The design, section by section, with "as built" notes |
| Record contract guide | What every source app must export, for app developers |
| MCP tools | Every tool, its arguments, limits, result shape and privacy annotation |
| The assistant | The loop, the prompt's rules and why each exists, the golden run and every score |
| Redaction | The mask object, field tokens, reveal, what the model sees |
| Knowledge graph | Tables, resolution, rules, who sees what, the benchmark |
| The hub API | Routes, errors, the event stream, the step-up handshake |
| Forget and export | Every path a deletion takes |
| First-deploy runbook | The ordered steps from merged pull requests to a working sign-in |

## Checklist
{: #checklist }

- [x] Isolation and masking were built before any screen
- [x] Every export follows one pattern with recorded pages
- [x] Debt is listed per phase with where it's tracked
- [ ] Conversation history and a shared rate limit
- [ ] Free-text masking in answers
- [ ] The flaky timeline test fixed with a total order

{% include project-nav.html %}
