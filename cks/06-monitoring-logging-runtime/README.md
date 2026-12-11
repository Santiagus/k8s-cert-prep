# cks/06-monitoring-logging-runtime

Monitoring, Logging and Runtime Security (20%). Numbered files are the tasks.

- [01-audit-policy-sketch.md](01-audit-policy-sketch.md) — audit policy — 8 min
- [02-readonly-rootfs.md](02-readonly-rootfs.md) — read-only root — 5 min
- [03-falco-rule-sketch.md](03-falco-rule-sketch.md) — Falco shell rule — 8 min
- [04-find-privileged-pods.md](04-find-privileged-pods.md) — find privileged Pods — 6 min
- [05-audit-secrets-exec.md](05-audit-secrets-exec.md) — audit Secrets and exec — 6 min
- [06-immutable-pod.md](06-immutable-pod.md) — immutable Pod — 7 min

**Total: 40 min.**

## NOTES

Competencies: behavioral detection; threat investigation; immutability at runtime; Kubernetes audit logs.

### Skill checklist

- [ ] Audit levels `None` / `Metadata` / `Request` / `RequestResponse` — [01-audit-policy-sketch.md](01-audit-policy-sketch.md), [05-audit-secrets-exec.md](05-audit-secrets-exec.md)
- [ ] Stage, resource, user, and namespace filters — [05-audit-secrets-exec.md](05-audit-secrets-exec.md)
- [ ] kube-apiserver flags `--audit-policy-file`, `--audit-log-path` — [01-audit-policy-sketch.md](01-audit-policy-sketch.md), [05-audit-secrets-exec.md](05-audit-secrets-exec.md)
- [ ] Falco rule for a shell in a container — [03-falco-rule-sketch.md](03-falco-rule-sketch.md)
- [ ] Immutable workload: read-only root, no privilege escalation, drop caps — [02-readonly-rootfs.md](02-readonly-rootfs.md), [06-immutable-pod.md](06-immutable-pod.md)
- [ ] Investigate privileged Pods, hostPath, and unexpected ServiceAccounts — [04-find-privileged-pods.md](04-find-privileged-pods.md)
- [ ] Detect, then contain (delete the Pod, fix the template, or enforce PSA) — [04-find-privileged-pods.md](04-find-privileged-pods.md)

### High-value commands

```bash
kubectl explain --api-version=audit.k8s.io/v1 policy
kubectl get pods -A -o json | jq '.items[] | select(.spec.hostNetwork==true) | .metadata'
kubectl get pods -A -o json | jq '.items[] | select(.spec.containers[].securityContext.privileged==true)'
kubectl logs -l app.kubernetes.io/name=falco --tail=50 -n falco
```

### Mental model

```
API requests → audit log (who/what/when)
syscalls / container events → Falco alerts
Pod securityContext → reduce what malware can do if it lands
```

### Doc / tool links

- [Auditing](https://kubernetes.io/docs/tasks/debug/debug-cluster/audit/)
- [Falco docs](https://falco.org/docs/)
- [Falco rules](https://falco.org/docs/rules/)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)
- [resources/cks-tools.md](../../resources/cks-tools.md)

### Gaps

<!-- after practice -->
