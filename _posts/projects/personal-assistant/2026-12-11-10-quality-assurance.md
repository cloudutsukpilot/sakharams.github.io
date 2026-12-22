---
layout: post
title: "Personal Assistant: Quality Assurance"
date: 2026-12-11 00:10:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, QA, Testing]
description: "How Personal Assistant is tested: a real Postgres in every privacy test, leak checks, an invented family with known answers, and dated before and after golden-run scores."
project: personal-assistant
project_step: 10
image:
  path: /assets/img/projects/personal-assistant/10-quality-assurance.webp
  alt: "Personal Assistant: Quality Assurance - Projects hero image"
---

Two kinds of wrong matter in Personal Assistant: showing someone data that isn't theirs, and answering confidently
with the wrong number. The first is tested against a real Postgres with two invented families; the second with a
golden question set scored so strictly that one extra citation fails an answer. The scores, before and after every
round of work, are in the [Metrics](#metrics) section at the end of this post.

<!-- more -->

{% include project-nav.html %}

## Unit testing
{: #unit-testing }

`make test` runs everything that needs no database: the contract and its validator, the collector against a fake
export app, the assistant with a **scripted model** (the allowlist on request and answer, the round limit, time
budgets, refused arguments fed back, citations, the grounding check, injected instructions, the redaction hook,
rate limits, and no personal value in logs), masked answers, the golden scorer on made-up answers, and graph walks
without a database. One unit test checks that the prompt and the tool descriptions repeat no held-out question (no
run of four of its words, none of its names), so the held-out set can't leak into tuning by accident.

```bash
make test                                       # unit tests; database tests skipped with the reason
uv run pytest tests/test_assistant_unit.py -q   # the assistant with a scripted model
```

## Integration testing
{: #integration-testing }

`make test-db` runs the tests that need Postgres 17, started from pinned binaries when no server is given. They
load the demo family through the real collector and check, as every member of two families:

- every MCP tool returns only what that member may read;
- every API route, the invite flow, reveal and "sync now";
- the assistant on fourteen known questions with a scripted model choosing the tools (exact numbers, exact
  citations), and fourteen more through the newer tools and filters;
- graph walks: citations, counts whatever `limit` shows, a hidden company in the middle of a walk;
- placeholders as filters: exactly the rows that share the pseudonym, never "contains".

## Contract testing
{: #contract-testing }

The record contract is tested from both sides. On the hub's side, every schema and example is validated in strict
mode in CI. On each app's side, the export's tests record sample pages and check them against a vendored copy of the
contract's schemas. Then the hub syncs those same recorded pages through the collector in its own tests. A change
on either side that breaks the other fails a build.

## End-to-end testing
{: #end-to-end-testing }

The leak check runs end to end over a seeded demo workspace (task 034): the family is loaded with the same commands
a deployment uses, the hub API and the MCP server start as real processes configured only from their environment,
and small local stand-ins play the sign-in keys, the model gateway (a model that repeats everything it's shown) and
the notes search. Every route, every assistant event, every tool answer and every log line is searched for the
family's real values, as each member, in about a minute of CI. Four planted leaks prove it can fail. There's no
test over the real screens yet: a Playwright walk of them over the same workspace would add what the browser
shows and caches. The real-model golden run covers the model end of the path.

## Regression testing
{: #regression-testing }

- **The demo family is byte-stable.** The same arguments always write the same bytes, checked against a SHA-256
  per file; a deliberate change refreshes the checksums in the same pull request.
- **The golden questions are the assistant's regression suite.** A run reports ids, outcomes, counts and seconds per
  question, never text, and can fail below a minimum number of passes.
- **Every lesson that was a bug gets a test** (the trigger splitter runs the schema twice on SQLite; the note
  fixtures now expect no warning).

## Performance and load testing
{: #performance-and-load-testing }

The graph benchmark (not in CI) fills Postgres with 250,000 records, 50,000 entities and about 1,000,000 links with a
strong skew, then calls the tools 200 times each as an ordinary adult under row-level security. Measured on
2026-12-10 on the DGX Spark, in milliseconds:

| Call | p50 | p95 |
|---|---|---|
| `neighbors`, 1 hop | 5.9 | 29.0 |
| `neighbors`, 2 hops | 37.7 | 83.0 |
| `neighbors`, 3 hops | 42.2 | 92.0 |
| `path_between`, up to 3 hops | 267.5 | 395.4 |
| `entity_profile` by name | 2.0 | 5.4 |
| `entity_timeline`, 50 records | 6.2 | 39.2 |

> **TODO:** No load test of the assistant yet: how many people asking at once can one GPU host serve? Tasks 056 and
> 046 measure it; the invite cap depends on the answer.
{: .prompt-warning }

## Security testing
{: #security-testing }

Leak tests are the security suite, and they run in CI on every pull request: every tool as every member, seventeen
questions through the assistant with a model that repeats everything it sees, and every API route, each searched
for every value on the demo family's sensitive list, then every token revealed and compared with the real value.
Isolation tests cover a member of another family, a viewer, a child, a forged user id from the model, and a record
that carries an instruction. Details in
[Security and Privacy](/posts/projects/personal-assistant/06-security-and-privacy/#security-testing-and-incident-response).

## Accessibility testing
{: #accessibility-testing }

Not done yet. The screens are behind a flag and haven't been through a screen reader or an automated check. I'd
add an axe pass to the same Playwright run as the leak check, on the demo workspace, so every screen is checked for
both in one go.

## Compatibility testing
{: #compatibility-testing }

The front end runs in flashy, an installed web app on a phone, and the flag-off build is checked byte for byte
against the build without the hub. The back end runs on Python 3.12 and Postgres 17 only, the versions the cluster
will run.

> **TODO:** Which phones and browsers must the hub's screens support (the owner's and the family's)? None has been
> tested against the real hub yet.
{: .prompt-warning }

## User acceptance testing
{: #user-acceptance-testing }

User acceptance is the plan's *Done when* lines that only a person can tick: "an answer streams with citations on
the phone", "the family view shows shared data only", "a revealed value masks again after 30 s". They wait for the
deployment. The first round will be the owner on the demo workspace, then on their own data, then the family.

## Test data and test environment management
{: #test-data-and-test-environment-management }

**Only the demo family is ever used in tests, evaluations, transcripts and screenshots.** It's one workspace, three
members (two adults, a child), six months of history before a fixed "today" (2026-12-01), and stories that make the
questions interesting: a house move that makes one month about three times the median, a job search that touches
every source, a surprise birthday gift shared with one adult only. The hub ends up with 237 records across four
sources; nine tombstones are of records it never had.

Transcripts of golden runs hold questions and data, so they're refused outside a development environment and
refused inside the repository's folder, where one could be committed.

## Metrics
{: #metrics }

The before and after numbers, dated, from the assistant's golden runs over the demo family with the local model
`qwen3.6-35b-a3b`, one run each unless noted. Owner's rules (2026-12-11): **the strict citation rule stays** (one cited
record outside the answer's supporting records fails it), and **the held-out set is never tuned on and is reported
as counts only**. "Right after the reveal" means the masked answer, with its values revealed, is scored by the same
scorer as an unmasked one. "Read poorly" counts right answers that would still be poor on a masked screen.

**Tuned set, masking off (2026-12-09).** The first build of the tools and the prompt, then two rounds:

| Run | Passed | Median s per question |
|---|---|---|
| Baseline | 14 / 46 | 5.7 |
| Iteration 1 (four new tools, more filters, the tool nudge) | 37 / 46 | 8.5 |
| Iteration 2 (member filters, clearer descriptions) | 44 / 46 | 9.2 |
| Held-out, asked once | 12 / 12 | 6.9 |
| Same code, `gemma-4-26b-a4b` instead | 35 / 46 | 5.3 |

**Tuned set, masking on (2026-12-10).** See [lesson L001](/posts/projects/personal-assistant/lessons-learned/#lesson-l001):

| Run | Right after the reveal | Read poorly |
|---|---|---|
| Before (the first placeholder rule) | 37 / 46 | 17 |
| Iteration 1 (the rule rewritten, one repair) | 38 / 46 | 5 |
| Iteration 2 (`find` names records) | 43 / 46 | 3 |
| Order without amounts, after two corrections | 45 / 46 | 3 |
| Held-out, asked once (masking on and off) | 12 / 12 and 12 / 12 | 0 with masking on |

**Multi-hop questions (2026-12-10).** Graph tools first, then task 061 ([lesson L002](/posts/projects/personal-assistant/lessons-learned/#lesson-l002)):

| Run | Before | After |
|---|---|---|
| Held-out multi-hop (nine questions), masking off | 5 / 9 | 7 / 9 |
| Held-out multi-hop, masking on | 2 / 9 | 8 / 9 |
| Held-out, the original twelve, masking off and on | 12 / 12 and 12 / 12 | 12 / 12 and 12 / 12 |
| Tuned, the eleven new multi-hop questions, masking off | 8 / 11 | 11 / 11 |
| Tuned, the eleven new multi-hop questions, masking on | 8 / 11 | 10 / 11 |
| Tuned, all 57, masking off and on | | 57 / 57 and 55 / 57 (8 read poorly) |
| One tuned multi-hop question, five runs, masking off | 2 / 5 | 5 / 5 |

**Graph speed (2026-12-10).** A 2-hop `neighbors` walk on about a million links: p50 305 ms and p95 710 ms with the
first bounded version, p50 37.7 ms and p95 83 ms after the loose index scan.

**The deployed hub, first records (2026-12-12).** The demo family loaded into the hub on the `ai` cluster, then
re-indexed into the `personal` space, and one member's job-search records forgotten:

| Check | Result |
|---|---|
| Records loaded, from 12 sources (one per member and app) | 237 |
| Re-index: records sent and embedded, points in the `personal` collection | 237, in 71 s |
| Forget of one member's job-search records: records removed, deletes handed to the vector and graph stores | 24, and 24 + 24 |
| Points left in the collection | 213 (237 - 24) |

**Links read from text (2026-12-13).** The local model's answers on 24 invented notes with hand-written links: 8 to
tune the prompt on, 16 kept apart. The answers are recorded once, and CI scores the recording on every change:

| Run | Precision | Recall | Right / wrong / missed |
|---|---|---|---|
| Held-out notes, first run | 0.895 | 0.824 | 34 / 4 / 6 |
| Held-out notes, after the member rule (a family tie between two members is dropped, found on a tuning note) | 0.944 | 0.824 | 34 / 2 / 6 |
| Tuning notes, with the rule | 0.960 | 0.947 | 24 / 1 / 1 |
| Entity resolution probe, real model (pairs to join, joined; wrong joins) | | | 5 of 5; 0 |

Five held-out multi-hop questions follow links that only the notes state (the clinic of a child's doctor, the
company of a friend's son, and so on). The graph tools reach all five link by link with only the notes as citations.
The assistant, asked once with masking off, answered all five from the records and passed 2 of 5: the other three
also cited records beside the notes, such as a payment to the same academy.

Then a tuning round on six new text multi-hop questions written for it, kept apart from the held-out five. Their
transcripts showed that nothing told the model the relations read from text exist: asked who works at a company, it
followed the email-domain link and cited meetings. And from a step that returned several people it went on from one
only. The tool's description and the prompt now name each text relation with the words that point to it. A new
rule says to take the next step for every candidate and cite only the ones that answer.

| Run (each tuning question three times; held-out asked once) | Before | After |
|---|---|---|
| Tuning text multi-hop, 18 answers | 9 / 18 | 16 / 18 |
| Held-out text multi-hop, strict citations | 2 / 5 | 5 / 5 |
| Held-out multi-hop through app records (ten) | | 6 / 10 |
| Tuned set, all 63 once | | 55 / 63 (the hop questions that fail also fail on the code before) |

**Four tuned multi-hop questions broken by the notes (2026-12-13).** Once the links read from the notes joined the
golden run's graph, four tuned questions failed on every run. Their transcripts showed three causes, none of them the
model's. The path tool linked two things through the asker herself, which links everything in her records. The
expected answers were still computed from the app records only, though a note now said who else she had met. And the
model looked for a company's people through one relation when there are two. The path no longer goes through the
asker, the expected answers read the notes' hand-written truth as well, one counting question now names the records
it counts, and the prompt names both relations. The citation rule is unchanged.

| Run (masking off) | Before | After |
|---|---|---|
| The four questions, each three times | 0 / 12 | 12 / 12 |
| Tuned set, all 63 once | 58 / 63 | 60 / 63 |
| Held-out, all 26, asked once at the end | | 21 / 26 (text multi-hop 5 / 5, multi-hop through app records 6 / 10) |

What's still open in the numbers: with masking on, a hidden value that the question asked for is sometimes left out
of the answer (8 of 57 read poorly), and with masking off two of the nine held-out multi-hop answers still cite a
record outside their supporting records. Next: a judge for text answers, scores exported as metrics, and the golden
set on a weekly schedule (task 025).

**Reading documents for intake (2026-12-17).** A golden set of 60 invented documents of the demo family (bills,
warranty cards, policy schedules, renewal notices, premium and subscription receipts, vehicle papers, ID documents,
investment statements), generated the same way every time as text PDFs, scans, phone photos and one
password-protected PDF. Each has its expected kind, fields, items and match outcome (new, update, renewal, duplicate,
conflict, fuzzy or unreadable). 37 are for tuning; 23 are held out, most of them in a wording and a date style the
tuning set never uses. A leak check keeps real names, numbers and addresses out, and CI holds each set to a floor.
Text comes from the PDF's text layer, or from local OCR on CPU for scans and photos; the local model
`qwen3.6-35b-a3b` classifies the document and reads its fields ([ADR 0030](/posts/projects/personal-assistant/architecture-decision-records/#adr-0030), proposed):

| Run | Fields right | Routed to the right tracker |
|---|---|---|
| Tuning, first full run (after the amounts fix, [L038](/posts/projects/personal-assistant/lessons-learned/#lesson-l038)) | 93.7 % | |
| Tuning, after OCR at about twice the resolution ([L039](/posts/projects/personal-assistant/lessons-learned/#lesson-l039)) and plan names without their type or cycle | 95.3 % (302 / 317) | 100 % |
| Held-out, scored once after tuning | 96.2 % (177 / 184) | 100 % |

By layout, over both sets: text PDFs 98.6 % (285 / 289), scans 94.7 % (144 / 152), phone photos 83.3 % (50 / 60).
The password-protected PDF is reported as unreadable. A text PDF takes 5 s (median), a scan about 8 s, 2 s of it OCR.
`gemma-4-26b-a4b` couldn't be compared: it wasn't loaded on the GPU host at the time, and its requests waited
15 minutes without an answer. That comparison is left for later.

**The intake worker's routing (2026-12-23).** With the worker built (step 131), every golden document goes through
the same routing an upload gets: the classified kind gives the tracker, and the hub asks "which tracker?" instead of
proposing when the kind is unknown, when an app's upload button gets another app's kind, or when fewer than half of
the kind's fields are found in the text. That threshold was set on the tuning set (its lowest share is 0.8), and the
held-out set was scored once, after:

| Set | Kind right | Proposed for the right tracker | Fields right |
|---|---|---|---|
| Tuning (37) | 100 % (37 / 37) | 100 % (37 / 37) | 95.3 % (302 / 317) |
| Held-out (23) | 100 % (22 / 22) | 95.5 % (21 / 22) | 96.2 % (177 / 184) |

No document was proposed for a wrong tracker. The one held-out miss is a renewal notice whose kind was right but whose
text held only two of its six fields: it asks which tracker, with the insurance tracker first. The password-protected
PDF is unreadable with its reason, and a blurred photo of a bill (OCR keeps 32 characters, under the floor of 80) is
too blurred. Median time per document, two at a time: text PDFs 4.6 s, scans 6.4 s, phone photos 6.8 s. CI now holds
the tracker score to a floor as well (1.0 tuning, 0.95 held-out).

## Checklist
{: #checklist }

- [x] Privacy tests run on a real Postgres in CI
- [x] Leak tests cover tools, the assistant and every API route
- [x] The golden set has a tuned part and a held-out part reported as counts only
- [x] Every score is dated with its model and its masking mode
- [ ] The golden set runs on a schedule and its scores reach a dashboard
- [x] Document intake has its own golden documents, tuning and held-out, with floors in CI
- [x] Document intake's routing to a tracker is scored on the same documents, with its own floor
- [x] The leak check end to end over a seeded demo workspace, with planted leaks (task 034)
- [ ] A Playwright walk of the real screens over the same workspace
- [ ] An accessibility pass and a phone check on the deployed hub
- [ ] A load test of the assistant on the GPU host

{% include project-nav.html %}
