# Monitoring on OpenShift

Lab notes for **Prometheus cardinality**, **KubeVirt metrics**, **VM dirty rate (QEMU monitor)**, **storage I/O stats**, and related OpenShift Observability tooling.

**Last Updated:** 2026-12-07

## Catalog

| Doc | Topic |
| --- | ----- |
| [metrics-scrape-path.md](metrics-scrape-path.md) | End-to-end scrape path: `node_exporter` flags → `ss` discovery (localhost + SNAT peers) → kube-rbac-proxy TLS/RBAC (401/200) → prometheus-k8s HA / Thanos; network-down behaviour |
| [top-metric-sample-count.md](top-metric-sample-count.md) | Query Prometheus TSDB from `prometheus-k8s`: total head series, top metric names by series count, verify sums, filter KubeVirt / OVN / Ceph |
| [prometheus-must-gather-dump.md](prometheus-must-gather-dump.md) | Dump Prometheus metrics with `oc adm must-gather -- gather_metrics` (epoch-ms `--min/max-time`, `--match` quoting gotcha), convert OpenMetrics → TSDB blocks with `promtool`, serve in a local Prometheus |
| [kubevirt-metrics-exporter-coo.md](kubevirt-metrics-exporter-coo.md) | Deploy kubevirt-metrics-exporter + COO Perses storage-latency dashboard |
| [kubevirt-vcpu-delay-wait.md](kubevirt-vcpu-delay-wait.md) | What `kubevirt_vmi_vcpu_delay_seconds_total` / `_wait_seconds_total` really measure (CPU steal / host run-queue wait, **not** I/O); libvirt field mapping + official docs |
| [linux-cpu-time-accounting.md](linux-cpu-time-accounting.md) | How the kernel tracks CPU time (timer tick → `/proc/stat` buckets) and why "1 core-second/second = 100%"; basis for CPU-usage and steal-time percentages; **how to read steal time inside a guest** (`st`/`%steal` in `top`/`vmstat`/`mpstat`/`sar`), the unit measured (percentage vs. USER_HZ ticks), and why a contended guest may report 0 steal |
| [qemu-monitor-dirty-rate-calculation.md](qemu-monitor-dirty-rate-calculation.md) | How QEMU `calc-dirty-rate` / `query-dirty-rate` work via `virsh qemu-monitor-command` (libvirt passthrough → KVM dirty bitmap) |
| [kernel-proc-diskstats.md](kernel-proc-diskstats.md) | How `/proc/diskstats` counts reads/writes (basis for many disk metrics) |
| [install-openshift.yaml](install-openshift.yaml) | Manifest used with monitoring / exporter install experiments |
| [`../../resources/templates/dashboard/json/descheduler_cnv.json`](../../resources/templates/dashboard/json/descheduler_cnv.json) | Grafana dashboard: descheduler + CNV (ideal-point distance, network utilization, migrations). Provision with vstorm [`provision-grafana-dashboards.sh`](../../../vstorm/monitoring/scripts/provision-grafana-dashboards.sh) |

## Related

- [eBPF / ocp-trace](../ebpf/README.md)
- [Network tracing](../networking/ocp-network-tracing/)
- [KubeVirt VM SSH path](../../troubleshooting/virtualization/kubevirt-vm-ssh-trace/kubevirt-vm-ssh-trace.md)
- [KubeVirt metrics catalog](https://kubevirt.io/monitoring/metrics.html)
