KubeVirt vCPU `delay` / `wait` metrics — what they really measure
===========================================================
## Last Updated
**Last Updated:** 2026-12-04

## Contents
- [TL;DR](#tldr)
- [The two metrics](#the-two-metrics)
- [Code path (KubeVirt)](#code-path-kubevirt)
- [What libvirt officially says](#what-libvirt-officially-says)
- [How to use it](#how-to-use-it)
- [Official documentation references](#official-documentation-references)

## TL;DR
`kubevirt_vmi_vcpu_delay_seconds_total` measures **CPU steal time** — time a vCPU thread was runnable but sat in the host run-queue because the host scheduler had something else running ahead of it. It is **not** I/O wait.

Its sibling `kubevirt_vmi_vcpu_wait_seconds_total` is measured almost identically (host run-queue wait). The KubeVirt help text for `wait` says "waiting on I/O", which is **inaccurate** per libvirt's own definition.

## The two metrics

| Metric | KubeVirt help text | What libvirt actually reports |
| --- | --- | --- |
| `kubevirt_vmi_vcpu_delay_seconds_total` | "Amount of time spent by each vcpu waiting in the queue instead of running." (accurate) | `vcpu.<num>.delay` — run-queue wait, exposed to the guest as steal time |
| `kubevirt_vmi_vcpu_wait_seconds_total` | "Amount of time spent by each vcpu while waiting on I/O." (**misleading — not I/O**) | `vcpu.<num>.wait` — run-queue wait (requires `CONFIG_SCHED_INFO`) |

Both are per-vCPU counters labeled by `id`, reported in **seconds** (libvirt reports nanoseconds; KubeVirt divides by 1e9).

## Code path (KubeVirt)
Straight pass-through of libvirt's per-vCPU domain stats — only a ns→s conversion, no other math:

```
libvirt virDomainGetStats (VIR_DOMAIN_STATS_VCPU)
   vcpu.<n>.delay / vcpu.<n>.wait   (nanoseconds)
      → statsconv/converter.go        (inItem.Delay → stats.VCPUStats.Delay)
      → domainstats/vcpu_metrics.go   (nanosecondsToSeconds(vcpu.Delay))
      → kubevirt_vmi_vcpu_delay_seconds_total  (seconds, labeled by vcpu id)
```

Source files (KubeVirt repo):
- `pkg/monitoring/metrics/virt-handler/domainstats/vcpu_metrics.go` — metric definitions + collect (`:47` delay, `:40` wait, `:94` conversion)
- `pkg/virt-launcher/virtwrap/statsconv/converter.go:131` — `Delay` / `DelaySet` mapping
- `pkg/virt-launcher/virtwrap/stats/types.go:103` — `Delay uint64`

## What libvirt officially says

Verbatim from the libvirt **virsh** manpage (`domstats`, `--vcpu` group):

> **vcpu.\<num\>.delay** — "time the vCPU \<num\> thread was waiting in the runqueue as the scheduler has something else running ahead of it (in nanoseconds). **Exposed to the VM as a steal time.**"

> **vcpu.\<num\>.wait** — "time the vCPU \<num\> thread was waiting in the runqueue as the scheduler has something else running ahead of it (in nanoseconds)." (requires `CONFIG_SCHED_INFO` on Linux)

The commit that introduced the per-vCPU `delay` stat describes its intent plainly:

> "adds delay time (**steal time inside guest**) to libvirt domain per-vcpu stats. Delay time is … a consequence of the overloaded CPU … used by cloud providers to provide quality of service, especially when the CPU is oversubscribed."

Units: the value comes from `/proc/<pid>/task/<tid>/schedstat`, which the kernel reports in **nanoseconds**.

## How to use it
Rising `delay` (or `wait`) = the **node is CPU-contended / oversubscribed**; the VM wants CPU cycles it isn't getting. Neither has anything to do with disk or network I/O.

```promql
# per-vCPU steal rate (seconds of steal per second), by VM
rate(kubevirt_vmi_vcpu_delay_seconds_total[5m])

# steal as a fraction of running time
  rate(kubevirt_vmi_vcpu_delay_seconds_total[5m])
/ rate(kubevirt_vmi_vcpu_seconds_total{state="running"}[5m])
```

Correlate with guest-side `%st` (steal) in `top` / `mpstat` inside the VM — it should track `delay`. For how to read steal from inside the guest and what unit it is in, see [linux-cpu-time-accounting.md](linux-cpu-time-accounting.md#observing-steal-time-from-inside-a-guest).

## Official documentation references
- libvirt virsh manpage — `domstats` (verbatim `wait`/`delay` field text): https://www.libvirt.org/manpages/virsh.html
- libvirt API, Module libvirt-domain (`VIR_DOMAIN_STATS_VCPU_SUFFIX_DELAY` / `_WAIT`): https://libvirt.org/html/libvirt-libvirt-domain.html
- libvirt commit `4719ec15` "qemu: add per-vcpu delay stats" (steal-time rationale): https://gitlab.com/libvirt/libvirt/-/commit/4719ec15e97d96befaaeecc7bd5c7bcdce53e53d
- libvirt docs patch — "vcpu.delay statistic is in nanoseconds" (units + schedstat source): https://www.mail-archive.com/devel@lists.libvirt.org/msg08107.html
- KubeVirt metrics catalog: https://kubevirt.io/monitoring/metrics.html
