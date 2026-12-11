# cka/02-workloads-scheduling

Workloads & Scheduling (15%). Numbered files are the tasks.

| # | File | Focus | Time |
|---|------|--------|------|
| 01 | [01-deployment-rollout.md](01-deployment-rollout.md) | Rollout, rollback, scale | 5 min |
| 02 | [02-configmap-secret.md](02-configmap-secret.md) | ConfigMap + Secret | 8 min |
| 03 | [03-job-cronjob.md](03-job-cronjob.md) | Job + CronJob | 5 min |
| 04 | [04-resources-hpa.md](04-resources-hpa.md) | Requests, limits, HPA | 6 min |
| 05 | [05-affinity-taints.md](05-affinity-taints.md) | Node affinity and taints | 8 min |
| 06 | [06-probes.md](06-probes.md) | Liveness and readiness | 6 min |
| 07 | [07-quota-limitrange.md](07-quota-limitrange.md) | ResourceQuota and LimitRange | 6 min |
| 08 | [08-daemonset.md](08-daemonset.md) | DaemonSet | 5 min |
| 09 | [09-nodeselector-antiaffinity.md](09-nodeselector-antiaffinity.md) | nodeSelector and pod anti-affinity | 8 min |
| | | **Total** | **57 min** |

## NOTES

Competencies: Deployments (rollout/rollback); ConfigMaps & Secrets; autoscaling; self-healing primitives; Pod admission & scheduling (limits, affinity, etc.).

### Skill checklist

- [ ] Deployments: create, scale, `set image`, rollout history / undo — [01-deployment-rollout.md](01-deployment-rollout.md)
- [ ] Jobs / CronJobs — [03-job-cronjob.md](03-job-cronjob.md)
- [ ] ConfigMaps & Secrets as env and volumes — [02-configmap-secret.md](02-configmap-secret.md)
- [ ] Probes: liveness, readiness, startup — [06-probes.md](06-probes.md)
- [ ] Requests / limits; LimitRange / ResourceQuota — [04-resources-hpa.md](04-resources-hpa.md), [07-quota-limitrange.md](07-quota-limitrange.md)
- [ ] HPA (`kubectl autoscale` / `autoscaling/v2`) — [04-resources-hpa.md](04-resources-hpa.md)
- [ ] nodeSelector, nodeAffinity, podAffinity / anti-affinity — [05-affinity-taints.md](05-affinity-taints.md), [09-nodeselector-antiaffinity.md](09-nodeselector-antiaffinity.md)
- [ ] taints & tolerations — [05-affinity-taints.md](05-affinity-taints.md)
- [ ] DaemonSet — [08-daemonset.md](08-daemonset.md)

### High-value commands

```bash
kubectl create deployment web --image=nginx:1.25 --replicas=3
kubectl set image deploy/web nginx=nginx:1.26
kubectl rollout undo deploy/web
kubectl scale deploy/web --replicas=5
kubectl autoscale deploy/web --min=2 --max=6 --cpu-percent=70
kubectl create configmap … / secret …
kubectl taint nodes <n> sku=gpu:NoSchedule
```

### Doc links

- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/) / [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) / [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Probe configuration](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Resource management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [HPA](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [Assigning Pods to nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Taints and tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)

### Exam tips

- Metrics Server is required for real HPA CPU metrics. kind may need metrics-server before an HPA can scale; the HPA task notes this.
- Prefer imperative Deployment create, then a dry-run edit for probes and affinity.

### Gaps

<!-- after practice -->
