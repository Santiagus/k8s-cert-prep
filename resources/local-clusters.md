# Local clusters

## Primary: kind

This repo standardizes on **[kind](https://kind.sigs.k8s.io/)** (Kubernetes IN Docker).

Why kind over k3d / minikube for CKA prep:

- Multi-node topologies are first-class (`kind create cluster --config`).
- Control-plane and worker nodes map cleanly to scheduling / taint drills.
- CNI is replaceable; default kindnet is enough for most NetworkPolicy learning when a supporting CNI is installed (see lab notes).
- Closer mental model to kubeadm-managed nodes than k3s abstractions.
- Official Kubernetes SIG project; free and OSS (Apache-2.0).

k3d is a fine **secondary** when you want faster recreate cycles. minikube is useful for addon experiments but is less ideal as the default multi-node CKA lab.

## WSL2 (Windows)

Run **kind, Docker, and kubectl inside the Linux distro**, not `kind.exe` from PowerShell. Official notes: [kind on WSL2](https://kind.sigs.k8s.io/docs/user/using-wsl2/). Do not install Go. kind ships a Linux binary. The URL below uses **v0.33.0**, the stable tag on the [kind quick start](https://kind.sigs.k8s.io/docs/user/quick-start/#installation) when this section was written. If that page shows a newer tag, use it in the URL.

### 1. Confirm WSL2

From Windows PowerShell: `wsl --list --verbose`. The version column must be `2`. This repo's shell is already that distro.

### 2. Install Docker

One of these:

- **Docker Desktop** with the WSL2 engine and integration turned on for this distro ([Docker Desktop WSL](https://docs.docker.com/desktop/wsl/)).
- **Docker Engine inside the distro**, with no Desktop. kind links one community write-up from the WSL2 page.

### 3. Check Docker

In the distro, `docker info` must succeed before kind will.

### 4. Install kubectl

Inside the distro. `uname -m` is `x86_64` here, so the build is `amd64`, not `arm64`. `sha256sum` must print `kubectl: OK` before install. Then delete the downloaded files so they are not left in the repo.

```bash
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl kubectl.sha256
kubectl version --client
```

`kubectl version --client` should report `platform: linux/amd64`.

### 5. Install kind

Next, still inside the distro, still `amd64`. No Go toolchain.

```bash
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64
chmod +x ./kind
sudo install -o root -g root -m 0755 kind /usr/local/bin/kind
rm kind
kind version
```

Skip the custom WSL kernel on the kind WSL2 page. That build is only for Services with `sessionAffinity: ClientIP`. CKA drills in this repo do not need it.

NodePort from the Windows host needs `extraPortMappings` in the kind config. From inside the distro, `kubectl port-forward` is enough. See the WSL2 page.

## Quick start

Prerequisites: Docker (or compatible runtime), [`kubectl`](https://kubernetes.io/docs/tasks/tools/), [`kind`](https://kind.sigs.k8s.io/docs/user/quick-start/#installation). On Windows, finish the WSL2 section first.

```bash
# from repo root
./labs/kind-bootstrap/create-cluster.sh
kubectl cluster-info --context kind-cka-prep
```

Tear down:

```bash
./labs/kind-bootstrap/delete-cluster.sh
```

Details: [labs/kind-bootstrap/README.md](../labs/kind-bootstrap/README.md).

## kubeadm topics

CKA install / upgrade / etcd tasks assume kubeadm-style clusters. Options:

1. Practice kubeadm on VMs (Multipass, local VMs) — closest to the exam.
2. Use kind for day-to-day drills; for etcd backup/restore, either use a kubeadm VM lab or follow kind-specific container/`crictl` paths documented in task solutions.
3. Optional: nested “kubeadm-in-kind” experiments — advanced; not required for the weekly Dec plan.

## StorageClass on kind

kind does not ship a default dynamic provisioner. The bootstrap lab installs [local-path-provisioner](https://github.com/rancher/local-path-provisioner) (OSS) so PVCs can bind during storage drills.
