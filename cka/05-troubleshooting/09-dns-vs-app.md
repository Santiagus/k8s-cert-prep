# Task 09 — DNS failure versus application failure

## Objective

Show a DNS miss and an application crash as two different failures.

## Time

6 min.

## Starting state

- Working cluster. CoreDNS is Running.

## Requirements

1. Namespace `ts-dns`.
2. Pod `web` (nginx) and ClusterIP Service `web`. `nslookup web.ts-dns.svc.cluster.local` from a client Pod succeeds.
3. `nslookup missing.ts-dns.svc.cluster.local` fails in DNS (name not found), while CoreDNS Pods stay Ready.
4. Pod `broken` runs `false` and enters CrashLoopBackOff. Its logs show the process exit, not a DNS error.

## Procedure

Candidate shell. Same on the exam.

```bash
kubectl create ns ts-dns
kubectl create deployment web --image=nginx:1.25 -n ts-dns
kubectl expose deployment web --port=80 -n ts-dns
kubectl run client --image=busybox:1.36 --restart=Never -n ts-dns -- sleep 3600
kubectl run broken --image=busybox:1.36 --restart=Never -n ts-dns -- false
```

Wait until `web` is Ready, then:

```bash
kubectl exec client -n ts-dns -- nslookup web.ts-dns.svc.cluster.local
kubectl exec client -n ts-dns -- nslookup missing.ts-dns.svc.cluster.local
kubectl logs broken --previous -n ts-dns
kubectl get pods -l k8s-app=kube-dns -n kube-system
```

A name that is not found, with CoreDNS Ready, is a missing Service or a wrong name. A CrashLoop with an application exit is the container command, even when DNS is fine.

## Verify

```bash
kubectl get pods -n ts-dns
kubectl get svc web -n ts-dns
```

Expect `web` Running, `broken` in CrashLoopBackOff, and CoreDNS Ready.
