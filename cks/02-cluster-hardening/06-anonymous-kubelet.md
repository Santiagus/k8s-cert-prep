# Task 06 — Anonymous API access and kubelet auth

## Objective

Show that anonymous API calls are denied, and read the kubelet authorization mode.

## Time

6 min.

## Starting state

- Working cluster. kubelet config is on the node.

## Requirements

1. `system:anonymous` cannot list Pods in `default` and cannot list Secrets in `kube-system`.
2. On the node, kubelet authorization mode is `Webhook` and anonymous auth is disabled.
3. kubeadm upgrade stays the CKA lifecycle task. Do not repeat a full upgrade here.

## Procedure

Candidate shell for the API check. Same on the exam.

```bash
kubectl auth can-i list pods --as=system:anonymous -n default
kubectl auth can-i list secrets --as=system:anonymous -n kube-system
```

Expect `no` and `no`.

Exam: `ssh` the node, then read the kubelet config (kubeadm path `/var/lib/kubelet/config.yaml`):

```bash
grep -n -e anonymous -e authorization -e mode /var/lib/kubelet/config.yaml
```

kind `cka-prep` has no SSH. The `auth can-i` checks still run. Webhook plus `anonymous.enabled: false` is the setting the exam wants on the node.

Upgrade plan and apply: [cka/01-cluster-architecture/08-kubeadm-lifecycle.md](../../cka/01-cluster-architecture/08-kubeadm-lifecycle.md).

## Verify

```bash
kubectl auth can-i list pods --as=system:anonymous -n default
```

Expect `no`.
