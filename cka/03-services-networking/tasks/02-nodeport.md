# Task 02 — NodePort Service

## Objective

Publish an app on a fixed NodePort.

## Time

4 min.

## Starting state

- Working cluster; Deployment/Service from task 01 may be reused or recreated in `net-lab`.

## Requirements

1. Ensure Deployment `web` exists in `net-lab`.
2. Create or patch Service `web-node` of type **NodePort** exposing port 80 with **nodePort 30080**.
3. Confirm `kubectl get svc web-node` shows `80:30080/TCP`.

## Procedure

Candidate shell. `kubectl create service nodeport -h` shows `--node-port`.

```bash
kubectl create service nodeport web-node --tcp=80:80 --node-port=30080 -n net-lab
```

The Service must select the existing `web` Pods. `kubectl create service` writes selector `app=web-node`. If the Deployment label is `app=web`, dry-run, change the selector, and apply:

```bash
kubectl create service nodeport web-node --tcp=80:80 --node-port=30080 --dry-run=client -o yaml -n net-lab > web-node.yaml
```

kind often cannot reach `<nodeIP>:30080` from the host. The exam grades the Service object (`80:30080/TCP`).

## Verify

```bash
kubectl -n net-lab get svc web-node -o yaml | grep -A3 ports
```

(From a kind node, traffic to `<nodeIP>:30080` may work depending on networking; API object correctness is the primary check.)
