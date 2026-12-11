# Task 06 — API server, etcd, and kubelet flags

## Objective

Read the control-plane flags that a CIS-style review checks, without pasting benchmark text.

## Time

8 min.

## Starting state

- kubeadm control plane, or kind `cka-prep`.

## Requirements

1. On the control-plane host, open `/etc/kubernetes/manifests/kube-apiserver.yaml` and `/etc/kubernetes/manifests/etcd.yaml`.
2. Record whether `--anonymous-auth` is false, whether an insecure port is absent, and which etcd client certificate files the API server uses.
3. Record the kubelet anonymous-auth setting from the kubelet config on that node.
4. Confirm no cluster-admin binding exists for `system:anonymous` or `system:unauthenticated`.

## Procedure

Exam: `ssh` the control-plane host named in the question, then read the files there.

kind `cka-prep` has no SSH. The manifests are still under `/etc/kubernetes/manifests` on the control-plane node. The commands below are the exam commands.

```bash
grep -n -e anonymous-auth -e insecure -e etcd /etc/kubernetes/manifests/kube-apiserver.yaml
grep -n -e cert-file -e key-file -e trusted-ca /etc/kubernetes/manifests/etcd.yaml
```

Kubelet config on a kubeadm node is typically `/var/lib/kubelet/config.yaml`:

```bash
grep -n -e anonymous -e authorization /var/lib/kubelet/config.yaml
```

Back on the candidate shell:

```bash
kubectl get clusterrolebindings -o json | grep -n -e system:anonymous -e system:unauthenticated
```

Do not paste CIS benchmark text into the repo. The flag names are on [kube-apiserver](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-apiserver/) and [Secure a Cluster](https://kubernetes.io/docs/tasks/administer-cluster/securing-a-cluster/).

## Verify

- You can point at the anonymous-auth flag, the etcd cert paths, and the kubelet anonymous setting.
- Anonymous and unauthenticated users are not bound to `cluster-admin`.
