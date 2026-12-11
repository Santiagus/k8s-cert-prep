# cka/03-services-networking

Services & Networking (20%). Numbered files are the tasks.

| # | File | Focus | Time |
|---|------|--------|------|
| 01 | [01-clusterip-dns.md](01-clusterip-dns.md) | ClusterIP and DNS | 5 min |
| 02 | [02-nodeport.md](02-nodeport.md) | NodePort | 4 min |
| 03 | [03-ingress.md](03-ingress.md) | Ingress | 6 min |
| 04 | [04-networkpolicy.md](04-networkpolicy.md) | Ingress NetworkPolicy | 8 min |
| 05 | [05-coredns-check.md](05-coredns-check.md) | CoreDNS | 5 min |
| 06 | [06-gateway-api.md](06-gateway-api.md) | Gateway API | 10 min |
| 07 | [07-loadbalancer.md](07-loadbalancer.md) | LoadBalancer and Endpoints | 4 min |
| 08 | [08-netpol-egress.md](08-netpol-egress.md) | Egress and namespace selector | 8 min |
| | | **Total** | **50 min** |

## NOTES

Competencies: Pod connectivity; NetworkPolicy; Service types & Endpoints; Gateway API; Ingress; CoreDNS.

### Skill checklist

- [ ] ClusterIP / NodePort / LoadBalancer; Endpoints / EndpointSlices — [01-clusterip-dns.md](01-clusterip-dns.md), [02-nodeport.md](02-nodeport.md), [07-loadbalancer.md](07-loadbalancer.md)
- [ ] DNS names: `<svc>.<ns>.svc.cluster.local` — [01-clusterip-dns.md](01-clusterip-dns.md)
- [ ] Ingress resource and controller — [03-ingress.md](03-ingress.md)
- [ ] Gateway API (GatewayClass / Gateway / HTTPRoute) — [06-gateway-api.md](06-gateway-api.md)
- [ ] NetworkPolicy: ingress/egress, podSelector, namespaceSelector, ipBlock — [04-networkpolicy.md](04-networkpolicy.md), [08-netpol-egress.md](08-netpol-egress.md)
- [ ] CoreDNS ConfigMap — [05-coredns-check.md](05-coredns-check.md)

### High-value commands

```bash
kubectl expose deploy/web --port=80 --target-port=80
kubectl get svc,endpoints,ing,netpol,gateway,httproute -A
kubectl run tmp --rm -it --restart=Never --image=busybox:1.36 -- nslookup kubernetes.default
kubectl get cm coredns -o yaml -n kube-system
```

### Doc links

- [Services](https://kubernetes.io/docs/concepts/services-networking/service/)
- [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Declare Network Policy](https://kubernetes.io/docs/tasks/administer-cluster/declare-network-policy/)
- [Gateway API](https://gateway-api.sigs.k8s.io/)
- [Debugging DNS](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/)

### Lab notes

- kind: install an Ingress controller (for example ingress-nginx kind manifests) before Ingress drills.
- NetworkPolicy requires a supporting CNI. See [labs/kind-bootstrap/README.md](../../labs/kind-bootstrap/README.md).
- Gateway API: install CRDs and a controller for end-to-end traffic. YAML authoring still matters without a data plane.

### Gaps

<!-- after practice -->
