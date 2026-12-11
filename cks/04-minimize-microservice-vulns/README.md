# cks/04-minimize-microservice-vulns

Minimize Microservice Vulnerabilities (20%). Numbered files are the tasks.

- [01-psa-baseline.md](01-psa-baseline.md) — PSA baseline — 6 min
- [02-secret-volume.md](02-secret-volume.md) — Secret as a volume — 6 min
- [03-psa-restricted.md](03-psa-restricted.md) — PSA restricted — 8 min
- [04-encryption-config-sketch.md](04-encryption-config-sketch.md) — encryption at rest — 8 min
- [05-no-hostpath.md](05-no-hostpath.md) — emptyDir instead of hostPath — 4 min
- [06-runtimeclass.md](06-runtimeclass.md) — gVisor / Kata RuntimeClass — 5 min
- [07-mtls-policy.md](07-mtls-policy.md) — strict mTLS policy — 6 min

**Total: 43 min.**

## NOTES

Competencies: Pod Security Standards; Secrets management; isolation (tenancy/sandbox); Pod-to-Pod encryption (Cilium/Istio).

### Skill checklist

- [ ] PSA labels `pod-security.kubernetes.io/{enforce,audit,warn}` — [01-psa-baseline.md](01-psa-baseline.md), [03-psa-restricted.md](03-psa-restricted.md)
- [ ] `pod-security.kubernetes.io/enforce-version` — [01-psa-baseline.md](01-psa-baseline.md)
- [ ] Restricted PSS: non-root, drop ALL, RuntimeDefault, no privilege escalation — [03-psa-restricted.md](03-psa-restricted.md)
- [ ] Secrets as volumes; never commit Secret data — [02-secret-volume.md](02-secret-volume.md)
- [ ] Encryption at rest (`EncryptionConfiguration`) — [04-encryption-config-sketch.md](04-encryption-config-sketch.md)
- [ ] Avoid hostPath; gVisor / Kata — [05-no-hostpath.md](05-no-hostpath.md), [06-runtimeclass.md](06-runtimeclass.md)
- [ ] mTLS via a service mesh — [07-mtls-policy.md](07-mtls-policy.md)
- [ ] Namespace tenancy: NetworkPolicy + RBAC + PSA — [01-psa-baseline.md](01-psa-baseline.md), [../01-cluster-setup/01-default-deny-netpol.md](../01-cluster-setup/01-default-deny-netpol.md), [../02-cluster-hardening/02-minimal-rbac.md](../02-cluster-hardening/02-minimal-rbac.md)

### High-value commands

```bash
kubectl create ns secure
kubectl label ns secure \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/warn=baseline \
  pod-security.kubernetes.io/audit=baseline
kubectl create secret generic db --from-literal=password=s3cret -n secure
kubectl explain pod.spec.volumes.secret
```

### Mental model

```
Namespace PSA (admission) → rejects non-compliant Pods
Pod SecurityContext → runtime constraints
Secret → volume mount (tmpfs) → app reads file
Mesh sidecar / Cilium → mTLS between Pods
```

### Doc links

- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/)
- [Secrets good practices](https://kubernetes.io/docs/concepts/configuration/secret/#best-practices)
- [Encrypting Secret Data at Rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)
- [Istio](https://istio.io/latest/docs/) / [Cilium](https://docs.cilium.io/)
- [gVisor](https://gvisor.dev/) / [Kata Containers](https://katacontainers.io/)

### Gaps

<!-- after practice -->
