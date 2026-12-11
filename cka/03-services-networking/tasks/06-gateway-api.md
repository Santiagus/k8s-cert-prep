# Task 06 — Gateway API HTTPRoute (authoring)

## Objective

Author Gateway API objects that route `shop.example.com` to Service `web` in `net-lab`.

## Time

10 min once the CRDs exist. Installing them on kind is extra.

## Starting state

- Service `web` in `net-lab` (create a minimal Deployment+Service if needed).
- Installing a full Gateway controller is optional for this task; focus on correct YAML. If you install one (OSS), verify end-to-end.

## Requirements

1. Install Gateway API standard CRDs **or** assume they are present (`kubectl get crd gateways.gateway.networking.k8s.io`).
2. Create a `GatewayClass` named `cka-example` (controllerName can be a placeholder string if no controller is installed, e.g. `example.com/cka`).
3. Create a `Gateway` `shop-gw` in `net-lab` listening HTTP `:80` with that GatewayClass.
4. Create an `HTTPRoute` `shop-route` attaching to that Gateway, matching host `shop.example.com`, forwarding to Service `web` port 80.

## Procedure

An exam question that uses Gateway API already has the CRDs. This kind cluster usually does not. Install the standard channel from [Gateway API install](https://gateway-api.sigs.k8s.io/guides/) (allowed in the exam browser).

Copy GatewayClass, Gateway, and HTTPRoute from that guide. Change names to `cka-example`, `shop-gw`, `shop-route`, host `shop.example.com`, backend Service `web` port 80. Do not memorize the schemas. After the CRDs exist, `kubectl explain gateway.spec` and `kubectl explain httproute.spec`.

A controller is optional for this task. On the exam, install one only if the question says to.

## Verify

```bash
kubectl get gatewayclass cka-example
kubectl -n net-lab get gateway shop-gw
kubectl -n net-lab get httproute shop-route -o yaml
```

Docs: [Gateway API](https://gateway-api.sigs.k8s.io/).
