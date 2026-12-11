# Task 03 — etcd snapshot

## Objective

Take a consistent etcd snapshot to a file on the control-plane node (or kind control-plane container).

## Time

8 min for the exam snapshot after `ssh`. Copying `etcdctl` on kind is extra.

## Starting state

- kubeadm-style control plane **or** kind cluster `cka-prep`.
- You need a root shell on the control plane. On the exam that shell is `ssh`. On this kind cluster there is no SSH server, so `docker exec` is the local stand-in.

## Requirements

1. Identify how etcd is exposed on your lab (host network ports + PKI paths for kubeadm; static Pod in kind).
2. Create a snapshot file at `/tmp/etcd-snapshot-cka.db` (inside the control-plane OS / container).
3. Confirm the file is non-empty.
4. (Optional stretch) Document the restore high-level steps from the official docs — do not restore on a shared lab without a disposable cluster.

## Procedure

Exam: `ssh` the control-plane host named in the question, then `sudo -i`, then the `etcdctl snapshot save` block below. The graded file is on that host.

kind `cka-prep` has no SSH. The kind block below is the local difference (how you get a shell and a copy of `etcdctl`). The snapshot flags are the same. Do not `kubectl exec` into the etcd Pod.

## Exam vs this kind cluster

Same `etcdctl` flags in both places. The shell and the location of the `etcdctl` binary differ.

| | Exam | kind `cka-prep` |
|---|---|---|
| Shell on the control plane | `ssh <host-in-the-question>`, then `sudo -i` | `docker exec -it cka-prep-control-plane bash` |
| `etcdctl` | On that host (install it if the image does not provide it) | Not in the control-plane container. `cd /usr/local/bin` there shows `crictl` and `containerd` only. The etcd Pod has its own `/usr/local/bin/etcdctl`, visible from this shell only as `/proc/<pid>/root/usr/local/bin/etcdctl`. Copy that file onto this container's `/usr/local/bin/etcdctl` |
| Snapshot path | The path the question grades, on that host | `/tmp/etcd-snapshot-cka.db` on the control-plane container |
| Certificates | `/etc/kubernetes/pki/etcd/ca.crt`, `server.crt`, `server.key` | Same paths inside the control-plane container |
| Endpoint | `https://127.0.0.1:2379` | Same. etcd listens on the container loopback (`--listen-client-urls` in `/etc/kubernetes/manifests/etcd.yaml`) |
| `ETCDCTL_API` | Not required. The exam binary defaults to API v3 | Same for the copied binary. `etcdctl version` on this image prints `3.5.10` and `API version: 3.5`. Not a kind-only step |

`kubectl exec` into the etcd Pod runs `etcdctl`, and the file it writes stays inside the Pod. The exam grades a file on the control-plane host. Do that from the control-plane shell.

### Exam (second shell, after ssh)

`snapshot save` is an API v3 operation. The exam `etcdctl` already defaults to v3, so do not set `ETCDCTL_API` unless the command is missing.

```bash
etcdctl snapshot save /tmp/etcd-snapshot-cka.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

ls -lh /tmp/etcd-snapshot-cka.db
```

Use the path from the question when it differs from `/tmp/etcd-snapshot-cka.db`.

If `etcdctl snapshot save -h` does not show that command, the binary is still on API v2. Set v3 in that same shell, then run `etcdctl` with no prefix. `export` lasts for later `etcdctl` commands in this ssh session. A new ssh session starts clean, so export again there.

```bash
export ETCDCTL_API=3
```

Prefixing one command (`ETCDCTL_API=3 etcdctl ...`) sets it for that command only. Same rule on kind after `etcdctl` is on `PATH`. The variable is not a kind-only step.

### kind (WSL host, then the control-plane container)

From the WSL host:

```bash
docker exec -it cka-prep-control-plane bash
```

You are now inside `cka-prep-control-plane`. `cd /usr/local/bin` and `ls` do not show `etcdctl`. That directory belongs to the node image.

The etcd Pod image stores `etcdctl` at its own `/usr/local/bin/etcdctl`. That Pod filesystem is not this directory. From this shell the same file appears under `/proc/<pid>/root/`. The `ls` prints the live path, including the pid. `cp` puts the binary on this container's `PATH`, at `/usr/local/bin/etcdctl`.

```bash
ls -l /proc/*/root/usr/local/bin/etcdctl
cp /proc/*/root/usr/local/bin/etcdctl /usr/local/bin/etcdctl
```

After the copy, the snapshot command matches the exam. It writes this container's `/tmp` and reads `/etc/kubernetes/pki/etcd/`. This binary is etcd 3.5.10 (`etcdctl version` prints `API version: 3.5`), so it already defaults to API v3. Leave `ETCDCTL_API` unset here too.

```bash
etcdctl snapshot save /tmp/etcd-snapshot-cka.db \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key

ls -lh /tmp/etcd-snapshot-cka.db
```

`ls` on the WSL host does not show this file. Check it in the same container shell.

## Restore (optional stretch)

Do not run a restore on `cka-prep` or any other shared cluster. Restore replaces cluster state. Use a disposable control plane.

Procedure: [Restoring an etcd cluster](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/#restoring-an-etcd-cluster). A restore builds a new logical cluster (new member and cluster IDs). When quorum is gone and membership must change, the member flags are in [etcd disaster recovery](https://etcd.io/docs/latest/op-guide/recovery/#restoring-a-cluster).

### When to restore

Restore when the control plane cannot use its current etcd data and a snapshot file is the copy to bring back.

- The exam question names a snapshot path and tells you to restore etcd.
- `etcdctl endpoint health` fails, or the API server cannot reach etcd (`kubectl get --raw /readyz` fails to connect).
- The etcd data directory is missing or unreadable, or etcd has lost quorum. Lost quorum with a new member set uses the membership flags in the etcd recovery doc above.

A healthy API server is still serving the current etcd. Stop every API server before restoring. Writing a new data directory does not by itself change the running cluster. The cluster is restored only after the etcd static Pod uses that directory and the API server is back.

### Identify

On the exam host: `ssh` to the control plane named in the question, then `sudo -i`. From the candidate shell, see whether the API answers:

```bash
kubectl get --raw /readyz
```

On the control-plane host, see whether etcd is healthy and whether the snapshot file can be read. `snapshot status` on etcd 3.5.10 prints `Deprecated: Use etcdutl snapshot status instead.` and still prints the table. A usable snapshot has size greater than 0 and a table with `HASH` and `REVISION`.

```bash
crictl ps | grep -E 'etcd|kube-apiserver'
etcdctl endpoint health \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key
ls -lh /tmp/etcd-snapshot-cka.db
etcdctl snapshot status /tmp/etcd-snapshot-cka.db --write-out=table
```

Use the snapshot path from the question when it differs. On etcd 3.6 and later, `etcdutl snapshot status /tmp/etcd-snapshot-cka.db --write-out=table` is the status command.

### Restore

While any API server is still running, do not restore. Same host as the checks above: `ssh`, then `sudo -i`.

1. Stop every API server instance. On kubeadm the API server is a static Pod. On each control-plane host, move that node's manifest out of the static Pod directory. Kubelet then stops the Pod. Keep the file; step 5 moves it back after etcd is serving the restored data.

```bash
mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/kube-apiserver.yaml
```

Kubelet reads `/etc/kubernetes/manifests` immediately on startup, on an inotify event, and on a timer. This node's `/var/lib/kubelet/config.yaml` sets `fileCheckFrequency: 0s`, which means the default: every 20 seconds. `syncFrequency: 0s` is the separate 1 minute pod sync, not this directory check. The first `crictl ps` can still show the old container as `Running`. Run it again until the `kube-apiserver` line is gone, or restart kubelet to force the read now. A restart also recreates the other static Pods. `crictl ps -a` still shows exited containers; those do not mean the API server is up.

```bash
systemctl restart kubelet
```

```bash
crictl ps | grep kube-apiserver
```

`kubectl` from the candidate shell then fails to connect. That is expected once this Pod is gone, and it is not the check. The check is the empty `crictl` line on the node.
2. Restore the snapshot into a **new** data directory on every etcd member. The restore creates that directory. Current docs use `etcdutl`. That binary is a separate file starting with etcd 3.6. This kind image is etcd 3.5.10 and has no `etcdutl` under the etcd Pod's `/usr/local/bin` (only `etcd` and `etcdctl`, plus the `3.4.18` and `3.5.10` copies). On 3.5.10, `etcdctl snapshot restore` still runs the restore. It prints `Deprecated: Use etcdutl snapshot restore instead.` and then does the work. `etcdctl snapshot restore -h` says `Moved to etcdctl snapshot restore`, which is the 3.5.10 help text, not the runtime warning.

```bash
etcdctl snapshot restore /tmp/etcd-snapshot-cka.db \
  --data-dir /var/lib/etcd-restore
```

Leave `ETCDCTL_API` unset. `API version: 3.5` already means v3. If a host's `etcdctl snapshot restore -h` does not show the command, `export ETCDCTL_API=3` in that same ssh session, as with snapshot save.

On the current exam cluster (Kubernetes v1.37, etcd 3.7) restore is `etcdutl` only. The etcd image is distroless, so it has no shell and `kubectl exec` cannot start one. From the control-plane host, after `ssh` and `sudo -i`, confirm the image tag, then copy `etcdutl` the same way this task copies `etcdctl`. `ls` prints the live path, including the pid. `cp` puts the binary on this host's `PATH`.

```bash
grep image: /etc/kubernetes/manifests/etcd.yaml
ls -l /proc/*/root/usr/local/bin/etcdutl
cp /proc/*/root/usr/local/bin/etcdutl /usr/local/bin/etcdutl
etcdutl version
```

`cka-prep` is etcd 3.5.10. That `ls` fails here: the Pod image has no `etcdutl`. On the exam host the same `ls` shows the file.

```bash
etcdutl snapshot restore /tmp/etcd-snapshot-cka.db \
  --data-dir /var/lib/etcd-restore
```

Use the snapshot path from the question when it differs. If `--data-dir` is the live etcd directory, stop etcd and delete that directory before restoring. A new directory avoids that.

3. Point the static Pod at the new directory. In `/etc/kubernetes/manifests/etcd.yaml`, set `volumes.hostPath.path` for the volume named `etcd-data` to `/var/lib/etcd-restore`. Leave the container `--data-dir` and `mountPath` as they are. Those paths are inside the Pod. The host path is only the `hostPath`. On a kubeadm cluster, also set `etcd.local.dataDir` to that same host path in the `kubeadm-config` ConfigMap (`kube-system`). If the next `kubeadm upgrade` still names the old directory, it rewrites the manifest. See [Reconfiguring a kubeadm cluster](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-reconfigure/).
4. Restart etcd from the updated manifest. Delete the etcd Pod, or restart kubelet on that host. The namespace flag is last:

```bash
kubectl delete pod etcd-<node-name> -n kube-system
```

```bash
systemctl restart kubelet.service
```

5. Start the API servers again. Move the manifest back into the static Pod directory. Kubelet starts the Pod. If the restored cluster's client URLs differ, start each API server with `--etcd-servers` set to the new endpoints. If a load balancer fronts etcd, update the balancer instead.

```bash
mv /tmp/kube-apiserver.yaml /etc/kubernetes/manifests/kube-apiserver.yaml
```

Kubernetes also recommends restarting `kube-scheduler`, `kube-controller-manager`, and `kubelet` so they drop watches from before the snapshot. During the restore those components lose their leader lock and restart on their own.

When the new cluster's members are not the old ones, pass the new membership on the restore. Each member restores the same snapshot into its own data directory. Flags: `--name`, `--initial-cluster`, `--initial-cluster-token`, `--initial-advertise-peer-urls`. The three-member example is in the etcd recovery doc linked above.

### Verify the restore

The restore command's own success is the log line `restored snapshot` and a new directory that contains `member`:

```bash
ls /var/lib/etcd-restore/member
```

That only proves the file was unpacked. The running etcd Pod still uses its original data directory until step 3.

After the hostPath change, the etcd restart, and the API server manifest move, both containers are `Running`, endpoint status succeeds, and the API answers. The `REVISION` from `snapshot status` is the revision etcd should report once it is serving that directory. An object that existed when the snapshot was taken is back. Objects created after the snapshot are gone.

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

kind `cka-prep` is the wrong place for this. It has no SSH server, and a restore would replace this cluster's data. The commands above are the exam commands. Run them only on a disposable control plane.

## Verify

- Snapshot file exists and size > 0.
- You can explain where CA/cert/key were referenced for `etcdctl`.
- You can say when a restore is required: etcd is unhealthy or the API cannot reach it, and `snapshot status` shows a `HASH` and `REVISION`.
- You can state the restore order: stop API servers, restore into a new data directory, retarget the etcd static Pod `hostPath`, restart API servers.
- After a restore on a disposable cluster, `/readyz` returns ok and an object from snapshot time is present.

Official reference: [Operating etcd clusters for Kubernetes](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/) ([restore](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/#restoring-an-etcd-cluster)). Membership restore: [etcd disaster recovery](https://etcd.io/docs/latest/op-guide/recovery/).
