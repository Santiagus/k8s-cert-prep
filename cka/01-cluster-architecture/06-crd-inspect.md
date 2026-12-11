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
5. Write 3–5 bullet answers into `cka/01-cluster-architecture/notes.md` under Gaps or a short “Lab inventory” section — do not invent values; use your cluster.

## Procedure

Candidate shell. Same commands on the exam. Write what you see into `notes.md`. Do not invent names.

```bash
kubectl get crd
kubectl get nodes -o wide
kubectl describe node <name> | grep -i containerRuntime
kubectl get ds -A
kubectl get sc
```

kind uses containerd and kindnet, and `local-path` as the provisioner. An exam node can name a different CNI and StorageClass. The fields you read are the same.

## Verify

```bash
kubectl get crd
kubectl get nodes -o wide
kubectl get ds -A
kubectl get sc
```

You can explain in one sentence each: what CNI, CSI/provisioner, and CRI do.
