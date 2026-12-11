# cka/05-troubleshooting

Troubleshooting (30%). Numbered files are the tasks.

Apply the matching file under [setup/](setup/) when a task says so, then follow that task’s procedure.

| # | File | Focus | Time |
|---|------|--------|------|
| 01 | [01-crashloop.md](01-crashloop.md) | CrashLoopBackOff | 6 min |
| 02 | [02-imagepull.md](02-imagepull.md) | ImagePullBackOff | 4 min |
| 03 | [03-service-endpoints.md](03-service-endpoints.md) | Empty Endpoints | 5 min |
| 04 | [04-pending-scheduling.md](04-pending-scheduling.md) | Pending Pod | 5 min |
| 05 | [05-node-drain.md](05-node-drain.md) | Cordon / drain | 6 min |
| 06 | [06-logs-previous.md](06-logs-previous.md) | logs --previous | 4 min |
| 07 | [07-node-conditions.md](07-node-conditions.md) | Node conditions | 5 min |
| 08 | [08-static-pod-health.md](08-static-pod-health.md) | Static Pod and /readyz | 8 min |
| 09 | [09-dns-vs-app.md](09-dns-vs-app.md) | DNS miss vs application crash | 6 min |
| 10 | [10-kubectl-top.md](10-kubectl-top.md) | kubectl top | 4 min |
| | | **Total** | **53 min** |

## NOTES

Highest CKA weight. Competencies: clusters and nodes; cluster components; resource usage; container output streams; services and networking failures.

### Skill checklist

- [ ] Node NotReady: kubelet, runtime, disk pressure, network — [07-node-conditions.md](07-node-conditions.md)
- [ ] Control plane static Pods under `/etc/kubernetes/manifests` — [08-static-pod-health.md](08-static-pod-health.md)
- [ ] API server / etcd / scheduler / controller-manager health — [08-static-pod-health.md](08-static-pod-health.md)
- [ ] `kubectl describe` and Events; `kubectl logs` / `--previous` — [01-crashloop.md](01-crashloop.md), [06-logs-previous.md](06-logs-previous.md)
- [ ] CrashLoopBackOff, ImagePullBackOff, Pending — [01-crashloop.md](01-crashloop.md), [02-imagepull.md](02-imagepull.md), [04-pending-scheduling.md](04-pending-scheduling.md)
- [ ] Service with empty Endpoints — [03-service-endpoints.md](03-service-endpoints.md)
- [ ] DNS failures versus application failures — [09-dns-vs-app.md](09-dns-vs-app.md)
- [ ] `kubectl top` (needs metrics-server) — [10-kubectl-top.md](10-kubectl-top.md)
- [ ] Cordon / drain / uncordon — [05-node-drain.md](05-node-drain.md)

### Triage order

1. Namespace and object names from the question.
2. `get` / `describe` / Events.
3. `logs` (and `--previous`).
4. `exec` / DNS / Service Endpoints.
5. Node and control-plane checks when the failure is cluster-scoped.

### High-value commands

```bash
kubectl get nodes -o wide
kubectl describe node <n>
kubectl get pods -A -o wide | grep -v Running
kubectl describe pod <p> -n <ns>
kubectl logs <p> --previous -n <ns>
kubectl get endpoints <svc> -n <ns>
kubectl top nodes
kubectl top pods -A
# on the control-plane host, after ssh:
sudo journalctl -u kubelet -n 100 --no-pager
```

### Doc links

- [Debug applications](https://kubernetes.io/docs/tasks/debug/debug-application/)
- [Debug clusters](https://kubernetes.io/docs/tasks/debug/debug-cluster/)
- [Debug Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)
- [Resource metrics pipeline](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/)

### Gaps

<!-- after practice -->
