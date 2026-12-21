# OKD on KubeVirt (home Talos cluster) — paused 2026-12-22

Goal: run OKD as KubeVirt VMs on the home cluster (box, w1, w2) instead of Proxmox:
3 nodes, all control plane + worker, one VM per host.

## Blocker

OKD 5.x (installer here: 5.0.0-okd-scos.10) ships SCOS 10.0 (CentOS Stream 10), which
requires x86-64-v3 (AVX/AVX2/FMA/BMI2). w1 and w2 are Dell Wyse 5070s with a
Celeron J4105 (Gemini Lake): no AVX at all. KubeVirt guests run on the host CPU, so
neither SCOS 10 nor OKD 5's CS10-based payload images can run there under any guest
OS. TCG emulation (KubeVirt `useEmulation`) is cluster-wide and 10-50x slower.

Options when resuming:
- AVX2-capable hardware for w1/w2 (then the plan below works with OKD 5.x), or
- newest OKD 4.x still on SCOS 9 (x86-64-v2), or
- OKD 5.x with all VMs on box (32 GB RAM, ~20 GiB free: below OKD minimums).

## Planned design

- Masters: 3 VMs (schedulable), one per node (required node affinity), plus a temporary
  bootstrap VM on box. Topology logic from the proxmox branch (keepalived VIPs) is not
  needed: API/ingress come from a Cilium LoadBalancer Service.
- Disks: DataVolumes on `nfs-nas` (NFS, csi-driver-nfs); sizes per README.
- Network: VMs on the pod network (masquerade); LoadBalancer IP 192.168.178.47 (free in
  the Cilium pool .44-.47) for 6443/22623/80/443.
- DNS: nip.io, base domain `192.168.178.47.nip.io`, cluster `okd`.
- Boot: SCOS live ISO with embedded ignition (coreos-installer in a container),
  uploaded with virtctl (CDI upload proxy); the installer's stream also has a
  kubevirt containerdisk (`c10s-coreos-kubevirt`).
- Node sizes: box 12 threads/32 GB; w1, w2 4 cores/32 GB, 64 GB SSD (VM disks go on NFS).
