# Apartment model

One kubeconfig is the neighborhood wall, and `kubectl` is the gate outside the houses. Each context is its own complex. A node is a house with several floors. Each floor has one Pod. The control-plane house is mandatory and looks different. The houses stay; the tenants come and go.

![Neighborhood wall with kubectl at the gate. Each context is a complex. Nodes are houses with one Pod per floor. The control-plane house is distinct.](k8s-apartment-analogy.jpg)

```mermaid
flowchart TB
  gate["kubectl: the gate, outside every house. use-context, get, apply"]

  subgraph neighborhood ["One wall: the kubeconfig"]
    subgraph ckac ["Context ckac"]
      cp["Node controlplane. kubeadm init. Floors: API, etcd, scheduler, controller-manager"]
      w1["Node worker1. kubeadm join. Floor 1: Pod web-a. Floor 2: Pod web-b"]
      w2["Node worker2. kubeadm join. Floor 1: Pod batch. Floor 2: empty"]
    end
    subgraph ckab ["Context ckab"]
      other["Its own control-plane house and its own workers"]
    end
  end

  gate -->|use-context ckac| ckac
  gate -.-> ckab
```

`kubectl` never moves inside a house. `kubeadm` is the construction crew: `init` on the control-plane node, `join` on each worker. After the houses exist, you leave `kubeadm` alone unless the task is to add a house, upgrade, or restore etcd.

The outer wall is the one shared entry: your kubeconfig. Each context inside it is a separate complex with its own office and its own buildings. Walking through `"ckac"` does not let you into `"ckab"`.

Quoted strings are names you pick, or that the exam already picked for you. They are not words Kubernetes invents.

| Quoted on the picture | What chose it |
|---|---|
| `"ckac"`, `"ckab"` | Context alias in the kubeconfig. `rename-context`, `--alias`, or the exam. |
| `"controlplane"`, `"worker1"`, `"worker2"` | The machine hostname (kubeadm uses that as the node name). kind builds these for you, like `cka-prep-worker`. |
| `"web-a"`, `"web-b"`, `"batch"` | The Pod name in your YAML or `kubectl run`. A Deployment adds its own suffix. |

| Kubernetes | Analogy | Exam habit |
|---|---|---|
| Street | The kubeconfig on the base system | Several clusters at once. `kubectl config get-contexts` lists the addresses. |
| Cluster | One complex on that street | One context is one address. `kubectl config use-context` before you touch anything. |
| Context | Which complex the front desk is talking to | The question prints the command. A second context is a different complex. |
| Control plane | Management office | `kube-apiserver`, `etcd`, scheduler, controller-manager. Static Pods on the control-plane node. |
| Node | House | `kubectl get nodes`. Several floors. Deleting a Pod empties a floor. The house stays. |
| Control-plane node | The one different house | Mandatory. One is enough. It holds the office Pods: API, etcd, scheduler, controller-manager. Your app floors are the worker houses. |
| Pod | One floor, one tenant | `kubectl get pods -o wide` shows which house. A house can hold many floors. |
| kubectl | The gate, not a house | It runs on the base system, outside the cluster. It does not need a node of its own. |
| Container | Resident | Usually one per apartment. Roommates share the front door and the kitchen: network namespace and volumes. |
| Deployment | The lease template | Keeps the right number of apartments filled. |
| Service | Intercom | Stable name. Endpoints are the apartments that answer. |
| Namespace | Wing | `web` in `app` is not `web` in `db`. |
| kubeadm | Construction crew | Built the buildings and opened the office. Used again only to add a building, upgrade, or restore etcd. |

## Exam examples

Each row is a target the question states, the broken piece, and the first command. Original patterns, not a past paper.

| Target the question states | What is actually wrong | First check |
|---|---|---|
| Deployment `web` in `app` has 2 ready Pods | The apartments were leased, but the resident's image does not exist (`ImagePullBackOff`) | `kubectl get pods -n app` then `kubectl describe pod -n app -l app=web` |
| Service `web` on port 80 reaches the Pods | The intercom name does not match the door plates (selector `app=frontend`, Pods labeled `app=web`), so Endpoints are empty | `kubectl get svc,ep,pods --show-labels -n app` |
| Pod `batch` runs to completion | The lease is `Pending` because every worker building refuses it (taint, or a request bigger than the node) | `kubectl describe pod batch` and read `Events` |
| Node `worker2` is Ready and accepts Pods | The building has no power: kubelet is stopped. The front desk can see `NotReady`; the fix is on the machine | `ssh worker2` then `systemctl status kubelet` |
| API answers on the cluster in the question | The office door is broken: `kube-apiserver` static Pod is crash-looping on the control-plane node | `ssh` to that node, then the manifest in `/etc/kubernetes/manifests/` |
| A new worker joins the cluster | The building was never added. This is construction, not a lease | `kubeadm join` on the new node, using the token from the control-plane node |

System Pods (`kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`, `kube-proxy`, CoreDNS) are the office and the utilities. They are not the apartments the question asks you to lease.
