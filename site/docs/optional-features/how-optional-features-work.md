---
sidebar_position: 2
title: How Optional Features Work
diataxis-tag: explanation
description: How an optional feature plugs into the platform without core depending on it. Covers the feature stack, its toggle, how CI deploys the same features, its root app, its tests, and why a feature is destroyed before it's turned off.
---

# How Optional Features Work

An optional feature spans the three repositories: a stack in the catalog, a toggle read by every environment, and a root app in the app of apps repository. This page explains how they fit together, and why turning a feature off takes the steps it does.
For what the features are, see [What Are Optional Features](/docs/optional-features/). To turn one off, see [Disable an Optional Feature](/docs/optional-features/disable-an-optional-feature/).

## Core Never Depends on a Feature
Each feature is a [stack](/docs/iac/#stacks) of its own in the catalog, like [`stacks/gpu`](https://github.com/ConsciousML/eks-forge-catalog/tree/main/stacks/gpu), with its units under `units/features/<name>/`. An environment's stack file declares it as a `stack` block after core's `unit` blocks, so a single `run --all` deploys core and the features together.

The feature needs core: GPU nodes can't launch before Karpenter is installed. So the `stack` block passes it the paths of the core units it relies on, through `values`. The feature's units turn each path into a [`dependency`](https://docs.terragrunt.com/reference/hcl/blocks/#dependency) through an [`autoinclude`](https://docs.terragrunt.com/reference/hcl/blocks/#autoinclude) block, which Terragrunt writes next to the unit when it generates the stack.

```mermaid
---
title: Dependencies between core and the gpu feature
---
flowchart LR
    subgraph gpu["stack gpu"]
        pools["node_pool_spot<br/>node_pool_on_demand"]
        nodeclass["ec2_node_class"]
        app["app_of_apps"]
    end
    subgraph core["core units"]
        karpenter["karpenter_iam<br/>karpenter_helm"]
        root["argocd_app_of_apps"]
    end
    app -->|depends on| pools
    pools -->|depends on| nodeclass
    nodeclass -->|depends on| karpenter
    app -->|depends on| root
```

The arrows only point from the feature to core. No core unit reads a feature's output, so removing a feature never breaks core, and core plans the same whether a feature is on or off. The trade-off is that a feature can only build on what core already exposes. It reads core's outputs, like the Karpenter node role, but it can't change a core unit's values.

## One Toggle per Feature
The `stack` block's `enabled` attribute reads the feature's toggle, `FEATURE_<NAME>_ENABLED`, and defaults to `false`:
```hcl
stack "gpu" {
  source  = "${get_repo_root()}/stacks/gpu"
  path    = "gpu"
  enabled = get_env("FEATURE_GPU_ENABLED", "false") == "true"
  ...
}
```

The `staging` and `prod` stack files of the live repository declare the same block, reading the same variable. One toggle turns the feature on in both, as in `dev`, so `staging` tests the features that `prod` runs.

The `FEATURE_` prefix is reserved for these toggles. CI picks its toggles by name: it exports every GitHub Actions variable that matches `FEATURE_<NAME>_ENABLED` and is `true` (see [CI Deploys What You Enabled](#ci-deploys-what-you-enabled)). A new feature's toggle reaches CI with no workflow change, and any other variable named this way would be taken for a toggle.

Turning a feature off doesn't delete its generated directory. `terragrunt stack generate` writes the enabled stacks under `.terragrunt-stack/`, but leaves what was already there, and `run --all` still finds the feature's units. That's why a toggle change calls for `terragrunt stack clean`, as removing a unit does (see [Deploy a Stack](/docs/iac/#deploy-a-stack)).

## CI Deploys What You Enabled
Your toggles live in your `.env` file, which only exists on your machine. CI and CD run Terragrunt on a GitHub runner, where every toggle would read `false`, so CI would plan and test without the feature and CD would never deploy it to `prod`.

The [Feature Toggles Bootstrap](/docs/optional-features/feature-toggles-bootstrap/) closes that gap. It reads every `FEATURE_<NAME>_ENABLED` set to `true` in your shell, and writes each one as a [GitHub Actions variable](https://docs.github.com/en/actions/learn-github-actions/variables) of your fork. It also removes the variables of the toggles that aren't set anymore. Then, the `setup` action of every CI and CD job that runs Terragrunt exports each of those variables before Terragrunt starts.

```mermaid
---
title: From your .env file to a CI run
---
flowchart LR
    env[".env<br/>FEATURE_GPU_ENABLED=true"] -->|"sourced, then read by"| bootstrap["Feature Toggles Bootstrap"]
    bootstrap -->|"writes"| vars["GitHub Actions variable<br/>FEATURE_GPU_ENABLED"]
    vars -->|"exported by the setup action of"| ci["CI and CD jobs"]
    ci -->|"run"| tg["Terragrunt<br/>stack gpu enabled"]
```

The catalog fork and the live fork each run the bootstrap, since each has its own CI. Forks don't inherit GitHub Actions variables, so a new fork starts with every feature off in CI until you run it there.

The trade-off is that nothing keeps your `.env` file and the variables in sync. Changing a toggle without rerunning the bootstrap leaves your machine and CI deploying different features.

## One Root App per Feature
A feature's Kubernetes side lives in the [app of apps repository](/docs/applications/how-the-app-of-apps-works/), under its own root chart: [`apps/features/gpu/`](https://github.com/ConsciousML/eks-forge-app-of-apps/tree/main/apps/features/gpu) next to core's `apps/core/`. The feature stack's `app_of_apps` unit creates its root Application, `app-of-apps-<name>`, once core's `app-of-apps-core` is `Synced` and `Healthy`, so the feature's charts can rely on core's, like the Prometheus CRDs. Its apply then waits for the feature's own Applications, as core's does (see [Waiting for the Root Apps](/docs/applications/how-the-app-of-apps-works/#waiting-for-the-root-apps)).

```mermaid
---
title: The gpu feature's root app next to core's
---
flowchart LR
    unit["app_of_apps unit<br/>of stack gpu"] -->|"creates, once app-of-apps-core<br/>is Synced and Healthy"| gpuroot["app-of-apps-gpu<br/>apps/features/gpu/"]
    coreroot["app-of-apps-core<br/>apps/core/"] --> coreapps["Core Applications<br/>like kube-prometheus-stack"]
    gpuroot --> gpuapps["gpu Applications<br/>like gpu-nvidia-device-plugin"]
    gpuapps -.->|"rely on the CRDs of"| coreapps
```

A root app per feature keeps core's list of Applications the same in every fork. Turning a feature on or off creates or deletes one root Application, with no change to `apps/core/values.yaml`.

The feature's namespaces are the exception to [Deletion Safety](/docs/applications/how-the-app-of-apps-works/#deletion-safety). Core's namespaces are never deleted by ArgoCD, but a feature's are: destroying the feature deletes `app-of-apps-<name>`, which deletes its child Applications, its namespaces included. A feature leaves nothing in the cluster once it's off, at the cost of anything stored in those namespaces.

## Tests Follow the Toggle
A feature's infrastructure checks run only when its toggle is `true`, in the same shell or CI job that deployed it. CI then tests exactly the features it deployed, and a fork without the feature doesn't fail on checks for something it never asked for (see [Optional Feature Checks](/docs/ci-cd/testing/how-the-infrastructure-tests-work/#optional-feature-checks)).

## Why the Feature Is Destroyed First
Turning a feature off takes two steps: destroy what it deployed, and unset its toggle, in your `.env` file and in CI. The destroy comes first because it needs the toggle. With `enabled` false, `terragrunt stack generate` no longer writes the feature's units, and `run --all destroy` doesn't see them: the GPU nodes would keep running and being billed.

The trade-off is a window between the two steps. Until you rerun the Feature Toggles Bootstrap, the GitHub Actions variable is still there, so a CD run in that window applies `prod` with the feature on and deploys it again. Rerunning the bootstrap right after the destroy, before merging anything in the live repository, keeps that window to a few minutes.

For the steps, see [Disable an Optional Feature](/docs/optional-features/disable-an-optional-feature/).
