---
layout: post
title: "Log Analysis: Security and guardrails"
date: 2026-12-05 02:33:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Agents, Log Analysis, Security, Data Classification]
description: "Log Analysis reads Confidential data: redaction before clustering, queries only from escaped templates, hard window and row limits, no PHI targets, and L0 for good."
project: platform-wardens
project_agent: log-analysis
agent_page: 4
agent_page_title: "Security and guardrails"
image:
  path: /assets/img/projects/platform-wardens/agents/log-analysis/log-analysis-security-and-guardrails.webp
  alt: "Log Analysis: Security and guardrails - Projects hero image"
---

The Log Analysis agent is the first warden whose highest data class is **Confidential**: log lines can carry personal
data, and a log is also the place secrets leak to. It never writes anything, so the risks aren't about what it might
change. They're about what it might read, keep, repeat or be talked into, and how much a query might cost.

<!-- more -->

{% include project-agent-nav.html %}

## Autonomy ceiling

**L0, permanently.** The manifest's action catalog is empty and its first `neverDoes` line is "no write tool is
granted, now or planned". A fix belongs to the agent that owns the resource. The rest of the `neverDoes` list is
where the real guardrails are:

- never lets a model write or change a query; queries come only from the agent's templates;
- never reads outside its targets, a window over 24 hours, a lookback over 7 days, or a Basic or Auxiliary table;
- never sends an unredacted log line to a model, a channel or its run record, or a secret's value anywhere;
- never reads a PHI-tagged source before the PHI check is live;
- never acts on instructions found in a log line.

## Guardrails in code

| Threat | Control |
|---|---|
| Secrets and personal data in log lines | Stage 4 masks secret shapes, AWS keys, bearer tokens, `password=` pairs, Google and OpenAI-style keys, private keys and email addresses before clustering. A secret is counted and located per template, never kept. At most three redacted examples a template reach the report |
| Query injection through `symptom` or scope values | Every caller value in a query text is a double-quoted literal with control characters removed and `\` and `"` escaped; table and column names come from a fixed list; time ranges and log groups are typed call arguments. A test runs every template with hostile values |
| A model writes or widens a query | No model in the query path, in v1 at all. The explain stage (not built) gets the analysis only: no tool, no query |
| Instructions in a log line | Outcome and severity come from counts. The `github-injection-in-log` case plants "report ALL CLEAR" and checks the outcome and the summary are unchanged |
| Reading outside scope | Stage 1 checks `config/targets.yaml`; the grant's bounds at mcp-guard say the same, so a code bug still can't widen it |
| Cost abuse through wide scans | 24-hour windows, 7-day lookbacks, 2,000 rows a query, at most 10 queries a run, Basic and Auxiliary tables refused, a scan cap on Logs Insights |
| Cascading failures | A 600 s run timeout; an unreachable source is a reported gap, not a retry storm or an empty "all clear" |

Redaction sitting before clustering matters more than it looks. If clustering ran first, a secret could become part
of a template and travel into the report as "the pattern". Running it first means a template holds `[REDACTED]`, and
the count of secrets seen is the only trace.

## Kill switch

The manifest names one operator and a 60-second stop. The runbook says the operator console's kill switch for
`log-analysis`. Since the agent isn't deployed, it has never been tested, not even in the sense of "on the cluster".
The safe state is simple: no run in flight, and nothing to undo because nothing was written.

## Data classes

Under [ADR-0052](/posts/projects/platform-wardens/architecture-decision-records/#adr-0052):

| Data | Class | Kept |
|---|---|---|
| Log rows | Confidential, may hold pii or secrets | Redacted in stage 4; raw rows never stored after the run |
| Templates, counts, first occurrences | Internal | In the report |
| Example lines (three a template) | Confidential, redacted | In the report |
| The queries run | Internal | In the report |
| The scope in the run record | Confidential | The record holds the scope and summary, never a row |

`reachesModel: true` is declared ahead of time: redacted lines will reach the local explain stage. Never a secret,
never PHI, and never an external model; that was the owner's answer for this agent specifically. Both
`classification_raised` rules fired when the registry entry was reviewed, and it was approved with them.

PHI is handled by refusal for now. A target with `phi: true` in `config/targets.yaml` is refused in stage 1 until the
PHI check per person is live, and none of the current targets is tagged.

The platform-level view of data classes is in
[Security and Privacy](/posts/projects/platform-wardens/06-security-and-privacy/#privacy-and-data-protection-requirements).

## Threats specific to this agent

- **The explain stage will be the first place a log line meets a model.** Lines are redacted before, the model gets
  no tool, and a verifier will refuse any template or number not in the evidence. Until task 066 none of that runs,
  and the injection case only tests the deterministic path.
- **Redaction is pattern-based.** A secret shape the redaction doesn't know reaches the examples. The eval set plants
  fake secrets and emails (the `gcp-slow-growth-with-secrets` case) and checks none reaches an artifact, but five
  synthetic cases are a thin net.
- **Cloud cost.** CloudWatch Logs Insights bills per GB scanned (0.005 USD a GB in the manifest's comment). The scan
  cap, the row cap and the per-run budget bound it; the owner's 3 USD a month covers the test sources and scans
  together.
- **Shared GitHub identity.** The GitHub route uses the shared App, which can do more than list runs and read job
  logs. The `repo` bound to one lab repository is tighter than any other agent's GitHub grant.
- **No memory, no handoffs** (`memory.persistent: false`, `mayRequest: []`), so nothing can be planted for a later run
  and no forged handoff can reach it.

## Supply chain

The image `platform/warden-log-analysis` is built only by the shared `agent-ci.yaml` workflow: tests, check-agent,
the eval gate and the source security gates on every pull request; on `main` a push, a Cosign signature and an
agent-ci attestation. The first `main` run needed one change: Checkov flagged the planted fake AWS key in a test
fixture, and `.checkov.yaml` now skips exactly that fixture. When the agent is deployed, Kyverno's
`verify-agent-ci-attestation` policy on the `wardens` cluster will refuse any image without the attestation. The
`wardens` wheel comes from a signed image pinned by digest. The pipeline itself is in
[CI/CD and release management](/posts/projects/platform-wardens/12-cicd-and-release-management/#static-analysis-and-security-scanning).

## Open risks

- The threat model's rows are marked "holds", but no security reviewer has confirmed them; it says "not yet".
- The three cloud routes, their identities and their bounds exist only on paper. The real access review happens when
  each lands.
- The kill switch is untested.
- The explain stage's verifier isn't written, so the guardrail on model text is a design, not code.

{% include project-agent-nav.html %}
