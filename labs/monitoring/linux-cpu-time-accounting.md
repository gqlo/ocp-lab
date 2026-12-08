How Linux tracks CPU time — the origin of "1s = 100% utilization"
===========================================================
## Last Updated
**Last Updated:** 2026-12-07

## Contents
- [TL;DR](#tldr)
- [A core is always doing exactly one thing](#a-core-is-always-doing-exactly-one-thing)
- [How the kernel tracks it: the timer tick](#how-the-kernel-tracks-it-the-timer-tick)
- [Why the buckets always sum to real time](#why-the-buckets-always-sum-to-real-time)
- [What /proc/stat looks like](#what-procstat-looks-like)
- [Per-process accounting](#per-process-accounting)
- [Multi-core and the "800%" in top](#multi-core-and-the-800-in-top)
- [How this connects to percentages and steal time](#how-this-connects-to-percentages-and-steal-time)
- [Observing steal time from inside a guest](#observing-steal-time-from-inside-a-guest)
  - [top](#top)
  - [vmstat](#vmstat)
  - [mpstat (per-vCPU)](#mpstat-per-vcpu)
  - [sar (historical)](#sar-historical)
  - [/proc/stat (the raw source)](#procstat-the-raw-source)
- [What unit steal time is measured in](#what-unit-steal-time-is-measured-in)
- [How to interpret guest steal](#how-to-interpret-guest-steal)
- [Why a contended guest may report 0 steal](#why-a-contended-guest-may-report-0-steal)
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
Because the unit of capacity is time, turning a monotonic CPU-seconds counter into a percentage is just "fraction of a core-second consumed per real second" (a `rate()` in Prometheus). The same denominator — real time elapsed — underlies **steal time**: `delay`/`wait` measure the time a vCPU was *denied* the CPU, bounded by the same 1-second-per-second ceiling. See [kubevirt-vcpu-delay-wait.md](kubevirt-vcpu-delay-wait.md) for the host-side metrics; the sections below cover reading steal (`st`/`%steal`) from inside the guest.

## Observing steal time from inside a guest
**Steal time** = the fraction of time a vCPU was *runnable but the hypervisor ran something else* on the physical CPU. It is a host-contention signal: your workload is slow through no fault of its own. It is not the same as `wa` (**iowait**, waiting on disk/network I/O), and it is a CPU-level concept — there is no per-process steal counter.

This is the guest-side view of the same contention KubeVirt exposes host-side as `kubevirt_vmi_vcpu_delay_seconds_total` / `_wait_seconds_total` (see [kubevirt-vcpu-delay-wait.md](kubevirt-vcpu-delay-wait.md)).

### top
Press `1` for per-CPU lines; the steal column is **`st`**:

```
%Cpu(s):  5.0 us,  2.0 sy,  0.0 ni, 80.0 id,  0.0 wa,  0.0 hi,  0.0 si, 13.0 st
                                                                          ^^^^
```

### vmstat
```bash
vmstat 1
```
Last column under `cpu` is `st`. Good for a quick sampled stream.

### mpstat (per-vCPU)
```bash
mpstat -P ALL 1      # sysstat package
```
Column `%steal`, broken out per vCPU — useful when only some vCPUs are contended.

### sar (historical)
```bash
sar -u 1 5           # live
sar -u                # replay today's logged data
```
Column `%steal`. The only one here that gives **history** (via the sysstat cron collector) — important because steal is bursty.

### /proc/stat (the raw source)
Everything above derives from the 8th field of the `cpu` line (the `steal` bucket shown earlier in [What /proc/stat looks like](#what-procstat-looks-like)):

```bash
$ cat /proc/stat | head -1
cpu  2255 34 2290 22625563 6290 127 456 0 0 0
#    user nice system  idle   iowait irq softirq STEAL guest guest_nice
```

## What unit steal time is measured in
Two different representations of the **same** quantity:

| Source | Unit | Nature |
| ------ | ---- | ------ |
| `top` / `vmstat` / `mpstat` / `sar` | **percentage of the sampling interval** | normalized, per-CPU (top's `%Cpu(s)` line averages across vCPUs) |
| `/proc/stat` field 8 | **time, in USER_HZ ticks** | cumulative counter since boot |

- USER_HZ is almost always **100**, so **1 tick = 10 ms** (1/100 s). Confirm with:
  ```bash
  getconf CLK_TCK
  ```
- The `/proc/stat` value is cumulative, so a single reading is meaningless. Diff two samples:

  ```
  steal% = (steal_t2 − steal_t1) / (total_t2 − total_t1) × 100
  ```

That division is exactly what `top`/`vmstat`/etc. do for you — the kernel measures *time* (10 ms ticks); the tools present a *percentage*. (This is the same USER_HZ accounting described above for every `/proc/stat` bucket, applied to the steal field.)

## How to interpret guest steal
- **Sustained non-zero steal** → host is oversubscribed; the vCPU wants to run but the physical core is busy with other guests/the host.
- **Occasional small spikes** are normal.
- Don't confuse with **`wa` (iowait)** — a different problem (I/O, not CPU contention).

## Why a contended guest may report 0 steal
Guest-visible `st` depends on the host exposing steal-time accounting to the guest. With KVM this is the **paravirt steal-time clock**: the host writes a per-vCPU steal counter into a shared page that the guest's `kvm-steal-time` driver reads.

If `st` is always `0.0` on a VM you *know* is contended, check that the guest kernel has `CONFIG_PARAVIRT` and the KVM steal-time clock enabled — otherwise the guest is blind to steal, and contention shows up only as unexplained slowness.

## References
- Linux kernel — CPU time accounting (tick-based vs. precise): https://docs.kernel.org/timers/cputime-accounting.html
- Linux kernel — `/proc/stat` fields: https://docs.kernel.org/filesystems/proc.html
- `man 5 proc` — `/proc/stat`, USER_HZ units: https://man7.org/linux/man-pages/man5/proc_stat.5.html
- Linux kernel — timekeeping / jiffies / HZ: https://www.kernel.org/doc/html/latest/core-api/timekeeping.html
- `man 1 mpstat` / `man 1 sar` — sysstat `%steal`: https://man7.org/linux/man-pages/man1/mpstat.1.html
- Linux kernel — KVM paravirt steal time (`kvm-steal-time`): https://docs.kernel.org/virt/kvm/x86/msr.html
- Related: [kubevirt-vcpu-delay-wait.md](kubevirt-vcpu-delay-wait.md) · [kernel-proc-diskstats.md](kernel-proc-diskstats.md)
