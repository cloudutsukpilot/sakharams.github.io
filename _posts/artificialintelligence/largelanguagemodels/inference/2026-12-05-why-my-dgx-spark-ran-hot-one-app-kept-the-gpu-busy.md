---
layout: post
title: "Why My DGX Spark Ran at 84 °C: How One App's Design Kept the GPU Busy All Night"
date: 2026-12-05 09:00:00 +0530
categories: [ArtificialIntelligence, LargeLanguageModel]
tags: [LLMs, Inference, vLLM, DGX Spark, Observability, LiteLLM]
image: /assets/img/artificialintelligence/largelanguagemodels/inference/why-my-dgx-spark-ran-hot-one-app-kept-the-gpu-busy.webp
description: My DGX Spark sat at 80-84 °C. The model wasn't the problem. One app's design and a few missing limits kept the GPU busy, and here's how I found it.
mermaid: true
---

My DGX Spark was running hot. Not "the fan is loud" hot: the GB10 sat at 83 °C and 96 % busy on a quiet Saturday morning, and over the week before it had averaged 61 °C with peaks of 86 °C. My first instinct was to blame the model and go shopping for a smaller or faster one. A new Qwen release had just come out, and it was tempting to treat that as the fix. It wasn't. When I lined up the GPU's temperature against who was sending it work, one application explained almost all of it, and the cause was in that app's design and configuration, not in the model. In this post I walk through how I found it, the numbers, the design choices that turned a job-search helper into a space heater, and what I changed.

<!-- more -->

## The setup

The model host is an NVIDIA DGX Spark: one GB10 chip with 128 GB of unified memory, shared between the CPU and the GPU. It serves my homelab's chat model, Qwen3.6-35B-A3B in FP8, through vLLM on Kubernetes, behind a LiteLLM gateway. Every client gets its own LiteLLM virtual key, so the gateway knows who sent each request. LiteLLM exports Prometheus metrics to Mimir and sends every call to Arize Phoenix as a trace. A DCGM exporter publishes the GPU's temperature and utilisation.

Several things call the model: an IaC drift agent, an evaluation pipeline for my agents, a personal assistant, a video studio, and Job Hunter, an app that finds job postings, scores them against my resume and drafts a tailored resume and cover letter for the good ones. Thinking mode was already off for Job Hunter (I covered why in [Why My Chatbot Took Minutes to Answer](/posts/artificialintelligence/largelanguagemodel/why-my-chatbot-took-minutes-to-answer-thinking-mode/)), so every token it asked for was answer, not reasoning.

## Heat follows busy time, not memory

The first thing worth getting straight: on a GPU like this, temperature tracks how many seconds the chip spends computing. It barely cares how much memory a model holds. A model sitting idle in memory is cold. A small model decoding all night is hot.

That matters because it changes which fixes are worth trying. "Use a model with half the memory" sounds like it should help, and it doesn't, unless the new model also spends less GPU time per token. "Cap the power" isn't available either: `nvidia-smi` reports no settable power limit on the GB10.

```bash
nvidia-smi --query-gpu=temperature.gpu,power.draw,utilization.gpu,clocks.sm --format=csv
# temperature.gpu, power.draw [W], utilization.gpu [%], clocks.current.sm [MHz]
# 83, 25.89 W, 96 %, 2184 MHz
```

So the real question was: who keeps the GPU busy, and why?

## Finding the culprit: tokens per caller

LiteLLM labels its token counters with the key alias, which makes the first cut a single PromQL query:

```text
sort_desc(
  sum by (api_key_alias) (
    increase(litellm_output_tokens_metric_total{model=~"qwen.*"}[7d])
  )
)
```

| Caller | Output tokens, 7 days | Output tokens, last 24 h |
|---|---|---|
| Job Hunter | 3.22M (71 %) | 424k (94 %) |
| Agent evaluation pipeline | 0.98M | 0 |
| Drift agent | 0.16M | 0 |
| Personal assistant | 0.11M | 9k |
| Video studio | 0.05M | 17k |

Job Hunter also sent 2.25M input tokens in that day, because every call carries a full resume and a full job description.

A share isn't proof of heat, though. The convincing part was putting its hourly output next to the GPU's hourly peak temperature:

| Hours (UTC) | Job Hunter output tokens per hour | GPU max temperature |
|---|---|---|
| Dec 4, 08:00-13:00 | 28k-69k | 81-84 °C |
| Dec 4 14:00 - Dec 5 02:00 | 0 | 51-57 °C |
| Dec 5, 03:00-05:00 (the daily scheduled run) | 14k-92k | 79-83 °C |
| Dec 5, 06:00 | 0 | 67 °C |
| Dec 5, 07:00-08:00 | 14k-64k | 81-82 °C |

When Job Hunter generated, the GPU ran at 80-84 °C. When it stopped, the GPU dropped to the mid-fifties. No other caller was active enough to matter. Swapping the model would have changed none of this, because the same work would still be waiting.

> If you run a shared model, give every client its own gateway key on day one. Without it, this whole investigation is guesswork.
{: .prompt-tip }

## What the app was actually doing

Knowing the caller is half the answer. The other half is which part of the app produced the tokens, and here I hit my first observability gap. Job Hunter's code already set a span attribute with each call's output schema, but the app had a service name and no OTLP endpoint configured, so those spans went nowhere. LiteLLM's spend log was no help either: it keeps token counts per request but, by design, no request content.

Phoenix saved me. Its traces keep the invocation parameters, and Job Hunter uses structured output with `response_format: json_schema`, so every call carries its schema's name. One SQL query against Phoenix's Postgres gave the split by step:

```sql
with s as (
  select (attributes->'llm'->>'invocation_parameters')::jsonb
           ->'response_format'->'json_schema'->>'name' as step,
         (attributes->'metadata'->'usage_object'->>'completion_tokens')::int as out
  from spans
  where start_time > now() - interval '7 days'
    and name = 'litellm_request'          -- each call is stored twice; keep one
    and attributes ? 'llm'
)
select step, count(*) as calls, sum(out) as output_tokens,
       percentile_disc(0.5)  within group (order by out) as p50,
       percentile_disc(0.99) within group (order by out) as p99,
       max(out)
from s group by step order by output_tokens desc;
```

> Phoenix records each LiteLLM call as two spans, `litellm_proxy_request` and `litellm_request`. My first query counted both and showed twice the tokens LiteLLM's own counters did. Filter on one span name before you trust a total.
{: .prompt-warning }

| Step | Calls | Output tokens | Share | Median / p99 / longest |
|---|---|---|---|---|
| Review (a "hiring manager" pass over resume and letter) | 567 | 1.21M | 37 % | 2,178 / 6,719 / 13,474 |
| JobEvaluation (score a posting) | 978 | 1.10M | 34 % | 1,107 / 2,106 / 4,778 |
| ResumeEdits (tailor the resume) | 425 | 0.47M | 14 % | 899 / 3,712 / 9,124 |
| CoverLetterDraft | 419 | 0.21M | 6 % | 496 / 724 / 920 |
| JobScore (a quick screen) | 411 | 0.13M | 4 % | 327 / 482 / 591 |
| Everything else | 413 | 0.14M | 4 % | |

Two steps made 71 % of the output. Neither number is outrageous on its own. The problem was how they were wired together.

## Four design choices that added up

### 1. A long chain of calls per job

For every new posting, Job Hunter runs an evaluation. If the score clears a bar, it drafts: company research, a tailored resume, a cover letter, a screening score, contact suggestions, and finally a reviewer that critiques both drafts and proposes edits. That's six to eight model calls per drafted job, each one carrying the resume and the posting as input.

```mermaid
%%{init: {"themeVariables": {"fontSize": "14px"}, "flowchart": {"useMaxWidth": false, "nodeSpacing": 30, "rankSpacing": 40, "padding": 8, "wrappingWidth": 150}}}%%
flowchart TB
  subgraph S["Every new job"]
    direction LR
    A[New posting] --> B[Evaluate<br/>~1,100 tokens]
    B --> C{Clears<br/>the bar?}
  end
  subgraph D["About half the jobs"]
    direction LR
    E[Research] --> F[Tailor resume] --> G[Cover letter]
    G --> H[Screen] --> I[Review<br/>~2,200 tokens]
  end
  S --> D
```

The ratios in the data tell the story. There were about two evaluations per draft, because only half the scored jobs clear the bar, and about 1.4 reviews per draft, which points at retries of long reviewer answers that failed to parse. And at the end of this chain, 445 drafts were sitting in the review queue, unread. A lot of GPU time went into documents nobody had looked at yet.

### 2. A resume change re-scored everything

This was the one that kept the GPU busy all night. Scores were stored per resume. When I deleted a few old resumes, the next scheduled run found hundreds of jobs that had no score against the remaining default resume, and dutifully scored and drafted all of them. On 2026-12-03 that run made 957 calls and 1.09M output tokens, and it was still going at 02:36 in the morning. The GPU was at 78 °C and 95 % busy while I slept.

Nothing crashed, and nothing was technically wrong. The code did exactly what the data model implied. That's what makes this kind of problem easy to miss: the system looks healthy, it just does far more work than anyone intended.

### 3. No limit on answer length

None of the calls sent `max_tokens`. With guided JSON decoding that usually doesn't matter, because the model closes the JSON and stops. But "usually" isn't a limit. The longest Review answer was 13,474 tokens, more than six times the median. On the day of the overnight run, after I stopped the app, two of its requests kept vLLM generating for about 40 more minutes, because nothing told the server when to give up. With the client's 600-second timeout and the OpenAI SDK's default of two retries, one bad call could also hold a run for half an hour.

### 4. No budget per run

The app had a schedule but no ceiling. A run processed whatever was in its queue, however long that took. A backlog of 400 jobs looked exactly like a backlog of 4, just 100 times longer and hotter.

## Why a new model wouldn't have fixed it

The new release that tempted me was Qwen4-35B-A3B. Its benchmarks look strong on agentic and coding tasks, and I'll probably test it for answer quality. But for heat:

- It activates the same 3B parameters per token as my current model, so each token costs about the same GPU work.
- Its official FP8 build needs about 40 GB of GPU-resident weights plus a 20 GB n-gram embedding table. The serving recipe "offloads" that table to host RAM, but on a unified-memory machine host RAM and GPU memory are the same pool, so nothing is saved.
- It needs a newer vLLM image than my pinned one, which on this machine means a driver upgrade first.

Same work, same heat, more memory, plus a driver upgrade. The work itself was the problem. A faster number format for the existing model (NVFP4 roughly halves the bytes read per token) is still worth doing, but only after the app stops asking for work it doesn't need.

> Before you change the model, find out who's asking it to work and why. A model swap is a big change; a missing `max_tokens` is a one-line fix.
{: .prompt-info }

## What I changed

### Score each job once

The first fix, from the night of the incident, changed the rule: a job is scored once, against whichever resume was current when it was found. A new or deleted resume applies only to jobs found from then on. Re-scoring an old job is now a deliberate action on that one job.

### A length limit per step

Every call now sends `max_tokens`, sized from a week of real outputs at about 1.5 times the 99th percentile, with one setting to raise them all at once:

```python
MAX_TOKENS = {
    "JobEvaluation": 3_200,      # p99 2,106
    "Review": 8_000,             # p99 6,719
    "ResumeEdits": 5_600,        # p99 3,712
    "CoverLetterDraft": 1_500,   # p99 724
    "JobScore": 1_000,           # p99 482
}
DEFAULT_MAX_TOKENS = 4_000
```

Sizing from the 99th percentile instead of a round guess matters. Set the limit too tight and you cut off legitimate answers, which then fail to parse and get retried, which costs more than the limit saved.

That leads to the second detail: what to do with an answer that hits the limit. The old repair path appended the model's invalid answer and asked it to fix the JSON. For a cut-off answer that's the worst option, because you send thousands of tokens of broken output back as input, and the model tends to repeat itself. Now an answer with `finish_reason == "length"` gets one fresh attempt with the original prompt and a short note asking for a shorter answer. If that's cut off too, the step fails and the job moves on. I also dropped the SDK's retries from two to one, so a stuck call doesn't run three times.

### A budget per run

The model client counts calls and output tokens, and production creates one client per run. Past 600 calls or 600k output tokens, the next call raises an error, the run stops, and its report says where it stopped. The jobs it didn't reach are picked up by the next run.

```python
def _check_budget(self) -> None:
    if self._max_calls and self.calls >= self._max_calls:
        raise LLMBudgetExceeded(f"run budget: {self.calls} model calls")
    if self._max_output and self.output_tokens >= self._max_output:
        raise LLMBudgetExceeded(f"run budget: {self.output_tokens} output tokens")
```

The numbers are deliberately loose. An ordinary day was 230-410 calls and 260-410k output tokens, so a normal run never notices the budget, and the overnight run would have stopped at about two thirds of its length. A budget isn't there to shape normal work. It's there so that the next surprise backlog ends in a log line instead of a hot night.

### A label on every call

Finally, every call is now tagged with the app and its step, so the next investigation is one query against LiteLLM's spend log instead of an afternoon in Phoenix's database. This one had a gotcha of its own. My first version sent the tags inside `metadata`, which is what older LiteLLM examples show:

```python
# Arrived with no tags on LiteLLM 1.103 from the OpenAI SDK
extra_body={"metadata": {"tags": ["job-hunter", "step:Review"]}}

# What this version reads: top-level tags (or the x-litellm-tags header)
extra_body={"tags": ["job-hunter", "step:Review"]}
```

The unit tests passed with either, because they only checked what the client sent. Only the first real call after the deploy showed the tags were missing. Check telemetry changes against the system that receives them, not just your own code.

## Common pitfalls

- **Judging load by memory.** Free memory feels like headroom, but heat follows seconds of compute. Measure busy time and tokens, not gigabytes.
- **One gateway key for everything.** Shared keys hide which app is busy. Per-client keys cost nothing and make the first query possible.
- **Telemetry that goes nowhere.** A service name without an exporter endpoint produces spans that vanish quietly. Check that your traces actually arrive.
- **Trusting trace totals blindly.** One logical call can be several spans. Compare a trace-derived total with a metric before you believe it.
- **Data models that multiply work.** "Score per resume" looked harmless until a resume change turned it into "re-score the whole history".
- **Unbounded generation.** Without `max_tokens`, the worst case of a call is the model's context window. Set limits from measured percentiles.
- **Building more than anyone reads.** A queue of 445 unread drafts is GPU time spent ahead of demand. Generate closer to when someone will look.

## What's next

These fixes cap the worst cases. They don't yet shrink the normal daily load, which is still mostly two steps. The next cuts are product decisions: run the reviewer only on drafts I open, ask the evaluator for a shorter answer, and raise the bar for drafting so fewer jobs go through the whole chain. After that comes the NVFP4 build of the current model, which halves the bytes per token. Then, with step labels in place, I can measure each change against the same hour of traffic, before and after.

## Conclusion

My GPU didn't run hot because the model was too big or too slow. It ran hot because one app asked for a lot of work it didn't need: a long chain of calls per job, a data model that re-scored history after a resume change, no limit on answer length and no budget per run. The investigation took two queries once the data was in reach: tokens per caller from the gateway's metrics, and tokens per step from the traces. If your inference box is running hot, start there. Put a key per client on your gateway, then find out which app and which step are doing the work, before you change the model.

## References

- [NVIDIA DCGM Exporter](https://github.com/NVIDIA/dcgm-exporter)
- [LiteLLM: Spend tracking and tags](https://docs.litellm.ai/docs/proxy/cost_tracking)
- [LiteLLM: Prometheus metrics](https://docs.litellm.ai/docs/proxy/prometheus)
- [Arize Phoenix documentation](https://arize.com/docs/phoenix)
- [OpenAI API: Chat Completions (`max_tokens`, `finish_reason`)](https://platform.openai.com/docs/api-reference/chat/create)
- [vLLM: Structured outputs](https://docs.vllm.ai/en/latest/features/structured_outputs.html)
- [Qwen4-35B-A3B model card](https://huggingface.co/Qwen/Qwen4-35B-A3B)
