# Task 05 — Helm install

## Objective

Install a chart with Helm into a dedicated namespace and verify release status.

## Time

6 min. Installing the Helm binary locally is extra.

## Starting state

- Working cluster.
- Helm 3 CLI installed locally ([helm.sh](https://helm.sh/docs/intro/install/)).

## Requirements

1. Create namespace `helm-lab`.
2. Add a public chart repository (e.g. Bitnami or the chart author's repo of your choice — **OSS only**).
3. Install a lightweight chart (e.g. `bitnami/nginx` or similar) as release name `web` into `helm-lab`.
4. Confirm release is `deployed` and at least one Pod is Ready.

If Bitnami repos change URLs, use any small OSS chart; record the repo URL under **Gaps** in this folder’s `README.md`.

## Procedure

The exam shell has `helm`. Locally, install Helm 3 first if `helm version` fails ([apt on Debian/Ubuntu](https://helm.sh/docs/intro/install/#from-apt-debianubuntu)). The question names the chart; do not memorize repo URLs. `helm repo add -h` and `helm install -h`.

<details>
<summary>Debian/Ubuntu apt install, from that page</summary>

```bash
HELM_BUILDKITE_APT_KEY_ID="DDF78C3E6EBB2D2CC223C95C62BA89D07698DBC6"

sudo apt-get install curl gpg --yes

curl -fsSL https://packages.buildkite.com/helm-linux/helm-debian/gpgkey > "${TMPDIR:-/tmp}/helm.asc"

# Ensure that the key ID matches to prevent a repository compromise from establishing an attacker controlled key
if [ "$(gpg --import --import-options=show-only --with-colons "${TMPDIR:-/tmp}/helm.asc" \
        | awk -F: '$1 == "fpr" {print $10}' | head -n 1)" != "${HELM_BUILDKITE_APT_KEY_ID}" ]; then
    echo "ERROR: Unexpected Helm APT key ID: potential key compromise"
    exit 1
fi

# Remove configuration left by earlier versions of these instructions
sudo rm -f /etc/apt/sources.list.d/helm-stable-debian.list /usr/share/keyrings/helm.gpg

sudo install -m 0644 -Dt /etc/apt/keyrings/ "${TMPDIR:-/tmp}/helm.asc"

sudo tee /etc/apt/sources.list.d/helm-stable-debian.sources > /dev/null <<EOF
Types: deb
URIs: https://packages.buildkite.com/helm-linux/helm-debian/any/
Suites: any
Components: main
Signed-By: /etc/apt/keyrings/helm.asc
EOF

sudo apt-get update
sudo apt-get install helm
```

</details>

```bash
kubectl create ns helm-lab
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm install web bitnami/nginx -n helm-lab
helm status web -n helm-lab
```

If that repo URL fails, use any other small OSS chart and note the URL.

## Verify

```bash
helm status web -n helm-lab
kubectl get pods -n helm-lab
```
