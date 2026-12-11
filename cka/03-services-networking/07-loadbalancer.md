# Task 07 — LoadBalancer Service and Endpoints

## Objective

Expose a Deployment as a LoadBalancer Service and show that it has Endpoints.

## Time

4 min.

## Starting state

- Deployment `web` in `net-lab` from task 01, or create it.

## Requirements

1. Service `web-lb` in `net-lab`, type **LoadBalancer**, port **80**, selecting Deployment `web`.
2. Endpoints (or EndpointSlices) for `web-lb` list the Pod addresses.
3. An empty external IP on kind is acceptable. The type and the Endpoints are the check.

## Procedure

Candidate shell. Same on the exam. `kubectl expose -h`.

```bash
kubectl expose deployment web --name=web-lb --type=LoadBalancer --port=80 -n net-lab
kubectl get endpoints web-lb -n net-lab
```

kind does not hand out a cloud load-balancer address. The exam grades `type: LoadBalancer` and non-empty Endpoints when Pods are Ready.

## Verify

```bash
kubectl get svc web-lb -n net-lab
kubectl get endpointslices -l kubernetes.io/service-name=web-lb -n net-lab
```
