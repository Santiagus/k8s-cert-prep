# cka/01-cluster-architecture

Cluster Architecture, Installation & Configuration (25%). Numbered files are the tasks. Each file is the guide: objective, procedure, and verify.

| # | File | Focus | Time |
|---|------|--------|------|
| 01 | [01-rbac-serviceaccount.md](01-rbac-serviceaccount.md) | SA + Role + RoleBinding | 6 min |
| 02 | [02-clusterrole-nodes.md](02-clusterrole-nodes.md) | ClusterRole / ClusterRoleBinding | 4 min |
| 03 | [03-etcd-snapshot.md](03-etcd-snapshot.md) | etcd snapshot save and restore | 8 min |
| 04 | [04-kustomize-deploy.md](04-kustomize-deploy.md) | `kubectl apply -k` | 8 min |
| 05 | [05-helm-install.md](05-helm-install.md) | Helm install | 6 min |
| 06 | [06-crd-inspect.md](06-crd-inspect.md) | CRDs / CNI / CSI / CRI | 6 min |
| 07 | [07-control-plane-nodes.md](07-control-plane-nodes.md) | Control plane and node processes | 6 min |
| 08 | [08-kubeadm-lifecycle.md](08-kubeadm-lifecycle.md) | kubeadm upgrade and certificates | 8 min |
| 09 | [09-ha-control-plane.md](09-ha-control-plane.md) | Stacked vs external etcd, join | 6 min |
| 10 | [10-helm-upgrade.md](10-helm-upgrade.md) | Helm upgrade and rollback | 6 min |
| | | **Total** | **64 min** |

## NOTES

Official competencies (CNCF curriculum): RBAC; install infrastructure; kubeadm create/manage; cluster lifecycle; HA control plane; Helm & Kustomize; CNI/CSI/CRI; CRDs & operators.

### Skill checklist

- [ ] Control plane: API server, scheduler, controller-manager, etcd, cloud-controller (if any) — [07-control-plane-nodes.md](07-control-plane-nodes.md)
- [ ] Node: kubelet, kube-proxy, container runtime (CRI) — [07-control-plane-nodes.md](07-control-plane-nodes.md), [06-crd-inspect.md](06-crd-inspect.md)
- [ ] RBAC: Role / ClusterRole / RoleBinding / ClusterRoleBinding / ServiceAccount — [01-rbac-serviceaccount.md](01-rbac-serviceaccount.md), [02-clusterrole-nodes.md](02-clusterrole-nodes.md)
- [ ] kubeadm: `init`, `join`, `upgrade`, certificates — [08-kubeadm-lifecycle.md](08-kubeadm-lifecycle.md)
- [ ] etcd: snapshot save / restore (kubeadm paths) — [03-etcd-snapshot.md](03-etcd-snapshot.md)
- [ ] HA: stacked vs external etcd; multiple control-plane join — [09-ha-control-plane.md](09-ha-control-plane.md)
- [ ] Helm: install / upgrade / rollback a chart — [05-helm-install.md](05-helm-install.md), [10-helm-upgrade.md](10-helm-upgrade.md)
- [ ] Kustomize: `kubectl apply -k` — [04-kustomize-deploy.md](04-kustomize-deploy.md)
- [ ] Extension interfaces: CNI, CSI, CRI — [06-crd-inspect.md](06-crd-inspect.md)
- [ ] CRDs: find installed CRDs; install a simple operator/chart that owns CRs — [06-crd-inspect.md](06-crd-inspect.md), [05-helm-install.md](05-helm-install.md)

### Mental model

```
kubectl → API server → etcd
              ↓
         controllers / scheduler
              ↓
           kubelet (node) → CRI → containers
```

### High-value commands

```bash
kubectl get nodes -o wide
kubectl get --raw /readyz?verbose
kubectl get componentstatuses   # deprecated but still seen; prefer /readyz
kubectl auth can-i list pods --as=system:serviceaccount:ns:sa -n ns
etcdctl snapshot save /path/snap.db   # with etcdctl + certs on control plane
kubeadm upgrade plan
kubeadm upgrade apply <version>
helm list -A
kubectl apply -k overlays/prod
kubectl get crd
```

### Doc links

- [Components](https://kubernetes.io/docs/concepts/overview/components/)
- [kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/)
- [etcd backup/restore](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/) ([restore](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/#restoring-an-etcd-cluster))
- [etcd disaster recovery](https://etcd.io/docs/latest/op-guide/recovery/) — new member IDs and `--initial-cluster` on restore
- [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Certificates](https://kubernetes.io/docs/setup/best-practices/certificates/)
- [Helm](https://helm.sh/docs/)
- [Kustomize](https://kubectl.docs.kubernetes.io/references/kustomize/)
- [Operators](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
- [CRI](https://kubernetes.io/docs/concepts/architecture/cri/) / [CNI](https://www.cni.dev/) / [CSI](https://kubernetes-csi.github.io/docs/)

### Lab notes

- Daily practice: [labs/kind-bootstrap/](../../labs/kind-bootstrap/).
- etcd snapshot on **kubeadm** nodes uses host certs under `/etc/kubernetes/pki/etcd/`. On **kind**, etcd runs in the control-plane container — the etcd snapshot task shows both paths.
- Restore order (disposable cluster only): stop API servers, restore into a new data dir, retarget the etcd static Pod `hostPath`, restart API servers. This kind image is etcd 3.5.10 with no `etcdutl` binary, so the command present is `etcdctl snapshot restore`. Do not restore on `cka-prep`.
- HA control plane: understand `kubeadm join --control-plane`; full three-CP lab is optional on VMs.

### Gaps

<!-- What you missed -->
