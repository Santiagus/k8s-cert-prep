# Curriculum map

Domain weights below match the current CNCF / Linux Foundation exam pages and the open [cncf/curriculum](https://github.com/cncf/curriculum) repo. Re-check those sources before an exam sitting; competencies can change even when folder names stay the same. Some CKS PDF revisions historically swapped the Cluster Setup vs System Hardening percentages — trust the live CNCF exam page if they disagree.

## CKA → folders

| Domain | Weight | Folder |
|--------|--------|--------|
| Cluster Architecture, Installation & Configuration | 25% | [cka/01-cluster-architecture/](../cka/01-cluster-architecture/) |
| Workloads & Scheduling | 15% | [cka/02-workloads-scheduling/](../cka/02-workloads-scheduling/) |
| Services & Networking | 20% | [cka/03-services-networking/](../cka/03-services-networking/) |
| Storage | 10% | [cka/04-storage/](../cka/04-storage/) |
| Troubleshooting | 30% | [cka/05-troubleshooting/](../cka/05-troubleshooting/) |

## CKS → folders

| Domain | Weight | Folder |
|--------|--------|--------|
| Cluster Setup | 10% | [cks/01-cluster-setup/](../cks/01-cluster-setup/) |
| Cluster Hardening | 15% | [cks/02-cluster-hardening/](../cks/02-cluster-hardening/) |
| System Hardening | 15% | [cks/03-system-hardening/](../cks/03-system-hardening/) |
| Minimize Microservice Vulnerabilities | 20% | [cks/04-minimize-microservice-vulns/](../cks/04-minimize-microservice-vulns/) |
| Supply Chain Security | 20% | [cks/05-supply-chain/](../cks/05-supply-chain/) |
| Monitoring, Logging and Runtime Security | 20% | [cks/06-monitoring-logging-runtime/](../cks/06-monitoring-logging-runtime/) |

## Per-topic layout

Each topic folder contains:

- `README.md` — index of the tasks, then a NOTES section (concepts, checklist, doc links, gaps)
- `NN-name.md` — one file per task: objective, procedure, and verify
