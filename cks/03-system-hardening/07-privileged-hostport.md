# Task 07 — Privileged, hostPort, and host modules

## Objective

Keep a Pod unprivileged, avoid hostPort, and know where a node’s kernel modules are listed.

## Time

6 min.

## Starting state

- Working cluster.

## Requirements

1. Namespace `cks-sys`.
2. Pod `plain` (nginx:1.25) with `privileged: false`, `allowPrivilegeEscalation: false`, and no `hostPort`.
3. Pod Running.
4. State why `hostPort` and a privileged container expose the node, and the exam command that lists kernel modules after `ssh`.

## Procedure

Candidate shell. `kubectl explain pod.spec.containers.securityContext.privileged` and `kubectl explain pod.spec.containers.ports.hostPort`.

```bash
kubectl create ns cks-sys
kubectl run plain --image=nginx:1.25 --dry-run=client -o yaml -n cks-sys > plain.yaml
```

Set `privileged: false` and `allowPrivilegeEscalation: false`. Do not set `hostPort` or `hostNetwork`. Apply the file.

`hostPort` opens that port on the node’s network namespace. `privileged: true` removes the device and capability boundary. NodePort Services are the cluster path that publishes a port without giving the Pod the host network.

Exam: `ssh` the node, then `lsmod` to see loaded modules. Unused modules are a host-hardening item. kind `cka-prep` has no SSH; `lsmod` is the exam command, not a kind substitute.

## Verify

```bash
kubectl get pod plain -o yaml -n cks-sys | grep -e privileged -e hostPort -e hostNetwork
kubectl get pod plain -n cks-sys
```

Expect `privileged: false` and a Running Pod. `hostPort` and `hostNetwork` should be absent.
