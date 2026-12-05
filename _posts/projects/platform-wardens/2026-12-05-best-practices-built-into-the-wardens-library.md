---
layout: post
title: "Best Practices Built Into the wardens Library, Module by Module"
date: 2026-12-05 01:30:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Python, AI Agents, Guardrails, Reliability]
description: "Fail closed, retries with jitter, redaction, schema checks, idempotent acts: where each practice lives in the wardens library and what's still missing."
image:
  path: /assets/img/projects/platform-wardens/best-practices-built-into-the-wardens-library.webp
  alt: "Best Practices Built Into the wardens Library, Module by Module - Projects hero image"
---

Every Platform Wardens agent lives in its own repository and installs the same `wardens` wheel. That
split only works if the practices I care about (timeouts, redaction, idempotent acts, a kill switch that
fails closed) live in the library and not in a checklist each agent author is meant to remember. A rule
in a wiki gets skipped on a Friday; a rule in the binding doesn't. This post goes through the library
module by module: what each one enforces, how the code does it, where to look, and where it falls short.

<!-- more -->

## The summary

| Module | Main practice | How it's enforced |
|---|---|---|
| `registry` | Only reviewed, approved agent versions are routable | Schema plus cross-field checks, signed approvals, last good read kept |
| `routing` | Unsure means a person, never the closest agent | Rules first, a threshold, every classifier failure escalates |
| `handoff` | Consent from both sides, limits only narrow | `plan_child_task` checks before a child exists |
| `durable` | Crash-safe runs, reads retry, acts don't | Manifest-driven retry policies, heartbeats, patches, replay tests |
| `guardrails` | Code decides what an agent may do, not the model | Pure checks at four points, fail-closed kill switch, hash-chained audit |
| `llm` | No provider credentials or SDKs in agents | `stage(...)` builds every model call: redaction, budget, limits, fallback |
| `mcp` | External systems only through the gateway | Grants, pinned tool definitions, bounds, act scope |
| `clients` | One transport with the platform's rules | Bounds, breaker, timeouts, retries with jitter, size cap, redacted spans |
| `state` | Records outlive Temporal, claims are atomic | Postgres with one role per writer, `ON CONFLICT` claims |
| `telemetry` | One trace per incident, secrets never leave | Deterministic span ids, two-layer redaction, JSON logs |
| `notify` and chat | A retry never sends twice | Claim per key and channel, a single egress holding the bot token |
| `eval` | Promotion needs measured evidence | Gate on regressions, calibrated judges from another model family |
| `errors` and `tools` | A failure says what the caller can do | Five-class taxonomy, pinned tool definitions |
| `check`, `release`, CLI | The rules above can't be skipped | `check-agent` in every agent's CI, `release check`, `wardens bump` |

## Registry: only what was reviewed runs

`wardens.registry` reads agents from one registry directory, `<agent>/<version>/manifest.yaml` plus its
schemas, samples and accepted eval report, published to the private deploy repository
([ADR-0042](/posts/projects/platform-wardens/architecture-decision-records/#adr-0042)). 
- **Validate before trust.** Every manifest is checked against the manifest schema and the registry's
  cross-field rules. An agent is routable only in the shadow, promote and operate stages, and never while
  quarantined.
- **Risk-raising changes need a signed approval.** `risk_diff(old, new)` lists what a new version raises
  (a new act tool, a higher level, a wider bound). Such a version needs an `approval.json` signed with an
  ECDSA P-256 transit key that never leaves OpenBao, approved by someone in the cell's reviewer group. A
  version without it is refused with `approval_missing` and isn't routable
  ([ADR-0048](/posts/projects/platform-wardens/architecture-decision-records/#adr-0048)).
- **Keep the last good read.** The router's `LiveRegistry` re-reads the directory every 30 seconds, and
  when a new read can't be parsed or is refused it keeps the one it had.

Pointer: `wardens/registry/approval.py`.

The honest gap: self-approval with a written reason is allowed today, because I'm the only reviewer. The
two-person rule is one flag away (`WARDENS_APPROVAL_TWO_PERSON=true`), and off.

## Routing: unsure goes to a person

`wardens.routing` follows [ADR-0029](/posts/projects/platform-wardens/architecture-decision-records/#adr-0029):
allowlisted alert labels map to a capability by rule first, and only what no rule matched goes to a model
classifier. Candidates are routable agents only, and a choice below the confidence threshold, or "none",
goes to a person.

- **Failure is an escalation.** The classifier runs in an activity that turns any failure (timeout, bad
  output, outage) into "escalate", so a model outage reaches a person the same way an unsure answer does.
- **No price, no start.** The router refuses to start if `routing.yaml` has no price for its model,
  because the per-classification cost limit can't be enforced without one (`require_price`).

Gap: the threshold is still a placeholder, so today every unmatched request escalates. Domain
supervisors from [ADR-0002](/posts/projects/platform-wardens/architecture-decision-records/#adr-0002)
aren't built.

## Handoff: consent on both sides

`wardens.handoff.plan_child_task` runs every check before a child task exists: the source's manifest must
list the capability in `handoffs.mayRequest`, the target's `acceptsHandoffs.from` must admit the source,
the target's data classification must be at least the source's, and the suggestion's inputs must
validate against the target's input schema. Then the hop budget, cycles, deadline and a level ceiling
that can only narrow.

There's no central list of allowed pairs; consent lives in the two manifests, and `check-agent`'s
`handoffs` rule catches a mismatch in CI. The incident also caps breadth: `maxSuggestionsPerFinding` and
`maxTasks`, from the root task's constraints under the framework's ceilings.

## Durable execution: crash-safe by default

The [Temporal post](/posts/projects/platform-wardens/how-temporal-works-in-wardens/) covers this in
depth, so here are only the practices:

- **Reads retry, acts don't** unless the action declares an idempotency key. `AgentBinding.retry_policy`
  gives an act one attempt otherwise, and errors that won't improve on retry are non-retryable.
- **Every act is idempotent by a claimed key.** The key is a sha256 of the workflow id, agent, method and
  the declared key parameters. The binding claims it before acting; a claim with a recorded result
  returns that result, and a claim without one runs the action's read-only guard first.
- **Heartbeats on every activity**, and **versioning** with `patched(...)` plus replayed histories.

Pointer: `wardens/durable/binding/idempotency.py`.

## Guardrails: the model never decides what's allowed

`wardens.guardrails` holds the checks
[ADR-0007](/posts/projects/platform-wardens/architecture-decision-records/#adr-0007) and
[ADR-0011](/posts/projects/platform-wardens/architecture-decision-records/#adr-0011) describe. Points 1 and
4 (`check_submission`, `check_action`) are pure functions with no I/O, so they run the same in a workflow
and an activity: the action is in the catalog, at its catalog level, within the task's and the
framework's ceiling (level 2), its target is in the agent's domain, and it matches the task's capability.

- **Point 2 checks every tool call** against the manifest
  ([ADR-0019](/posts/projects/platform-wardens/architecture-decision-records/#adr-0019)): undeclared tool,
  an act tool called by a model, undeclared parameters, values outside `bounds`. In a chat run two more
  refusals apply: a tool that needs a person's credential, and a record id outside the task's context.
- **The kill switch fails closed.** Reading it is the whole practice:

```python
async def is_engaged(switch: KillSwitch, agent: str | None = None) -> bool:
    """True if engaged or unreadable: fail closed."""
    try:
        state = bool(await switch.engaged())
    except Exception:  # any failure to read the switch counts as engaged
        state = True
```

  Engaging it also cancels every running workflow of the agent, and only `killSwitch.operators` from
  the manifest may flip it.
- **The audit log is tamper-evident.** Each event carries the SHA-256 of the previous one, and in Postgres
  the agent role may only insert and read audit events. See the playbook's
  [audit logging](/posts/projects/platform-wardens/06-security-and-privacy/#audit-logging).
- **Approvals are bound to what was shown.** `invalid_reason` refuses a decision for a different
  parameter hash or change-summary hash, after expiry, from a non-person, or from someone outside the
  approver groups ([ADR-0047](/posts/projects/platform-wardens/architecture-decision-records/#adr-0047)).
- **Circuit breakers per agent and dependency**: after consecutive failures, calls fail fast with
  `CircuitOpen` and stages take their fallback.
- **Daily budgets per agent and per cell** ([ADR-0020](/posts/projects/platform-wardens/architecture-decision-records/#adr-0020)),
  checked again at the start of every run on the agent's worker, with LiteLLM key budgets as the hard
  stop if the check itself fails.

Gaps: the breakers live in process memory, so each replica learns on its own. The ownership map is mostly
placeholders. The production stores for the switch and audit log on Azure are open; the homelab uses
Postgres.

## Model access: one way in

`wardens.llm` is the only module that builds a model
([ADR-0018](/posts/projects/platform-wardens/architecture-decision-records/#adr-0018)). The provider comes
from configuration (`model_from_env`), so moving an agent between the homelab's LiteLLM gateway and Azure
is a setting. Keys come from the secret store through the environment, and a placeholder counts as unset.

Agents declare each model stage once with `stage(...)`, and the library does the rest on every run:

- **Redaction before the model sees anything**: the agent's own `redact` function, then the library's
  secret patterns. A stage without `redact` on an agent whose data is above public refuses to run.
- **Budget as a limit.** The run's remaining cost becomes the call's token limit; with nothing left the
  stage takes its fallback without calling the model.
- **Limits from the manifest**: requests, tool calls, per-request timeout and output tokens, under the
  framework's ceilings. The third identical tool call is refused (`repeated_call`).
- **A deterministic fallback on any model failure**, with the reason recorded.
- **The gateway joins the trace**, and above Internal it logs the call without prompt or completion.

Enforcement in agent repositories is `check-agent`'s `model-stages` rule: no `pydantic_ai`, `openai` or
`anthropic` import. Gap: content-safety checks and logical model profiles aren't built.

## MCP client: the only way out

Since [ADR-0051](/posts/projects/platform-wardens/architecture-decision-records/#adr-0051), agent code
reaches external systems through MCP servers behind the gateway, and `wardens.mcp.McpClient` is how
deterministic code does it:

- **Grants first.** The tool must be granted in the manifest, or it's `ToolNotGranted` and nothing is sent.
- **Pinned definitions.** The gateway's definition of a tool must match the hash pinned in the manifest,
  checked once per client, so a server that quietly rewords a tool description is refused.
- **Bounds and parameters** checked by guardrail point 2 before the call.
- **Act tools only inside an act's activity**, with the kill switch read before the call.
- **One JSON log line per call**, with the decision and latency.

The [MCP tool platform](/posts/projects/platform-wardens/05-technical-architecture/#the-mcp-tool-platform)
covers the gateway side.

## Clients: the transport with the rules in it

`wardens.clients` predates the MCP rule and is still in use. Every request through its shared transport
goes through the same six steps: bounds (host, repository, subscription or namespace) before anything is
sent; writes only inside an act's activity with the kill switch read; a breaker; timeouts (30 seconds by
default, connect at most 10); retries; a 10 MiB response cap read in chunks; and an `http` span with
`Authorization` and other secret headers masked.

The retry is where the jitter lives:

```python
@staticmethod
def _backoff(attempt: int) -> float:
    return min(BACKOFF_CAP, BACKOFF_BASE * 2**attempt) * (0.5 + random.random() / 2)  # jitter
```

Only what surely wasn't served is resent: a 429 or 503 on any method, and a transport error only for
idempotent methods. `Retry-After` is honoured up to a maximum wait, and a GitHub 403 with no rate limit
left counts as a 429.

Gap: the `external-access` rule that flags direct client use against ADR-0051 runs in report mode (a
warning), so an agent can still pass CI with a direct client and a `directAccess` entry.

## State: records that outlive Temporal

`wardens.state` picks Postgres when `WARDENS_STATE_DSN` is set, else local stores for tests. The practices:

- **The framework owns the schema**: numbered migrations, each in its own transaction, applied by a job as
  the owner role. Agents get a role that can't update or delete audit events.
- **Claims are one statement**, so two replicas can't both win:

```sql
INSERT INTO wardens.dedupe_claims (fingerprint, task_id, until) VALUES (%s, %s, %s)
ON CONFLICT (fingerprint) DO UPDATE SET task_id = EXCLUDED.task_id, until = EXCLUDED.until
WHERE wardens.dedupe_claims.until <= %s RETURNING task_id
```

- **A run record is written once.** A retried activity inserts the same run id and changes nothing. If
  Postgres is down the sink writes a local file, logs an error, counts a fallback metric and an alert
  fires, so a database restart never costs a finished run its outcome.
- **Memory has row-level security per agent** and is reached only through `acts.memory`, with keys the
  manifest declares.

Gap: the restore drill of the state databases hasn't run.

## Telemetry: one trace, nothing secret

- **One trace per incident without passing context.** The trace id is the correlation id and every
  framework span id is the first 8 bytes of `sha256("<kind>:<correlation id>:<key>")`, so the console, the
  router and agent workers write spans that join into one tree. Spans are built after the fact in
  activities, never in workflow code. See [distributed tracing](/posts/projects/platform-wardens/14-operations-and-observability/#distributed-tracing).
- **Redaction in two layers.** Secrets by key name and value shape (tokens, keys, connection strings, SAS
  signatures, private keys) always; extra keys per data classification from `redaction.yaml`. Outputs on
  spans are a size, a hash and, at Internal or below, a redacted excerpt.
- **JSON logs with the run's ids**, set up once by `configure()`. `check-agent`'s `logs` and `traces`
  rules fail an agent that prints, configures logging or builds its own spans.

## Notify and team chat: a retry never sends twice

`wardens.notify` sends findings and approval cards. A notification never fails a run, a placeholder
channel is skipped and logged, and webhook URLs are secrets read from the environment, never the config
file. The webhook channel is careful about duplicates: it resends only a 429, a 503 or a connection that
never opened. A timeout after the request went out is reported as failed and **not** resent, because the
message may be there. On top, the Notifier claims one key per message and channel, so a retried activity
skips what was recorded as sent.

Team chat ([ADR-0041](/posts/projects/platform-wardens/architecture-decision-records/#adr-0041)) goes
further. One chat egress worker is the only process holding the Slack bot token. Every post carries a
deterministic key (`<thread id>:<event key>`): the egress claims it before posting, and when a claim has
no recorded result it looks for its own message with that key first, refusing to post blind if the read
fails. Content is filtered at the egress (redaction, the channel's classification ceiling, mentions,
links, length) whatever the caller sent. A person's message reaches the thread workflow as ids and a
hash, never the text, so chat text stays out of Temporal history. The generated `<agent>.ask` is level 0
and read-only.

## Eval: no promotion without evidence

`wardens.eval` and `wardens eval run` gate each agent's changes against its accepted report
([ADR-0039](/posts/projects/platform-wardens/architecture-decision-records/#adr-0039)):

- **An unmeasured threshold blocks promotion**; it never passes by default.
- **Judges come from another model family** than any model the agent uses, and a judged measure counts
  only while its agreement with people's scores stays at or above 0.8 over the last 30 days with at
  least 10 samples.
- **Only real, owner-confirmed cases count toward promotion.** Synthetic and unlabelled cases are shown
  with a warning, never silently mixed in.
- **A wrong verdict from production blocks promotion** until it's turned into a case or dismissed with a
  reason.

The nightly run is described in [accepted reports and the nightly run](/posts/projects/platform-wardens/10-quality-assurance/#accepted-reports-and-the-nightly-run).

## Errors and tools: say what the caller can do

`wardens.errors` has five classes named for the caller's next move: `Retryable`, `InvalidInput`,
`NotFound`, `PermissionDenied` and `Fatal`. In a model stage, `InvalidInput` and `NotFound` go back to the
model as a structured retry with a hint; the others end the stage in its fallback, and an unclassified
exception's text never reaches the model. In an activity, Temporal retries `Retryable` with the
manifest's backoff and treats the rest as non-retryable.

`wardens.tools.ToolSet` makes local model tools safe to describe: each needs a description and one per
parameter, and its definition is pinned by hash in the manifest, so a reworded description is a manifest
change that re-runs the evals. A stage gets at most 13 tools.

## check-agent, release and bump: rules that can't be skipped

None of this would hold if an agent could just not use it. `wardens check-agent` runs in every agent's CI
and fails on the shortcuts: importing `temporalio`, `httpx`, `boto3` or a model SDK; setting a timeout or
retry count in code; building a JSON Schema validator, a memory store or a span; running a model stage
inside an act; suggesting a handoff the manifest doesn't request. It also checks supply chain: the
`wardens==` pin and the Dockerfile's base image digest agree, and `uv` only takes releases at least 14
days old.

On the framework side, `wardens release check` diffs the contracts against the last release and treats a
tightening (something the old schema accepted and the new one refuses) as breaking: it must be in the
CHANGELOG and ship as a major version. `wardens bump` moves an agent's pin, image digest and lock file
together, refuses a major bump without `--allow-major`, and opens the pull request, where the agent's
replay tests catch a release that would break runs in flight. See
[versioning and release notes](/posts/projects/platform-wardens/12-cicd-and-release-management/#versioning-and-release-notes).

## What isn't done yet

- The routing threshold is a placeholder: every request no rule matches goes to a person.
- Domain supervisors, content-safety checks, logical model profiles and cross-agent eval scenarios.
- Circuit breakers are per process; an agent-availability breaker in the router is only proposed.
- The router doesn't check its kill switch or daily budget before classifying a finding's needs; the cost
  only counts at the next check.
- `external-access` is a warning, not a failure, so ADR-0051 is enforced by review as much as by code.
- Redaction labels and the ownership map are mostly placeholders until the organisation's labels are
  decided.
- Self-approval is allowed while there's one reviewer.
- The restore drill of the state databases hasn't run, and run records can lose up to a day on a restore.
- Chat's open-thread cap, daily digest and Teams support are still to come.
