# Index — find notes by symptom

Primary lookup for humans and AI. Prefer matching **symptoms** / error strings first, then open the linked note.

## Troubleshooting

| Symptoms / keywords | Domain | Note |
| ------------------- | ------ | ---- |
| OSD pods Running but `ceph osd` up count low; Rook 24h sleep; UDN / OVS overflow; OSDs flapping across zones | networking + storage | [udn-odf-osd-flapping](troubleshooting/networking/udn-odf-osd-flapping/udn-odf-osd-flapping.md) |
| DNS resolution failures on OpenShift | networking | [dns-resolution-error](troubleshooting/networking/dns-resolution-issue/dns-resolution-error.md) |
| All NICs down; `Failed to find a suitable node IP`; `NO-CARRIER`; `Link detected: no`; BMC console; GRUB `single` | networking | [rhcos-all-nics-down-no-carrier](troubleshooting/networking/rhcos-all-nics-down-no-carrier/rhcos-all-nics-down-no-carrier.md) |
| `virtctl ssh` timeout; VMI status IP is `10.0.2.2` (masquerade guest IP) | virtualization | [kubevirt-vm-ssh-trace](troubleshooting/virtualization/kubevirt-vm-ssh-trace/kubevirt-vm-ssh-trace.md) |
| VM stuck at Starting; CPU starve / iDRAC | virtualization | [vm-stuck-at-starting](troubleshooting/virtualization/vm-stuck-at-starting/vm-stuck-at-starting.md) |
| MCP drain stuck; Rook/ODF PDBs vs `maxUnavailable`; OSD eviction blocks drain | storage | [odf-pdb-vs-mcp-drain](troubleshooting/storage/odf-pdb-vs-mcp-drain.md) |
| OSD FD count >1024; many `socket:` FDs; CRI-O `nofile=1024:2048`; OSD failures at ~200+ OSDs | storage | [osd-crio-nofile-fd-exhaustion](troubleshooting/storage/osd-crio-nofile-fd-exhaustion.md) |
| Jetlag `mno-deploy` / `boot-iso`; `Invalid Command 'VirtualMediaInsert'`; Dell r670 / iDRAC10; old `community.general` on Python 3.6 | jetlag | [idrac10-virtualmediainsert-community-general](troubleshooting/jetlag/idrac10-virtualmediainsert-community-general.md) |

## Runbooks

| Task | Domain | Note |
| ---- | ------ | ---- |
| Remove failed bare-metal workers (NotReady, no Machine API) | cluster-admin | [node-management](runbooks/cluster-admin/node-management.md) |
| Cluster upgrade notes | cluster-admin | [cluster-upgrade](runbooks/cluster-admin/cluster-upgrade.md) |
| Clean delete CNV/KubeVirt workloads at scale (VMs, PVCs, leftovers) | virtualization | [vm-workload-clean-deletion](runbooks/virtualization/vm-workload-clean-deletion.md) |

## Labs

| Topic | Domain | Note |
| ----- | ------ | ---- |
| OpenShift network tracing (OVN/OVS, nettools image) | networking | [ocp-net-tracing](labs/networking/ocp-network-tracing/ocp-net-tracing.md) |
| Single-node OCP network tracing | networking | [single-node-ocp-net-tracing](labs/networking/single-node-ocp-network-tracking/single-node-ocp-net-tracing.md) |
| eBPF / ocp-trace debugging | ebpf | [ebpf README](labs/ebpf/README.md) |
| PVC vs snapshot vs clone (Ceph) | storage | [pvc-vs-snapshot-clone](labs/storage/pvc-vs-snapshot-clone.md) |
| CDI DataSource clone vs HTTP import; LVMS HostClone; boot images / default SC | storage | [cdi-datasource-vs-http-import](labs/storage/cdi-datasource-vs-http-import.md) |
| NetApp Trident NFS SVM setup | storage | [netapp-setup-notes](labs/storage/netapp/netapp-setup-notes.md) |
| Prometheus cardinality, KME/COO, diskstats, dirty rate; node_exporter scrape path; `ss` / kube-rbac-proxy / SNAT peers; `:9100` / `:9101` | monitoring | [monitoring catalog](labs/monitoring/README.md) · [metrics-scrape-path](labs/monitoring/metrics-scrape-path.md) |
| Dump Prometheus metrics offline; `oc adm must-gather -- gather_metrics`; `gather_metrics_tsdb` No such file; `--match` parse error `inside braces: '('`; OpenMetrics → TSDB `promtool create-blocks-from`; `mmap, size 0`; serve local Prometheus | monitoring | [prometheus-must-gather-dump](labs/monitoring/prometheus-must-gather-dump.md) |
| High-scale cluster / ODF config notes | scale | [high-scale-config-notes](labs/scale/high-scale-config-notes.md) |
| CNV memory tiering (swap, KSM, FPR, THP, transparent huge pages, descheduler, autopilot); Alertbox alerting dashboard; HammerDB (TPROC-C) workload VMs and results; env / install; `ClusterVersionOverridesSet` upgrade blocker; ESXi install / iDRAC Redfish / VirtualMedia / BootSourceOverride / BootOrder LIVE vs PENDING (comparison host); ESXi VM on routable/public VLAN, port group, access vs tagged / `--vlan-id`, uplink/MAC vs vmnicN, Host Client network dropdown bug | virtualization + scale | [memory-tiering lab-setup](labs/memory-tiering/lab-setup.md) |
| Live migration strategies: auto-converge, pre-copy, post-copy, `completionTimeoutPerGiB`, migration mode switch, QEMU throttle; KubeVirt/CNV migration strategy | virtualization | [autoconverge-precopy-postcopy](labs/live-migration/autoconverge-precopy-postcopy.md) |
| Fedora CSB bootable USB | os-install | [fedora-csb-installation](labs/os-install/fedora-csb-installation.md) |

## Blogs

| Topic | Article |
| ----- | ------- |
| HCP + KubeVirt provider | [hosted-control-plane-with-the-kubevirt-provider](resources/blogs/hosted-control-plane-with-the-kubevirt-provider.md) |
| HCP resource usage / QPS | [hcp-resource-usage-pattern](resources/blogs/hcp-resource-usage-pattern.md) |
| Hypershift KubeVirt cluster config | [hypershift-kubevirt-cluster-config](resources/blogs/hypershift-kubevirt-cluster-config.md) |

## Resources

| Kind | Path |
| ---- | ---- |
| YAML templates | [resources/templates/](resources/templates/) (cnv, odf, multus, localnet, …) |
| Helper scripts | [resources/scripts/](resources/scripts/) (ceph, cnv, node, promethus, …) |
| Blogs | [resources/blogs/](resources/blogs/) |
