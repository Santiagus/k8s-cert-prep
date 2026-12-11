# CKA

Certified Kubernetes Administrator prep. Domain weights from the [CNCF CKA page](https://www.cncf.io/training/certification/cka/) / [cncf/curriculum](https://github.com/cncf/curriculum) (verified Nov 2025).

## Domains & weights

| # | Domain | Weight | Folder |
|---|--------|--------|--------|
| 01 | Cluster Architecture, Installation & Configuration | 25% | [01-cluster-architecture/](01-cluster-architecture/) |
| 02 | Workloads & Scheduling | 15% | [02-workloads-scheduling/](02-workloads-scheduling/) |
| 03 | Services & Networking | 20% | [03-services-networking/](03-services-networking/) |
| 04 | Storage | 10% | [04-storage/](04-storage/) |
| 05 | Troubleshooting | 30% | [05-troubleshooting/](05-troubleshooting/) |

## Topic index

- [01 Cluster Architecture](01-cluster-architecture/notes.md) — control plane, etcd, kubeadm, upgrades, HA
- [02 Workloads & Scheduling](02-workloads-scheduling/notes.md) — Deployments, Jobs, ConfigMaps/Secrets, scheduling
- [03 Services & Networking](03-services-networking/notes.md) — Services, Ingress, NetworkPolicies, CoreDNS, CNI
- [04 Storage](04-storage/notes.md) — volumes, PV/PVC, StorageClass, dynamic provisioning
- [05 Troubleshooting](05-troubleshooting/notes.md) — cluster, node, and application failure diagnosis

Each topic has `notes.md`, `tasks/`, and `solutions/`. Follow them in order from [docs/study-guide.md](../docs/study-guide.md): notes, then tasks, then solutions, then the matching exam sim.

The **Time** line on each task is an exam-pace target once the procedure is familiar. A first attempt runs longer. The sitting is 2 hours for about 15–20 items, so a single item should usually land under 10 minutes. Stop at the number. Kind-only setup (Ingress controller, Gateway CRDs, Helm install, copying `etcdctl`) is called out on the task and is not part of that number.
