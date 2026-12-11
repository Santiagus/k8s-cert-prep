# cks/01-cluster-setup

Cluster Setup (10%). Numbered files are the tasks.

- [01-default-deny-netpol.md](01-default-deny-netpol.md) — default-deny ingress — 5 min
- [02-ingress-tls.md](02-ingress-tls.md) — Ingress TLS — 8 min
- [03-pod-to-pod-allow.md](03-pod-to-pod-allow.md) — Pod allowlist — 6 min
- [04-egress-dns.md](04-egress-dns.md) — DNS egress — 8 min
- [05-metadata-ipblock.md](05-metadata-ipblock.md) — metadata ipBlock — 6 min
- [06-cis-api-flags.md](06-cis-api-flags.md) — API, etcd, and kubelet flags — 8 min
- [07-verify-binaries.md](07-verify-binaries.md) — release checksums — 5 min
- [08-cni-enforcement.md](08-cni-enforcement.md) — which CNI enforces policy — 4 min

**Total: 50 min.**

## NOTES

Competencies: NetworkPolicies for cluster access; CIS-style review of etcd/kubelet/DNS/API; Ingress TLS; protect node metadata/endpoints; verify platform binaries.

### Skill checklist

- [ ] Default-deny Ingress and Egress with empty `podSelector: {}` — [01-default-deny-netpol.md](01-default-deny-netpol.md), [04-egress-dns.md](04-egress-dns.md)
- [ ] Allowlist Pod-to-Pod and namespace selectors; DNS egress (UDP/TCP 53) — [03-pod-to-pod-allow.md](03-pod-to-pod-allow.md), [04-egress-dns.md](04-egress-dns.md)
- [ ] `ipBlock` / `except` for link-local metadata `169.254.169.254/32` — [05-metadata-ipblock.md](05-metadata-ipblock.md)
- [ ] Ingress TLS Secret (`kubernetes.io/tls`) and host routing — [02-ingress-tls.md](02-ingress-tls.md)
- [ ] kube-apiserver / kubelet / etcd flags (CIS — link only, no PDF paste) — [06-cis-api-flags.md](06-cis-api-flags.md)
- [ ] Dashboard and metrics endpoints; no anonymous admin — [06-cis-api-flags.md](06-cis-api-flags.md)
- [ ] Verify kubeadm / kubectl / kubelet checksums before install — [07-verify-binaries.md](07-verify-binaries.md)
- [ ] CNI must enforce NetworkPolicy (kindnet does not) — [08-cni-enforcement.md](08-cni-enforcement.md)

### High-value commands

```bash
kubectl create ns secure
kubectl apply -f netpol.yaml -n secure
kubectl get netpol -o wide -n secure
kubectl explain networkpolicy.spec --recursive
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout tls.key -out tls.crt -subj "/CN=secure.example.com"
kubectl create secret tls web-tls --cert=tls.crt --key=tls.key -n secure
# On the control plane, after ssh: inspect /etc/kubernetes/manifests/kube-apiserver.yaml
```

### Mental model

```
Client → Ingress (TLS terminate) → Service → Pods
Pods ↔ Pods gated by NetworkPolicy (CNI)
API / etcd / kubelet: flags and network exposure
```

### Doc / tool links

- [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Declare Network Policy](https://kubernetes.io/docs/tasks/administer-cluster/declare-network-policy/)
- [Ingress TLS](https://kubernetes.io/docs/concepts/services-networking/ingress/#tls)
- [CIS Kubernetes Benchmark](https://www.cisecurity.org/benchmark/kubernetes) (do not paste proprietary text)
- [kubeadm certificates](https://kubernetes.io/docs/setup/best-practices/certificates/)
- [Secure a Cluster](https://kubernetes.io/docs/tasks/administer-cluster/securing-a-cluster/)
- More: [docs/sources.md](../../docs/sources.md), [resources/cks-tools.md](../../resources/cks-tools.md)

### Lab notes

- Practice objects on kind even when kindnet does not enforce. Check the YAML with `kubectl get` and `kubectl describe`.
- Metadata IP drills have no cloud IMDS on kind. The `ipBlock` is still the object to write.
- Cross-link CKA networking: [cka/03-services-networking/](../../cka/03-services-networking/).

### Gaps

<!-- after practice -->
