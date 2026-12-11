# Task 09 — HA control plane

## Objective

Tell stacked etcd from external etcd, and state the command that joins another control-plane node.

## Time

6 min.

## Starting state

- kubeadm cluster, or kind `cka-prep` (single control plane).

## Requirements

1. Decide whether etcd is stacked (static Pod on the control-plane node) or external.
2. Record the `kubeadm join --control-plane` shape you would use to add a control-plane node.
3. Do not join a node on this shared cluster.

## Procedure

Exam: `ssh` the control-plane host, then look at the static Pod manifests and the kubeadm config.

kind `cka-prep` has no SSH. It is a single control plane with a stacked etcd static Pod. The commands below are the exam commands.

```bash
ls /etc/kubernetes/manifests
kubectl get cm kubeadm-config -o yaml -n kube-system
```

Stacked etcd: `etcd.yaml` is in that manifests directory and the kubeadm config has a local etcd endpoint. External etcd: no local `etcd.yaml`, and the config lists external etcd endpoints.

The join token and certificate key come from the first control plane:

```bash
kubeadm token create --print-join-command
kubeadm init phase upload-certs --upload-certs
```

A second control-plane node joins with that join command plus `--control-plane` and `--certificate-key <key>`. `kubeadm join -h` lists both flags.

## Verify

- You can say stacked or external for this cluster, and where you read it.
- You can write the extra flags a control-plane join needs beyond a worker join.
