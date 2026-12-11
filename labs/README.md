# labs

Multi-topic or cluster-level practice. Single-domain drills stay as numbered files in `cka/<domain>/` or `cks/<domain>/`.

| Lab | Purpose |
|-----|---------|
| [kind-bootstrap/](kind-bootstrap/) | Create / delete the primary multi-node kind cluster for daily CKA drills |
| [exam-sim/](exam-sim/) | Timed exam-style sims: broken state → fix → `verify.sh` (CKA + CKS; sims 08–10 are CKS-heavy) |
| [cka-mixed-drill/](cka-mixed-drill/) | Untimed/build-from-scratch multi-domain stack (workloads + net + storage) |

## When to use what

| Need | Go here |
|------|---------|
| Cluster up / tear down | [kind-bootstrap/](kind-bootstrap/) |
| Learn one skill | numbered files in `cka/<domain>/` or `cks/<domain>/` |
| Exam-like repair under a timer | [exam-sim/](exam-sim/) (`setup.sh` → fix → `verify.sh`) |
| Build a stack from an empty namespace | [cka-mixed-drill/](cka-mixed-drill/) |
| December weeks 6–8 dress rehearsal | exam-sim 01 + 05, then weak-topic redo |

## Conventions

- Each lab has a `README.md` with goal, timebox, domains, and success criteria (no full spoilers).
- Exam sims also ship `setup.sh`, `verify.sh` (exit 0 = pass), and `SOLUTION.md`.
- Setup scripts/manifests are path-relative to the repo root.
- An exam-sim worked fix is `SOLUTION.md` in that sim directory. A lab with more than one solution file can keep a `solution/` folder.
