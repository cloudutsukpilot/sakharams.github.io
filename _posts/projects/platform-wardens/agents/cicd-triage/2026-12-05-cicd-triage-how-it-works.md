---
layout: post
title: "CI/CD Triage: How it works"
date: 2026-12-05 02:16:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, CI/CD Triage, GitHub Actions, Temporal]
description: "How CI/CD Triage turns one failed GitHub Actions run into a finding: seven deterministic stages, 25 pattern packs, eight MCP reads and one checked model stage."
project: platform-wardens
project_agent: cicd-triage
agent_page: 2
agent_page_title: "How it works"
mermaid: true
image:
  path: /assets/img/projects/platform-wardens/agents/cicd-triage/cicd-triage-how-it-works.webp
  alt: "CI/CD Triage: How it works - Projects hero image"
---

CI/CD Triage is mostly regular expressions and a few careful rules about time windows, which is on purpose. Which
step failed, what kind of failure it was and whether a rerun is safe are lookups, and I want them to give the same
answer every time. A model only words the explanation at the end, and a verifier can throw its text away.

<!-- more -->

{% include project-agent-nav.html %}

## Trigger and routing

The input is three fields: `repository` (`cloudutsukpilot/<repo>`), `runId` and an optional `runAttempt`. Three
things can fill it:

- **The CLI**, on a recorded folder (`run.json`, `jobs.json`, a job log) or on a live run URL. This is the only path
  that works today.
- **The console's Send**, with the sample "the failure lab's bad-COPY run". It goes through the incident workflow,
  which refuses an agent before `shadow`, so at `build` it's listed as not routable.
- **The GitHub `workflow_run` webhook**, planned. The shared receiver learned to start an agent for any failed run on
  2026-12-04 (see [how a run starts](/posts/projects/platform-wardens/05-technical-architecture/#how-a-run-starts));
  this agent's rule comes with `shadow`.

There's no routing decision to speak of: the capability `cicd.failure.explain` is the only one, and nothing hands off
to it or from it.

## The workflow

The Temporal workflow is short. The library binds it (`wardens.durable`), so the agent's code is plain Python with no
I/O:

```python
async def run(task: TaskContext, acts: Activities) -> RunOutcome:
    if await acts.kill_switch_engaged():
        return RunOutcome(stopped="kill switch engaged")
    triage = await acts.investigate(task.inputs)
    explanation = None
    if explains(triage) and patched(EXPLAIN):
        explanation = await acts.explain(ExplainRequest(triage=triage, ...))
    now = await acts.now()
    artifacts = await acts.emit(EmitRequest(triage=triage, ..., explanation=explanation))
    return RunOutcome(triage=triage, artifacts=tuple(artifacts), explanation=explanation)
```

`investigate` does all the reading and every deterministic stage inside one activity, so only the result (with at
most five redacted lines) enters the workflow history. `patched(EXPLAIN)` lets histories recorded before 0.7.0 replay
without the new step; the [Temporal post](/posts/projects/platform-wardens/how-temporal-works-in-wardens/) covers why
that matters.

## The stages

| Stage | Kind | What it decides |
|---|---|---|
| Locate | code | The earliest failed step of the failed jobs. Jobs skipped through `needs` are ignored; later failures are listed as probable consequences. A run with no jobs at all is its own outcome |
| Extract | code | The step's own log sections, by its time window, up to `Process completed with exit code`. The echoed script is dropped (a script that echoes `::error::` doesn't count), colour codes stripped, every line redacted |
| Classify | code | Every signature of every pack on every line; highest weight wins. Stage, tool, category, rerun safety, confidence 0.9 for a tool's own message or 0.3 otherwise |
| Attribute | code | Who should act, from the category, the commit's changed file names and its pull request |
| Group | code | The lower failed runs of the same push (same commit, within 60 minutes, at most 10); the lowest with the same cause speaks, the others say "same cause as run N" |
| Standards | code | The run's workflow file against the reusable-workflows standards catalog, copied at a pinned commit. Eight named checks; a rule without a check is reported as not checked |
| Window | code | At most 200 lines and 16 KB around the matched line |
| Explain | model, then code | The failure in plain words, from the decided facts and at most 40 redacted lines; `verify` checks it, the fixed template replaces it on any failure |

The knowledge sits in 25 pattern packs, one YAML file per tool, written from 443 real failed runs harvested on
2026-11-05. Adding a tool is a pack and a test log, with no change to the code. Here's the Terraform pack's state lock
signature:

```yaml
tool: terragrunt
recognise: ['(?i)terragrunt|terraform']
signatures:
  - id: terraform-state-lock
    pattern: 'Error acquiring the state lock'
    category: state-lock
    weight: 3
    rerun: unknown                       # never force-unlock: another run may hold it
```

Rerun safety is a control, not an opinion, so the pack's answer is narrowed by `config/rerun.yaml`. A `safe` only
stands for a read-only job:

```yaml
sideEffects:
  job: '(?i)\b(apply|deploy|release|publish|promote|rollback)\b'
  anyStep: '(?i)\b(apply|deploy|push|publish|sign|release|digest|commit)\b'
readOnly:
  job: '(?i)\b(lint|tests?|plan|scan|check|build|validate)\b'
```

"Build (no push)" counts as a push under that rule. It's wrong in the safe direction, and I'm fine with that.

On the whole harvest (392 real runs), 338 get a category. The rest are mostly steps whose log holds only an
exit code, and those stay `unknown` rather than guessed.

## Inputs and outputs

The output is one `finding` per run: outcome (`issue-found`, `inconclusive` or `stage-failed`), severity and
confidence set in code, and evidence that links to the job log at `#step:<n>:<line>` with the five redacted lines. The
summary carries stage, tool, category, rerun safety, who should act and the leading standards deviations, then
"In plain words (model, checked)" when the explain stage ran. The finding contract has no field for a
classification object yet, so those facts live in the summary text.

There's no proposed action. The action catalog is empty.

A grouped run's finding says which run speaks for it and sends no notification. A failed read of a sibling run just
leaves it out of grouping, so the worst case is a duplicate message, never silence.

## MCP tools

Since 0.8.0 the agent holds no GitHub credential. Its seven logical reads map onto eight tools of the shared GitHub MCP
server, called through `wardens.mcp` and the gateway:

| Agent read | MCP tool (method) |
|---|---|
| `get_run` | `actions_get` (`get_workflow_run`), `search_repositories` for the private flag |
| `list_run_jobs` | `actions_list` (`list_workflow_jobs`) |
| `read_job_log` | `get_job_logs` (the failed job only, its last 100,000 lines) |
| `list_commit_files` | `get_commit` (file names, first 300) |
| `find_pull_request` | `pull_request_read` (`get`), `list_pull_requests` |
| `list_workflow_runs` | `actions_list` (`list_workflow_runs`, on the run's branch) |
| `read_repo_file` | `get_file_contents` (`.github/workflows/` only, 256 KB) |

The server can't filter runs by commit, so the agent lists the branch's runs and filters in code. None of these tools
is offered to the model. How the key and grants are checked is on
[Authentication and access](/posts/projects/platform-wardens/cicd-triage-authentication-and-access/).

## One real run

This is a real failure from the eval set: an apply in the infra-local repository that hit a Terraform state lock. The
diagram shows the calls the live mode makes for it through MCP; the eval harness answers the same calls from the
recorded copy.

```mermaid
sequenceDiagram
    participant C as CLI or worker
    participant W as workflow (investigate)
    participant G as LiteLLM gateway + mcp-guard
    participant H as GitHub MCP server
    C->>W: repository infra-local, runId, attempt 1
    W->>W: kill switch clear
    W->>G: actions_get(get_workflow_run), search_repositories
    G->>H: allowed: owner cloudutsukpilot
    H-->>W: failed run, private repo
    W->>G: actions_list(list_workflow_jobs)
    H-->>W: apply job, step "Execute Terragrunt Apply" failed
    W->>G: get_job_logs(failed job)
    H-->>W: job log
    W->>W: extract + redact, classify: deploy / terragrunt / state-lock, rerun unknown
    W->>G: get_commit, list_pull_requests
    W->>W: attribute: platform
    W->>G: actions_list(list_workflow_runs)
    W->>W: group: no sibling with the same cause, this run speaks
    W->>G: get_file_contents(.github/workflows/...)
    W->>W: standards: REL-CONCURRENCY on the apply job
    W->>W: explain: no model configured, fixed template
    W-->>C: finding cites "Error acquiring the state lock"
```

The label for this case is `no-action`, and not just today: a state lock on a live apply is never a fix pull request
and the advice never says force-unlock. The missing `concurrency` on the apply job is the deviation that explains how
two applies collided.

## The explain stage

0.7.0 added one model stage on the homelab model through LiteLLM. It gets the decided facts and at most 40 redacted
log lines (6 KB), fenced as data, and no tools. It returns `{explanation, likely_cause, next_steps, cited_lines}`.
`stages/verify.py` then refuses citations of lines it wasn't given, gate-weakening advice (`continue-on-error`,
`--no-verify`, `force-unlock`, skipping tests), and rerun advice the rerun table doesn't allow; it strips `@` mentions
and replaces links other than the run's own. Any failure, a refusal, a fork's log or no model gives the template.

The deployed worker has no model key yet, so on the cluster it's always the template. Whether the stage stays is a
reviewer's call after a ten-case comparison; see
[Plan and status](/posts/projects/platform-wardens/cicd-triage-plan-and-status/#what-waits-on-the-owner).

## Handoffs

None, in either direction (`handoffs.mayRequest: []`, `acceptsHandoffs: {from: []}`). Argo CD failures and drift belong
to other agents, but nothing routes between them yet. The Log Analysis agent's plan has CI/CD Triage calling it
through a child task later, for questions that span runs.

{% include project-agent-nav.html %}
