# Task 07 — Control plane and node components

## Objective

Name the control-plane processes and the node processes on this cluster.

## Time

6 min.

## Starting state

- Working cluster.

## Requirements

1. From `kube-system`, identify the API server, scheduler, controller-manager, and etcd.
2. Identify kube-proxy.
3. From a node, name the kubelet and the container runtime (CRI).
4. Write the six names under **Gaps** in this folder’s `README.md`.

## Procedure

Candidate shell. Same on the exam. Static control-plane Pods show up in `kube-system`. `kubectl get pods -n kube-system` and `kubectl get nodes -o wide`.

```bash
kubectl get pods -n kube-system
kubectl get nodes -o wide
kubectl describe node <name> | grep -i "container runtime"
```

kubelet is the node agent. It is not a Pod. The CRI value is the `CONTAINER-RUNTIME` column (`containerd://…` on this lab). kube-proxy is the DaemonSet in `kube-system` that is not the CNI.

## Verify

```bash
kubectl get pods -n kube-system
kubectl get ds -n kube-system
```

Expect Pods whose names start with `kube-apiserver`, `kube-scheduler`, `kube-controller-manager`, and `etcd`, plus a `kube-proxy` DaemonSet.
