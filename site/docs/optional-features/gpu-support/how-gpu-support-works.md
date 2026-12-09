---
sidebar_position: 3
title: How GPU Support Works
diataxis-tag: explanation
description: Why the gpu feature runs GPU pods the way it does. Covers the spot and on-demand NodePools, the NVIDIA AMI instead of the GPU Operator, the GPU DaemonSets, the instance allowlist, the G and VT quotas, consolidation, GPU memory, and the smoke test.
---

# How GPU Support Works

The `gpu` [optional feature](/docs/optional-features/) adds Karpenter nodes with an NVIDIA GPU, which a pod gets by requesting `nvidia.com/gpu`. This page explains why those nodes are set up the way they are, and what each choice costs.
For how the feature plugs into core, through its stack, its toggle, and its root app, see [How Optional Features Work](/docs/optional-features/how-optional-features-work/). To run a workload, see [Run a GPU Workload](/docs/optional-features/gpu-support/run-a-gpu-workload/).

## From a GPU Pod to a GPU Node
GPU nodes don't exist until a pod asks for one. Karpenter knows each instance type's GPU count, so it launches a node for a pending pod requesting `nvidia.com/gpu`, before anything on that node has advertised a GPU. Two DaemonSets from the feature's root app then land on the new node: the [NVIDIA device plugin](https://github.com/NVIDIA/k8s-device-plugin), which advertises the GPU to the kubelet, and the [DCGM exporter](https://github.com/NVIDIA/dcgm-exporter), which exports its metrics to Prometheus.

```mermaid
---
title: A GPU pod brings up its node
---
sequenceDiagram
    autonumber
    participant pod as GPU pod
    participant karpenter as Karpenter
    participant node as GPU node
    participant plugin as Device plugin
    participant dcgm as DCGM exporter
    pod->>karpenter: Pending, requests nvidia.com/gpu
    karpenter->>node: Launches a node from the pool<br/>its capacity-type picks
    plugin->>node: Scheduled, on instance-gpu-manufacturer=nvidia
    dcgm->>node: Scheduled, on instance-gpu-manufacturer=nvidia
    plugin->>node: Advertises nvidia.com/gpu: 1
    pod->>node: Scheduled
    dcgm->>dcgm: Exports GPU metrics to Prometheus
```

## Two Pools, One Taint
The feature creates two [NodePools](https://karpenter.sh/docs/concepts/nodepools/), `gpu-spot-node-pool` and `gpu-on-demand-node-pool`. They differ only in their `karpenter.sh/capacity-type` requirement, and each has its own CPU limit. Both use the `gpu-ec2-node-class` EC2NodeClass and carry the same taint, `karpenter.sh/workload-class=gpu:NoSchedule`, so like the [core NodePools](/docs/compute/how-pods-are-scheduled/#why-every-node-is-tainted), they only take the pods that tolerate them.

```mermaid
---
title: A pod picks a pool by capacity type
---
flowchart LR
    pod["GPU pod<br/>tolerates workload-class=gpu"] -->|"capacity-type: spot"| spot["gpu-spot-node-pool"]
    pod -->|"capacity-type: on-demand"| od["gpu-on-demand-node-pool"]
    spot --> nc["gpu-ec2-node-class"]
    od --> nc
```

A single NodePool allowing both capacity types would also let a pod pick a capacity type. It exists twice because spot and on-demand GPU capacity have separate AWS quotas, and a NodePool's CPU limit counts all its nodes together. Two pools give each quota its own limit (see [Quotas Cap Each Pool](#quotas-cap-each-pool)).

One toleration lets a pod onto both pools, and a `karpenter.sh/capacity-type` nodeSelector picks one. [Spot](https://aws.amazon.com/ec2/spot/) nodes cost a fraction of the on-demand price, but AWS can reclaim them with a two-minute notice. On-demand nodes are never reclaimed for capacity.

A pod without the nodeSelector fits both pools, and the spot pool wins. Karpenter tries NodePools by their `weight`, and breaks a tie by name, so with no weight set, `gpu-spot-node-pool` comes before `gpu-on-demand-node-pool`. It falls back to the on-demand pool only when no spot instance can launch. Spot as the default keeps the bill low, at the cost of interruptions for a pod that didn't ask for on-demand.

## The NVIDIA AMI Instead of the GPU Operator
A GPU node needs the NVIDIA driver and the [container toolkit](https://github.com/NVIDIA/nvidia-container-toolkit) before a container can use its GPU. The common way to get them on Kubernetes is the [NVIDIA GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html), which installs both on every GPU node from privileged pods, along with the device plugin, the DCGM exporter, and node labeling tools.

The Operator's driver install doesn't run on Amazon Linux: on EKS, its [supported platforms](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/platform-support.html) list Ubuntu only. Karpenter has no [AMI alias](https://karpenter.sh/docs/concepts/nodeclasses/#specamiselectorterms) for Ubuntu, so GPU nodes would need a custom AMI pinned by ID, with its own bootstrap user data to maintain, and no tie between the image and EKS's Kubernetes versions. With the driver and the toolkit turned off, the Operator does run on AWS's AMI, but then it only deploys the device plugin, the DCGM exporter, and node labeling tools.

EKS Forge uses the [EKS-optimized AL2023 NVIDIA AMI](https://docs.aws.amazon.com/eks/latest/userguide/ml-eks-optimized-ami.html) instead, which ships the driver and the toolkit preinstalled. The EC2NodeClass selects it with an `al2023` alias, like core's, and Karpenter picks the NVIDIA variant of the AMI on GPU instance types. A node is ready for GPU pods once it boots, with no driver to install, and AWS tests the driver against the AMI's kernel. Only the device plugin and the DCGM exporter remain to deploy, each from its own chart.

The trade-off is control over the driver. Its version is whatever the AMI ships, so you can't hold the driver back or move it forward on its own. In `dev`, the alias follows the latest AMI release, and Karpenter drifts the GPU nodes to each new one. `staging` and `prod` pin the GPU nodes' AMI release on its own, kept on core's, so the driver changes only when the GPU pin moves. You also don't get the Operator's node labels: the device plugin's chart expects them by default, so EKS Forge replaces its affinity with a Karpenter label (see [GPU DaemonSets Run Only on GPU Nodes](#gpu-daemonsets-run-only-on-gpu-nodes)).

## GPU DaemonSets Run Only on GPU Nodes
Core [DaemonSets](/docs/compute/how-pods-are-scheduled/#daemonsets) tolerate every taint and run on every node, GPU nodes included. The device plugin and the DCGM exporter are the opposite case: a GPU is all they work with, so a pod of theirs on a node without one would only waste resources.

So both tolerate only the `gpu` taint, and select the nodes labeled `karpenter.k8s.aws/instance-gpu-manufacturer=nvidia` (see the [`gpu-nvidia-device-plugin`](/docs/reference/helm_charts/features/gpu/nvidia-device-plugin/) and [`gpu-dcgm-exporter`](/docs/reference/helm_charts/features/gpu/dcgm-exporter/) references). Karpenter sets that label from the instance type, on the nodes of both pools. One selector then covers spot and on-demand nodes alike, and no other node.

## Sizing a GPU Node
Both pools share the same requirements, which narrow Karpenter's choice to a short list of instance types (`dev` sets them in its [stack file](https://github.com/ConsciousML/eks-forge-catalog/blob/main/pipelines/dev/eks/stack/terragrunt.stack.hcl)).

### One GPU per Node
The `karpenter.k8s.aws/instance-gpu-count` requirement allows only single-GPU instances. Instances with more GPUs are also much larger in vCPUs, so one would take far more of the quota than a GPU workload usually needs. With one GPU per node, a GPU pod also has its node to itself: the node is empty as soon as the pod ends, and Karpenter can remove it (see [Consolidation Saves on Empty Nodes](#consolidation-saves-on-empty-nodes)).

The trade-off is that a pod can't request more than one GPU. Workloads spanning several GPUs on one machine, like multi-GPU training, need a pool of their own.

### A Family Allowlist
The `karpenter.k8s.aws/instance-family` requirement lists G families only. They fall under the G and VT quotas the feature requests, unlike P instances, which have quotas of their own. Each family on the list has an NVIDIA GPU of [CUDA compute capability](https://developer.nvidia.com/cuda-gpus) 7.5 or higher, which CUDA 13 and later require, and local NVMe storage.

## Node Data on Local NVMe
The EC2NodeClass sets `instanceStorePolicy: RAID0`, which combines the instance's local NVMe disks into one volume and puts the kubelet's and containerd's data on it. GPU images and the model files written to `emptyDir` volumes run into gigabytes, and the NVMe is both faster and larger than the root EBS volume, which keeps the AMI's default size for the OS.

The NVMe is lost with the instance. That costs nothing here, since a Karpenter node holds nothing that must outlive it, but a pod's `emptyDir` data never survives a node replacement.

## Quotas Cap Each Pool
GPU instances don't launch under the Standard vCPU quotas that core's nodes count against. They count against the G and VT Spot and On-Demand quotas, which are separate and 0 on a new AWS account. The [AWS Service Quotas Bootstrap](/docs/quickstart/bootstrap/aws_service_quotas/) requests a small quota for each, only when `FEATURE_GPU_ENABLED` is `true`, so an account that never turns the feature on never asks AWS for GPU capacity (see the [AWS EC2 Quotas](/docs/reference/bootstrap/aws_ec2_quotas/) reference).

Each pool's CPU limit matches its quota, so Karpenter stops launching nodes before AWS refuses them. The pods it can't place stay `Pending` until a GPU node frees up. Without the limit, Karpenter would keep creating nodes that AWS refuses, and retry them.

The limit also caps the instance size: a pool sized for a few small nodes can't launch a large instance until its limit is raised.

The trade-off is that the two values must move together: a raised quota gives no extra capacity until the pool's limit is raised as well (see [Raise the GPU Capacity](/docs/optional-features/gpu-support/run-a-gpu-workload/#raise-the-gpu-capacity)).

## Consolidation Saves on Empty Nodes
Both pools use the same disruption settings, which `dev` also sets in its stack file. Their [consolidation](https://karpenter.sh/docs/concepts/disruption/#consolidation) policy lets Karpenter remove a node that's empty, or replace an underutilized one whose pods would fit on cheaper capacity, once the node has been a candidate for a short while (its `consolidateAfter`). Their budgets let every empty node go at once, since an idle GPU node costs the most for nothing, but replace busy or drifted nodes one at a time, since removing a busy GPU node restarts its workload.

On the spot pool, Karpenter almost never replaces an underutilized node. Replacing a spot node with a cheaper spot one requires Karpenter's `spotToSpotConsolidation` [feature gate](https://karpenter.sh/docs/reference/settings/#feature-gates), which EKS Forge leaves off, like Karpenter does by default. All Karpenter could still do is delete a busy node whose pod fits elsewhere, and a pod holding a whole GPU fits only on another node with a free GPU. So the savings come from deleting empty nodes, the common case with one GPU pod per node.

On the on-demand pool, Karpenter can replace a busy node with a cheaper instance type that still fits its pod, which restarts the pod.

On either pool, a pod annotated `karpenter.sh/do-not-disrupt: "true"` blocks consolidation, which matters for a long job. It only delays drift and expiry, though: once Karpenter starts deleting the node, the pool's [termination grace period](https://karpenter.sh/docs/concepts/nodepools/#spectemplatespecterminationgraceperiod) bounds the wait, then the pod is deleted. And the annotation never stops AWS from reclaiming a spot node.

## No GPU Memory Resource
Kubernetes schedules a GPU as a whole: `nvidia.com/gpu: 1` says nothing about its memory, and Kubernetes has no resource for GPU memory. A model that needs 20 GiB of GPU memory would then fit a T4 as far as the scheduler knows, and fail when it loads. So a pod sets its floor as a node affinity on Karpenter's `karpenter.k8s.aws/instance-gpu-memory` label, in MiB, and Karpenter launches the cheapest instance type above it. For the values per family and how to size the floor, see [Run a GPU Workload](/docs/optional-features/gpu-support/run-a-gpu-workload/).

## What the Smoke Test Proves
The feature ships [`gpu-smoke-test`](/docs/reference/manifests/features/gpu/smoke-test/), which runs one CUDA sample on a GPU node and logs `Test PASSED`. It proves the whole chain: Karpenter launches the node, the driver loads, and the device plugin advertises the GPU.

It's a `CronJob` with `suspend: true`, so it runs only when you create a `Job` from it, for the same reason as the k6 load test (see [Why a Suspended CronJob](/docs/applications/load-testing/how-load-testing-works/#why-a-suspended-cronjob)).
