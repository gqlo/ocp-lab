# Prometheus metrics dump via must-gather (gather, convert, serve)

Take a point-in-time **Prometheus dump** off an OpenShift cluster with
`oc adm must-gather`, convert the OpenMetrics output to local TSDB blocks, and
serve it in a throwaway Prometheus for offline analysis. `gather_metrics` is a
thin wrapper around `promtool tsdb dump-openmetrics` run inside `prometheus-k8s-0`.

**Last Updated:** 2026-12-03

Tested on: `oc` client 4.22.9 against server **5.0.3** (Kubernetes v1.36.6),
local `promtool`/`prometheus` 3.x (Fedora).

Needs: `oc` as cluster-admin; local `promtool` + `prometheus` (Fedora:
`dnf install prometheus`); free disk for both the dump and the blocks (an
all-metrics 6-hour window on a dense Virt cluster was ~35 GB).

## Contents
- [1. Pick the time window](#1-pick-the-time-window)
- [2. Gather the dump](#2-gather-the-dump)
- [3. Verify the dump](#3-verify-the-dump)
- [4. Convert OpenMetrics → TSDB blocks](#4-convert-openmetrics--tsdb-blocks)
- [5. Serve on a shared test machine](#5-serve-on-a-shared-test-machine)
- [6. (Optional) View in Grafana locally](#6-optional-view-in-grafana-locally)
- [References](#references)

---

## 1. Pick the time window

Timestamps are **epoch milliseconds** — `date +%s%3N` gives 13 digits. Set both
in the same shell so `MAX` is "now" and `MIN` is relative to it.

```bash
cd ~/tmp
MIN=$(date -d '20 minutes ago' +%s%3N)
MAX=$(date +%s%3N)
echo "$MIN $MAX"   # both 13 digits, MAX > MIN
```

## 2. Gather the dump

`{__name__=~".+"}` matches every metric name → **all series** in the window.

```bash
oc adm must-gather --dest-dir=./md -- gather_metrics \
  --min-time="$MIN" --max-time="$MAX" \
  --match='{__name__=~\".+\"}'
```

- Keep the inner quotes escaped (`\".+\"`); must-gather strips one quote level
  in-pod, and without them you get a 0-byte dump.
- To scope down, swap the match, e.g.
  `--match='{__name__=~\"kubevirt_.+\"}' --match='{__name__=~\"node_.+\"}'`.
- While it runs, a `[disk usage checker] ... allowed = 70` heartbeat prints every
  ~5 s. Rising % = writing; must-gather **aborts at 70%** of its scratch volume.

## 3. Verify the dump

```bash
DUMP=$(find ./md -name metrics.openmetrics)
ls -lh "$DUMP"                                  # must be > 0 bytes
find ./md -name metrics.stderr -exec cat {} \;  # must be empty
```

A valid dump line looks like `metric_name{...} <value> <timestamp>`. Don't
convert a 0-byte file — `create-blocks-from` then fails with `mmap, size 0`.

## 4. Convert OpenMetrics → TSDB blocks

```bash
promtool tsdb create-blocks-from openmetrics "$DUMP" ./data
```

Single-threaded, CPU/cardinality bound; tens of GB ≈ **15–45 min**. Import into a
**blank** dir, and match the major Prometheus version (OCP 5.0 and `promtool` 3.x
are both Prometheus 3.x).

## 5. Serve on a shared test machine

Run it on a host Red Hat engineers can reach, and bind to all interfaces (not
just localhost) so it's accessible remotely.

```bash
prometheus --storage.tsdb.path="$PWD/data" --web.listen-address=0.0.0.0:9090
```

Then browse `http://<machine-host-or-ip>:9090` → Graph, or add it as a Grafana
datasource (see §6). Make sure port `9090` is open in the host firewall. If the dump is
**older than ~15 days** (Prometheus' default retention), add
`--storage.tsdb.retention.time=10y` or the old blocks get pruned on cleanup.

## 6. (Optional) View in Grafana locally

Grafana gives you dashboards over the same data. The quickest route is a
throwaway container with **host networking**, so the datasource can reach the
local Prometheus at `127.0.0.1` with no extra plumbing.

```bash
podman run -d --name grafana --network=host docker.io/grafana/grafana:latest
```

- `--network=host` is the key: without it, `127.0.0.1` inside the container means
  the *container*, not the host, and the datasource test fails. (Alternative:
  `-p 3000:3000 --add-host=host.containers.internal:host-gateway` and use
  `http://host.containers.internal:9090` as the URL.)
- Native install instead of a container: `dnf install grafana` then
  `systemctl enable --now grafana-server`.

Then:

1. Open `http://127.0.0.1:3000`, log in `admin` / `admin` (first login forces a
   password change).
2. **Connections → Data sources → Add data source → Prometheus**.
3. **Prometheus server URL** = `http://127.0.0.1:9090` → **Save & test** →
   expect "Successfully queried the Prometheus API".
4. **Explore**, paste a query (e.g. `rate(kubevirt_vmi_vcpu_delay_seconds_total[5m])`).

Set the Grafana time range (top-right) to the **dump's window** — a default
"last 6 hours" against an older dump shows nothing (same retention caveat as §5).

Lifecycle: `podman logs -f grafana`, `podman stop/start grafana`,
`podman rm -f grafana`.

---

## References

- [OpenShift — Gathering data about your cluster](https://docs.openshift.com/container-platform/latest/support/gathering-cluster-data.html)
- [openshift/must-gather `monitoring_common.sh`](https://github.com/openshift/must-gather/blob/master/collection-scripts/monitoring_common.sh) · [#434](https://github.com/openshift/must-gather/pull/434)
- [`promtool tsdb create-blocks-from`](https://prometheus.io/docs/prometheus/latest/command-line/promtool/#promtool-tsdb-create-blocks-from-openmetrics)
- Related: [top-metric-sample-count.md](top-metric-sample-count.md) · [metrics-scrape-path.md](metrics-scrape-path.md)
