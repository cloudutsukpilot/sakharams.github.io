---
layout: post
title: "How Temporal Works in Platform Wardens: Incidents, Handoffs and a 24-Hour Approval"
date: 2026-12-05 01:20:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Temporal, Durable Execution, Python]
description: "One incident workflow on the router, a child workflow per agent task, manifest-driven retries, and a level 2 approval that waits up to 24 hours."
mermaid: true
image:
  path: /assets/img/projects/platform-wardens/how-temporal-works-in-wardens.webp
  alt: "How Temporal Works in Platform Wardens: Incidents, Handoffs and a 24-Hour Approval - Projects hero image"
---

A Platform Wardens incident can start from a drift scan at 2 am, hand work to a second agent, open a
pull request and then wait until someone wakes up and presses Approve in Slack. Pods get replaced in
between: an image digest bump, a node restart, a rollout of the router itself. None of that is allowed to
lose the incident or run an apply twice. Temporal is what makes that true, and the `wardens` library is
what stops each agent from having to know how. This post walks through how the two fit together, using
the real code.

<!-- more -->

## The short version

Every agent run is a Temporal workflow, every step that touches the outside world is an activity, and a
human approval is a signal with a timer where timeout means deny. That mapping is
[ADR-0004](/posts/projects/platform-wardens/architecture-decision-records/#adr-0004), and it has held up.
What changed since is *where* things run: since the move to one repository per agent
([ADR-0040](/posts/projects/platform-wardens/architecture-decision-records/#adr-0040)), the router is
the only process that hosts the incident workflow, each agent's worker hosts only its own workflows and
activities on its own task queue, and agent code never imports `temporalio` at all.

| Temporal concept | What it is in wardens | Hosted by |
|---|---|---|
| Workflow `wardens.incident` | One per incident (`incident-<correlation id>`), holds the task tree | Router |
| Child workflow `<agent>.task` | One agent's run for one task, root or handoff | That agent's worker |
| Activity `<agent>.<method>` | A stage, a read, an act | That agent's worker |
| Activities `wardens.resolve_capability`, `wardens.plan_handoff` | Registry lookups and handoff checks | Router |
| Workflow `wardens.approve_act` | One per proposed level 2 action | Router |
| Signal `approval` | A person's decision | Sent by the Slack ingress consumer or the console |
| Schedules | A manifest's `schedules[]` | Synced by the agent's worker at start |

## The cluster: Temporal on its own Postgres

Temporal runs self-hosted in the `wardens` cluster from the official Helm chart, with persistence and
visibility on a dedicated Postgres instance (`wardens-db`) that holds two databases, `temporal` and
`temporal_visibility`. The platform side of that is
[ADR-0070](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0070). A few choices in
the Argo CD application are worth calling out:

- **One Temporal namespace, `wardens`, with 30 days of retention.** There's no `default` namespace. The
  30 days matter later: they decide how long a versioning patch has to stay in the code.
- **64 history shards, fixed forever.** Temporal can't change the shard count after the first start, so
  I picked a number that's generous for a homelab and moved on.
- **No Helm hooks.** Argo CD would run them as PreSync, before the database Secret exists. The schema job is
  a plain Job named after the chart version, so an upgrade runs a new one, and `setup-schema` and
  `update-schema` are idempotent.
- **The frontend (gRPC 7233) is reachable only from inside the cluster**, and only from namespaces
  labelled as wardens agents. A NetworkPolicy says so. The UI sits behind Keycloak and is limited to
  admins, because the open-source UI has no read-only mode.
- Images pinned by digest, a restricted security context and a read-only root, as Kyverno enforces
  everywhere else on the platform.

Temporal's database is treated as **resettable**. The agents' records live in a second Postgres,
`wardens-state-db` ([ADR-0077](/posts/projects/cloudutsuk-platform/architecture-decision-records/#adr-0077)),
because on a homelab the usual fix for a broken Temporal is to wipe it, and that must not take the audit
log with it. More on that split at the end.

Workers connect through `wardens.durable.connect`, which uses Pydantic's data converter (every payload is
a typed model) and retries the first connection with backoff. That retry exists because of a real
annoyance: a pod that connected in its first second was sometimes refused before the network policy
covered its new address, and the router used to restart on every rollout.

```python
CONNECT_ATTEMPTS = 6  # 1 + 2 + 4 + 8 + 15 s between them: about 30 s before a worker gives up

for attempt in range(1, attempts + 1):
    try:
        return await Client.connect(target, namespace=namespace,
                                    data_converter=pydantic_data_converter, **kwargs)
    except RuntimeError as exc:
        if attempt == attempts or "Failed client connect" not in str(exc):
            raise
        await asyncio.sleep(min(2 ** (attempt - 1), 15))
```

## One incident, end to end

Here's a drift incident with a handoff to the Change Correlator and a level 2 approval
([ADR-0047](/posts/projects/platform-wardens/architecture-decision-records/#adr-0047)). The approval
workflow is deliberately *not* a child of the incident: it outlives it.

```mermaid
sequenceDiagram
    autonumber
    participant W as Webhook
    participant I as wardens.incident (router)
    participant D as terraform-drift.task (drift queue)
    participant C as change-correlator.task (correlator queue)
    participant A as wardens.approve_act (router)
    participant E as Chat egress
    actor P as Approver
    W->>I: start incident id, REJECT_DUPLICATE
    I->>I: activity resolve_capability
    I->>D: start child workflow
    D->>D: activities: read plan, open draft PR
    D->>A: activity approval_handoff starts approval id
    D-->>I: finding with suggestedHandoffs change.correlate
    I->>I: activity plan_handoff (consent, hops, budget)
    I->>C: start child workflow
    C-->>I: finding: who changed it
    I->>I: one message for the incident, then end
    A->>E: activity chat post: card with Approve and Deny
    E->>P: card in the cell channel
    P->>A: approval signal (via the ingress consumer)
    A->>D: act activity on the drift queue, one attempt
    A->>E: activity chat update: result
```

Steps 1 and 13 are the only places a person or a webhook talks to Temporal. Everything else is commands
in workflow histories.

## The incident workflow lives on the router

Every entry point (the console, the GitHub and Alertmanager webhooks, the Slack ingress consumer,
scheduled incidents) starts `wardens.incident` on the router's queue with the id
`incident-<correlation id>` and Temporal's `REJECT_DUPLICATE` reuse policy. A webhook delivered twice is a
no-op, not two incidents. The router runs from its own image with two replicas, and its rollouts add a pod
before removing one, so the queue always has pollers.

The workflow resolves each task's capability to an agent in an activity (registry reads are I/O, so they
can't be workflow code), then starts the agent's task workflow as a child on *that agent's* queue:

```python
handle = await workflow.start_child_workflow(
    route.workflow,                      # "<agent>.task"
    task,
    id=f"{state.correlation_id}-{task['taskId']}",
    task_queue=route.task_queue,         # the agent's own queue
    result_type=dict,
    execution_timeout=self._child_timeout(route),
    memo={DEFER_MEMO: "deferred"},       # hold the agent's message: one message per incident
)
```

It starts and then awaits rather than calling `execute_child_workflow`, which records the same command,
so an operator's hold can reach a child while it runs. Up to four children run at once by default
(`max_parallel`, capped at 16). Each child's execution timeout is the smaller of what's left of the
incident's deadline and the agent's own `runTimeoutSeconds`. When a child returns a finding with
`suggestedHandoffs`, the router plans each one in `wardens.plan_handoff`: consent from both manifests, the
hop budget, cycles, the level ceiling, and a cost share of whatever the parent and the incident have left.
A refused handoff becomes a line in the incident's message, never a silent drop.

## An agent's run is a workflow it never writes

An agent author writes a plain async function over a `Protocol` of activities. Here's the whole workflow
of `incident-triage`:

```python
class Activities(Protocol):
    async def now(self) -> datetime: ...
    async def kill_switch_engaged(self) -> bool: ...
    async def emit(self, request: EmitRequest) -> list[dict[str, Any]]: ...


async def run(task: TaskContext, acts: Activities) -> RunOutcome:
    if await acts.kill_switch_engaged():
        return RunOutcome(stopped="kill switch engaged")
    now = await acts.now()
    artifacts = await acts.emit(EmitRequest(alert=task.inputs, task_id=task.task_id,
                                            correlation_id=task.correlation_id, now=now))
    return RunOutcome(alert=task.inputs, artifacts=tuple(artifacts))
```

The worker module hands that to an `AgentBinding`, and the library builds two Temporal workflow classes
from it: `define_workflow` for a direct run and `define_task_workflow` for `<agent>.task`, the child the
incident starts. Inside, `acts` is an `ActivityProxy`. Each method call becomes
`workflow.execute_activity("<agent>.<method>", ...)` with the timeout, heartbeat and retry policy filled in
from the manifest, an operator-hold checkpoint before it starts, and an entry in the run record's activity
log after it ends. `acts.now()` never reaches the worker at all: it's answered with `workflow.now()`, so the
agent gets a clock that replays.

The task workflow's first step converts the contract envelope into the agent's input type, in an activity
because validation reads JSON Schema files:

```python
agent_input = await workflow.execute_activity(
    f"{binding.name}.{FROM_TASK}", task,
    result_type=binding.input_type,
    start_to_close_timeout=timedelta(minutes=1),
    retry_policy=RetryPolicy(maximum_attempts=1),
)  # an invalid task never becomes valid
```

## Retries and timeouts come from the manifest

Nobody sets a timeout in agent code. The `limits` rule of `wardens check-agent` fails any
`start_to_close_timeout=`, `execution_timeout=` or `max_attempts=` in an agent's `src/`. The manifest
declares them, under ceilings the framework keeps in `limits.yaml`:

```yaml
limits:
  run:
    runTimeoutSeconds: 300
    activityTimeoutSeconds: 60
  activities:
    kill_switch_engaged: { timeoutSeconds: 15 }
failureBehavior:
  timeout: { response: retry, maxRetries: 2 }
```

The binding turns that into a retry policy, with one rule I care about more than any other: **reads
retry, acts don't, unless the act declares an idempotency key.**

```python
def retry_policy(self, method: str, limits: "AgentLimits | None" = None) -> RetryPolicy:
    opts = self.options_for(method)
    attempts = self.attempts(method, limits) if opts.kind == "read" or self.idempotent(method) else 1
    backoff = retry_backoff(self.manifest, self.timeout(method, limits), ...)
    if backoff is None:
        return RetryPolicy(maximum_attempts=attempts,
                           non_retryable_error_types=[*NEVER_RETRY, *self.non_retryable])
    ...
```

`NEVER_RETRY` lists the errors that won't get better on a second try: a validation error, an open circuit
breaker, a refused tool, an engaged kill switch, a client call outside its bounds, and the non-retryable
classes of the `wardens.errors` taxonomy. An open breaker that Temporal kept retrying would just wait on
itself.

Every agent activity also gets a heartbeat timeout (30 seconds unless the manifest says otherwise), and the
worker side heartbeats at a third of it. A worker that dies is noticed in 30 seconds, not after its
start-to-close timeout, and a cancellation from the kill switch reaches a long activity
through the same heartbeat. A long activity can save `progress(details)` and read `saved_progress()` on
its next attempt instead of starting over.

The framework's own calls have fixed, short policies: capability lookups and handoff planning get 30
seconds and three attempts, chat egress calls 30 seconds and five attempts, audit writes five attempts.

## Level 2: one workflow per action, a signal and a 24-hour timer

When `terraform-drift` wants to merge its own fix, it doesn't wait for the decision inside its run. It
calls `acts.hand_off_for_approval(handoff)`, a framework activity on its own worker starts
`wardens.approve_act` on the router's queue, and the drift run carries on and ends. The approval
workflow's id is a hash of the agent and the action's idempotency key, started with `REJECT_DUPLICATE`, so
the same action is never asked twice and a retried hand-off finds the one already running:

```python
def approval_workflow_id(agent: str, idempotency_key: str) -> str:
    digest = hashlib.sha256(f"wardens-approval\x00{agent}\x00{idempotency_key}".encode()).hexdigest()
    return f"approval-{digest[:32]}"
```

The workflow prepares (the action is level 2 in the agent's catalog, the target is in its domain, the
artifact hasn't expired), sends the card through the chat egress worker, and waits. The wait is a
`wait_condition` on the list of signalled decisions with a timeout of whatever is left before expiry:

```python
while True:
    remaining = request.expires_at - workflow.now()
    if remaining <= timedelta(0):
        break
    try:
        await workflow.wait_condition(lambda: len(decisions) > seen, timeout=remaining)
    except TimeoutError:
        break
    while seen < len(decisions):
        decision = decisions[seen]
        seen += 1
        reason = invalid_reason(request, decision)
        if reason:
            await audit("approval.denied", request, decision.approver, ignored=True, reason=reason)
            continue
        ...
await audit("approval.expired", request, framework)   # timeout = deny
```

The signal handler only appends; it never trusts the decision. `invalid_reason` checks it's bound to
the same action, target, parameter hash and change-summary hash the approver saw, that it came from a
person in an approver group, and before expiry. An invalid press is audited and the wait goes on. The
wait is at most 24 hours (`APPROVAL_WAIT_MAX`) or the artifact's own expiry, whichever comes first, and the
workflow's run timeout is that plus four hours of room to act and report.

On approval the act runs **on the agent's queue, once**:

```python
return await workflow.execute_activity(
    f"{handoff.agent}.{handoff.act}",
    args=[approved, guard],
    task_queue=prepared.act_queue,
    start_to_close_timeout=ACT_TIMEOUT,            # 30 minutes
    schedule_to_close_timeout=ACT_SCHEDULE_TIMEOUT, # 2 hours: the worker is down this long, it fails
    retry_policy=_ONCE,
)
```

On the agent's worker, the binding checks the kill switch again (failing closed), claims the act's
idempotency key, and the act re-checks its target, so an apply never runs against a pull request that
changed after the card was shown. The playbook's [first level 2 go-live](/posts/projects/platform-wardens/13-deployment-and-go-live/#the-first-level-2-go-live)
covers the policy side.

## Determinism, and how the library holds agents to it

Temporal replays workflow code from history, so that code must make the same decisions every time. The
library doesn't trust anyone to remember that. It enforces it in four layers:

1. **Temporal's sandbox.** Every worker built with `create_worker` runs workflows in
   `SandboxedWorkflowRunner`. Only pure modules pass through (`pydantic`, `wardens`, and whatever an agent
   lists in `passthrough`, typically its own state models and `yaml`).
2. **No `temporalio` in agent code.** `check-agent`'s `model-stages` rule fails an import of `temporalio`
   (and of `pydantic_ai`, `openai`, `anthropic`). Agents reach the few workflow APIs they need through
   `wardens.durable`.
3. **No time, I/O or model calls in workflow code.** The clock is `acts.now()`; config reads, registry
   lookups and schema validation are activities; spans are built after the fact in activities with
   recorded times, never in workflow code. Limits are read when the workflow class is defined at import,
   never inside a run.
4. **A model stage is read-only.** The `stage-acts` rule fails any act method that runs a model stage.
   The activity is the checkpoint: a retried activity repeats its stage, and a model doesn't answer the
   same way twice, so a write inside one could differ on retry.

My favourite example is in the router. Team-chat threads are behind a feature flag, and a flag read in
workflow code would make the commands depend on the worker's environment. So with the flag off, every
incident still makes one `wardens.thread_open` activity call, which answers "no thread". Whether an
incident has a thread is then a fact in its history, and flipping the flag while incidents run never
changes what a replay expects.

## Versioning across wardens releases

Agents release on their own schedule and pin a `wardens` version, so at any moment the router and six
agent workers can be on different framework versions. Two mechanisms handle that.

**Patches for workflow code.** A change to the commands a running workflow issues goes behind
`workflow.patched("<id>")`. The incident workflow has seven of its own, one per change: parallel children,
budgets, limits, Continue-As-New, thread posts, needs, thread carry. Agent code gets the same thing
without importing Temporal:

```python
def patched(patch_id: str) -> bool:
    if not workflow.in_workflow():
        return True                 # unit tests run the new code
    return workflow.patched(patch_id)
```

`terraform-drift` uses it for its level 2 path (`level_two = patched(LEVEL_TWO)`). A patch can be
removed once no run older than it can still be open, which is the namespace's 30-day retention. To prove
nothing slipped through, `wardens.durable.replay` replays recorded histories against today's code in the
same sandbox the worker uses. The framework keeps 28 recorded histories in its tests, one per workflow
shape, and each agent's CI replays its own, so a `wardens bump` pull request fails if the new release
would replay an old run differently.

**Measured versions for the router.** Each worker's Temporal build id is set from the installed wheel:
`wardens=<version>;agent=<name>@<manifest version>;caps=...`. The router reads it from the pollers on each
agent's task queue (`DescribeTaskQueue`, pollers seen in the last three minutes, cached for 30 seconds)
and compares it with its own version. Same minor is `current`, one behind is `warning` (routed and
alerted), two behind is `refused` with reason `framework_version` until the agent's bump is deployed.
During a rollout the oldest live worker counts. I don't use Temporal's worker versioning to route by build
id; the build id is only a measurement, and patching does the compatibility work.

## Scale to zero and cold starts

Two different things scale to zero here, and Temporal treats them differently.

**Agent workers.** Each agent's Deployment has one replica, and zero is the last layer of its kill switch.
With no worker polling, Temporal simply holds the task. The router sees the agent as `absent` and still
routes to it; the child waits on the queue until a worker appears or its execution timeout (the
incident's deadline, or the agent's `runTimeoutSeconds`) ends it. For level 2 acts the waiting is bounded
separately: the act's two-hour schedule-to-close timeout fails it rather than letting it run hours late.
Autoscaling workers on queue backlog is in the framework's design, but not on the homelab.

**Models.** The homelab chat model scales to zero on the GPU host, so its first request after a quiet spell
can take minutes. That's an activity concern, not a workflow one: the stage's request timeout fires, the
stage takes its deterministic fallback, and its failure reason says the model was likely asleep, not
"model unavailable". Cold-start timeouts count towards the model's circuit breaker.

## Long runs: hold, resume and Continue-As-New

An operator can **hold** a run or a whole incident with a signal. The binding waits before the next
activity starts, a hold on an incident covers its children, it escalates to the owner at its maximum
hold, and the kill switch still wins. Past Temporal's history threshold
(`is_continue_as_new_suggested()`), the incident starts no new child, lets the running ones finish, and
continues as a new run with the same workflow id, carrying its task tree, budgets, held messages and
thread state in a typed `IncidentCarry`. Conversations do the same with a `ConversationCarry`.

## What Temporal gives, and what the state store adds

| Need | Temporal | `wardens-state-db` |
|---|---|---|
| Resume after a crash, retries, timers | Yes | No |
| Durable approval wait | Signal plus timer | Audit events for each step |
| How long it's kept | 30 days, resettable | Run records 180 days (30 for confidential data) |
| Tamper evidence | No | Hash-chained, insert-only audit log |
| Exactly-once side effects | No (at-least-once activities) | Idempotency claims per act and per message |
| Duplicate triggers | Workflow id reuse policy | Dedupe claims with a cooldown |
| Kill switch | Cancels running workflows | The switch itself, read before every act |
| Memory across runs | No | Per-agent rows, row-level security |
| Chat text | Never: ids and hashes only | Kept by reference |

Temporal's history is how a run survives; it isn't the record of what happened. That's the run record and
the audit log, and they're written by activities into a database I don't wipe. The playbook's
[resilience table](/posts/projects/platform-wardens/05-technical-architecture/#resilience-and-disaster-recovery)
has the failure modes this covers.

## What isn't done yet

- **An agent that stops answering still holds an incident until its timeout.** An agent-availability
  circuit breaker is proposed, not built.
- **The "asleep" wording isn't model-aware yet.** The decision is a per-model `scalesToZero` setting; until
  it's built, any cold timeout says the model was likely asleep.
- **Workers don't autoscale.** One replica per agent, two for the router. KEDA on queue backlog is design
  only.
- **No WAL archiving for Temporal's database.** It's dumped nightly, so up to a day of history can be lost.
  That's acceptable for a resettable store, less so outside the homelab.
- **The restore drill of the state databases hasn't run.**
- **Temporal's retry policy has no jitter.** Activity retries are plain exponential backoff; the jitter
  lives in the library's HTTP transport instead. With one replica per agent that hasn't mattered.
