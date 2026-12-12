## Infrastructure

### Two-Repository GitOps, No Cluster Credentials in CI
The app repository builds and pushes images. Declarative infrastructure (OpenTofu, Kubernetes manifests) lives in a separate infra repository watched by the GitOps controller. CI never holds cluster credentials.
Source: docs/adr/0003-github-two-repo-gitops.md.

### Multi-Architecture Images to GHCR
CI builds linux/amd64 and linux/arm64 images and pushes them to GHCR.
Source: docs/adr/0003-github-two-repo-gitops.md.

### Environment Overlays Gated by Active and Standby Files
Overlays live on one main branch. Only dev is active; staging and prod are standby with no cluster footprint, gated by .active.yaml and .standby.yaml files. Every PR is checked by kustomize build, kubeconform and policy-as-code.
Source: docs/adr/0006-trunk-based-environment-overlays.md.

### OpenTofu for Declarative Infrastructure
Infrastructure is declared as code with OpenTofu. Ephemeral dev nodes are created with tofu apply and removed with tofu destroy.
Source: docs/adr/0003-github-two-repo-gitops.md; docs/adr/0005-hybrid-multi-cloud-topology.md.
