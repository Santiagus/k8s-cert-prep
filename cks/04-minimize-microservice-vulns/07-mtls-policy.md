# Task 07 — Peer mTLS policy

## Objective

Write a namespace-scoped strict mTLS policy and say which product admits it.

## Time

6 min.

## Starting state

- Working cluster. Istio and Cilium CRDs are not installed on kind `cka-prep`.

## Requirements

1. A local file `peer-auth.yaml` for Istio `PeerAuthentication` in namespace `cks-psa`, mode `STRICT`.
2. One sentence under **Gaps** in this folder’s `README.md`: Istio uses `PeerAuthentication`; Cilium uses a `CiliumNetworkPolicy` with authentication. Do not install a mesh for this task.
3. Apply the file only when `kubectl get crd peerauthentications.security.istio.io` succeeds.

## Procedure

Copy the strict example from the [Istio PeerAuthentication](https://istio.io/latest/docs/reference/config/security/peer_authentication/) page. Set `metadata.namespace: cks-psa` and `spec.mtls.mode: STRICT`. An empty `selector` applies the policy to the whole namespace.

```bash
kubectl get crd peerauthentications.security.istio.io
```

kind `cka-prep` has no Istio CRD. The file is the deliverable. The exam applies it only on a cluster where that CRD exists.

## Verify

- `peer-auth.yaml` names `PeerAuthentication`, namespace `cks-psa`, and mode `STRICT`.
- The Gaps line names Istio and Cilium.
