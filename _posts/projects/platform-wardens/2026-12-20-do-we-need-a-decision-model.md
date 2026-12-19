---
layout: post
title: "Do We Need a Decision Model? Evaluating One for an AI Agent Router"
date: 2026-12-20 00:10:00 +0530
categories: [projects, platform-wardens]
tags: [Projects, Platform Wardens, Decision Models, Model Evaluation, Calibration, LiteLLM, vLLM]
description: "We tested an open decision model against the LLM we already run, with the rules written before any result. The answer was no, and the cheap baseline is what we keep."
mermaid: true
image:
  path: /assets/img/projects/platform-wardens/do-we-need-a-decision-model.webp
  alt: "Do We Need a Decision Model? Evaluating one for an AI agent router - Platform Wardens hero image"
---

Platform Wardens has a router that sends each request to the right agent. Part of that router is an LLM that
picks an agent and says how sure it is. A new kind of model, the *decision model*, is built for exactly
that job. So I tested one against what we already had. This post is the why, the rules, the numbers and the
decision. The short answer: no, we don't need one, and the cheap baseline we built to compare against is
the thing worth keeping.

<!-- more -->

## What a decision model is

A chat model writes prose. A decision model takes a text and a fixed question, and returns a choice, a yes
or no, or a score, with a probability for each option. It doesn't explain itself. It just answers, and the
probability is supposed to mean something: when it says 0.9, it should be right about nine times in ten.
That property is called *calibration*.

The platform used no decision model. But three places ask an LLM for exactly this kind of answer:

| Place | What it asks |
|---|---|
| The router's classifier | Which agent should take this request, and how sure are you? |
| The terraform-drift agent | Which kind of drift is this? It acts only at a stated confidence of 0.8 |
| The eval judges | Score this answer from 1 to 5 |

I started with the router, because it is the one where a wrong answer costs the most.

## Why the router needs a number it can trust

The router works in three steps: rules first, then the classifier, then a person.

```mermaid
flowchart LR
  R[Request] --> Rules{A rule matches?}
  Rules -- yes --> A[Agent]
  Rules -- no --> C{Classifier sure enough?}
  C -- yes --> A
  C -- no --> P[A person picks]
```

The classifier only routes on its own when its confidence is above a threshold. Below it, a person decides.
So the whole design leans on one number. If the model says 0.95 and is wrong, a request goes to the wrong
agent and nobody looks at it. Until now the LLM simply *stated* its confidence in its answer, and the
threshold had never been set.

## The three contenders

| Name | What it is |
|---|---|
| **stated** | Our chat model, Qwen3.6-35B-A3B, picks an agent and writes its own confidence |
| **logprobs** | The same Qwen. The agents become a lettered multiple choice, and the confidence is read from the probabilities of the first token (A, B, C …), rescaled with one temperature |
| **decision** | [Strands Decider E4B v2](https://huggingface.co/StrandsAgents/strands-decider-E4B-gemma4-v2-2611), an open Apache 2.0 decision model, served on our own GPU box behind the LiteLLM gateway |

The *logprobs* method is the cheap baseline. It needs no new service: the model is already running, and the
gateway can return token probabilities. Any new model has to beat that, not just the stated confidence.

I picked the decision model in a short desk check of five open candidates: licence, size, whether it runs on
our arm64 GPU box, how it is served, and whether it takes options it was never trained on. A side finding:
the field has settled on one request format (`/v1/systemone`), so one client covers most of these models.
Our LiteLLM was too old for it and had to be upgraded first.

## The rules, written before any result

Rules written after the results get bent to fit them. So I fixed these first. On the held-out cases, a
candidate is adopted only if all five hold against the better of the two baselines:

1. **Wrong routes:** no more than the baseline, and at most one.
2. **Coverage** (requests routed correctly with no person): at least 10 points higher, or within 2 points
   with a p95 latency at most a fifth of the baseline's.
3. **Brier score** (how far the probabilities are from the truth, lower is better): lower, with a 95% interval
   of the difference that excludes zero.
4. **Order:** shuffling the list of agents changes at most 2% of the answers.
5. **The right agent is missing:** it escalates to a person and doesn't misroute more often than the baseline.

If nothing passes, we stop. Stopping is a fine outcome: it costs no new service.

## The test cases

The cases started at 51 and grew to 304 by the first full run, as agents were added. They are split in two:

- **tune:** used to pick each method's threshold. The rule: the lowest threshold with no wrong route.
- **held-out:** 148 cases, scored once with that threshold. 113 of them fit an agent; the rest fit none and
  should go to a person.

There were no recorded user requests to learn from, so **the cases are invented**. That is the biggest limit
of this trial, and I come back to it below.

## First, the cheap fix

Before the decision model, I compared *stated* against *logprobs*. Same model, two ways of reading its
confidence:

| | stated | logprobs |
|---|---|---|
| Accuracy | 84.5% | 86.5% |
| Routed correctly with no person | 23% | 59% |
| p95 latency | 7.3 s | 0.39 s |
| Cost per 1,000 requests (cloud-equivalent price) | $1.85 | $0.38 |
| Answers changed by shuffling the agents | 22 | 11 |

Reading the token probabilities instead of asking the model to write a number made the same model faster,
cheaper and far more usable. That alone was worth the work. But neither method was good enough to route alone
yet, so the decision model got its chance.

## Serving the decision model

It runs on the GPU box like our other models, scaled to zero when idle:

- **Cold start:** 26.6 s. **Warm, one question:** 77 ms median.
- **Memory:** about 24.5 GB.
- **Scales to zero** after 5 minutes without a request.
- **Correct:** it matched the publisher's reference answers on 180 questions, so the serving was right before
  any of our own cases ran.
- **Cost to its neighbours:** while decisions were asked without a pause, the chat model dropped from 47.7 to
  21.1 tokens a second.

## The result

The full run, on the 148 held-out cases, *logprobs* against *decision*:

| | logprobs (Qwen) | decision (Strands) | Rule | Passes? |
|---|---|---|---|---|
| Threshold picked on tune | 0.88 | 0.81 | | |
| Accuracy | 86.5% | 79.1% | | |
| Right routes, no person | 76 | 63 | | |
| Wrong routes | 5 | 3 | 1: at most one | No |
| Coverage | 67.3% | 55.8% | 2: 10 points higher | No |
| Brier score | 0.209 | 0.336 | 3: lower | No |
| p95 latency | 0.435 s | 0.896 s | | |
| Answers changed by shuffling | 11 | 5 | 4: at most 2% | No (3.4%) |
| Misrouted when the right agent was withheld | 7 of 113 | 0 of 113 | 5: no more than baseline | Yes |

Rules 1 to 4 fail. Rule 5 passes. The Brier gap is 0.127, with a 95% interval of 0.047 to 0.216, so the
decision model's probabilities are clearly worse here, not just a little.

It has real strengths. It never sent a request to the wrong agent when the right one was missing, and it
changed fewer answers when the list was shuffled. But it is less accurate and less well calibrated on our
task, and it routes fewer requests on its own.

## Checking the result

One run on one task could be luck. So before deciding, I checked it three ways.

**A repeat run.** The decision model is fully deterministic: 304 of 304 answers identical, with identical
probabilities. Qwen changed only 1 of 304 answers, but its confidence moved by up to 0.28 on some cases. That
small move flipped the threshold picked on tune from 0.88 to 0.95, and coverage fell to 61%. A threshold rule
this sensitive is a finding of its own (more below).

**Against chance.** A paired bootstrap of the gaps: Qwen's lead in accuracy and Brier score holds beyond
chance in both runs. Its lead in coverage does not.

**Other wordings.** Maybe it was my question, not the model. Two other wordings of the decision model's
question gave held-out accuracy 76.4% and 81.8%, and Brier 0.363 and 0.303. The best is still below Qwen.

## A second use case: CI/CD failures

Routing might just be a bad fit. So I tried a different job: the CI/CD triage agent sorts a failed pipeline
into one of 48 categories, and says whether a rerun would help. It has 59 recorded job logs with labels.

| | Hand-written patterns | logprobs (Qwen) | decision (Strands) |
|---|---|---|---|
| Category right | 59 of 59 | 46 of 59 | 46 of 59 |
| Right among answers given at ≥ 0.8 confidence | | 39 of 45 | 31 of 32 |
| "Would a rerun help?" right | 59 of 59 | 48 of 59 | 47 of 59 |

Here the two models draw level. The decision model is better calibrated: when it says 0.8 or more, it is
almost always right. Qwen answers more often with high confidence, and is wrong more often when it does. But
every paired interval between them includes zero, so neither is proven better.

Two caveats. The agent's own hand-written patterns score 59 of 59, but they were written from these same
logs, so that is not a fair fight. And the labels are not yet confirmed by me. What it does show: this agent
has no reason to use either model for its category.

## The decision: stop

On 2026-12-20 I closed the trial with a no:

- **No decision model** for the router. The model is removed from the GPU box.
- **Keep the token-probability idea** for reading an LLM's confidence. It is the real winner of this trial,
  and it needs nothing new.
- **Keep the LiteLLM upgrade** made for the trial.

Two follow-ups came out of it:

- **The threshold needs a safety margin.** "The lowest threshold with no wrong route on tune" jumped from
  0.88 to 0.95 between two near-identical runs. Live, it needs a margin or many more tune cases.
- **One agent's description is too broad.** All of Qwen's wrong routes went to the same agent, the one that
  answers "who changed this resource?". Its description pulls in requests it can't answer. That is a prompt
  fix, not a model problem.

## Lessons from the live runs

The trial also taught me things about running evals, not just about models:

- **A broken run can look like a result.** One run had no API key. Every call failed, every case scored 0%,
  and the report looked perfectly normal. Now a run makes one real call per method first and stops on a 401.
- **Save answers as they come.** Two long runs lost everything because the report was written only at the
  end. Answers are now saved one by one, a run can resume, and it shows progress.
- **Evals find real bugs.** After an empty answer, our agent framework (Pydantic AI) retried with a second
  system message. Qwen's chat template refuses that ("System message must be at the beginning", HTTP 400),
  so stages fell back instead of retrying. The eval caught it.

## Limits

- **The cases are invented.** No recorded user requests existed. Real requests may be messier or easier.
- **Little live traffic reaches the classifier.** A rule takes every alert, so the classifier only sees chat
  and requests no rule matches. Even a better model would change few real decisions today.
- **Calibration is local.** These numbers hold for our agents and our wording. A decision model may well do
  better on a task closer to what it was trained on.
- **One decision model.** I tested one open model on our own hardware, not every candidate.

## What I'd tell someone else

Before adding a decision model, read the token probabilities of the LLM you already run. That cheap baseline
was faster, cheaper and better calibrated than the model's own stated confidence, and on our router it beat
the decision model too. Write your adopt-or-stop rules before you see a single number, and keep a held-out
split you only score once. Then a "no" is a clean, cheap answer instead of an argument.
