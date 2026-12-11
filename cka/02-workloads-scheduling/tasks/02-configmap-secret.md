# Task 02 — ConfigMap and Secret consumption

## Objective

Inject configuration via environment variables and a mounted Secret file.

## Time

8 min.

## Starting state

- Working cluster.

## Requirements

1. Namespace `cfg-lab`.
2. ConfigMap `app-config` with key `LOG_LEVEL=debug`.
3. Secret `app-creds` of type Opaque with key `token` (any value).
4. Pod `consumer` (image `busybox:1.36`, command sleep) that:
   - exposes `LOG_LEVEL` from the ConfigMap as an env var
   - mounts the Secret at `/etc/creds` (file `token` present)
5. Pod Running.

## Procedure

Candidate shell. Same on the exam.

```bash
kubectl create ns cfg-lab
kubectl create configmap app-config --from-literal=LOG_LEVEL=debug -n cfg-lab
kubectl create secret generic app-creds --from-literal=token=practice -n cfg-lab
kubectl run consumer --image=busybox:1.36 --restart=Never --dry-run=client -o yaml -n cfg-lab --command -- sleep 3600 > consumer.yaml
```

Edit `consumer.yaml`: env `LOG_LEVEL` from the ConfigMap, Secret volume at `/etc/creds`. Do not memorize that YAML. Field names: `kubectl explain pod.spec.containers.env.valueFrom` and `kubectl explain pod.spec.volumes.secret`. Copyable examples: [ConfigMap](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/) and [Secrets as files](https://kubernetes.io/docs/concepts/configuration/secret/#using-secrets-as-files-from-a-pod). Then `kubectl apply -f consumer.yaml`.

## Verify

```bash
kubectl exec consumer -n cfg-lab -- printenv LOG_LEVEL
kubectl exec consumer -n cfg-lab -- cat /etc/creds/token
```
