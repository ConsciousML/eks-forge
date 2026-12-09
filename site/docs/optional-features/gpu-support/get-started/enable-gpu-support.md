---
sidebar_position: 1
title: Enable GPU Support
diataxis-tag: tutorial
hands-on-time: 15
description: Turn the gpu feature on in dev, request its GPU quotas, deploy it, and check its ArgoCD applications, NodePools, and DaemonSets.
---

# Enable GPU Support

Now that you've completed the [Quickstart](/docs/quickstart/), you'll turn the `gpu` [optional feature](/docs/optional-features/) on in your `dev` cluster: you'll request the GPU quotas of your AWS account, deploy the feature from your catalog fork, and check the pieces it adds to the cluster.

Before starting, make sure your `dev` cluster is still running. If it isn't, deploy it by following the Quickstart again.

## Turn the Feature On
Add [`FEATURE_GPU_ENABLED`](/docs/reference/environment_variable/#feature_gpu_enabled) to the `.env` file of your catalog fork:
```bash
export FEATURE_GPU_ENABLED=true
```

## Request the GPU Quotas
GPU instances launch under two EC2 vCPU quotas of their own, [G and VT Spot](/docs/reference/bootstrap/aws_ec2_quotas/#inputs) and [G and VT On-Demand](/docs/reference/bootstrap/aws_ec2_quotas/#inputs), which are 0 on a new account. First, check their current values:
```bash
aws service-quotas get-service-quota --service-code ec2 --quota-code L-3819A6DF --query Quota.Value --output text # G and VT Spot
aws service-quotas get-service-quota --service-code ec2 --quota-code L-DB2E81BA --query Quota.Value --output text # G and VT On-Demand
```

If both print at least `8.0`, skip to [Turn the Feature On in CI](#turn-the-feature-on-in-ci).

Otherwise, run the [AWS Service Quotas](/docs/quickstart/bootstrap/aws_service_quotas/) bootstrap again from the root of your catalog fork:
```bash
source .env
cd pipelines/bootstrap/aws_service_quotas
terragrunt stack clean
terragrunt stack generate
terragrunt run --all apply --backend-bootstrap --non-interactive --no-stack-generate
```

Notice two new units in its output, `ec2_gpu_spot_quota` and `ec2_gpu_ondemand_quota`, each with `desired_value = 8`: they request 8 vCPUs for each GPU quota. The bootstrap adds them only when `FEATURE_GPU_ENABLED` is `true` in your shell, which is why the commands start with `source .env`. For more information about this bootstrap, read the [AWS EC2 Quotas](/docs/reference/bootstrap/aws_ec2_quotas/) reference.

AWS often reviews GPU quota requests manually, which can take a day or more. Until it approves them, the two checks still print the old values. Track the requests in the [Service Quotas request history console](https://console.aws.amazon.com/servicequotas/home/requests).

Then, run the two checks again. Once AWS approves the requests, you should see `8.0` for both.

:::warning
You can finish this tutorial while AWS reviews the requests, since none of its steps launch a GPU node, but you'll need both approved before [Run Your First GPU Workload](/docs/optional-features/gpu-support/get-started/run-your-first-gpu-workload/).
:::

## Turn the Feature On in CI
Your `.env` file only exists on your machine, so the CI of your catalog fork doesn't see the toggle yet. Follow the [Feature Toggles Bootstrap](/docs/optional-features/feature-toggles-bootstrap/) to copy it to a GitHub Actions variable.

When it's done, list the GitHub Actions variables of your catalog fork:
```bash
gh variable list
```

You should see `FEATURE_GPU_ENABLED`.

## Deploy the Feature
Apply the `dev` stack again from the root of your catalog fork, as in the [Run the Terragrunt Stack](/docs/quickstart/deployment/#run-the-terragrunt-stack) step of the dev deployment:
```bash
source .env
cd pipelines/dev/eks/stack
terragrunt stack clean
terragrunt stack generate
terragrunt run --all apply --backend-bootstrap --non-interactive --no-stack-generate
```

It returns only once ArgoCD has deployed the feature's applications. The [core platform](/docs/optional-features/) is already deployed and only gets refreshed, so this is much faster than the first deployment.

## Check the Feature
First, list the ArgoCD applications of the feature:
```bash
kubectl get app -n argocd | grep gpu
```

You should see an output similar to:
```text
app-of-apps-gpu            Synced        Healthy
gpu-dcgm-exporter          Synced        Healthy
gpu-namespaces             Synced        Healthy
gpu-nvidia-device-plugin   Synced        Healthy
gpu-smoke-test             Synced        Healthy
```

Notice `app-of-apps-gpu`, the feature's root application, and the applications it deploys, all `Synced` and `Healthy`.

Next, list the Karpenter NodePools:
```bash
kubectl get nodepools | grep gpu
```

You should see an output similar to:
```text
gpu-on-demand-node-pool   gpu-ec2-node-class   0       True    2m
gpu-spot-node-pool        gpu-ec2-node-class   0       True    2m
```

Notice the two GPU NodePools, `gpu-spot-node-pool` and `gpu-on-demand-node-pool`, both ready (`True`) with `0` nodes.

Then, list the DaemonSets of the `gpu` namespace:
```bash
kubectl get daemonsets -n gpu
```

You should see three DaemonSets, all with `0` pods desired:
```text
NAME                                          DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   ...
gpu-dcgm-exporter                             0         0         0       0            0           ...
gpu-nvidia-device-plugin                      0         0         0       0            0           ...
gpu-nvidia-device-plugin-mps-control-daemon   0         0         0       0            0           ...
```

The third one is the device plugin's [MPS](https://docs.nvidia.com/deploy/mps/) daemon, for sharing a GPU between pods. EKS Forge doesn't use MPS, so it stays at `0` even on GPU nodes.

The first two only run on GPU nodes, and there are none yet. Check it:
```bash
kubectl get nodes -l karpenter.k8s.aws/instance-gpu-manufacturer=nvidia
```

You should see `No resources found`. Karpenter launches a GPU node only when a pod asks for a GPU, so you pay for no GPU instance until then.

## What's Next
Next, see [Run Your First GPU Workload](/docs/optional-features/gpu-support/get-started/run-your-first-gpu-workload/) to make Karpenter launch a GPU node and run a CUDA sample on it.

To turn the feature on in `staging` and `prod`, see [Enable or Disable an Optional Feature](/docs/iac/edit-live-configuration/#enable-or-disable-an-optional-feature).

To learn how the feature schedules GPU pods, see [How GPU Support Works](/docs/optional-features/gpu-support/how-gpu-support-works/).
