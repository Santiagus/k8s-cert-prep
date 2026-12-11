# Task 04 — Default-deny egress + DNS allow

## Objective

Lock down egress while preserving DNS resolution for selected Pods.

## Time

8 min.

## Requirements

1. Namespace `cks-setup`.
2. NetworkPolicy `default-deny-egress` selecting all Pods, policyTypes Egress, no egress rules.
3. NetworkPolicy `allow-web-dns` selecting Pods `app=web`, allowing egress UDP and TCP port 53.
4. (Optional) Also allow egress to an in-cluster Service CIDR if your CNI requires it for kube-dns — document what you chose.

## Procedure

Two policies, both copied from [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) — do not memorize the egress schema.

1. `default-deny-egress`: empty `podSelector`, `policyTypes: [Egress]`, no egress rules.
2. `allow-web-dns`: selector `app=web`, egress UDP 53 and TCP 53.

`kubectl explain networkpolicy.spec.egress`. The `app=web` Pod is from task 01.

kindnet will not enforce these. If you also need the cluster DNS Service IP, note what you added. The exam CNI enforces the object as written.

## Verify

```bash
kubectl get netpol default-deny-egress allow-web-dns -o yaml -n cks-setup
```
