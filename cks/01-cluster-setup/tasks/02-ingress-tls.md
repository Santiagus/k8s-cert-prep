# Task 02 — Ingress with TLS

## Objective

Expose a Service via Ingress using a TLS Secret.

## Time

8 min. The exam already has an Ingress controller. Installing one on kind is extra.

## Requirements

1. Namespace `cks-setup` (reuse).
2. Deployment+Service `secure-web` on port 80.
3. TLS Secret `secure-web-tls` (self-signed is fine for lab) for host `secure.example.com`.
4. Ingress `secure-web` with TLS host `secure.example.com` and HTTP path to the Service.
5. Ingress controller installed (see CKA networking notes).

## Procedure

The exam cluster has an Ingress controller. This kind cluster does not until you install one (same as the CKA Ingress task).

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout tls.key -out tls.crt -subj "/CN=secure.example.com"
kubectl create secret tls secure-web-tls --cert=tls.crt --key=tls.key -n cks-setup
kubectl create deployment secure-web --image=nginx:1.25 -n cks-setup
kubectl expose deployment secure-web --port=80 -n cks-setup
kubectl create ingress secure-web --class=nginx --rule="secure.example.com/*=secure-web:80,tls=secure-web-tls" -n cks-setup
```

`openssl req -h` and `kubectl create ingress -h` (the `tls=` example). `--class` must match the controller. Do not commit `tls.key`.

## Verify

```bash
kubectl -n cks-setup get secret secure-web-tls
kubectl -n cks-setup get ing secure-web -o yaml
```
