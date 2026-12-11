---
layout: post
title: "OOMKilled at 768Mi: glibc arenas, a 500-row page and pydantic's JSON parser"
date: 2026-12-11 10:00:00 +0530
categories: [devops, orchestration, kubernetes]
tags: [Kubernetes, Python, Memory, OOMKilled, Troubleshooting]
description: "A FastAPI pod OOMKilled almost daily. The first fix stopped the slow climb but not the backup export's spike. How I found the real cost of one PostgREST page, and the numbers before and after."
mermaid: true
image:
  path: /assets/img/devops/orchestration/kubernetes/troubleshooting/job-hunter-oomkilled-glibc-postgrest-json-parser.webp
  alt: "Cover with the title: OOMKilled at 768Mi, glibc arenas, a 500-row page and pydantic's JSON parser"
---

My job-hunting app runs as a single FastAPI pod on my homelab's k3d cluster, with a 768Mi memory limit and a
hosted Supabase database behind it. One morning a scheduled run ended `failed` with *interrupted: the app
restarted*, and the pod's last state said `OOMKilled`, exit code 137. I assumed one big run had blown through
the limit. It turned out the container had been killed at 768Mi almost every day for two weeks, for two
different reasons, and my first fix only dealt with one of them.

<!-- more -->

This post walks through both: the slow climb that nobody noticed because the pod kept coming back, and the
spike that I thought I'd fixed until I pressed "Run it now" and watched the pod die again. The second one is the
more interesting bug, because the tool I used to measure the fix couldn't see the memory that was killing the
pod.

## The symptom: a pod that restarts and looks fine

Kubernetes is very good at hiding this kind of problem. The container gets killed, the kubelet restarts it,
the readiness probe passes a few seconds later, and the app is back. Unless something you care about was
running at that moment, you don't notice.

What I did notice, once I looked, was this:

```text
$ kubectl -n job-hunter get pod -o wide
NAME                 READY   STATUS    RESTARTS       AGE
job-hunter-...       4/4     Running   15 (3h ago)    12d
```

Fifteen restarts on a twelve-day-old pod. The restart count alone doesn't tell you why, so the first stop was
the metrics. kube-state-metrics and cAdvisor both feed Mimir in my setup, and two queries answered most of the
"when" question:

```promql
# how often, and with what reason
kube_pod_container_status_last_terminated_reason{namespace="job-hunter", container="app"}
increase(kube_pod_container_status_restarts_total{namespace="job-hunter", container="app"}[1d])

# what kind of memory was growing
container_memory_rss{namespace="job-hunter", container="app"}
container_memory_cache{namespace="job-hunter", container="app"}
```

At least nine of those restarts were OOMKills, spread across most days since late November. The page cache
stayed under 12 MiB the whole time, so this wasn't the kernel counting file cache against the limit (a trap I
had hit before with [self-hosted runners](/posts/devops/cicd/github%20actions/runner-memory-gate-reclaimable-cache/)).
It was anonymous memory, the Python process's own heap.

> If `container_memory_working_set_bytes` is near the limit but `container_memory_rss` isn't, look at page
> cache first. If RSS itself is climbing, it's your process.
{: .prompt-tip }

## Cause one: memory that goes up in steps and never comes down

Plotting RSS for a single pod's lifetime showed a staircase. One pod went
180 → 294 → 368 → 421 → 432 → 496 MiB, one step per hourly Gmail sync, then jumped about 190 MiB at the 22:00
UTC nightly upkeep, crept to 731 MiB, and died on the next job.

Each step lined up with a job that reads whole tables: the pipeline loads every job of a user (about 3,400 of
them, roughly 44 MiB once they're Pydantic models), the Gmail sync reads its tables, and the upkeep reads
everything. When the job finished, Python freed those objects. The memory didn't go back to the system.

That's glibc behaving as designed. Python hands freed blocks back to `malloc`, and glibc's allocator keeps
the pages in its arenas for the next allocation instead of returning them to the kernel. With several worker
threads (every Supabase query here runs in `asyncio.to_thread`), you get several arenas, each holding on to its
own high-water mark. From the container's point of view the memory is still in use, and the cgroup limit
counts it.

I reproduced it outside the cluster with a copy of the data's shape: four simulated days of runs and exports
left 335 MiB resident. Two things I tried:

| Change | Resident after four days |
|---|---|
| Nothing | 335 MiB |
| `MALLOC_ARENA_MAX=2` | no real difference |
| `gc.collect()` + `malloc_trim(0)` after each job | 130 MiB |

`MALLOC_ARENA_MAX` is the knob everyone recommends first, and here it did nothing useful. The memory wasn't
spread over too many arenas; it was free memory inside them that nobody asked glibc to give back.
`malloc_trim(0)` does exactly that. Python doesn't expose it, but `ctypes` does:

```python
import asyncio, ctypes, ctypes.util, gc

def _malloc_trim():
    try:
        return ctypes.CDLL(ctypes.util.find_library("c") or "libc.so.6").malloc_trim
    except (OSError, AttributeError):
        return None  # musl or macOS: no malloc_trim, only collect garbage

_TRIM = _malloc_trim()

def release() -> bool:
    gc.collect()
    return bool(_TRIM(0)) if _TRIM else False

async def release_every(seconds: float) -> None:
    while True:
        await asyncio.sleep(seconds)
        await asyncio.to_thread(release)  # ctypes drops the GIL while malloc_trim runs
```

The app now calls `release()` every 60 seconds and right after the backup export. Live, a fresh pod went from
217 MiB at start to 127 MiB at the first tick, where it used to sit around 200 MiB and only grow.

## Cause two: the nightly backup export

The 22:00 UTC upkeep step that writes a backup of every table to a mounted volume was the other half. The
original code built the whole export in memory and then wrote it: about 103 MiB of JSON on a normal night,
mostly from three tables holding large JSON columns (agent outputs, tailored resumes, job descriptions). On
two nights it killed the app outright, and four nights had no backup at all.

The obvious fix was to stream it: read a page of rows, write it, drop it, read the next one. I did that with
500-row pages, wrote a test that measured the export's peak with `tracemalloc`, and got a nice result: 8.7 MiB
for 23 MiB of rows, against 49.8 MiB with the old code. Tests passed, the image deployed, and the slow climb
was gone.

```mermaid
%%{init: {"themeVariables": {"fontSize": "14px"}, "flowchart": {"useMaxWidth": false, "nodeSpacing": 30, "rankSpacing": 40, "padding": 8, "wrappingWidth": 150}}}%%
flowchart TB
  subgraph A["First fix (looked done)"]
    direction LR
    A1[Daily OOMKills] --> A2[malloc_trim every 60 s] --> A3[500-row pages] --> A4[tracemalloc: 8.7 MiB]
  end
  subgraph B["Manual upkeep"]
    direction LR
    B1[Export starts] --> B2[+560 MiB in 50 s] --> B3[OOMKilled again]
  end
  subgraph C["Second fix"]
    direction LR
    C1[Measure RSS, not tracemalloc] --> C2[json.loads parser] --> C3[Pages by bytes] --> C4[Peak 390 MiB, backup written]
  end
  A --> B --> C
```

## The fix that wasn't: pressing "Run it now"

Rather than wait for 22:00, I triggered the upkeep by hand and watched the container's cgroup memory:

```bash
kubectl -n job-hunter exec "$POD" -c app -- cat /sys/fs/cgroup/memory.current /sys/fs/cgroup/memory.peak
```

RSS was about 200 MiB when the export started. Fifty seconds later the container was OOMKilled at 768 MiB.
The backup folder had a 16 MB `.partial` file and nothing else. The streaming export had added roughly
560 MiB in under a minute, which was supposed to be impossible with 500-row pages.

So the test was wrong, not just a little optimistic. Two things were off.

**The rows weren't real.** My test data averaged a few KB per row. Production has tables where a single row is
much bigger: a run's full log, or a site attempt's screenshots at around 1 MiB a row. Five hundred of those is
not a "page", it's tens of MiB of JSON in a single HTTP response.

**tracemalloc only sees Python's own allocations.** That was the real blind spot. tracemalloc hooks Python's
memory allocators. Anything allocated by a C or Rust extension with its own `malloc` calls is invisible to it.

## Cause three: what one PostgREST page really costs

To get honest numbers I stopped using tracemalloc and read the process's peak resident memory from
`/proc/self/status` (`VmHWM`), resetting it between steps by writing `5` to `/proc/self/clear_refs`. I ran the
export through the real Supabase client against a fake PostgREST server in a separate process, so the fake's
own memory didn't count.

One 7.2 MiB page of runs (each with a 400-line log) took the process from 67 MiB to 206 MiB, and the memory
stayed there after the rows were freed. Parsing the same bytes with `json.loads` cost about 40 MiB, and that
was given back.

The difference is in the client library. postgrest-py (what supabase-py uses for table queries) parses every
response with a Pydantic `TypeAdapter` over a recursive `JSON` type, a union of sequences and mappings.
pydantic-core is written in Rust; validating against that type builds its own tree of the whole response
outside Python's heap before handing Python objects back. For log-heavy rows that came to about 19 times the
size of the JSON. For screenshot and agent-output rows it was 6 to 7 times. None of it shows up in tracemalloc.

There was one more piece. httpx keeps each response body alive in a reference cycle (the response and its
streams point at each other) until the cyclic garbage collector runs. Python triggers that collector by object
allocation counts, not bytes. Pages of a few very large rows create few objects, so the collector rarely runs,
and the bodies pile up.

Put together: a 500-row page of big rows was tens of MiB of JSON, the parser multiplied it by up to 19, and
the bodies weren't freed promptly. One read could cost hundreds of MiB.

## The second fix

Three changes, each small.

**Parse responses with `json.loads`.** postgrest-py reads a module-level `JSONAdapter` for every response. I
swapped it for a tiny class that has the same `validate_json` method and raises the same exception type on bad
JSON, so the library's fallback (use the raw text when the body isn't JSON) still works:

```python
import json
from typing import Any
from postgrest import base_request_builder
from pydantic import ValidationError

class PlainJson:
    @staticmethod
    def validate_json(data: bytes | str) -> Any:
        try:
            return json.loads(data)
        except ValueError as exc:
            raise ValidationError.from_exception_data(
                "JSON", [{"type": "json_invalid", "loc": (), "input": data, "ctx": {"error": str(exc)}}]
            ) from exc

base_request_builder.JSONAdapter = PlainJson
```

Yes, this patches a library internal. The version is pinned in the lock file, and there's a unit test that
fails if a future postgrest-py stops reading `JSONAdapter`. I'd rather own that than a 768Mi container that
needs 2 GiB for a backup. It also helps every other read in the app, not just the export.

**Size pages by bytes, not rows.** The export now targets about 4 MiB of JSON per request. It starts with 5
rows, measures how big they were, and sizes the next page from the average so far, capped at 500 rows. Small
tables still go in one or two reads; the log and screenshot tables go in many small ones.

**Hand memory back during the export.** Rows are written one at a time with `model_dump_json`, each page is
dropped before the next read, and `release()` (the same `gc.collect()` plus `malloc_trim(0)`) runs every 16 MiB
written. The explicit `gc.collect()` is what breaks the httpx cycles that the allocation-count trigger was
missing.

Measured with the same `VmHWM` harness, peak memory above the start of the export:

| Dataset | Before | After |
|---|---|---|
| 87 MiB of JSON, production-like mix | +185 MiB | +38 MiB |
| 174 MiB of JSON, heavy on logs and screenshots | +552 MiB | +38 MiB |

The flat +38 MiB is the point: it no longer depends on how big the database gets. On the larger dataset, each
half of the fix alone wasn't enough. Byte-sized pages with the Pydantic parser still peaked at +110 MiB, and
500-row pages with `json.loads` at +239 MiB. The export also got a bit faster locally, 6.7 s against 9.9 s,
even though it makes about twice as many requests.

The regression test now runs the real client over an `httpx.MockTransport`, with 300 runs carrying 400-line
logs and a dozen site attempts with screenshots, and fails if the `VmHWM` peak goes over 60 MiB. On the old
code it peaks at +472 MiB.

## Running it again

After the deploy I pressed "Run it now" again and polled `memory.current` and `memory.peak` every 15 seconds.
The container started at 173 MiB, moved through the earlier upkeep steps around 200 to 240 MiB, and during the
export peaked at 390 MiB, about half the limit. A 24.6 MB `.json.gz` landed in the backup folder, the first
complete backup in four days, and the restart count stayed at zero.

One step in that same upkeep still failed, for an unrelated reason: the retention clean-up queried a table
whose migration hadn't been pushed yet. That's a deploy-order problem, not a memory one, and it's next on the
list.

## What I'd do differently

- **Measure the thing that gets killed.** The kernel kills on cgroup memory, so the test should measure process
  RSS (`VmHWM`, or `memory.peak` in a container), not tracemalloc. tracemalloc is great for finding which
  Python line allocates; it's the wrong tool for answering "will this fit in 768Mi?".
- **Test with production-shaped rows.** Not production data, just the same sizes. Row count is a bad proxy when
  one table has 2 KB rows and another has 1 MiB rows.
- **Don't trust a restart count of zero to mean healthy, or a high one to mean one bug.** Two causes were
  interleaved here: the staircase made every job start closer to the limit, and the export spike finished it
  off.
- **Trigger the scheduled job by hand right after the fix.** Waiting for 22:00 would have cost another night
  without a backup and hidden the problem for a day.
- **Check what your client library does with a response.** I had never looked at how the Supabase client parsed
  JSON. It's a reasonable default for small responses and a very expensive one for large ones.

## Conclusion

The pod had two memory problems that looked like one. glibc keeping freed heap made the resident memory climb
all day, and `malloc_trim(0)` on a timer fixed that. The backup export's spike survived my first fix because my
test measured Python allocations while the cost lived in pydantic-core's Rust code, and my test rows were far
smaller than the real ones. Swapping the response parser for `json.loads` and sizing pages by bytes brought the
export's peak down to a flat +38 MiB in tests and 390 MiB for the whole container in production.

If you have a Python pod that gets OOMKilled during a big read, start by measuring its RSS around one request
with `VmHWM`. Compare the number with the size of the JSON. If it's 10 or 20 times bigger, look at how the
response is parsed before you raise the limit.

## References

- [malloc_trim(3), Linux manual page](https://man7.org/linux/man-pages/man3/malloc_trim.3.html)
- [Assign Memory Resources to Containers and Pods, Kubernetes docs](https://kubernetes.io/docs/tasks/configure-pod-container/assign-memory-resource/)
- [Control Group v2, memory controller (memory.current, memory.peak)](https://docs.kernel.org/admin-guide/cgroup-v2.html)
- [proc_pid_status(5): VmHWM](https://man7.org/linux/man-pages/man5/proc_pid_status.5.html)
- [tracemalloc, Python docs](https://docs.python.org/3/library/tracemalloc.html)
- [Pydantic TypeAdapter](https://docs.pydantic.dev/latest/concepts/type_adapter/)
- [postgrest-py](https://github.com/supabase/postgrest-py)
