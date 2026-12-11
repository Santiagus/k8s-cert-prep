# Task 08 — DaemonSet

## Objective

Run one Pod on every node with a DaemonSet.

## Time

5 min.

## Starting state

- Working cluster.

## Requirements

1. Namespace `ds-lab`.
2. DaemonSet `logger`, image `busybox:1.36`, command `sleep 3600`.
3. One Pod is Running on each Ready node.

## Procedure

Candidate shell. There is no `kubectl create daemonset`. Generate a Deployment, change `kind` to `DaemonSet`, and delete `replicas`, `strategy`, and `status`. `kubectl explain daemonset.spec`.

```bash
kubectl create ns ds-lab
kubectl create deployment logger --image=busybox:1.36 --dry-run=client -o yaml -n ds-lab -- sleep 3600 > logger.yaml
```

Edit `logger.yaml`, then:

```bash
kubectl apply -f logger.yaml
```

A DaemonSet is the right controller when every node (or every node matching a selector) must run a copy, which is how kube-proxy and CNI plugins run. A Deployment is for a counted set of replicas.

## Verify

```bash
kubectl get ds logger -n ds-lab
kubectl get pods -o wide -n ds-lab
```

`DESIRED` matches the number of Ready nodes.
