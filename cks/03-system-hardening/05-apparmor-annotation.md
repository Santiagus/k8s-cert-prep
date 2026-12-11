# Task 05 — AppArmor profile reference

## Objective

Attach an AppArmor profile reference to a container (lab may be annotation-only on kind).

## Time

5 min.

## Requirements

1. Namespace `cks-sys`.
2. Pod `apparmor-pod` with either:
   - annotation `container.apparmor.security.beta.kubernetes.io/<container>: runtime/default`, **or**
   - container `securityContext.appArmorProfile.type: RuntimeDefault` (supported API versions).
3. Pod should be Running if the node supports the profile; if kind rejects/ignores, keep the manifest correct and note node support in Gaps.

## Procedure

Dry-run a Pod, then set container `securityContext.appArmorProfile.type: RuntimeDefault`. The annotation form is the fallback. Copy either from [AppArmor](https://kubernetes.io/docs/tutorials/security/apparmor/). `kubectl explain pod.spec.containers.securityContext.appArmorProfile`.

kind nodes often have no AppArmor. A correct manifest is enough here; note whether the Pod ran or the node ignored the profile. Exam nodes that load the profile expect Running.

## Verify

```bash
kubectl get pod apparmor-pod -o yaml -n cks-sys | grep -i apparmor
```
