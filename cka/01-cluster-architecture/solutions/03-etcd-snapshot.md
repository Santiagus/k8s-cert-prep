# Solution 03 — etcd snapshot

Official: [configure-upgrade-etcd](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/).

## kubeadm (VM / bare metal)

On the control-plane node (paths typical for kubeadm):

```bash
etcdctl snapshot save /tmp/etcd-snapshot-cka.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

etcdctl --write-out=table snapshot status /tmp/etcd-snapshot-cka.db
ls -lh /tmp/etcd-snapshot-cka.db
```

The exam binary defaults to API v3, so `ETCDCTL_API` is unset. If `etcdctl snapshot save -h` does not show the command, `export ETCDCTL_API=3` in that same shell, then rerun. Install `etcdctl` if missing (match etcd minor version when possible).

## kind

This cluster has no `sshd`. `docker exec` replaces `ssh`. After that, `cd /usr/local/bin` on `cka-prep-control-plane` still has no `etcdctl`. The etcd Pod's copy shows up as `/proc/<pid>/root/usr/local/bin/etcdctl`. Copy it onto this container's `/usr/local/bin/etcdctl`, then the snapshot command matches the exam and writes this container's `/tmp`.

```bash
docker exec -it cka-prep-control-plane bash
```

```bash
ls -l /proc/*/root/usr/local/bin/etcdctl
cp /proc/*/root/usr/local/bin/etcdctl /usr/local/bin/etcdctl

etcdctl snapshot save /tmp/etcd-snapshot-cka.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

ls -lh /tmp/etcd-snapshot-cka.db
```

## Restore (disposable cluster only)

Do not run this on `cka-prep`. Official order: [Restoring an etcd cluster](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/#restoring-an-etcd-cluster). New membership: [etcd disaster recovery](https://etcd.io/docs/latest/op-guide/recovery/#restoring-a-cluster).

Restore when the control plane cannot use its current etcd data and a snapshot file is the copy to bring back. The exam question names that file. Confirm with the API from the candidate shell, then etcd and the snapshot on the control-plane host (`ssh`, then `sudo -i`):

```bash
kubectl get --raw /readyz
```

```bash
etcdctl endpoint health \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
etcdctl snapshot status /tmp/etcd-snapshot-cka.db --write-out=table
```

A usable snapshot prints `HASH` and `REVISION`. On etcd 3.6+, `etcdutl snapshot status` is the status command. Stop every API server before restoring.

On the control-plane host:

1. Stop every API server. On each control-plane host, move that node's static Pod manifest aside. Kubelet stops the Pod.

```bash
mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/kube-apiserver.yaml
crictl ps | grep kube-apiserver
```

No `kube-apiserver` line means the API server container is stopped. The first check can still show `Running`. `fileCheckFrequency: 0s` in the kubelet config means the default 20 second re-read. `systemctl restart kubelet` forces it now and also recreates the other static Pods. `crictl ps -a` still lists exited containers.
2. Restore into a new data directory. This kind image is etcd 3.5.10 (`API version: 3.5`) and ships no `etcdutl` binary. `etcdctl snapshot restore` still performs the restore and prints `Deprecated: Use etcdutl snapshot restore instead.` Leave `ETCDCTL_API` unset unless the subcommand is missing from `etcdctl` help.

```bash
etcdctl snapshot restore /tmp/etcd-snapshot-cka.db \
  --data-dir /var/lib/etcd-restore
```

On the exam host (Kubernetes v1.37, etcd 3.7) the image has `etcdutl` and no shell. Copy it from the etcd Pod filesystem, then restore with `etcdutl`.

```bash
grep image: /etc/kubernetes/manifests/etcd.yaml
ls -l /proc/*/root/usr/local/bin/etcdutl
cp /proc/*/root/usr/local/bin/etcdutl /usr/local/bin/etcdutl
etcdutl snapshot restore /tmp/etcd-snapshot-cka.db \
  --data-dir /var/lib/etcd-restore
```

3. In `/etc/kubernetes/manifests/etcd.yaml`, set `volumes.hostPath.path` for `name: etcd-data` to `/var/lib/etcd-restore`. On kubeadm, set `etcd.local.dataDir` to that path in the `kubeadm-config` ConfigMap so a later `kubeadm upgrade` does not rewrite the old directory ([reconfigure](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-reconfigure/)).
4. Restart etcd, then put the API server manifest back. If client URLs changed, set `--etcd-servers` to the new endpoints.

```bash
kubectl delete pod etcd-<node-name> -n kube-system
```

```bash
systemctl restart kubelet.service
```

```bash
mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/kube-apiserver.yaml
```

Also restart `kube-scheduler`, `kube-controller-manager`, and `kubelet` so they drop pre-snapshot watches. For a new member set, add `--name`, `--initial-cluster`, `--initial-cluster-token`, and `--initial-advertise-peer-urls` on the restore. Each member restores the same snapshot into its own data directory.

The log line `restored snapshot` and `ls /var/lib/etcd-restore/member` prove the new directory. The cluster is serving it when etcd and `kube-apiserver` are `Running`, `endpoint status` succeeds, and `/readyz` returns ok. The snapshot `REVISION` matches that etcd, and an object from snapshot time is present.

```bash
crictl ps | grep -E 'etcd|kube-apiserver'
etcdctl endpoint status \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  --write-out=table
```

```bash
kubectl get --raw /readyz
kubectl get nodes
```

**Failure modes:** Wrong cert files; HTTP vs HTTPS endpoint; snapshot on the wrong member in multi-etcd HA.
