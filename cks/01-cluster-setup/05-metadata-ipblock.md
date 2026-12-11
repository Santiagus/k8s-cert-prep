# Task 05 — Block cloud metadata via ipBlock

## Objective

Write a NetworkPolicy that denies egress to the classic cloud instance metadata address.

## Time

6 min.

## Requirements

1. Namespace `cks-setup`.
2. NetworkPolicy `deny-metadata` selecting Pods `app=web`.
3. policyTypes include Egress.
4. Use an egress rule pattern that **blocks** `169.254.169.254/32` while still allowing other egress you need — common exam pattern: allow `0.0.0.0/0` with `except: [169.254.169.254/32]` (and separately allow DNS if you also default-deny).
5. Note this is conceptual on kind (no IMDS); correctness of the object matters.

## Procedure

Copy an `ipBlock` egress example from [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/). Allow `0.0.0.0/0` with `except: [169.254.169.254/32]`. Selector `app=web`, `policyTypes: [Egress]`. `kubectl explain networkpolicy.spec.egress.to.ipBlock`.

kind has no cloud metadata service. The exam grades the same object. Do not expect a live block here.

## Verify

```bash
kubectl get netpol deny-metadata -o yaml -n cks-setup
# confirm except or explicit deny targeting 169.254.169.254/32
```
