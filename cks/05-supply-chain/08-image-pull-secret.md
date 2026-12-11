# Task 08 — imagePullSecret

## Objective

Attach a docker-registry Secret to a Deployment without putting the password in the Pod spec.

## Time

5 min.

## Starting state

- Working cluster.

## Requirements

1. Namespace `cks-supply`.
2. Secret `regcred` of type `kubernetes.io/dockerconfigjson`.
3. Deployment `private`, image `nginx:1.25`, `imagePullPolicy: IfNotPresent`, `imagePullSecrets` naming `regcred`.
4. The Secret is not committed. The password in this lab is the dummy value `lab`.

## Procedure

Candidate shell. `kubectl create secret docker-registry -h`.

```bash
kubectl create ns cks-supply
kubectl create secret docker-registry regcred --docker-server=https://index.docker.io/v1/ --docker-username=lab --docker-password=lab -n cks-supply
kubectl create deployment private --image=nginx:1.25 --dry-run=client -o yaml -n cks-supply > private.yaml
```

Set `imagePullPolicy: IfNotPresent` on the container. Under `spec.template.spec`, add `imagePullSecrets: [{name: regcred}]`. `kubectl explain deployment.spec.template.spec.imagePullSecrets`. Do not put the password in the Deployment.

```bash
kubectl apply -f private.yaml
```

## Verify

```bash
kubectl get secret regcred -o jsonpath='{.type}{"\n"}' -n cks-supply
kubectl get deploy private -o yaml -n cks-supply | grep -e imagePull -e image:
```

Expect type `kubernetes.io/dockerconfigjson`, `imagePullPolicy: IfNotPresent`, and `regcred`.
