# Task 06 — Localhost seccomp profile

## Objective

Point a container at a node-local seccomp profile.

## Time

6 min.

## Starting state

- Working cluster. The profile file must exist on the node that runs the Pod.

## Requirements

1. Namespace `cks-sys`.
2. A profile file on the node at the kubelet seccomp directory, named `cka-audit.json`, with `defaultAction: SCMP_ACT_ERRNO` and an allow list that includes the calls a pause container needs, **or** `defaultAction: SCMP_ACT_LOG` so the Pod still starts.
3. Pod `seccomp-local` sets `seccompProfile.type: Localhost` and `localhostProfile: cka-audit.json`.

## Procedure

Exam: `ssh` the node that will run the Pod. kubelet looks up `Localhost` profiles under `/var/lib/kubelet/seccomp/`. Copy a profile from [Restrict a Container's Syscalls with seccomp](https://kubernetes.io/docs/tutorials/security/seccomp/).

kind `cka-prep` has no SSH, and the kind node image often has no custom profile directory. The Pod fields are still the exam answer. Use `RuntimeDefault` (task 01) when the question only asks for the runtime default.

```bash
kubectl create ns cks-sys
kubectl run seccomp-local --image=registry.k8s.io/pause:3.9 --dry-run=client -o yaml -n cks-sys > seccomp-local.yaml
```

Set `spec.securityContext.seccompProfile.type` to `Localhost` and `localhostProfile` to `cka-audit.json`. `kubectl explain pod.spec.securityContext.seccompProfile`. Apply only after the file is on the node. If the node has no profile, leave the YAML correct and record that under **Gaps** in this folder’s `README.md`.

## Verify

```bash
kubectl get pod seccomp-local -o yaml -n cks-sys | grep -A3 seccompProfile
```

Expect `type: Localhost` and `localhostProfile: cka-audit.json` when the Pod was accepted. A node without the file rejects the Pod; the YAML is still the answer.
