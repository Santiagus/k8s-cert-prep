# cks/03-system-hardening

System Hardening (15%). Numbered files are the tasks.

Confirm weights on the [CNCF CKS page](https://www.cncf.io/training/certification/cks/) before the exam. Some PDF revisions swap Setup and System percentages.

- [01-seccomp-runtime-default.md](01-seccomp-runtime-default.md) — RuntimeDefault seccomp — 4 min
- [02-drop-caps-nonroot.md](02-drop-caps-nonroot.md) — drop caps, non-root — 6 min
- [03-no-privilege-escalation.md](03-no-privilege-escalation.md) — no privilege escalation — 4 min
- [04-no-host-namespaces.md](04-no-host-namespaces.md) — host namespaces — 5 min
- [05-apparmor-annotation.md](05-apparmor-annotation.md) — AppArmor — 5 min
- [06-seccomp-localhost.md](06-seccomp-localhost.md) — localhost seccomp profile — 6 min
- [07-privileged-hostport.md](07-privileged-hostport.md) — privileged, hostPort, kernel modules — 6 min

**Total: 36 min.**

## NOTES

Competencies: reduce host OS attack surface; least-privilege IAM; minimize external network access; AppArmor / seccomp.

### Skill checklist

- [ ] seccomp `RuntimeDefault` and a custom `Localhost` profile — [01-seccomp-runtime-default.md](01-seccomp-runtime-default.md), [06-seccomp-localhost.md](06-seccomp-localhost.md)
- [ ] AppArmor annotation or `appArmorProfile` — [05-apparmor-annotation.md](05-apparmor-annotation.md)
- [ ] Drop Linux capabilities (`drop: ["ALL"]`) — [02-drop-caps-nonroot.md](02-drop-caps-nonroot.md)
- [ ] `runAsNonRoot`, `runAsUser`, `allowPrivilegeEscalation: false` — [02-drop-caps-nonroot.md](02-drop-caps-nonroot.md), [03-no-privilege-escalation.md](03-no-privilege-escalation.md)
- [ ] Avoid `hostNetwork` / `hostPID` / `hostIPC` — [04-no-host-namespaces.md](04-no-host-namespaces.md)
- [ ] Privileged containers — [07-privileged-hostport.md](07-privileged-hostport.md)
- [ ] Node OS modules and services; least privilege on the node — [07-privileged-hostport.md](07-privileged-hostport.md)
- [ ] Firewall, NodePort, and hostPort exposure — [07-privileged-hostport.md](07-privileged-hostport.md)

### High-value fields

```bash
kubectl explain pod.spec.securityContext
kubectl explain pod.spec.containers.securityContext
```

```yaml
securityContext:
  runAsNonRoot: true
  seccompProfile:
    type: RuntimeDefault
```

```yaml
securityContext:
  allowPrivilegeEscalation: false
  capabilities:
    drop: ["ALL"]
  readOnlyRootFilesystem: true
```

### Mental model

```
Host kernel (AppArmor / seccomp / capabilities)
    ↑
  container runtime (CRI)
    ↑
  Pod securityContext + container securityContext
```

### Doc links

- [Seccomp](https://kubernetes.io/docs/tutorials/security/seccomp/)
- [AppArmor](https://kubernetes.io/docs/tutorials/security/apparmor/)
- [Security Context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [Linux kernel security features](https://kubernetes.io/docs/concepts/security/linux-kernel-security-features/)
- Tools overview: [resources/cks-tools.md](../../resources/cks-tools.md)

### Lab notes

- kind nodes may not load AppArmor profiles. Write the manifest anyway. Enforce it on a kubeadm VM when you have one.
- Images that already run as non-root (`nginxinc/nginx-unprivileged`, `registry.k8s.io/pause`) let the Pod start.

### Gaps

<!-- after practice -->
