# Task 04 — Install with Kustomize

## Objective

Deploy a small app using `kubectl apply -k` with a name prefix.

## Time

8 min.

## Starting state

- Working cluster.
- Create the files in `/tmp/kust-demo`. On the exam, use the directory the question names.

## Requirements

1. Namespace `kust-lab` exists (create if needed).
2. A Kustomize base that defines a Deployment `web` (image `nginx:1.25`) and Service `web` (ClusterIP port 80).
3. An overlay or root `kustomization.yaml` that:
   - sets `namespace: kust-lab`
   - sets `namePrefix: demo-`
4. Apply with `kubectl apply -k <dir>`.
5. Resources appear as `demo-web` Deployment and Service in `kust-lab`.

Requirements name the pieces to practice (base, overlay, fields). An exam question names a directory, the Deployment and Service, the namespace, and the prefix, then grades the final names `demo-web` in `kust-lab`. It uses "name prefix" when that is the instruction. It uses "base" or "overlay" only when it gives you those directories. Stems written that way belong in [labs/exam-sim](../../../labs/exam-sim/).

## Procedure

These commands are the exam commands. Run them in the candidate shell (the one that already has `kubectl`). This task never leaves that shell: no `ssh`, no node filesystem.

On the exam, use the directory the question names. Here, that directory is `/tmp/kust-demo`. `kubectl kustomize` and `kubectl apply -k` both take that path. The three YAML files have to be inside it.

The exam shell includes `kubectl apply -k` and `kubectl kustomize`. It does not guarantee a standalone `kustomize` binary, so stay on the `kubectl` forms.

### Memorize

| Command or fact | Why it is worth memorizing |
|---|---|
| `kubectl create ns <name>` | Creates the namespace. Kustomize sets `metadata.namespace` on resources; it does not create the Namespace object. |
| `kubectl create deployment <name> --image=<image> --dry-run=client -o yaml > deployment.yaml` | Usual way to start a Deployment file. |
| `kubectl create service clusterip <name> --tcp=<port>:<targetPort> --dry-run=client -o yaml > service.yaml` | Usual way to start a ClusterIP Service. `--tcp=80:80` is service port, then container port. |
| `resources`, `namespace`, `namePrefix` | The whole `kustomization.yaml` for this task. No `kubectl create` writes this file. |
| `namePrefix` rewrites `metadata.name` only | Labels and selectors stay as they are in the YAML, so `app: web` still matches. |
| `kubectl kustomize <dir>` | Prints the rendered YAML before anything is applied. |
| `kubectl apply -k <dir>` | Applies that render. This is the command the task requires. |
| `kubectl get deploy,svc -n <ns>` | Confirms the prefixed names. |

### Look up instead

- `kubectl create deployment -h` — `--image`, `--replicas`, `--port`, `--dry-run`.
- `kubectl create service clusterip -h` — `--tcp`.
- `kubectl apply -h` — the example `kubectl apply -k dir/`, and that `-k` cannot be combined with `-f`.
- `kubectl kustomize -h` — how to point at a directory. It does not list `kustomization.yaml` fields.
- `kubectl explain deployment` and `kubectl explain service` — when you edit a generated file and need a field name. These need a reachable API server.
- [Declarative Management Using Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/) — open during the exam for `patches`, `images`, `replicas`, `configMapGenerator`, and `labels`. Leave those fields to the docs page.

`apiVersion` and `kind` on Deployments and Services come from the dry-run output. Do not memorize them. A `kustomization.yaml` also works with those two lines omitted.

### 1. Namespace

```bash
kubectl create ns kust-lab
```

### 2. Deployment and Service

Dry-run is the usual CKA start for these two files. Copying a Deployment or Service example from the docs is allowed and is the fallback when `kubectl create` cannot express the object. For this task the generators cover it, so a docs copy is the slower start.

```bash
mkdir -p /tmp/kust-demo
cd /tmp/kust-demo

kubectl create deployment web --image=nginx:1.25 --dry-run=client -o yaml > deployment.yaml
kubectl create service clusterip web --tcp=80:80 --dry-run=client -o yaml > service.yaml
```

Leave both `metadata.name` values as `web`. The prefix is applied in the next file. Both objects use the label `app: web` (`kubectl create deployment web` writes it; `kubectl create service clusterip web` selects it). Keep that pair aligned.

`kubectl create deployment -h` shows `--port` if you want a `containerPort` written into the file. nginx listens on 80 without that field, and the Service already targets port 80.

### 3. kustomization.yaml

Typing this file is the usual CKA start. There is no dry-run that emits it. The fallback is [Declarative Management of Kubernetes Objects Using Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/) on `https://kubernetes.io/docs`, which the exam browser allows. That page has copyable `kustomization.yaml` examples for `resources`, `namespace`, and `namePrefix`. Copying one is slower than typing these four keys. `https://kubectl.docs.kubernetes.io` is not on the [CKA allow list](https://docs.linuxfoundation.org/tc-docs/certification/certification-resources-allowed).

`nano kustomization.yaml` is the easier editor for this short file. Candidates who have sat the exam confirm `nano` is installed on the terminal, so using it is allowed. The [CKA instructions](https://docs.linuxfoundation.org/tc-docs/certification/tips-cka-and-ckad) document `vim` because the Insert key is disabled: `i` enters insert mode and Esc leaves it. Write the file on the SSH host the question names. The desktop VSCodium does not see that host's files.

```yaml
namespace: kust-lab
namePrefix: demo-
resources:
  - deployment.yaml
  - service.yaml
```

### 4. Preview, then apply

`kubectl kustomize .` is the check for a hand-typed `kustomization.yaml`. Run it in the directory that contains that file (or pass the directory path). It prints the rendered objects and does not change the cluster. Read `name` and `namespace` in that printout before you apply. The printout is the expanded Deployment and Service, so do not save it back as `kustomization.yaml`.

```bash
kubectl kustomize .
kubectl apply -k .
```

The preview should show `name: demo-web` and `namespace: kust-lab` on the Deployment and the Service, with selectors still `app: web`.

`kubectl apply -f` on the same directory submits the files as written: name `web`, namespace `default`.

### 5. Check

```bash
kubectl get deploy,svc -n kust-lab
kubectl get pods -l app=web -n kust-lab
```

Expect Deployment and Service `demo-web`, and a Running pod whose name starts with `demo-web-`.

From another working directory, pass the path instead of `.`:

```bash
kubectl kustomize /tmp/kust-demo
kubectl apply -k /tmp/kust-demo
```

## Verify

```bash
kubectl get deploy,svc -n kust-lab
# expect names prefixed with demo-
kubectl get pods -l app=web -n kust-lab   # or whatever label you chose
```
