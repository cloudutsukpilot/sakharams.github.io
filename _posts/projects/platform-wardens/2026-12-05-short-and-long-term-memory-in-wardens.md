---
layout: post
title: "Short-Term and Long-Term Memory in Platform Wardens: What an Agent Remembers, Where, and for How Long"
date: 2026-12-05 01:10:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, AI Agents, Memory, Temporal, Postgres, Privacy]
description: "How Wardens agents remember within a run, across a Slack thread or console chat, and across runs, with provenance, expiry, review and per-agent row security."
mermaid: true
image:
  path: /assets/img/projects/platform-wardens/short-and-long-term-memory-in-wardens.webp
  alt: "Short-Term and Long-Term Memory in Platform Wardens: What an Agent Remembers, Where, and for How Long - Projects hero image"
---

Ask a Wardens agent in a Slack thread why last night's drift scan flagged a storage account, and it answers
with the context of the whole thread, even if the thread went quiet an hour ago. Start a new conversation
with Stack Author and it suggests the cloud you used last time. Neither of those is a hidden chat buffer,
and neither is a vector store. They are two different kinds of memory with different rules, and most of
what an agent "knows" between runs is neither: it's a run record that nobody feeds back into a prompt.
This post walks through each layer, from a run's typed state to the one Postgres table that holds
long-term memory, and is honest about which parts are built, which are wired, and which aren't either.

<!-- more -->

## Three kinds of remembering

| Kind | Lasts | Where it lives | Who reads it |
|---|---|---|---|
| Within a run | One run | The workflow's typed state, in Temporal history | The run's own stages |
| Within a conversation | One console chat or one Slack thread | A Temporal workflow per conversation; thread turns and message text in the state store, 30 days | The next turn of the same conversation |
| Across runs | Up to each item's `expiryDays` | `wardens.memory_items` in the state store | Only the agent that wrote it, and only for declared keys |

The default for every agent is the first row only. The manifest says `memory.persistent: false`, and with
that setting the binding refuses every memory call. Of the agents built so far, one has long-term memory:
Stack Author.

## Within a run: typed state, not a transcript

Short-term memory is the run's state model, a Pydantic object the workflow passes from stage to stage. A
stage gets the fields it needs, writes its result back, and the next stage reads that. There is no message
list that grows with every step, so a late stage's model call doesn't carry every earlier call's prompt
and answer along with it.

Because every agent is a Temporal workflow, that state is durable for free. Each activity's result is in
the workflow's history, so a worker pod replaced mid-run picks up where it was, without redoing the model
calls it already paid for. Temporal history is for replay, not for audit: the playbook treats Temporal's
database as resettable, and nothing depends on it after a run ends
([Data architecture](/posts/projects/platform-wardens/05-technical-architecture/#data-architecture-and-data-models)).

The same goes for an incident. When one agent hands work to another, the incident workflow keeps the task
tree (who asked whom, what each child cost, which handoffs were refused) in its workflow state. Agents
exchange references to artifacts and run records, not transcripts.

## Within a conversation: one workflow per chat

Stack Author is a conversation, not a single request, and
[ADR-0026](/posts/projects/platform-wardens/architecture-decision-records/#adr-0026) settled how to hold
one: the whole conversation is one Temporal workflow. Messages arrive on a `message` signal and wait in
order, so a message sent during a slow model call isn't lost; the console polls a `view` query, because a
model turn can outlast any request timeout. The conversation survives a worker restart and writes one run
record at the end.

A conversation has limits, from the manifest, under the framework's ceilings:

```yaml
# warden-stack-author, manifest.yaml
limits:
  conversation:
    maxTurns: 40
    maxDurationMinutes: 225       # ends with a message before the run timeout stops it
    idleMinutes: 30
```

The interesting one is history size. A long conversation grows its Temporal history past the server's
threshold, and Temporal suggests Continue-As-New. An agent that passes a `carry` function to
`next_message` is carried: at a turn boundary the binding waits for the signal handlers, then starts a new
run of the same workflow id with the conversation's state, the run's spend and activity log, and the
agent's own state. Nothing resets, so the turn limit and the budget keep counting. An agent that can't be
carried ends the conversation with `limit: history` and the person starts a new one.

## Slack threads: history by reference

Team chat ([ADR-0041](/posts/projects/platform-wardens/architecture-decision-records/#adr-0041)) needed
memory that outlives a workflow, and the owner asked for it on 2026-11-20: a message in a Slack thread
should reach the agent with the context of the whole thread, not start from scratch after the thread's
workflow has closed.

The constraint was that Temporal has no payload encryption here, so message text must not go into workflow
history. The design keeps text by reference:

- After the ingress consumer's secret check, a person's message goes into `chat_messages` in the state
  store, kept 30 days. A message with a secret in it is refused and never stored.
- The thread workflow gets only ids and the text's sha256 on its `chat` signal.
- Every turn the thread handled goes into `chat_turns`, ids and hashes only, oldest first. The agent's
  posted answer joins `chat_messages` as `wardens:<agent>`, redacted as the channel saw it.
- When the agent's `ask` runs, it reads the text from `chat_messages` by id and keeps each one only if its
  sha256 matches the task.

```sql
-- migration 0018
CREATE TABLE wardens.chat_turns (
    seq             bigint GENERATED ALWAYS AS IDENTITY,
    platform        text NOT NULL CHECK (platform IN ('slack', 'teams')),
    workspace       text NOT NULL,
    channel         text NOT NULL,
    thread          text NOT NULL,
    message_id      text NOT NULL,
    author_kind     text NOT NULL CHECK (author_kind IN ('person', 'agent')),
    ...
```

A thread waiting only on people closes after 15 minutes with nothing (an incident thread whose incident
hasn't ended waits 24 hours). Temporal keeps nothing running for an idle thread. The next message starts a
new run of the same thread, which reads the history back first:

```mermaid
sequenceDiagram
    participant P as Person in Slack
    participant C as Ingress consumer
    participant DB as State store
    participant T as Thread workflow
    participant A as Agent ask
    P->>C: Reply in thread
    C->>C: Secret check, account link
    C->>DB: chat_messages (text, 30 days)
    C->>T: chat signal (ids and sha256 only)
    T->>DB: thread_history (last 20 turns)
    T->>A: ask task: turns by id and hash, contextRefs
    A->>DB: Read texts, check each sha256
    A->>A: One model call, turns quoted as data
    A-->>T: Answer and the runs it read
    T->>DB: chat_turns + answer text as wardens:agent
    T-->>P: Reply with Read: and Console: lines
```

An ask gets at most the last 20 turns (`MAX_TURNS`, the ask-input contract's limit). It reads only its own
thread, and the run records and artifacts named in its task's `contextRefs`, through declared read tools.
Anything outside those refs is refused as `out_of_context`. The `Read:` line, naming each run it read and
when, comes from the runs' records, never from the model.

Two points I care about here. First, `chat_turns` is not agent memory: an incident thread spans every agent
that worked on the incident, while long-term memory belongs to one agent. Second, a thread's rows are read
back as untrusted context. The router and agents share one database login, so the database can't stop an
agent from adding a row; the ask quotes every turn as data and checks every text against its hash.

## Across runs: the memory table

Long-term memory is one table, created by migration 0005:

```sql
CREATE TABLE wardens.memory_items (
    agent          text NOT NULL,
    subject        text NOT NULL,
    key            text NOT NULL,
    value          text NOT NULL,
    source         text NOT NULL,
    written_by     text NOT NULL,
    classification text NOT NULL,
    reviewed       boolean NOT NULL,
    expires_at     timestamptz NOT NULL,
    PRIMARY KEY (agent, subject, key)
);
```

One value per agent, subject and key: a newer write replaces the old one. Migration 0008 added row-level
security, because every agent connects with the same `wardens_agent` role:

```sql
CREATE POLICY memory_items_own_agent ON wardens.memory_items TO wardens_agent
    USING (agent = current_setting('wardens.agent', true))
    WITH CHECK (agent = current_setting('wardens.agent', true));
```

The store sets `wardens.agent` on every connection to the agent it serves, and a session without the
setting sees nothing. The console's role has a policy over every row, so people can review; the read-only
reader role behind dashboards can't see the table at all, because subjects can be people.

Agents never touch that store directly. [ADR-0040](/posts/projects/platform-wardens/architecture-decision-records/#adr-0040)
rule 13 puts memory behind the binding: the workflow calls `acts.memory.recall(subject)` and
`acts.memory.remember(subject, key, value)`, and the binding runs each as an activity after checking it
against the manifest. `wardens check-agent` refuses a store in agent code. These are the refusals:

| Reason code | When |
|---|---|
| `memory_not_persistent` | The manifest says `persistent: false` |
| `undeclared_memory_key` | The key isn't one of `memory.items[].key` |
| `memory_classification` | The content is classed above the item |
| `memory_too_large` | The value is over 1,000 characters |
| `memory_scope` | A malformed typed subject, or one outside the item's `scopes` |

The agent never supplies provenance. The binding sets `source` (the run, the task and, if named, an
artifact this run emitted) and `written_by` (the agent's name and version from the worker). A rewrite by
the agent resets `reviewed` to false.

Here is what Stack Author actually remembers, all three items the same shape:

```yaml
memory:
  persistent: true
  items:
    - key: last_cloud
      what: "Per person: the cloud of their last confirmed change, offered as a suggestion in their next conversation"
      store: wardens-state-db memory_items (Postgres, row-level security by agent)
      provenance: Taken in code from a change the person confirmed, never model text
      expiryDays: 90
      classification: Internal
```

The other two are `last_stack` and `last_location`. All three are written in code from a change the person
confirmed, never from what the model said, which closes the obvious poisoning path.

## Unreviewed memory is advice, not evidence

Recall is where memory could quietly change behaviour, so it has the strictest rules:

- Every recalled item goes into the run record's `inputsRead`, with source `memory` and its classification.
  Weeks later you can still see what the agent remembered when it decided.
- In a prompt, recalled items sit in their own `<advisory-memory>` block, each marked reviewed or
  unreviewed, redacted like the rest of the prompt.
- A finding whose evidence cites a memory item the run didn't recall as reviewed is tainted, and guardrail
  point 4 refuses any proposed action built on it (`unreviewed_memory`).
- From a chat thread, an agent may only propose an item (`reviewed: false`, scoped to the thread or
  channel). Review happens in the console.

People review and forget on the console's Memory page or with `wardens memory list|review|forget`. Forget
can remove every item about one subject across all agents, which is the privacy request path. Each change is
an audit event naming the person, with the subject kept only as a digest.

## Everything else the state store keeps

Most of what Wardens persists isn't memory in the prompt sense. It's the record of what happened, and no
agent reads it back into a model unless a person asks a follow-up:

| Table | Kept | Built | Wired |
|---|---|---|---|
| `run_records` | 180 days, 30 for confidential data | Yes | Yes: every run's record, and the source of daily spend |
| `memory_items` | Each item's own expiry | Yes | Yes, for Stack Author |
| `chat_messages`, `chat_turns`, `chat_threads` | 30 days | Yes | Yes, through the router and the consumer |
| `dedupe_claims` | Until the claim expires | Yes | Yes: the console and the ingress consumer |
| `action_claims` | 30 days | Yes | Yes: one claim per act, so a retried act runs once |
| `audit_events` | 365 days, insert-only | Yes | Yes |
| `artifacts` | With an expiry per row | Yes (`PostgresArtifactStore`) | No: nothing uses it yet |

The retention numbers are constants in the framework (180, 30 and 365 days), so changing them is a reviewed
code change. A daily job, `python -m wardens.state.maintenance retention`, deletes what has expired and
exports `wardens.memory.items`, the live items per agent and classification
([Data retention](/posts/projects/platform-wardens/07-data-and-integration/#data-retention-and-deletion)).

The artifacts row explains the playbook's line that the state store is "built, not all wired"
([Phase 0 steps](/posts/projects/platform-wardens/03-product-planning/#phase-0-steps), step 7). When a
follow-up in Slack reads an earlier run's artifacts today, it reads them from Temporal: the agent's own
completed task workflow, its summary and artifacts. The Postgres artifact store exists and is tested, but no
worker writes to it.

## Privacy and data classes

Each memory item has a classification, and it can't be higher than the agent's
`dataClassification.highest`. The store knows four labels, Public, Internal, Confidential and Restricted,
and refuses anything else rather than guessing.
[ADR-0052](/posts/projects/platform-wardens/architecture-decision-records/#adr-0052) adds six data classes
that map onto those four: `public` to Public, `internal` to Internal, `confidential` and `pii` to
Confidential, `phi` to Restricted, with `secret` standing apart because a secret value never reaches anyone
through an agent. For memory, the decision that matters is that PHI is kept by reference with a seven-day
expiry, never in memory.

The thread side follows the same idea. The binding records the highest classification of everything an
`ask` read; when that's above the channel's ceiling (Internal for the four cell channels), the reply posted
is a summary and a console link, whatever the model wrote.
[Privacy and data protection](/posts/projects/platform-wardens/06-security-and-privacy/#privacy-and-data-protection-requirements)
has the wider picture.

## No vector store, on purpose

There are no embeddings and no retrieval in Wardens. The framework's memory note says it plainly: no vector
store until retrieval is a proven need. Past RCAs as a knowledge source are listed as a legitimate future
use, handled as retrieval over reviewed documents rather than as agent memory, and nothing builds it yet.

The closest thing to stored knowledge is the SRE playbooks each agent keeps in `skills/`
([ADR-0057](/posts/projects/platform-wardens/architecture-decision-records/#adr-0057)). They are reference,
not behaviour: no code loads them, and using one in a stage prompt is a reviewed and evaluated change like
any other. Knowledge that changes behaviour goes through a pull request, not through a memory write.

## What isn't done yet

- **The artifact store isn't wired.** Artifacts live in Temporal results, so a follow-up about a run is
  bounded by Temporal's namespace retention (30 days), not by the store's.
- **The incident's task tree is in workflow state,** not the state store. The playbook carries a TODO for it.
- **Retention per classification** for memory, beyond each item's own `expiryDays`, isn't decided.
- **Typed scopes aren't required yet.** `memory.items[].key` and `scopes` are optional in the schema
  (expand, then contract); a key becomes required once every persistent agent declares one.
- **The data-plane rules of ADR-0052 are decided, not built.** No system holds PHI today, so the
  "never in memory" rule has nothing to refuse yet.
- **Retrieval over reviewed documents** is a recorded idea, not a plan.

If I had to put the whole design in one sentence: the run remembers in typed state, a conversation
remembers in its own workflow and by reference in Postgres, and an agent remembers across runs only what
its manifest names, with a source, an expiry and a person who can see and delete it.
