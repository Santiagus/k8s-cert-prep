# Task 03 — Ingress

## Objective

Route host-based HTTP traffic to Service `web` via an Ingress.

## Time

6 min. The exam already has an Ingress controller. Installing one on kind is extra.

## Starting state

- Working cluster with an Ingress controller installed (for kind: [ingress-nginx kind deploy](https://kind.sigs.k8s.io/docs/user/ingress/)).
- Service `web` in `net-lab` from earlier tasks (create if missing).

## Requirements

1. Ingress `web-ing` in `net-lab`.
2. Host `shop.example.com` path `/` (Prefix or ImplementationSpecific as appropriate) backend Service `web` port 80.
3. Ingress shows an address once the controller processes it (may be pending on bare kind without port mappings — object correctness still required).

## Procedure

The exam cluster already has an Ingress controller. This kind cluster does not until you install one ([kind ingress-nginx](https://kind.sigs.k8s.io/docs/user/ingress/)). `--class` must match that controller.

```bash
kubectl create ingress web-ing --class=nginx --rule="shop.example.com/*=web:80" -n net-lab
```

`kubectl create ingress -h` has the `--rule` examples. If the path type must be exact, copy the Ingress example from [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) and change host, Service, and namespace. An empty address on kind is fine; the object is the check.

## Verify

```bash
kubectl -n net-lab get ing web-ing -o yaml
```
