---
layout: post
title: "How Cost and Budget Limits Work in Platform Wardens: From a Manifest Line to a Token Limit"
date: 2026-12-05 01:00:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, AI Agents, Cost, LiteLLM, Guardrails]
description: "Where a Wardens agent declares its budget, how each model call is priced and capped, and what happens when a run or a day runs out of money."
mermaid: true
image:
  path: /assets/img/projects/platform-wardens/how-cost-and-budget-limits-work-in-wardens.webp
  alt: "How Cost and Budget Limits Work in Platform Wardens: From a Manifest Line to a Token Limit - Projects hero image"
---

Every Wardens agent runs on a local model that costs nothing per token, and every one of them still has a
cost ceiling. That sounds like theatre until you picture the day an agent moves to a paid endpoint, or a
multi-agent incident fans out into a dozen runs that each call a model in a loop. I wanted the limit to be
in place and tested long before that day, so in Wardens cost is a limit the library enforces, not a number
someone reads on a dashboard afterwards. This post follows one dollar figure from the agent's manifest down
to the token limit on a single model call, and back up to the alert that fires when a day's budget is spent.

<!-- more -->

## Where a budget is declared

Each agent declares its budget in `manifest.yaml`, next to its models. The schema requires all three
fields and refuses a zero:

```yaml
# warden-terraform-drift, manifest.yaml
costCeiling:
  perRunUsd: 0.50
  perDayUsd: 20
  onReach: degrade-to-alert       # stop | degrade-to-alert | escalate
```

`perRunUsd` bounds one run, `perDayUsd` bounds the agent's spend per UTC day, and `onReach` says what
happens when the day's money is gone. There is no monthly figure anywhere: budgets are per run and per
UTC day, and they roll at midnight UTC.

The real numbers today, from the agents' manifests:

| Agent | Per run | Per day | On reach | Calls a model |
|---|---|---|---|---|
| terraform-drift | 0.50 | 20 | degrade-to-alert | Yes: classify, recommend, chat follow-ups |
| stack-author | 1.00 (one whole conversation) | 10 | stop | Yes: every chat turn |
| cicd-triage | 0.10 | 3 | degrade-to-alert | Yes: one explain stage |
| log-analysis | 0.05 | 0.5 | degrade-to-alert | Yes: one explain stage |
| incident-triage | 0.05 | 2 | degrade-to-alert | No, deterministic so far |

All figures are USD. Two more places narrow a run further. An entry point carries a `costLimitUsd` for the
tasks it starts (0.50 for drift's schedule and dispatch, 1.00 for the console chat, 0.25 for a Slack
request), and a task's limit can only go down from the manifest's. An agent with team chat on also declares
`interaction.chat.budgetUsd`, the most one follow-up question may spend: 0.05 for terraform-drift. The
router's own classifier has no manifest, so its budget lives in `routing.yaml`: 0.02 per classification and
1.00 per day.

`onReach` defaults to `stop` when a manifest leaves it out. The function says so in one line:

```python
def on_reach(manifest: Mapping[str, Any]) -> BudgetOutcome:
    """The manifest's `costCeiling.onReach`; a manifest without one stops (fail closed)."""
```

## Pricing a model nobody bills you for

Every model call on the homelab goes to `qwen3.6-35b-a3b` on the GPU cluster, through LiteLLM. Nobody sends
an invoice for it. If I priced it at zero, every ceiling above would be decoration, so the agents that call
it price it at what the nearest Azure model would cost:

```yaml
# config/prices.yaml (terraform-drift, stack-author, cicd-triage)
prices:
  qwen3.6-35b-a3b: {inputPerMillion: 0.275, outputPerMillion: 2.20}  # Azure-equivalent: gpt-5-mini, DataZoneStandard
  gpt-5-mini:      {inputPerMillion: 0.275, outputPerMillion: 2.20}  # DataZoneStandard, Azure price sheet
```

That's an estimate, not a bill, and the
[capacity and cost section of the playbook](/posts/projects/platform-wardens/14-operations-and-observability/#capacity-and-cost-monitoring)
says so. The payoff is that a run which calls the model shows a realistic non-zero cost, and the day an
agent moves to a paid deployment the numbers don't change shape.

Two rules keep the prices honest. A worker refuses to start with a model its prices don't list:

```python
def require_price(model: str, prices: Mapping[str, tuple[float, float]]) -> None:
    if model != "unavailable" and model not in prices:
        raise UnpricedModelError(
            f"no price for model {model!r} (priced: {priced}): add it to the agent's "
            "config/prices.yaml, or its cost ceiling can't be enforced"
        )
```

And a cost is never guessed. `call_cost` returns `None` for a model with no price rather than inventing a
figure, and a model priced at exactly zero gets only the stage's request limit, with no token limit at all.
The framework's design note describes that zero-price path for self-hosted models; in practice the homelab
agents chose the Azure-equivalent price instead, so their ceilings bite.

The gateway prices the same model differently. LiteLLM's config prices `qwen3.6-35b-a3b` as gpt-oss-120B,
0.15 in and 0.60 out per million tokens. So the library's figure is the more cautious of the two, which is
the right way round: the library stops first, and the gateway is the backstop.

## From a dollar figure to a token limit

Pydantic AI has its own `cost_limit`, but it needs its own price data, which doesn't know an Azure
deployment name, let alone a homelab alias. So `wardens.llm` turns the money left into a token limit itself:

```python
def usage_limits(*, remaining_usd, model, prices, request_limit=None, tool_calls_limit=None) -> UsageLimits:
    if remaining_usd <= 0:
        raise CostCeilingReached(f"no budget left for a model call (remaining {remaining_usd} USD)")
    price = prices.get(model)
    if price is None:
        warnings.warn(UnpricedModelWarning(...))
        return UsageLimits(request_limit=request_limit, tool_calls_limit=tool_calls_limit)
    if max(price) == 0:  # a free (self-hosted) model: only the request limit applies
        return UsageLimits(request_limit=request_limit, tool_calls_limit=tool_calls_limit)
    # conservative: every token at the dearer rate
    tokens = int(remaining_usd / max(price) * 1_000_000)
    return UsageLimits(request_limit=request_limit, tool_calls_limit=tool_calls_limit,
                       total_tokens_limit=max(tokens, 1))
```

Every token is counted at the dearer of the two rates, output. For a fresh drift run with its full 0.50,
that works out to 0.50 / 2.20 per million, about 227,000 tokens. It overestimates the cost of input-heavy
calls, and I'm fine with that: a limit that is slightly too tight takes a fallback, while one that is too
loose spends money.

The budget isn't fixed per stage. The binding opens a `RunBudget` around every activity, seeded with the
task's `costLimitUsd` and what the run's earlier activities spent (the workflow sums `ModelCall.cost_usd`
from what each activity returned). Each call is charged as it ends, so the next stage in the same activity
sees less:

```python
@dataclass
class RunBudget:
    limit_usd: float
    spent_usd: float = 0.0
    prices: Prices | None = None

    @property
    def remaining_usd(self) -> float:
        return max(round(self.limit_usd - self.spent_usd, 6), 0.0)
```

A run with nothing left doesn't call the model. The stage raises `CostCeilingReached` internally and takes
its deterministic fallback, which every model stage must have. For terraform-drift that means every
attribute is classified `unknown` and becomes "investigate"; the proposal kind never depends on the model in
the first place.

## Four budgets and a backstop

The per-call limit is the innermost of four, with LiteLLM as the outer stop. This is how a run passes
through them:

```mermaid
flowchart TD
    A[Task arrives with costLimitUsd] --> B{Point 1: within<br/>costCeiling.perRunUsd?}
    B -- no --> R1[Refused at submission]
    B -- yes --> C{"Start of run: today's UTC spend<br/>vs perDayUsd and cell budget"}
    C -- within --> D[Run with its full budget]
    C -- "reached, stop" --> R2[Rejected: budget-exhausted]
    C -- "reached, escalate" --> R3[Rejected and the team is told]
    C -- "reached, degrade-to-alert" --> E[Run with a budget of 0]
    C -- "store unreadable" --> U[Run anyway, counted unchecked]
    D --> F{Stage: money left?}
    E --> G[Every stage takes its fallback]
    F -- yes --> H[Token limit from remaining USD]
    F -- no --> G
    H --> I[LiteLLM key: perDayUsd + 10% per day]
    I -- over --> G
    I -- ok --> J[Call charged to the run]
```

| Budget | Where it's checked | On reach |
|---|---|---|
| Per model call | `wardens.llm.stage`, from the activity's `RunBudget` | The stage takes its fallback |
| Per run | Point 1 at submission, then every call | The rest of the run is deterministic |
| Per incident, across agents | The incident workflow, at each handoff | The handoff is refused (`incident_budget` or `cost_share`) |
| Per agent per day, per cell per day | Start of every run, point 1 in the console, each handoff | The manifest's `onReach` |
| Gateway | LiteLLM, on every request | The call is refused; the stage falls back |

The incident budget is the one that matters for multi-agent work. The root task's `costLimitUsd` is the
incident's money, each child's actual cost comes back on `ChildResult.cost_usd` as a running total, and a
child gets its `cost_share` of whichever is smaller, what its parent has left or what the incident has left.
A task still running counts at its whole limit. That rule is there because a fan-out can cost many times a
single chat, and a per-run ceiling alone won't see it.

The daily check reads today's spend from the run-record store, one SQL sum over `wardens.run_records` since
midnight UTC. Every replica of every worker reads the same table, so there's no per-process counter to drift
apart. A run counts when its record is written, so a run still in flight isn't in today's figure; the
per-run ceiling bounds what it can add.

The gateway key is set by a host script: `max_budget` is the agent's `perDayUsd` plus 10%, with
`budget_duration: 1d`. It never decides anything on a good day. It's there for the day the library's own
check has a bug.

## What happens when the money runs out

It depends on which budget, and I tried to make each answer boring:

- **A stage runs out:** it takes its deterministic fallback and the run carries on. A stage never raises for
  a model problem, and the run record marks the call `outcome: fallback` with the reason.
- **The day runs out, `onReach: stop`:** the run is recorded as `rejected` with
  `terminationReason: budget-exhausted`. stack-author uses this: half a conversation without a model is
  worse than none.
- **`escalate`:** the run is refused too, and the agent's team gets an escalation.
- **`degrade-to-alert`:** the run goes ahead with a budget of 0. No model call, every stage on its fallback,
  the decision recorded and counted, which alerts. Most agents use this, because a drift report without
  the model's rationale is still a drift report.

The one place this fails open is deliberate. If the budget check can't read the store, the run goes ahead
and counts `unchecked`. I'd rather a broken database didn't stop every agent, and the gateway key is the
hard stop behind it. The alert below makes sure "unchecked" doesn't stay quiet.

## Checked before it ships

Most of these rules would be easy to undo in one careless commit, so several checks guard them before a
manifest goes anywhere near the cluster:

- **The schema:** `costCeiling` needs all three fields, each amount above zero, and `onReach` from the list.
- **`wardens check-agent`'s `budgets` rule** reads the agent's code (the AST, nothing imported) and refuses
  `stage(token_limit=...)`, any call to `usage_limits` or `UsageLimits`, and `run_budget`. A fixed cap in
  agent code would either cut a run that still has money or let one spend past it. A narrower budget for one
  call (`remaining_usd=`) is allowed, because it can only lower the run's.
- **The chat contract:** `interaction.chat.budgetUsd` can't exceed `costCeiling.perRunUsd`.
- **The registry's risk diff:** raising `perRunUsd`, `perDayUsd`, the chat budget or an action's
  `bounds.budgetUsd` by more than 20% over the last accepted entry is `budget_raised`, and the new version
  waits for a reviewer of the agent's cell to approve it in the console. Comparing against the last
  *accepted* entry means three raises of 15% can't sneak through one at a time
  ([ADR-0040](/posts/projects/platform-wardens/architecture-decision-records/#adr-0040)).
- **Worker start:** `require_price`, above.

## Metrics and alerts

Every run record carries `cost.calls` (model, stage, input and output tokens, `costUsd` per call),
`cost.totalUsd`, the ceiling and whether it was reached. The same figures go on the spans, with the
dimensions from [ADR-0025](/posts/projects/platform-wardens/architecture-decision-records/#adr-0025) so cost
can be sliced per agent and cell. Four metric families feed the alerts:

| Metric | What it is |
|---|---|
| `wardens.run.cost` | A histogram of each run's `totalUsd` |
| `wardens.agent.cost_ceiling` | The manifest's per-run and per-day ceilings, read live from the registry |
| `wardens.budget.used`, `wardens.budget.limit` | Today's spend against each budget, as the last check read it |
| `wardens.budget.decisions` | Every refusal, degrade, escalation and unreadable store, by outcome and reason |

The alert rules in `alerts/wardens` turn those into six alerts (eight rules):

| Alert | Fires when |
|---|---|
| `WardensBudgetNearLimit` | 80% of a daily or cell budget is spent |
| `WardensBudgetReached` | Any budget decision other than `unchecked` |
| `WardensBudgetUnchecked` | The store was unreadable for 15 minutes |
| `WardensDailyCostOverBudget` | 24-hour cost over the daily ceiling; critical at twice it for an agent in `promote` or `operate` |
| `WardensRunCostOverCeiling` | The hour's average run cost is above the per-run ceiling |
| `WardensCostPerRunAnomaly` | Cost per run is more than twice the 7-day average, with at least 3 runs |

The near-limit rule is short enough to read at a glance:

```yaml
- alert: WardensBudgetNearLimit
  expr: |
    max by (cluster, agent, cell, period) (wardens_budget_used_USD)
      / max by (cluster, agent, cell, period) (wardens_budget_limit_USD > 0) >= 0.8
```

`WardensDailyCostOverBudget` should never fire while the library works, because the day's check refuses or
degrades first. If it does fire, something got past the library, and that's exactly what I want paged.

## What isn't done yet

- **Cell budgets are placeholders.** `cells.yaml` has a `dailyBudgetUsd` for devops, sre, dba and common,
  but each is still `<... daily budget, USD>`, so no cell budget is checked today
  ([ADR-0020](/posts/projects/platform-wardens/architecture-decision-records/#adr-0020)).
- **log-analysis's model calls are unpriced.** Its worker passes an empty price table, so its explain stage
  runs with the request limit only. Its manifest notes that its real cost is Logs Insights scans, which the
  agent prices itself at 0.005 USD a GB and caps at 1 GB a query.
- **Logical model profiles aren't built.** Manifests still name a model (`qwen3.6-35b-a3b`), not a profile
  such as `fast-extraction`, so moving a model means editing every manifest that names it.
- **The gateway keys don't follow the registry.** When a manifest's `perDayUsd` changes, someone re-runs
  the host script to resize the LiteLLM key.
- **The default per-incident budget** is still whatever the channel's `costLimitUsd` is; nobody has set an
  incident-wide figure.
- **Caching** (tool results, model responses for identical redacted input) is written down as an order of
  preference, not built.

The short version: a dollar figure in the manifest becomes a token limit on every call, a day's spend is
one SQL sum, and every way out of the budget lands on a deterministic fallback rather than an error. The
[architecture post](/posts/projects/platform-wardens/05-technical-architecture/#scalability-and-performance-strategy)
has the one-line rule behind all of it: cost is a limit, not a report.
