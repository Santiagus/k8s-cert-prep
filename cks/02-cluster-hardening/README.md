# cks/02-cluster-hardening

Cluster Hardening (15%). Numbered files are the tasks.

- [01-sa-automount.md](01-sa-automount.md) — automount token — 4 min
- [02-minimal-rbac.md](02-minimal-rbac.md) — minimal Role — 5 min
- [03-secret-reader-rbac.md](03-secret-reader-rbac.md) — secret reader — 5 min
- [04-default-sa-no-bind.md](04-default-sa-no-bind.md) — dedicated SA — 7 min
- [05-auth-can-i-audit.md](05-auth-can-i-audit.md) — auth can-i — 4 min
- [06-anonymous-kubelet.md](06-anonymous-kubelet.md) — anonymous API and kubelet auth — 6 min
- [07-binding-scope.md](07-binding-scope.md) — RoleBinding vs ClusterRoleBinding — 5 min

**Total: 36 min.**

## NOTES

Competencies: least-privilege RBAC; ServiceAccount hygiene; restrict API access; upgrade Kubernetes securely.

### Skill checklist

- [ ] Role / ClusterRole with minimal verbs and resources — [02-minimal-rbac.md](02-minimal-rbac.md), [03-secret-reader-rbac.md](03-secret-reader-rbac.md)
- [ ] RoleBinding vs ClusterRoleBinding scope — [07-binding-scope.md](07-binding-scope.md)
- [ ] Dedicated ServiceAccounts; do not privilege `default` — [04-default-sa-no-bind.md](04-default-sa-no-bind.md)
- [ ] `automountServiceAccountToken: false` when the Pod does not call the API — [01-sa-automount.md](01-sa-automount.md)
- [ ] `kubectl auth can-i` as the ServiceAccount — [05-auth-can-i-audit.md](05-auth-can-i-audit.md)
- [ ] API server authn/authz flags; anonymous requests — [06-anonymous-kubelet.md](06-anonymous-kubelet.md)
- [ ] kubelet authorization and anonymous auth — [06-anonymous-kubelet.md](06-anonymous-kubelet.md)
- [ ] kubeadm upgrade plan/apply — [cka/01-cluster-architecture/08-kubeadm-lifecycle.md](../../cka/01-cluster-architecture/08-kubeadm-lifecycle.md)

### High-value commands

```bash
kubectl create sa app -n secure
kubectl create role cm-reader --verb=get,list --resource=configmaps -n secure
kubectl create rolebinding cm-reader --role=cm-reader --serviceaccount=secure:app -n secure
kubectl auth can-i list secrets --as=system:serviceaccount:secure:app -n secure
kubectl auth can-i --list --as=system:serviceaccount:secure:app -n secure
kubectl get clusterrole system:discovery -o yaml
```

### Mental model

```
Subject (User / Group / SA)
    → RoleBinding / ClusterRoleBinding
        → Role / ClusterRole (verbs × resources × apiGroups)
            → API server authorization
```

### Doc links

- [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Manage Service Accounts](https://kubernetes.io/docs/reference/access-authn-authz/service-accounts-admin/)
- [Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#service-account-permissions)
- [Anonymous requests](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#anonymous-requests)
- [kubeadm upgrade](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
- [API Access Control](https://kubernetes.io/docs/concepts/security/api-server-audience-restriction/)
- CKA foundation: [cka/01-cluster-architecture/](../../cka/01-cluster-architecture/)

### Gaps

<!-- after practice -->
