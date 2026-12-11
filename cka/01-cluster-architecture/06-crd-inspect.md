# Task 06 — CRDs and extension interfaces

## Objective

Inventory CRDs and map CNI / CSI / CRI in your lab cluster.

## Time

6 min.

## Starting state

- Working kind or kubeadm cluster.

## Requirements

1. List CustomResourceDefinitions; note count and 2–3 example names.
2. Identify the container runtime from node status / `node.info` (CRI).
3. Identify which CNI plugin is in use (kindnet, Calico, etc.) from DaemonSets / node annotations / docs for your lab.
4. List StorageClasses and name the CSI driver or provisioner string if present (local-path uses a provisioner name, not always a full CSI driver).
5. Write 3–5 bullet answers into the **Gaps** section of this folder’s `README.md`. Do not invent values; use your cluster.

## Procedure

Candidate shell. Same commands on the exam. Write what you see into the **Gaps** section of this folder’s `README.md`. Do not invent names.

```bash
kubectl get crd
kubectl get nodes -o wide
kubectl describe node <name> | grep -i "container runtime"
kubectl get ds -A
kubectl get sc
```

kind uses containerd and kindnet, and `local-path` as the provisioner. An exam node can name a different CNI and StorageClass. The fields you read are the same.

## How to read the output

`kubectl get crd` with no rows (`No resources found`) means this cluster has zero CRDs. That is normal on a fresh kind cluster before a chart or operator installs any. It is not a kind-only display bug, and it is not the output to expect on the exam. The exam runs the same command against a pre-built cluster that often already has CRDs. Write down the names that appear. If that cluster also has none, the count is 0 — do not invent names.

A cluster that has cert-manager installed looks like this. These names are a sample of the columns, not this lab and not an exam answer:

```text
NAME                                 CREATED AT
certificates.cert-manager.io         2026-01-01T00:00:00Z
clusterissuers.cert-manager.io       2026-01-01T00:00:00Z
issuers.cert-manager.io              2026-01-01T00:00:00Z
```

CRI is the `CONTAINER-RUNTIME` column of `kubectl get nodes -o wide` (`containerd://1.7.13` on this lab). That value is `status.nodeInfo.containerRuntimeVersion`. `kubectl describe node` prints it as `Container Runtime Version` (with spaces), so `grep containerRuntime` matches nothing.

CNI is the DaemonSet from `kubectl get ds -A` that is not `kube-proxy`. On this lab that is `kube-system/kindnet`. `kube-proxy` programs Service traffic. Other clusters name the CNI DaemonSet `calico-node`, `cilium`, or `kube-flannel-ds`.

Storage is the `PROVISIONER` column of `kubectl get sc`. On this lab both `local-path` and `standard` use `rancher.io/local-path`. That string is the provisioner the requirement asks for.

## Verify

```bash
kubectl get crd
kubectl get nodes -o wide
kubectl get ds -A
kubectl get sc
```

You can explain in one sentence each: what CNI, CSI/provisioner, and CRI do.
