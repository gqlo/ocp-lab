How Linux tracks CPU time — the origin of "1s = 100% utilization"
===========================================================
## Last Updated
**Last Updated:** 2026-12-04

## Contents
- [TL;DR](#tldr)
- [A core is always doing exactly one thing](#a-core-is-always-doing-exactly-one-thing)
- [How the kernel tracks it: the timer tick](#how-the-kernel-tracks-it-the-timer-tick)
- [Why the buckets always sum to real time](#why-the-buckets-always-sum-to-real-time)
- [What /proc/stat looks like](#what-procstat-looks-like)
- [Per-process accounting](#per-process-accounting)
- [Multi-core and the "800%" in top](#multi-core-and-the-800-in-top)
- [How this connects to percentages and steal time](#how-this-connects-to-percentages-and-steal-time)
- [References](#references)

## TL;DR
"100% CPU utilization" is not a defined scale — it falls out of time itself. A single core experiences exactly **1 second of real time per second**, and the kernel accounts for *all* of it into buckets (user / system / idle / iowait / steal / …). "100% busy" simply means **none** of that second went to the idle bucket. The unit of CPU capacity **is time**, so 1 core-second consumed per 1 real second = the whole core = 100%.

## A core is always doing exactly one thing
At any instant a CPU core is in exactly one state: running a user process, running kernel code, servicing an interrupt, or **idle** (running the "idle task" — a loop that parks the core). It is never doing two things, and never doing nothing: `idle` is itself a tracked state.

So over 1 second of wall-clock time, the core spent all of that second spread across those states — there is no leftover. **100% utilization = 0 of that second was idle.** That is the entire idea; "1 second of CPU = 100%" just means "the core existed for 1 second of real time and all of it was busy."

The only real question is *how the kernel knows how much time went to each state*.

## How the kernel tracks it: the timer tick
Classic mechanism — **tick-based (sampling) accounting**:

1. The kernel programs a hardware timer to fire a periodic interrupt — the **tick** — at a fixed frequency `CONFIG_HZ` (commonly 100, 250, or 1000 Hz). One tick = one **jiffy**.
2. On **every tick**, the kernel looks at what the core was doing *at that instant* and adds one tick to the matching per-CPU bucket:
   - current task in user mode → `user`
   - current task in kernel mode → `system`
   - idle task running → `idle`
   - idle but with pending block I/O → `iowait`
   - plus `irq`, `softirq`, `steal`, `guest`
3. It is **statistical sampling** — like a stopwatch checked `HZ` times per second. At 250 Hz you get 250 samples per second, each dropped into exactly one bucket.

(Modern tickless / `NO_HZ` kernels and `VIRT_CPU_ACCOUNTING_GEN` use finer, event-based accounting, but the conceptual model is identical: all time is accounted somewhere.)

## Why the buckets always sum to real time
This is the key to the 100% ceiling. For one core:

```
ticks per second = HZ          (fixed, e.g. 250)
each tick → charged to exactly ONE bucket
```

Therefore:

```
user + system + idle + iowait + irq + softirq + steal + ...  =  HZ ticks  =  1 second
```

Every tick lands in exactly one bucket, and exactly `HZ` of them happen per real second, so the buckets for one core **always add up to the real time that elapsed** — by construction. The denominator is never chosen; it falls out of "all of time is accounted for."

That is why the maximum a core can be *busy* is "every tick non-idle" = the full second = 100%. You cannot exceed it: there are only `HZ` ticks per second to hand out.

## What /proc/stat looks like
Those per-core buckets are exactly `/proc/stat` (units: USER_HZ):

```
$ cat /proc/stat
cpu  2255 34 2290 22625563 6290 127 456 0 0 0
cpu0  1132 34 1441 11311718 3675 127 438 0 0 0
...
#     user nice system   idle    iowait irq softirq steal guest guest_nice
```

Utilization of a core over any span = `(all ticks − idle ticks) / (all ticks)`. All non-idle → 100%. This is what `node_exporter` exposes as `node_cpu_seconds_total{mode=...}`.

## Per-process accounting
A process's CPU time (`utime`/`stime` in `/proc/<pid>/stat`, feeding `top`'s per-process %) was historically sampled the same way: on each tick, whichever task is *current* gets that tick charged to its user or system counter. Modern kernels also track a precise nanosecond runtime per task via the scheduler clock (`se.sum_exec_runtime`), but the model is the same: "time the core spent on you."

## Multi-core and the "800%" in top
Each core runs its own tick and its own buckets, so each core independently caps at 100%. An 8-core machine produces **8 core-seconds of capacity per real second** — hence `top` showing up to 800%. Any *single* core is still capped at 100%. To express a machine-level percentage, average across cores (or divide the sum by the core count).

## How this connects to percentages and steal time
Because the unit of capacity is time, turning a monotonic CPU-seconds counter into a percentage is just "fraction of a core-second consumed per real second" (a `rate()` in Prometheus). The same denominator — real time elapsed — underlies **steal time**: `delay`/`wait` measure the time a vCPU was *denied* the CPU, bounded by the same 1-second-per-second ceiling. See [kubevirt-vcpu-delay-wait.md](kubevirt-vcpu-delay-wait.md).

## References
- Linux kernel — CPU time accounting (tick-based vs. precise): https://docs.kernel.org/timers/cputime-accounting.html
- Linux kernel — `/proc/stat` fields: https://docs.kernel.org/filesystems/proc.html
- `man 5 proc` — `/proc/stat`, USER_HZ units: https://man7.org/linux/man-pages/man5/proc_stat.5.html
- Linux kernel — timekeeping / jiffies / HZ: https://www.kernel.org/doc/html/latest/core-api/timekeeping.html
- Related: [kubevirt-vcpu-delay-wait.md](kubevirt-vcpu-delay-wait.md) · [kernel-proc-diskstats.md](kernel-proc-diskstats.md)
