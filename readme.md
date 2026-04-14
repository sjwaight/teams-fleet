# Team Payments – Applications Repository

This repository contains **application manifests owned by Team Payments**.

It is consumed by **FluxCD**, which is installed and orchestrated across clusters by the
**platform-fleet** repository using **KubeFleet**.

This repo **does not** contain:
- Flux installation manifests (`gotk-components.yaml`)
- KubeFleet placement or rollout resources
- Cluster-level or fleet-level configuration

Those are owned and managed centrally by Platform/SRE.

---

## Repository purpose

This repository defines **what the Payments team wants running** in Kubernetes.

Platform/SRE controls:

- **where** these applications run (cluster selection),
- **when** changes are rolled out (progressive rollout), and
- **how** Flux is installed and upgraded.

Team Payments controls:

- application manifests
- environment-specific configuration (staging, canary, production),
- application-level changes via Git.

---

## Namespace model

- **Namespace per team**
- This team deploys only into the `payments` namespace
- The `payments` namespace is **created and managed by platform-fleet**

> Note: Do not define the Namespace in this repository.  
> All application manifests must reference `namespace: payments`.

This avoids accidental namespace deletion and ensures platform policies
(quotas, network policies, security controls) remain enforced.

---

## Directory structure

```text
apps/
└── podinfo/
    ├── base/
    │   ├── deployment.yaml
    │   ├── service.yaml
    │   └── kustomization.yaml
    └── overlays/
        ├── staging/
        ├── canary/
        └── production/

clusters/
├── staging/
│   ├── apps.yaml
│   └── kustomization.yaml
├── canary/
│   ├── apps.yaml
│   └── kustomization.yaml
└── production/
    ├── apps.yaml
    └── kustomization.yaml
``