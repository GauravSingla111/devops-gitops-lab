# End-to-End CI/CD & GitOps Platform Lab

A hands-on Kubernetes & GitOps reference implementation built to demonstrate automated CI pipelines, declarative deployments, self-healing, and Helm-based templating.

## Architecture Flow
1. **Developer Push (`main`)** → Triggers **GitHub Actions CI** workflow.
2. **GitOps Sync (ArgoCD)** → Watches `k8s/` directory, detects drift, and auto-syncs `gitops-web` Deployment & Service into Kubernetes (`kind`).
3. **Self-Healing** → Automated reconciliation (`selfHeal: true`, `prune: true`) reverts manual cluster changes back to Git state.
4. **Templating & Rollbacks (Helm)** → Packaged `my-web-chart` with `values.yaml` overrides, revision history tracking, and instant rollbacks.

## Tech Stack
- **Containers & Orchestration:** Docker, Kubernetes (`kind`), `kubectl`
- **CI/CD & GitOps:** GitHub Actions, ArgoCD (Server-Side Apply)
- **Packaging:** Helm v3 (`template`, `install`, `upgrade`, `rollback`)
- **IaC & Environment:** Terraform, Linux (WSL Ubuntu)

## Key Scenarios Verified
- Resolved CRD annotation size limits (`262144 bytes`) using `--server-side` apply.
- Configured automated Git-driven scaling (`replicas: 1` → `3`) with zero manual `kubectl apply`.
- Tested drift recovery by overriding live cluster replicas and verifying ArgoCD self-healing.
- Performed zero-downtime Helm upgrades (`REVISION: 1 → 2`) and instant rollbacks (`REVISION: 3`).
