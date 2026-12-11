# Task 08 — Static Pod and control-plane health

## Objective

Place a static Pod manifest on the control plane and confirm the API is healthy.

## Time

8 min.

## Starting state

- kubeadm-style control plane, or kind `cka-prep`.

## Requirements

1. A Pod manifest `static-nginx.yaml` under `/etc/kubernetes/manifests` on the control-plane host.
2. The mirror Pod appears in `kube-system` with the node name appended.
3. `kubectl get --raw /readyz?verbose` reports the control-plane checks.

## Procedure

Exam: `ssh` the control-plane host named in the question, then write the file there. The graded file is on that host.

kind `cka-prep` has no SSH. The manifests directory is still `/etc/kubernetes/manifests` on the control-plane node. Do not `kubectl apply` this file from the candidate shell; kubelet reads the directory itself.

```bash
# on the control-plane host, after ssh
cat > /etc/kubernetes/manifests/static-nginx.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: static-nginx
  namespace: kube-system
spec:
  containers:
  - name: nginx
    image: nginx:1.25
EOF
```

Back on the candidate shell, the mirror Pod name is `static-nginx-<node-name>`:

```bash
kubectl get pods -n kube-system
kubectl get --raw '/readyz?verbose'
```

`/readyz` failing on `etcd` or `kube-apiserver` is a control-plane failure. A CrashLoop in a namespace is an application failure.

## Verify

```bash
kubectl get pod -l run!=none -n kube-system | grep static-nginx
kubectl get --raw '/readyz'
```

Expect the mirror Pod Running, and `/readyz` printing `ok`.
