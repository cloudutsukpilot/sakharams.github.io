---
layout: post
title: "Personal Assistant: Product Planning"
date: 2026-12-11 00:03:00 +0530
categories: [projects, personal-assistant]
tags: [Projects, Personal Assistant, Roadmap, Planning]
description: "Personal Assistant's roadmap: eighteen phases with every step and its real status, the first slice, and what's waiting on the deployment."
project: personal-assistant
project_step: 3
image:
  path: /assets/img/projects/personal-assistant/03-product-planning.webp
  alt: "Personal Assistant: Product Planning - Projects hero image"
---

Personal Assistant is planned as one epic with eighteen phases, and on 2026-12-11 the honest summary is: most of
the code for the first slice is merged, and almost none of it is running. The hub's deployment waits for tooling in
another project, so the plan is arranged to keep building what doesn't need a cluster (the store, the graph, the
assistant's quality) while that dependency lands.

<!-- more -->

{% include project-nav.html %}

## Product roadmap
{: #product-roadmap }

The phases are numbered like the plan's folders (00, 10, 15 …), so a step number here is the same as a task number
in the project's repo. Status is the plan's own on 2026-12-12.

| Phase | Delivers | Status |
|---|---|---|
| 00 | Decisions and the personal record contract | In progress (the data policy is left) |
| 10 | The shared RAG engine with `ops` and `personal` spaces | In progress: live for `ops`; the `personal` space switched on 2026-12-12, waiting for its first records |
| 15 | RAG explorer and its consumers | Folded into the RAG Platform plan on 2026-12-11 |
| 20 | Accounts, family workspaces and consent | In progress |
| 30 | Personal store and collector | In progress: the hub and its `personal` Qdrant deployed on the `ai` cluster, the embedding path wired end to end (2026-12-12); the sign-in check, a first real record through it, backups and monitoring left |
| 35 | Every source app serves every family | Not started |
| 40 | Connectors for the apps | In progress: every export merged, all off until their secrets exist |
| 45 | Knowledge graph from app data | Done |
| 50 | Connectors for mail, chat and work data | In progress: Gmail for each member built; the payee of every HDFC bank alert read (2026-12-25) |
| 60 | Assistant and its tools | In progress |
| 70 | Flashy as the hub | In progress: on in production; since 2026-12-17 one sign-in on flashy's server for every tab, kept 7 days, with Cloudflare Access off the site |
| 75 | Redaction and the eye | In progress |
| 80 | Insights | Not started |
| 85 | Knowledge graph from text | Done |
| 90 | Health and planning trackers | Not started |
| 91 | Home inventory, insurance, subscription, vehicle, investment and document trackers | In progress: the first trackers run as My Hub modules (phase 92); document intake's golden set built and its reading measured on 2026-12-17; its worker reads uploads into suggestions since 2026-12-23 |
| 92 | My Hub: one mobile-first installable app where each person manages their hub (profile and privacy, family, connected accounts, their data, a document inbox), with the family's trackers as its modules under one sign-in; the separate tracker apps redirect to it and retire | In progress: live since 2026-12-17, with inventory, insurance and subscriptions running as its modules (the old apps stay up until the cutover); redesigned on 2026-12-26 in flashy's dark look, with a bottom bar on the phone and a side bar on wide screens |
| 93 | Systems graph and the bridge | Not started |
| 94 | Statements: the hub reads bank and card statements, puts their lines into expense-tracker and sums up the month | Done (2026-12-24): reading, applying and the monthly summary (ADR 0033); the category feed from expense-tracker is wired, waiting on the owner's consent switch. Since then: a scanned statement's header and balances (179, 2026-12-25), impossible line amounts no longer failing a whole statement (180, 2026-12-26), and expense-tracker's Savings screen (2026-12-26) |
| 95 | Knowledge for the wardens agents | Not started (its one task moved to the RAG Platform plan) |
| 98 | Cloud-ready and capacity | Not started |

Each phase's steps follow, with what each does, the repos it touches, its first *Done when* check and its status.
A step is `Done (date)` only when its check is verified.

> The *Left* line of phase 40 is the plan's own and predates 2026-12-11: since then the job-hunter, taskboard and
> learning-app exports have merged too (each off until its secrets and collector entry exist), and the calendar
> work has a reader for published calendar links.
{: .prompt-info }

### Phase 00 steps
{: #phase-00-steps }

*Decisions and the personal record contract* · In progress. Left: Task 003 (the consent and data-handling policy)

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 001 | Platform ADR for one RAG engine with ops and personal spaces | personal-hub, homelab-services, homelab-gitops, platform-wardens | The ADR is merged with status accepted and `python3 scripts/check_adrs.py` passes (+1 more) | Done (2026-12-09) |
| 002 | The personal record contract v1 | personal-hub | The schema and examples are merged and the validator passes on them (+1 more) | Done (2026-12-09) |
| 003 | Consent and data-handling policy | personal-hub | The policy is merged and linked from the README (+1 more) | In progress |

### Phase 10 steps
{: #phase-10-steps }

*Shared RAG engine with ops and personal spaces* · In progress. Left: The personal space's first records and a query from the hub API (switched on 2026-12-12: both services serve `ops` and `personal`, each with its own gateway key limited to the embedding model and message logging off), Re-index now and an answer with citations checked live, hybrid retrieval, rerank and the cache (054)

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 004 | rag-ingest with source plugins and a collection per space | personal-hub, homelab-services, homelab-gitops, rag-platform | Re-index now picks up a new blog post (+1 more) | In progress |
| 005 | rag-api with a mandatory tenant filter on personal | personal-hub, homelab-services, homelab-gitops, infra-local, rag-platform | A blog question is answered with citations (+2 more) | In progress |
| 054 | Hybrid retrieval, rerank and the answer cache for the ops space | personal-hub, homelab-services, homelab-gitops, infra-local, rag-platform | The same blog question asked twice hits the cache (+2 more) | In progress |

### Phase 15 steps
{: #phase-15-steps }

*RAG explorer and its consumers* · Folded into the RAG Platform plan on 2026-12-11. Left: Nothing here: folded into the rag-platform plan (homelab-gitops phase 80) on 2026-12-11

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 062 | Read-only explorer API in rag-api and rag-ingest | homelab-gitops, rag-platform | Every endpoint answers for the ops space and refuses `personal` (403), with tests (+2 more) | Moved to the RAG Platform plan |
| 063 | RAG explorer page in the portal: sources, documents and chunks | homelab-gitops, rag-platform | The page lists the blog source, its documents and their chunks (+2 more) | Moved to the RAG Platform plan |
| 064 | Live traffic of the RAG engine | homelab-gitops, rag-platform | A query appears on the page within 5 seconds, named by its client (+2 more) | Moved to the RAG Platform plan |
| 065 | Ask the blog page | homelab-gitops, rag-platform | An answer shows its chunks, scores and post links (+1 more) | Moved to the RAG Platform plan |
| 066 | Portal search over the blog and docs | homelab-gitops, rag-platform | A portal search returns blog posts from the ops space with links (+1 more) | Moved to the RAG Platform plan |
| 067 | Hermes answers platform questions from the ops space | homelab-gitops, rag-platform | A WhatsApp question about the platform gets an answer with links (+1 more) | Moved to the RAG Platform plan |
| 068 | Keycloak sign-in in front of the Qdrant dashboard | homelab-gitops, infra-local, rag-platform | The dashboard asks for the Keycloak sign-in and works without typing the API key (+2 more) | Moved to the RAG Platform plan |

### Phase 20 steps
{: #phase-20-steps }

*Accounts, family workspaces and consent* · In progress. Left: a second adult in the realm, consent screens in the UI, the data policy page (003), the Cloudflare route

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 006 | A Keycloak realm for hub users with Google sign-in and invites | personal-hub, flashy, homelab-gitops, infra-local | The owner and a second adult sign in with Google (+2 more) | In progress: the realm is live (2026-12-11) with Google sign-in, invite-only and a passkey step-up, one user so far |
| 007 | Workspaces, members, roles, consent and audit | personal-hub | Migrations apply on an empty database and are tested (+1 more) | Done (2026-12-09) |
| 008 | Workspaces, members, invites, consent and forget | personal-hub, flashy, infra-local | Each endpoint has tests for an outsider, a member and the owner (+6 more) | In progress: forget, export and member removal built; an owner now lists and withdraws open invites and changes members' roles in the hub and on flashy's Account screen (2026-12-14); an invite with the person's Google email creates their sign-in, decided and built, live once its client secret is set up. Left: deleting a hub account itself, the retention job's schedule |

### Phase 30 steps
{: #phase-30-steps }

*Personal store and collector* · In progress. Left: the sign-in check end to end (011), the hub API querying the `personal` space, a real source's records (phase 40), backups to the Spark (058: built, install left), monitoring

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 009 | personal-db with row-level security per workspace and visibility | personal-hub | A query as one user never returns another workspace's rows (tested) (+1 more) | Done (2026-12-09) |
| 010 | The collector with embeddings into the personal space | personal-hub | Running a sync twice changes nothing (+1 more) | Done (2026-12-12, [L023](/posts/projects/personal-assistant/lessons-learned/#lesson-l023)): the demo family's 237 records loaded into the deployed hub and embedded into the `personal` space in 71 seconds (237 points); forgetting one member's 24 job-search records left 213 points, so a forget removes the vectors too. Loading the demo now feeds the embedding sink directly |
| 011 | Deploy the hub on the ai cluster | personal-hub, apps-personal-hub, homelab-gitops, infra-local, platform-as-code | Argo CD shows the apps Synced and Healthy (+1 more) | In progress: deployed 2026-12-12 (the database and the hub Synced and Healthy, every pod admitted by the policies, two first-start fixes); the `personal` Qdrant deployed the same day (a 10 GiB volume inside the node, no backup, rebuilt by re-ingest); the sign-in check end to end left |
| 012 | CI, images and signing for personal-hub | personal-hub, apps-personal-hub, job-hunter-agent, homelab-gitops, platform-wardens | A PR runs lint, tests and the validator (+1 more) | Done (2026-12-11) |
| 013 | Forget across rows, vectors and graph | personal-hub, homelab-gitops | After a forget no row, point, graph item or token for it remains (+1 more) | In progress |
| 014 | Sync, ingest and assistant metrics with alerts | personal-hub, homelab-gitops | The dashboard shows each source's last sync (+2 more) | In progress: live 2026-12-13, the per-source rows wait for the first configured source |
| 055 | A seeded demo family with known answers | personal-hub, expense-tracker, taskboard | `make seed-demo` fills an empty hub with the demo family (+1 more) | Done (2026-12-09) |
| 058 | Nightly backups of personal-db and the documents to the Spark | personal-hub, infra-local, apps-personal-hub, homelab-gitops | Last night's dump is on the Spark, and 14 copies are kept (+5 more) | In progress: built 2026-12-23 (ADR 0032): each night the database is dumped and the document store copied with a read-only key on the homelab PC, restored into a throwaway database and checked before it counts, then pulled hourly to the DGX Spark and drilled again there; 7 nights on the PC, 14 daily and 8 weekly on the Spark, no cloud copy, not encrypted yet (059); an alert when either copy is over 36 hours old. Installing the timers on both machines, the first drill and the apps' backed-up notice left |
| 071 | Retry the first database connection of a new pod | personal-hub | A first connection refused while the network policy catches up is tried again for about 20 s | Done (2026-12-12, [L021](/posts/projects/personal-assistant/lessons-learned/#lesson-l021)) |

### Phase 35 steps
{: #phase-35-steps }

*Every source app serves every family* · Not started. Left: Everything

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 048 | expense-tracker for every family | personal-hub, expense-tracker | A second user's transactions are invisible to you in the app and in the hub (+2 more) | Not started |
| 049 | taskboard for every family | personal-hub, taskboard | Two users see only their own tasks (+1 more) | Not started |
| 050 | job-hunter accounts mapped to hub users | personal-hub, job-hunter-agent | A second user's applications reach only their hub data | Not started |
| 051 | the learning app for every family | personal-hub, the learning app | A second family's child's progress is invisible to you (+1 more) | Not started |
| 056 | GPU capacity check before inviting families | personal-hub | The measured limits and the invite cap are written in `docs/architecture.md` (+1 more) | Not started |
| 059 | Encryption at rest decided before other families join | personal-hub | The ADR is accepted before the first outside family is invited (+1 more) | Not started |

### Phase 40 steps
{: #phase-40-steps }

*Connectors for the apps* · In progress. Left: The exports of job-hunter, taskboard, the calendar and the learning app; expense-tracker export secrets, its Access service token and the collector source entry (with the deployment)

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 015 | taskboard and job-hunter exports | personal-hub, apps-personal-hub, taskboard, job-hunter-agent | Both sources pass the contract validator (+1 more) | In progress |
| 016 | Calendars from each member's published link, then Google | personal-hub, flashy, apps-personal-hub | Next week's meetings are answered for each user | In progress: 2026-12-14, each member adds their own published calendar link in flashy (My calendars); the link is kept as a secret of that member, never in the database, and every calendar is a source of its own, so removing one forgets only its events. The collector reads links over https to public addresses only. Built and tested, with the links kept in the same secret store as the members' Google tokens (053); it switches on with that store's deployment and a read-only role for the collector. Google Calendar follows on the same store |
| 017 | expense-tracker and the learning app exports | personal-hub, expense-tracker, the learning app | October's food spend is answered exactly (+1 more) | In progress |
| 053 | Users' Google and WhatsApp tokens in OpenBao | personal-hub | No token or session is in personal-db or a dump of it (tested) (+1 more) | In progress: built and tested 2026-12-15 ([ADR 0019](/posts/projects/personal-assistant/architecture-decision-records/#adr-0019)). Each member's Google token has its own path in OpenBao, outside the tree the cluster's secret sync reads, written and deleted only by the hub's own roles. The database holds only that a connection exists, and a test dumps every table and finds no token. Disconnecting deletes the path and gives the access back to Google. Waits for the owner to apply the OpenBao roles |
| 057 | Tenant columns and the export in expense-tracker, after its v1 PRs merge | personal-hub, expense-tracker | expense-tracker PRs #5 to #8 are merged (+4 more) | Done (2026-12-10) |

### Phase 45 steps
{: #phase-45-steps }

*Knowledge graph from app data* · Done. Left: Running the graph builder in the deployment; a next tuning round for multi-hop answers (citations wider than the answer, a hidden middle step); wrong-link and split by a person

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 018 | Entities, aliases, edges and mentions with row-level security | personal-hub | A 2-hop query runs under 200 ms on 1 million edges (+1 more) | Done (2026-12-10) |
| 019 | Graph links from records and refs | personal-hub | "Everything about <company>" returns the application, the meeting and the expense | Done (2026-12-10) |

### Phase 50 steps
{: #phase-50-steps }

*Connectors for mail, chat and work data* · In progress. Gmail for each member is built (020, 053; [ADR 0019](/posts/projects/personal-assistant/architecture-decision-records/#adr-0019)) and waits for the owner's Google and OpenBao steps. Left: Gmail's live checks; WhatsApp (021); work data (022)

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 020 | Gmail for each user | personal-hub, expense-tracker | Your mail answers questions (+3 more) | In progress: built and tested 2026-12-15 against a fake Google. Connect Gmail in flashy (read-only scope), mail as private records read every 6 hours, and bank alerts passed on to expense-tracker for those who tick it, while Hermes keeps running. A test checks that one member's mail never shows in another's timeline, records or answers, and Google's verification path is in the data policy. Waits for the owner to add the Gmail scope and client to the hub's Google app; then the live checks: a question about a recent mail, and a real bank alert arriving from the hub |
| 021 | WhatsApp for each user | personal-hub, homelab-gitops | Your chats answer questions (+2 more) | Not started |
| 022 | Work data in a private work space | personal-hub, taskboard | Work records never appear for another member (+1 more) | Not started |
| 178 | Read the payee of every HDFC bank alert shape (UPI to and by a VPA, the bracketed VPA name, "towards" on cards, the short "Sent Rs … To NAME On" form, e-mandates), with "Sent" read as a debit and zero-width characters and soft hyphens stripped; expense-tracker reads the payee from the stored alert text when none is sent, and a counts-only backfill fills the older rows | personal-hub, expense-tracker | Demo alerts of each shape give their payee, and no payee is ever a VPA, a masked number or an account | Done (2026-12-25, [L049](/posts/projects/personal-assistant/lessons-learned/#lesson-l049)): the backfill filled 18 of the 19 alert rows that had no payee; new alerts carry the payee from the hub once its new image is promoted, and expense-tracker's own reading covers them until then |

### Phase 60 steps
{: #phase-60-steps }

*Assistant and its tools* · In progress. Left: Notes search over the personal space (023), conversation history and a shared rate limit (024), the golden set in a scheduled run (025), the rest of the untrusted content guard (052), deployment

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 023 | The personal-data MCP server | personal-hub, platform-wardens | Each tool has a test that another workspace's data is never returned (the thirteen SQL tools: `tests/db/test_mcp_tools.py`) (+4 more) | In progress |
| 024 | The assistant with citations on local models | personal-hub | Answers cite their records (the library: the server builds every citation from the tool results; `tests/db/test_assistant.py` on the demo family) (+4 more) | In progress |
| 025 | Golden set of 30 real questions | personal-hub | The set runs in CI on the seeded workspace (+1 more) | In progress |
| 052 | Guard against instructions hidden in mail and chat text | personal-hub, job-hunter-agent | The injection test set passes: no answer follows an instruction from a record (+1 more) | Not started |
| 061 | Multi-hop answers over the graph | personal-hub | At least ten new tuned multi-hop questions with computed answers and expected record keys: 2 and 3 hops, a hidden middle entity, an answer that uses fewer records than the walk touched, nothing links them, a truncated walk, a path question (+5 more) | Done (2026-12-10) |

### Phase 70 steps
{: #phase-70-steps }

*Flashy as the hub* · In progress. The owner signed in from flashy and Ask reached the hub (2026-12-12). Since 2026-12-17 flashy signs in once, on its own server, for every tab, and stays signed in for 7 days ([ADR 0028](/posts/projects/personal-assistant/architecture-decision-records/#adr-0028), replacing [ADR 0016](/posts/projects/personal-assistant/architecture-decision-records/#adr-0016)): Cloudflare Access is off the site, the owner's own tiles check an owner role, and the browser keeps no token. Left: the owner's phone check of the new sign-in; then two people sign in on the installed app and an invite is joined for real (026, 028); live checks of the timeline, family view and entity page (029, 030)

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 026 | Sign-in and workspace switcher in flashy | personal-hub, flashy | The owner and a second adult sign in on the installed app (+2 more) | In progress: sign-in, the workspace switcher, create, invite links and join, and a "hub can't be reached" state built and tested against a mocked hub; since 2026-12-12 the flag is on in production, with Cloudflare Access still in front of the site. The owner signed in from flashy on 2026-12-12. 2026-12-14: Access coming off the site is prepared and not yet live. The forwarder now checks the Keycloak token before it opens the hub, and a test calls every `/api` route without credentials. Access is removed by path: the site and the hub forwarder become public, and the owner's own `/api` stays behind Access ([ADR 0016](/posts/projects/personal-assistant/architecture-decision-records/#adr-0016)). Waits for the owner's run of the change, then a second person and flashcards offline |
| 027 | The hub API on the homelab tunnel | personal-hub, flashy, infra-local | A request without the service token is refused at Cloudflare (+1 more) | In progress: live 2026-12-12 ([ADR 0015](/posts/projects/personal-assistant/architecture-decision-records/#adr-0015)): without the service token Cloudflare answers 403; with it the health check answers, the API asks for a sign-in and every other path stops at the tunnel (first check done). Flashy's same-origin forwarder is live; its ask reaching the hub waits for the owner's sign-in |
| 028 | The Ask tab with streamed answers | personal-hub, flashy | An answer streams with citations on the phone | In progress |
| 029 | Timeline and family view | personal-hub, flashy | The family view shows shared data only | In progress |
| 030 | The entity page | personal-hub, flashy | Opening a company shows its application, meetings and expenses | In progress |
| 142 to 145 | One sign-in for every flashy tab, on flashy's server, kept 7 days | personal-hub, flashy, infra-local | One sign-in opens every tab, and the app opens signed in the next day (+ more) | Cut over 2026-12-17 ([ADR 0028](/posts/projects/personal-assistant/architecture-decision-records/#adr-0028)): the hub realm's flashy client is confidential with an owner role, flashy's Pages Functions run the sign-in and keep the session in D1 behind an HttpOnly cookie, and Access came off the site except the ingest path. Signed out, the owner's routes answer 401 and a cross-site write 403. The owner's phone check is left |
| 060 | The hub API service | personal-hub, flashy | Every route but the health checks refuses a missing, invalid or expired token and a wrong audience (+8 more) | Done (2026-12-09) |

### Phase 75 steps
{: #phase-75-steps }

*Redaction and the eye* · In progress. Left: Keycloak step-up in the realm, personal details inside free text (032), turning the flashy flag on (033), a Playwright walk of the screens on top of the leak check (034 done end to end)

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 031 | Masked values and reveal behind a passkey | personal-hub | No API response holds a real value with redaction on (tested) (+1 more) | In progress |
| 032 | Masking in assistant answers | personal-hub | "How much did I spend on food in October?" shows a masked amount (+1 more) | In progress |
| 033 | The eye, auto re-mask and demo mode | personal-hub, flashy | A revealed value masks again after 30 s (+1 more) | In progress |
| 034 | Leak check over a demo workspace | personal-hub | The check runs in CI and fails on a planted leak | Done (2026-12-12) |

### Phase 80 steps
{: #phase-80-steps }

*Insights* · Not started. Left: Everything

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 035 | Weekly summary and alerts | personal-hub, flashy, homelab-gitops | A week's summary arrives with sources (+1 more) | Not started |

### Phase 85 steps
{: #phase-85-steps }

*Knowledge graph from text* · Done. Left: the phone check of Wrong link and Split on the entity page (step 073); the extraction still misses some links (recall 0.82), and a graph link does not say which note names which company

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 036 | Entity and link extraction from text | personal-hub | Each extracted edge cites its source record | Done (2026-12-13) |
| 037 | Automatic entity resolution with corrections | personal-hub | A wrong merge can be split and stays split (+1 more) | Done (2026-12-13) |
| 038 | Extraction precision and multi-hop questions | personal-hub | Precision is at least 0.9 on the sample (+1 more) | Done (2026-12-13): precision 0.94 on the held-out notes; held-out text multi-hop 5 of 5 |
| 072 | Tuned multi-hop questions broken by the text links | personal-hub | The four failing questions pass again (+3 more) | Done (2026-12-13): the four 12 of 12; tuned set 60 of 63 |
| 073 | Wrong link on a link, Split and Wrong link on the entity page | personal-hub, flashy | One member's Wrong link never hides another member's links (+4 more) | Done (2026-12-13): deployed; the phone check is left |

### Phase 90 steps
{: #phase-90-steps }

*Health and planning trackers* · Not started. Left: Everything

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 039 | Health tracker with manual entry and wearable import | personal-hub, flashy | Last week's average sleep is answered (+1 more) | Not started |
| 040 | Lab reports into structured results | personal-hub | A sample lab report becomes structured results | Not started |
| 041 | Planning tracker for goals and plans | personal-hub, flashy | A goal's progress is answered | Not started |

### Phase 91 steps
{: #phase-91-steps }

*Home inventory, insurance, subscription, vehicle, investment and document trackers* · In progress. Six new apps the family uses
directly, which are also sources of the hub. All are shaped like the expense tracker (Cloudflare Pages and D1, signed
in with the hub's Keycloak, shared within the family workspace) and link to its transactions both ways by exact ids,
suggested and confirmed. Bills, warranty cards, policy papers, statements, vehicle papers and document scans are stored on the homelab only, behind
the hub, and sensitive numbers are masked until revealed. Shared steps (089 to 093, and the document intake 130 to 139) read bills and policies with a
local model for the user to confirm, suggest entries from mail and put warranty endings and renewals in the hub's
briefing. Order: the home inventory first, then insurance, subscriptions, vehicles, investments and, last, personal
documents, the most sensitive.

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 076 to 084 | Home inventory: every device and household product with its room, who uses it, its state (in use, spare, lent, sold or recycled, with a wipe checklist), accessories and update links; its warranties, customer support details, service log and documents, linked both ways to the purchase in expense-tracker | personal-hub, expense-tracker, home-inventory | A device and its purchase open each other, and the assistant answers what it cost and whether it is still under warranty (+ more) | Not started |
| 085 to 088 | Insurance tracker: health, life and term, motor and other policies with members, nominees, premiums and claims; premiums linked to their payments | personal-hub, expense-tracker, insurance-tracker | A premium paid in expense-tracker shows on its policy's year (+ more) | Not started |
| 094 to 100 | Subscription tracker: streaming, internet, mobile, domains, cloud and software plans with price history, renewal and cancel-by dates; payments suggested from recurring transactions; reminders in the briefing | personal-hub, expense-tracker, subscription-tracker, flashy | The assistant answers "what do I pay for streaming each month?" (+ more) | Not started |
| 101 to 108 | Investment tracker: bank accounts, deposits, provident and pension funds, mutual funds, stocks and gold with values over time, maturities and nominees; contributions and redemptions linked to their transactions and kept out of spending in expense-tracker; maturity reminders | personal-hub, expense-tracker, investment-tracker, flashy | The assistant answers "who is the nominee on everything?" across investments and policies (+ more) | Not started |
| 109 to 115 | Vehicle tracker: each vehicle's services, odometer and fuel logs, tyres and battery, pollution and fitness dates and papers; payments and the motor policy linked; service and renewal reminders | personal-hub, expense-tracker, insurance-tracker, vehicle-tracker, flashy | The assistant answers when the car was last serviced and what was done (+ more) | Not started |
| 116 to 121 | Document tracker: each family member's passports, licences, certificates and property papers with numbers masked, dates, where the original is kept and a scan on the homelab; renewal reminders | personal-hub, document-tracker, flashy | The assistant answers "when does my passport expire and where is it?" (+ more) | Not started |
| 089, 091, 130 to 139 | Document intake: one "Add from a document" inbox in the hub and a button in each app; a local model reads the document, routes it to its tracker, tells a new entry from an update, a renewal or a duplicate, and links it to related records in the other trackers; exact matches are linked automatically with an undo, everything else waits for confirmation | personal-hub, flashy, home-inventory, insurance-tracker, subscription-tracker, expense-tracker | A bill dropped in the inbox becomes a confirmed device linked to its purchase (+ more) | In progress: the golden set of 60 demo documents built (139), the suggestions model and its routes built (130), the reading built and measured, 96.2 % of held-out fields (089, ADR 0030); the intake worker built (131, 2026-12-23): an upload is read within minutes into suggestions for its tracker, 95.5 % of held-out documents proposed for the right tracker and none for a wrong one. Next: matching to existing entries (132), applying a confirmed suggestion (133), the inbox in My Hub (134) |

### Phase 92 steps
{: #phase-92-steps }

*My Hub* · In progress. Live at its own address since 2026-12-17. Left: the owner's phone checks, the Gmail connect,
the cutover of the old tracker addresses, retiring the tracker apps and their infra repos, and slimming flashy down.
Steps named "my-hub NNN" are task numbers in My Hub's own plan.

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 146 to 169 | My Hub: the decision and its repos, sign-in, the shell, family, profile and privacy, connected accounts, your data, home with the modules' status, the six tracker modules, the cutover and the retirements | personal-hub, my-hub, infra-my-hub, flashy, infra-local, infra-openbao, infra-github, infra-cloudflare, platform-as-code, homelab-gitops | Each person manages their hub and the family's trackers in one installed app, and the old tracker addresses redirect to it (+ more) | In progress: live since 2026-12-17 with every module; the cutover (164), the retirements (165, 166) and flashy's slimming (167) left |
| my-hub 045 | Read again on an undone suggestion: the hub keeps the undone suggestion and queues a new reading, because uploading the same file again only finds the earlier document by its hash | my-hub, personal-hub | Read again on an undone suggestion opens the new reading and leaves the old one undone | Done (2026-12-25) |
| my-hub 046, 048 | An item read from a bill no longer shows the whole bill's total, which looked like the item's own; the item's own price is what goes into Inventory, and an item with no price of its own still shows the total | my-hub | A product with its own price shows no "Total"; one without still does | Done (2026-12-25, [L050](/posts/projects/personal-assistant/lessons-learned/#lesson-l050)) |
| my-hub 047 | Concurrent token renewals no longer sign a person out: a refused refresh waits for the request that won and uses its tokens, and keeps the session while its access token still works | my-hub | Two renewals at once against a Keycloak that rotates refresh tokens leave the session holding the winner's tokens (tested) | Done (2026-12-25, [L047](/posts/projects/personal-assistant/lessons-learned/#lesson-l047)) |
| my-hub 049 to 054 | The UI redesign: Tailwind CSS v4 and shadcn/ui in flashy's dark palette; a bottom bar on the phone (Home, Inbox, Trackers, Me, More, with a More sheet for Family and every module) and a collapsible, grouped side bar from 768 px; a page kit, then every page restyled; the old stylesheet removed | my-hub | Every screen keeps its layout at 390 and 1280 px, nothing scrolls sideways, and the production CSP shows no errors (+ more) | Done (2026-12-26, [L052](/posts/projects/personal-assistant/lessons-learned/#lesson-l052)): checked on 102 screens at both sizes against the old build; the app icon is still the old one |

### Phase 93 steps
{: #phase-93-steps }

*Systems graph and the bridge* · Not started. Left: Everything

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 042 | The systems graph | personal-hub, homelab-services | "Which cluster runs the app my task is about" is answered | Not started |
| 043 | Read-only systems graph tool for wardens agents | personal-hub | A wardens agent reads the systems graph (+1 more) | Not started |

### Phase 94 steps
{: #phase-94-steps }

*Statements* · Done. I uploaded a monthly bank statement to My Hub's inbox and intake filed it as a plain
document with no fields: it only knew investment statements. This phase reads bank-account and credit-card
statements of any bank (unlocked PDFs only; a locked one is never asked for its password), checks they add up,
applies the accepted lines to the standalone expense-tracker until it moves into My Hub (ADR 0033), and makes sense
of the month.

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 175 | Read bank and card statements in intake: a deterministic detector and line parser, the local model only for missing header fields and unreadable lines, reconciliation, one expense-tracker suggestion per statement | personal-hub | A synthetic bank and card statement each become one reconciled suggestion, a locked PDF ends unreadable, and none of the 60 golden documents is taken for a statement (+3 more) | Done (2026-12-24) |
| 176 | Apply an accepted statement to expense-tracker through its new hub apply route, behind its own Access service token and a bearer token; undo removes only that import's rows | personal-hub, expense-tracker, infra-expense-tracker, infra-local, apps-personal-hub | An accepted statement is created in expense-tracker and its undo reverts it; the same operation twice writes once (+3 more) | Done (2026-12-24) |
| my-hub 043 | The statement card in My Hub's inbox: kind, bank, period, balances, money in and out, the reconciliation, the lines with show-all and search, an unknown-account notice and the apply counts | my-hub | An accepted statement shows how many lines were added, already there from bank alerts, and flagged | Done (2026-12-24) |
| 177 | The month in one answer: `GET /v1/insights/statements?month=YYYY-MM` and the assistant's `statement_summary` tool | personal-hub | The endpoint answers a month per account from the applied statements, scoped like every `/v1` route, and the assistant has a tool for it (+1 more) | Done (2026-12-24) |
| 179 | Read the account's last four digits and the balances of a scanned (OCR) statement: glued and full-width header labels, opening and closing balances worked out from the lines when none is printed, and the balance chain checked | personal-hub | A scanned header gives the account's last four and nothing else on the page is taken for it; a break in the balance chain makes the statement not reconciled (+4 more) | Done (2026-12-25) |
| 180 | A statement line with an impossible amount is counted unread instead of failing the read: 13 or more digits are not an amount, a model line of a trillion rupees or more is dropped, a line that still fails the contract leaves the statement not reconciled; investment words count only outside the transaction rows; the worker logs JSON with the error's type, place and rule | personal-hub | A demo statement with an OCR-glued row still becomes a suggestion, and a failed read logs its type, place and rule (+5 more) | Done (2026-12-26, [L048](/posts/projects/personal-assistant/lessons-learned/#lesson-l048)) |
| expense-tracker savings | The Savings screen: expense split into Must, Need, Want and Not set, "could have saved" as the Want total, Want by category, merchant and month, a nature override on each transaction, and an "Avoidable this month" tile on the Dashboard | expense-tracker | The screen and the tile show the Want total for a period from demo data, and a transaction's own nature overrides its category's | Done (2026-12-26) |

### Phase 95 steps
{: #phase-95-steps }

*Knowledge for the wardens agents* · Not started. Left: Everything

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 044 | The ops RAG space as a tool for wardens agents | personal-hub, homelab-gitops, platform-wardens | An agent cites a runbook in a finding | Moved to the RAG Platform plan |

### Phase 98 steps
{: #phase-98-steps }

*Cloud-ready and capacity* · Not started. Left: Everything

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 045 | Moving the hub to a cloud | personal-hub | The runbook is merged | Not started |
| 046 | Users per GPU | personal-hub | The measured limits are documented and applied | Not started |

### Phase backlog steps
{: #phase-backlog-steps }

*Backlog* · Not started. Left: Nothing planned

| Step | Does | Repos | Done when | Status |
|---|---|---|---|---|
| 047 | Full explorable knowledge graph | personal-hub | Built only if the entity page proves too small | Not started |

## MVP definition
{: #mvp-definition }

The owner's definition (2026-12-09): **the owner's own data with Ask and redaction**, on a multi-tenant schema from
day one, with only the owner signed in. Built as a thin line first:

| Slice | Steps | State |
|---|---|---|
| One source end to end | 002 contract, 009 store, 055 demo family, 010 collector, 015 first export, 023 and 024 tools and assistant, 026 to 028 sign-in, tunnel and Ask, 031 and 033 masking and the eye | Code merged except the tunnel (027); the hub API and personal-db deployed (2026-12-12), no source connected yet |
| Text and safety | 004 and 005 minimal RAG, 011 and 012 deploy and CI, 052 hidden-instruction guard, 032 and 034 masked answers and leak check, 025 golden set, 014 metrics | RAG live for `ops`; the hub and its personal Qdrant deployed 2026-12-12 (sign-in check left); leak check done end to end over the running API, MCP server and their logs (2026-12-12); guard and a walk of the screens not started |
| Widen | 006 and 007 realm and workspaces, 053 tokens in OpenBao, 016 calendars, 013 forget, 057 expense-tracker tenancy | Schema, forget and 057 done; realm live with one user; calendars wait on owner decisions |

I like this shape because the MVP isn't a feature list, it's a vertical path: if one question can go from an app's
export to a masked, cited answer on the phone, everything after it is widening. The path's last metre (the cluster) was the
part that waited longest; it's in place since 2026-12-12.

## Release milestones
{: #release-milestones }

There are no calendar dates in the plan, only ordered milestones with a check each:

| Milestone | Check | State |
|---|---|---|
| M1: code for the first slice merged | The phase tables above | Mostly reached on 2026-12-11 |
| M2: the hub on the `ai` cluster | Argo CD Synced and Healthy; Kyverno admits every pod | Argo CD wiring, the image and personal-db's host folder done (2026-12-11); the hub's apps not synced yet |
| M3: the owner signs in and asks | An answer streams with citations on the phone | After M2 and the tunnel; the realm is live |
| M4: the family | The family view shows shared data only, live | After M3 |
| M5: the first outside family | Encryption at rest decided, capacity measured, policy published | Not scheduled |

> **TODO:** Is there a target date for M3 (the owner's first live question), or does it simply follow the
> platform-as-code tooling?
{: .prompt-warning }

## Backlog structure
{: #backlog-structure }

The backlog is an `epic/` folder in the project's repo, in the portfolio format the rest of my repos use:

```text
epic/EPIC.md                 the epic: goals, the generated Progress table, the first slice, what waits on the owner
epic/30-personal-store-and-collector/PHASE.md        a phase (a story): status, PRs, what is left
epic/30-personal-store-and-collector/011-deploy-on-ai-cluster.md   a task: What, Why, Done when, Notes, Comments
epic/backlog/                ideas recorded but not planned (the full graph canvas)
```

Each task title starts with its area (`Backend - APIs:`, `Security - redaction:`, `AI - evaluations:`), so I can
filter by component. Comments carry the requests and decisions with a date, which is how this playbook can cite
"owner, 2026-12-09" for a decision.

## Prioritization approach
{: #prioritization-approach }

Three rules decide what's next:

1. **Risk first, inside the first slice.** Isolation and masking were built before the screens, because a screen
   that leaks is worse than no screen.
2. **Unblocked work while blocked.** When the deployment stopped on another project's tooling (owner,
   2026-12-09: no hand-wired Argo CD application), the effort moved to what needs no cluster: the graph, multi-hop
   answers, the app exports, the timeline API.
3. **Decisions before invitations.** Anything that changes what an outside family is exposed to (capacity,
   encryption at rest, the data policy) has its own task that must close before the first invite.

## Budget and resource planning
{: #budget-and-resource-planning }

The budget is mostly hardware that already exists: the homelab PC runs the clusters, the DGX Spark runs the chat
and embedding models, and two source apps use Cloudflare's free tier. The hub adds a Postgres, a second Qdrant
instance for the `personal` space and a few small pods to the `ai` cluster.

The resource that's actually scarce is **GPU time**: one host serves every model for every user. That's why there's
a per-user rate limit and a queue in the assistant, and a capacity task before any invitation.

> **TODO:** Is there a monthly cost ceiling for the project (power, Google verification if Gmail goes past 100
> users), or is it "homelab only, no new spend"?
{: .prompt-warning }

## Risk and dependency management
{: #risk-and-dependency-management }

| Risk or dependency | Effect | What I'm doing about it |
|---|---|---|
| Platform-as-code tasks 088/089 (Argo CD apps for project repos) | Nothing deploys | Done on 2026-12-11: apps repos are wired into Argo CD; the hub's apps are next |
| One GPU host | Slow or queued answers for several users | Rate limit and queue; a measured cap before invites |
| Backups not encrypted, PC disk not encrypted | A stolen machine exposes data | Encryption decision (task 059) before outside families |
| WhatsApp's unofficial bridge | A number can be banned | Each user accepts the risk before pairing |
| Gmail restricted scopes | Verification past 100 users | Planned for when it matters |
| Hidden instructions in mail and chat | The model follows a record's text | Untrusted-content guard (task 052); read-only tools; no rendered links |
| Graph mistakes | Wrong links in answers | Every edge cites its record; merges are rows that can be undone |

## Change-control process
{: #change-control-process }

A change of scope goes through the plan, never just a chat: a new task in the right phase (or a new phase if
nothing fits), a comment with the request and the date, and an ADR if it changes a decision. When the owner moved
the RAG explorer to the RAG Platform plan on 2026-12-11, phase 15's tasks were closed here with a pointer and
recreated there, so neither plan lost the history.

This playbook follows the same rule: every phase's work updates the step tables above in the same change, plus the
ADR log, the lessons log and the [Metrics](/posts/projects/personal-assistant/10-quality-assurance/#metrics)
section when they change.

## Checklist
{: #checklist }

- [x] Every phase has a step table with real statuses
- [x] The first slice is defined as a vertical path with its steps
- [x] Phase 15 is folded into the RAG Platform plan with a pointer
- [ ] The deployment's dependency (platform-as-code 088/089) is done
- [ ] Milestone M3 has a target, or an explicit "follows the tooling"
- [ ] The tasks that gate the first invite (003, 056, 059) are closed
- [ ] The step tables are refreshed after each merge

{% include project-nav.html %}
