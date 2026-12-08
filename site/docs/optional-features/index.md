---
sidebar_position: 1
title: What Are Optional Features
diataxis-tag: explanation
description: What an optional feature is, why EKS Forge deploys it only on request, the features available, and how to turn one on and off.
---

# What Are Optional Features

EKS Forge deploys a core platform in every environment: the cluster, its networking, its monitoring, ArgoCD, and the tools listed in [Features](/docs/overview/#features). An optional feature is an addition you choose to deploy on top of it, like GPU nodes. It's off by default, and one environment variable, `FEATURE_<NAME>_ENABLED`, turns it on in every environment of your fork.

## Why Features Are Opt-In
Not every team needs every feature, and some cost more than the rest of the cluster. GPU instances are billed at several times the price of the nodes core runs on, and a new AWS account can't launch any: their quotas default to 0 (see the [AWS EC2 Quotas](/docs/reference/bootstrap/aws_ec2_quotas/) reference). Deploying them in every fork would make each one pay for, and request quota for, hardware it may never use.

So core stays the same for everyone, and each feature is added only where it's wanted. The trade-off is one more step: a feature has to be turned on, in your `.env` file and in CI, before it deploys.

## Available Features

| Feature | What it deploys | Toggle |
|---|---|---|
| `gpu` | Karpenter GPU nodes, spot and on-demand, with the NVIDIA device plugin and the DCGM exporter (see [`units/features/gpu/`](https://github.com/ConsciousML/eks-forge-catalog/tree/main/units/features/gpu)) | [`FEATURE_GPU_ENABLED`](/docs/reference/environment_variable/#feature_gpu_enabled) |

## Turning a Feature On and Off
To turn a feature on, you set its toggle to `true` in your `.env` file and deploy it. Then you run the [Feature Toggles Bootstrap](/docs/optional-features/feature-toggles-bootstrap/), so CI and CD deploy it too. Some features need more steps, like a quota request for `gpu`, described in the [`FEATURE_GPU_ENABLED`](/docs/reference/environment_variable/#feature_gpu_enabled) reference.

To turn it off, you destroy the feature while its toggle is still set, then unset the toggle and rerun the bootstrap, as in [Disable an Optional Feature](/docs/optional-features/disable-an-optional-feature/).

For why it works this way, read [How Optional Features Work](/docs/optional-features/how-optional-features-work/).
