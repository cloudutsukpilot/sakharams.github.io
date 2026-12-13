---
layout: post
title: "My DGX Spark Shut Itself Off at 98 °C: CPU Caps, a Request Queue and a Thermal Gate"
date: 2026-12-13 12:00:00 +0530
categories: [homelab]
tags: [HomeLab, DGXSpark, NVIDIA, GPU, vLLM, Kubernetes]
image:
  path: /assets/img/homelab/dgx-spark-thermal-shutdown-cpu-caps-queue-thermal-gate.webp
  alt: "Cover: My DGX Spark Shut Itself Off at 98 °C"
description: "My DGX Spark lost power with nothing in the logs after 75 minutes at 93-98 °C. How I proved it was heat, and the three layers I added so it can't happen quietly again."
mermaid: true
---

At 10:51 this morning my DGX Spark switched off. No kernel panic, no out-of-memory kill, no "critical
temperature reached" line, no shutdown record. The journal just stops mid-sentence, on a chatty language server
log line, and the next entry is the boot a minute later. If you run anything 24x7 on a small box, that's the
worst kind of failure: nothing tells you why.

This post walks through how I worked out what happened, why the fix wasn't the one I expected (the GPU was
already capped), and the three layers I put in so the Spark slows itself down before it gets near its cut-off:
CPU clock caps at boot, a request queue inside each model, and a thermal gate in the service that decides which
models may load.

<!-- more -->

## What a crash with no log looks like

The first job is to rule things out. On a systemd box, three commands tell you most of the story:

```bash
last -x -n 10 reboot shutdown          # is there a "shutdown" line before the last boot?
journalctl --list-boots                 # when did the previous boot's journal end?
journalctl -b -1 -n 50 --no-pager       # the last things it wrote
```

A clean reboot leaves a `shutdown system down` line in `last -x`. Here there wasn't one: the previous boot
(up since 7 December) simply ended at 10:51:17, and the next one started at 10:52:16. The last lines of the old
journal were routine noise, so nothing was dying slowly.

Then I searched the whole previous boot for the usual suspects:

```bash
journalctl -b -1 --no-pager | grep -iE 'out of memory|oom-kill|thermal|throttl|watchdog|NVRM: Xid|hardware error|panic'
```

Nothing near the crash. A couple of `NVRM: ... Out of memory` lines from days earlier, which the box survived,
and that was it. No pstore crash dump either. So it wasn't the kernel, it wasn't memory pressure (the
metrics showed 39-65 GB free the whole time), and it wasn't a GPU driver fault.

What about a power cut in the house? The homelab PC sits on the same supply, and its boot time hadn't changed
and its metrics carried on straight through 10:51. So the Spark lost power on its own.

## The metrics told the real story

The journal had nothing, but node-exporter had been sending the ACPI thermal zones to Mimir every few seconds.
The hottest zone over the morning:

| Time (IST) | Hottest ACPI zone | GPU | GPU power |
|---|---|---|---|
| 09:00 | 73 °C | 69 °C | 26 W |
| 09:40 | 94 °C | 83 °C | 42 W |
| 10:10 | 98 °C | 86 °C | 55 W |
| 10:30 | 97 °C | 84 °C | 53 W |
| 10:50 | 97 °C | 85 °C | 56 W |

From about 09:35 until the end, the box sat between 93 and 98 °C for roughly 75 minutes. The zones' critical
trip point is 104.8 °C:

```bash
for z in /sys/class/thermal/thermal_zone*; do
  echo "$(basename $z) $(cat $z/type) now=$(cat $z/temp) $(paste -d: $z/trip_point_*_type $z/trip_point_*_temp)"
done
# thermal_zone0 acpitz now=79200 critical:104800
```

Metrics are scraped every few seconds but I was looking at 5-minute maximums, so a short spike past 104.8 °C
wouldn't necessarily show. And here's the important bit: if Linux had hit that trip point itself, it would
have logged it and run an orderly `poweroff`. A sudden cut with nothing in the log points at the firmware's own
protection pulling the power, below the OS.

> I can't prove the last few seconds from logs, and I want to be honest about that. What I can show is that
> nothing else fits: no software fault, no memory pressure, no house power loss, and over an hour at 93-98 °C
> right before the cut.
{: .prompt-info }

The load at the time was almost embarrassing: one chat model (a 35B mixture-of-experts in FP8) serving one or
two requests at a time, around 11 requests a minute, GPU at about 48% and 50 W. That's not a stress test.
That's an ordinary Sunday morning. And it's exactly why a fix that only limits load wasn't going to be enough.

## The GPU was already capped. The CPU wasn't

My first instinct was the GPU clock. In October I wrote about
[capping the GB10's GPU clock at 2200 MHz](/posts/homelab/dgx-spark-gpu-clock-cap-2200mhz/), and when I looked
at `nvidia-smi -q -d CLOCK` it showed a max of 3003 MHz. So I assumed the cap had been lost.

It hadn't. `clocks.max` is the hardware maximum, not the current cap. The October unit was still enabled, and
DCGM's SM clock in Mimir sat at 2184-2190 MHz all morning. The GPU was doing exactly what I'd asked.

The CPU was a different story:

```bash
cat /sys/devices/system/cpu/cpufreq/policy0/scaling_governor
# performance
grep CONFIG_CPU_FREQ_DEFAULT_GOV /boot/config-$(uname -r) | grep =y
# CONFIG_CPU_FREQ_DEFAULT_GOV_PERFORMANCE=y
```

The kernel on the Spark defaults to the `performance` governor. Every one of the 20 cores sat at its maximum
clock all the time, busy or not: the ten Cortex-X925 cores at 3.9 GHz and the ten Cortex-A725 cores at 2.8 GHz.
On a box where the CPU and GPU share one package and one cooler, that's a constant heat source underneath
whatever the GPU is doing.

Honestly, this default is a trap on a machine that's also a quiet desk box. It makes sense for a benchmark
server. It doesn't for something that idles most of the day.

## Layer 1: clock caps at every boot

The fix for the host is one small script and a systemd oneshot unit. The script sets three things:

| Setting | Before | After |
|---|---|---|
| CPU governor | `performance` (always max) | `schedutil` (follows load) |
| Cortex-X925 max | 3.9 GHz | 3.0 GHz |
| Cortex-A725 max | 2.8 GHz | 2.2 GHz |
| GPU max (`nvidia-smi -lgc`) | 2200 MHz | 2000 MHz |

The CPU part is plain sysfs. The only thing to watch is telling the two core types apart, which is easy because
their hardware maximums differ:

```bash
for p in /sys/devices/system/cpu/cpufreq/policy*; do
  hw=$(cat "$p/cpuinfo_max_freq")
  if [ "$hw" -gt 3000000 ]; then cap=3000000; else cap=2200000; fi   # X925 vs A725
  echo schedutil > "$p/scaling_governor"
  echo "$cap"    > "$p/scaling_max_freq"
done
nvidia-smi --lock-gpu-clocks=0,2000
```

The GB10 reports no settable power limit (`nvidia-smi -pl` shows N/A), so clocks are the only lever on the GPU
side. A minimum of 0 keeps it free to idle at a couple of hundred MHz.

The unit runs that at boot, after `nvidia-persistenced`:

```ini
[Unit]
Description=Cap DGX Spark CPU and GPU clocks below the thermal cut-off
After=nvidia-persistenced.service
Wants=nvidia-persistenced.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/lib/homelab/thermal/limits.sh apply

[Install]
WantedBy=multi-user.target
```

Two gotchas cost me time here.

**Two units, one setting.** The October `gb10-clock-cap.service` was still there, also ordered after
`nvidia-persistenced`. Two oneshot units with the same ordering run in no fixed order, so whichever finished
last decided the GPU cap. The installer now removes the old unit, so there's one owner of the clocks.

**Don't `daemon-reload` on a GPU host with running containers.** I mentioned this in the October post and then
walked straight into it again. A `systemctl daemon-reload` (and `systemctl enable`, which reloads for you) can
make running GPU containers lose device access, and they fail with `Failed to initialize NVML: Unknown Error`
until they're recreated. The installer now writes the `multi-user.target.wants` symlink itself and applies the
caps directly, and systemd reads the unit at the next boot.

Right after applying it, idle cores dropped to between 338 MHz and 1.4 GHz instead of sitting at 2.8-3.9 GHz,
and the zones read 58-67 °C at idle. The real test is the next long busy stretch, and that's what the alert
below is for.

## Layer 2: a queue inside each model

The second question was how work reaches the Spark at all. Every model call in my homelab goes through a LiteLLM
gateway, then the KEDA HTTP add-on's interceptor (which scales each model to zero when idle), and then the vLLM
pod. When I looked for any limit on how much runs at once, I found none:

- vLLM had no `--max-num-seqs`, so it used its default, which is 1,024 sequences on a GPU this size.
- LiteLLM had no `max_parallel_requests`.
- The interceptor only queues requests while a model is cold. Once a model is warm, everything goes straight
  through.

An embedding burst earlier that morning ran at about 1,650 requests a minute, all of it straight into vLLM.

The cheapest place for a queue is vLLM itself. `--max-num-seqs` caps how many sequences it schedules at once,
and anything above that waits in vLLM's own scheduler instead of failing:

```yaml
command:
  - vllm
  - serve
  - Qwen/Qwen3.6-35B-A3B-FP8
  - --gpu-memory-utilization
  - "0.36"
  - --max-num-seqs   # queue above 4 concurrent sequences instead of running them all
  - "4"
```

I set chat to 4, the second chat model to 2, embeddings to 16 and the reranker to 8. Callers don't change at
all: they just wait a little longer when it's busy.

I looked at two alternatives and passed on both:

| Option | Why not |
|---|---|
| LiteLLM `max_parallel_requests` per model | Over the limit it returns an error instead of queueing, so every caller needs retries. And it's per model, not per box |
| A new "gpu gate" proxy with one global queue | The most exact control, but a new service that every model call depends on, duplicating what the interceptor already does |

There's one trade-off to keep an eye on. Time spent in vLLM's queue counts toward the gateway's timeout and the
interceptor's response timeout. A long burst that used to just run slowly can now time out instead. The metric
to watch is `vllm:num_requests_waiting`: if it stays high while the box runs cool, the limit is too tight.

## Layer 3: a model cap and a thermal gate

The last layer lives in a small service I already had, the model arbiter. Its job until now was memory: it
lets a model load only if its size plus a 15 GB floor fits in the free memory, and otherwise keeps the model's
KEDA scaler paused, so the interceptor holds its requests until there's room.

That's a good place for heat rules too, because the arbiter already decides who's allowed to start. I added two
things.

**A cap on big models.** `max_loaded_models: 2` covers the chat models and image and video generation. A third
one waits, or an idle model (no requests for five minutes) unloads early to make room. The embedding and rerank
models don't count. They're small, and with them counting, a RAG search could find its reranker held behind
chat and embeddings, and quietly fall back to unranked results.

**A thermal gate.** On every check the arbiter reads the hottest of the GPU temperature (from the DCGM
exporter) and the host's ACPI zones (from node-exporter), straight from the exporters on the Spark, not from
Mimir, which runs on another machine and lags by up to a minute:

```json
"max_loaded_models": 2,
"thermal": {
  "hold_above_c": 85,
  "drain_above_c": 92,
  "hysteresis_c": 5
}
```

```mermaid
%%{init: {"themeVariables": {"fontSize": "14px"}, "flowchart": {"useMaxWidth": false, "nodeSpacing": 30, "rankSpacing": 40, "padding": 8, "wrappingWidth": 150}}}%%
flowchart LR
  O[Open: models load normally] -->|above 85 °C| H[Hold: no new model loads]
  H -->|above 92 °C| D[Drain: idle models unload too]
  D -->|below 87 °C| H
  H -->|below 80 °C| O
```

Above 85 °C nothing new loads. Above 92 °C idle models also unload, one per check, never a busy one. The 5 °C
hysteresis stops it flapping around a threshold. And if the temperature can't be read at all, the gate stays
open and an alert fires. I'd rather run warm for a while than have a missing metric switch off every model in
the house.

The first status line after the rollout:

```text
INFO status: temperature 56.7 °C, gate open, loaded 1 of 2, MemAvailable 71 GB
```

Finally, an alert I should have had from day one: `DGXSparkOverheating` fires when the hottest GPU or ACPI zone
stays above 90 °C for 10 minutes and goes to Slack. This morning that would have given me over an hour of
warning.

```mermaid
%%{init: {"themeVariables": {"fontSize": "14px"}, "flowchart": {"useMaxWidth": false, "nodeSpacing": 30, "rankSpacing": 40, "padding": 8, "wrappingWidth": 150}}}%%
flowchart TB
  subgraph R["Request path"]
    direction LR
    G[LiteLLM gateway] --> I[KEDA interceptor] --> V[vLLM queue per model]
  end
  subgraph C["Controls on the Spark"]
    direction LR
    A[Arbiter: cap + thermal gate] --> K[Clock caps at boot] --> L[Alert above 90 °C]
  end
  R --> C
```

## A side effect worth knowing: git on a crashed box

One more lesson, unrelated to heat. When the power went, git was in the middle of writing in two repositories
on the Spark. One was left with 35 empty object files and a remote branch pointing at one of them, so every
git command failed with:

```text
error: object file .git/objects/82/0a16... is empty
fatal: unable to parse object: origin/main
```

The repair is safe if you take it slowly: move the empty files aside rather than deleting them, fetch again so
git downloads the real objects, then check:

```bash
find .git/objects -type f -empty                 # what's broken
mkdir -p ../git-crash-backup && find .git/objects -type f -empty -exec mv --backup=numbered -t ../git-crash-backup {} +
git fetch origin
git fsck --connectivity-only
```

The two local branches git was writing at that moment were empty too, and since they'd never been pushed, that
work was gone. Push early, even to a draft branch.

## What I'd do differently

- **Check the governor on day one.** I spent time capping the GPU in October and never looked at the CPU.
  `cat /sys/devices/system/cpu/cpufreq/policy0/scaling_governor` takes a second.
- **Alert on sustained temperature, not only on failures.** The metrics had the whole story an hour before the
  crash. Nothing was looking at them.
- **Make one thing own each setting.** Two boot units writing the same GPU clock is the kind of thing that
  works by luck until it doesn't.
- **Don't treat a load limit as a heat limit.** The queue and the model cap stop bursts. They wouldn't have
  stopped this morning, when one model was serving one request at a time. The clock caps and the thermal gate
  are what deal with sustained heat.

## Conclusion

A DGX Spark will happily run itself into its firmware's thermal cut-off under a light, steady load if you let
the CPU sit at full clock and nothing watches the temperature. The fix was layered: cap the clocks at boot,
queue requests inside each model, let the arbiter refuse new models when it's hot, and alert long before the
cut-off.

If you have a Spark, run the governor check above today. If it says `performance` and the box is on all day,
switch it to `schedutil` and see what your idle temperatures do. The earlier posts cover
[the GPU clock cap](/posts/homelab/dgx-spark-gpu-clock-cap-2200mhz/),
[the app that kept the GPU busy all night](/posts/artificialintelligence/largelanguagemodel/why-my-dgx-spark-ran-hot-one-app-kept-the-gpu-busy/)
and [scale-to-zero with the KEDA HTTP add-on](/posts/homelab/dgx-spark-scale-to-zero-vllm-keda-http-add-on/).

## References

- [Linux kernel: CPU performance scaling (governors)](https://docs.kernel.org/admin-guide/pm/cpufreq.html)
- [vLLM engine arguments (`--max-num-seqs`)](https://docs.vllm.ai/en/latest/configuration/engine_args.html)
- [NVIDIA Container Toolkit troubleshooting: containers losing GPU access after `daemon-reload`](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/troubleshooting.html)
- [nvidia-smi documentation (`--lock-gpu-clocks`)](https://docs.nvidia.com/deploy/nvidia-smi/index.html)
