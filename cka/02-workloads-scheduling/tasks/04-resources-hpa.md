# Task 04 — Resource requests and HPA

## Objective

Set CPU requests on a Deployment and attach a HorizontalPodAutoscaler.

## Time

6 min.

## Starting state

- Working cluster.
- For HPA to change replica counts based on CPU, Metrics Server must be installed. If metrics are unavailable, still create a valid HPA object and note that in verification.

## Requirements

1. Namespace `hpa-lab`.
2. Deployment `api` with image `nginx:1.25`, **2** replicas, container CPU **request** `100m` and **limit** `200m`.
3. HPA named `api` targeting Deployment `api`: min **2**, max **5**, target CPU utilization **70%**.

## Procedure

Candidate shell. `kubectl set resources -h` and `kubectl autoscale -h`.

```bash
kubectl create ns hpa-lab
kubectl create deployment api --image=nginx:1.25 --replicas=2 -n hpa-lab
kubectl set resources deployment/api --requests=cpu=100m --limits=cpu=200m -n hpa-lab
kubectl autoscale deployment api --min=2 --max=5 --cpu=70% -n hpa-lab
```

The exam cluster usually has Metrics Server, so current CPU can show a number. This kind lab often does not. The HPA object is still valid; current CPU stays `<unknown>`.

## Verify

```bash
kubectl get deploy api -o yaml -n hpa-lab | grep -A5 resources
kubectl get hpa api -n hpa-lab
```
