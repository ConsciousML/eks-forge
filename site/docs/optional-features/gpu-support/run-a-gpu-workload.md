---
sidebar_position: 2
title: Run a GPU Workload
diataxis-tag: how-to
description: Schedule a pod on a spot or on-demand GPU node, set its minimum GPU memory, protect a long job from disruption, and raise the GPU capacity.
---

# How to Run a GPU Workload

This guide shows you how to run your own workload on a GPU node: schedule its pod, size its GPU memory, keep a long job running, and raise the GPU capacity when you need more. To understand how the GPU nodes work, see [How GPU Support Works](/docs/optional-features/gpu-support/how-gpu-support-works/).

The `gpu` feature must be deployed in your [environment](/docs/iac/#environments). If it isn't, follow [Enable GPU Support](/docs/optional-features/gpu-support/get-started/enable-gpu-support/) first.

## Schedule the Pod on a GPU Node

Add these to the pod spec:
- A toleration for the `karpenter.sh/workload-class=gpu:NoSchedule` taint, which both GPU NodePools carry.
- A `karpenter.sh/capacity-type` nodeSelector, which picks the pool.
- A `nvidia.com/gpu: 1` limit. The NodePools launch single-GPU instances only, so a pod asking for more GPUs never schedules.

```yaml
spec:
  tolerations:
    - key: karpenter.sh/workload-class
      operator: Equal
      value: gpu
      effect: NoSchedule
  nodeSelector:
    karpenter.sh/capacity-type: spot # or on-demand
  containers:
    - name: model
      resources:
        limits:
          nvidia.com/gpu: 1
```

Pick the `karpenter.sh/capacity-type` value that fits your workload:
- `spot`: the cheapest, but AWS can reclaim the node with a 2 minute notice. Use it for a workload that can restart.
- `on-demand`: costs more, and AWS never reclaims it for capacity. Use it for a job that can't restart.

Without the nodeSelector, Karpenter tries the spot pool first, and falls back to on-demand only when no spot instance is available.

The [`gpu-smoke-test` CronJob](https://github.com/ConsciousML/eks-forge-app-of-apps/blob/main/manifests/features/gpu/smoke-test/gpu-smoke-test-cronjob.yaml) shows the toleration and the limit in a full manifest. It leaves out the nodeSelector, so it fits both pools.

## Set a Minimum GPU Memory

Kubernetes has no GPU memory resource. To get a GPU with enough memory, add a node affinity on `karpenter.k8s.aws/instance-gpu-memory` to the pod spec, with the `Gt` operator:
```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
          - matchExpressions:
              - key: karpenter.k8s.aws/instance-gpu-memory
                operator: Gt
                values: ["20479"] # at least 20 GiB
```

Karpenter then launches the cheapest allowed instance type that matches it and the pod's CPU and memory requests.

The value is in MiB, as AWS reports it, which doesn't always match the GPU's marketing size: an A10G or L4 sold as 24 GB reads `22888`, not `24576`. Pick your floor from the GPU memory of each family the NodePools allow, and check that your CUDA build supports the family's compute capability:

| Family | GPU | `instance-gpu-memory` (MiB) | CUDA compute capability |
|--------|-----|------------------------------|-------------------------|
| `g4dn` | T4 | 16384 | 7.5 |
| `g5` | A10G | 22888 | 8.6 |
| `g6`, `gr6` | L4 | 22888 | 8.9 |
| `g7` | RTX PRO 4500 | 32768 | 12.0 |
| `g6e` | L40S | 45776 | 8.9 |
| `g7e` | RTX PRO 6000 | 98304 | 12.0 |

The pools' default CPU limit of 8 vCPUs caps the instances too. The smallest `gr6` has 16 vCPUs, so it never launches until you [raise the GPU capacity](#raise-the-gpu-capacity), and a single `g7` or `g7e` takes the whole limit of its pool.

## Size the GPU Memory

Find the floor your workload needs by repeating these steps:
1. Estimate the GPU memory the workload needs, such as the size of the model's weights plus room for its inputs.
2. Set the `instance-gpu-memory` floor to that estimate, as in [Set a Minimum GPU Memory](#set-a-minimum-gpu-memory).
3. [Deploy the workload](#deploy-the-workload), and run it under its usual load. In Grafana, open the **NVIDIA DCGM Exporter Dashboard** of the **GPU** folder, as in [Open a Dashboard](/docs/monitoring/get-started/metrics/#open-a-dashboard), and read the **GPU Framebuffer Mem Used** panel.
4. If the memory used is close to the GPU's memory, raise the floor. If it's far below, lower it to get a cheaper instance.

:::warning
Some frameworks hold more GPU memory than they use, so the dashboard shows more than the workload needs:
- vLLM takes a share of the GPU's memory up front, set by `--gpu-memory-utilization` (0.92 by default), whatever the GPU. The panel always reads close to full, so size the floor from the model weights and KV cache sizes vLLM logs at startup instead.
- PyTorch's caching allocator keeps freed memory reserved, so the panel shows its peak reservation. Read `torch.cuda.max_memory_allocated()` instead.
:::

To set the pod's CPU and memory requests, see [Right-Size a Workload](/docs/compute/right-size-a-workload/).

## Protect a Long Job

To keep Karpenter from removing the node while a long job runs, add the `karpenter.sh/do-not-disrupt` annotation to the pod's metadata:
```yaml
metadata:
  annotations:
    karpenter.sh/do-not-disrupt: "true"
```

The annotation stops consolidation from removing the node, but delays drift and expiry by at most `node_pool_termination_grace_period` (`1h` in the shipped stack files). It doesn't stop AWS from reclaiming a spot node, so run a job that can't restart on `on-demand`. For why, see [Consolidation Saves on Empty Nodes](/docs/optional-features/gpu-support/how-gpu-support-works/#consolidation-saves-on-empty-nodes).

## Deploy the Workload

Ship the change to your cluster by following [Add, Edit, or Remove an App](/docs/applications/add-edit-or-remove-an-app/).

If the pod stays `Pending`, read why in its events and in Karpenter's logs:
```bash
kubectl describe pod <pod> -n <namespace>
kubectl logs -n kube-system deployment/karpenter | grep -i gpu
```

The usual causes:
- The pod's toleration, nodeSelector, or GPU memory floor match no GPU NodePool or instance.
- The pod's CPU and memory requests, with its floor, fit no instance under the pool's CPU limit.
- The pool is at its CPU limit, held by other GPU pods.
- The pool's quota isn't approved: Karpenter logs `MaxSpotInstanceCountExceeded` (spot) or `VcpuLimitExceeded` (on-demand).

To check that the GPU nodes work at all, run the `gpu-smoke-test`:
```bash
kubectl create job --from=cronjob/gpu-smoke-test gpu-smoke-test-manual -n gpu
kubectl wait --for=condition=complete job/gpu-smoke-test-manual -n gpu --timeout=15m
kubectl logs job/gpu-smoke-test-manual -n gpu
```

If the logs show `Test PASSED`, the smallest GPU node of a pool launches and works, so the cause is in your pod's spec or the pool's capacity. For more about the test, see the [`gpu` Smoke Test Manifests](/docs/reference/manifests/features/gpu/smoke-test/) reference.

## Raise the GPU Capacity

Each GPU NodePool's CPU limit matches its account quota:

| NodePool | Limit in the `stack "gpu"` block | Quota |
|----------|----------------------------------|-------|
| `gpu-spot-node-pool` | `node_pool_spot_limits_cpu` | G and VT Spot (`L-3819A6DF`) |
| `gpu-on-demand-node-pool` | `node_pool_on_demand_limits_cpu` | G and VT On-Demand (`L-DB2E81BA`) |

Raise a pool's limit and its quota together. A limit above the quota lets Karpenter try nodes AWS refuses, and the pods stay `Pending`. The quotas are account-wide, shared by every environment on the account.

First, raise the quota: change the `8` of `gpu_spot_desired_value` or `gpu_ondemand_desired_value` in [`pipelines/bootstrap/aws_service_quotas/terragrunt.stack.hcl`](https://github.com/ConsciousML/eks-forge-catalog/blob/main/pipelines/bootstrap/aws_service_quotas/terragrunt.stack.hcl) of your catalog fork. Then run the [AWS Service Quotas Bootstrap](/docs/quickstart/bootstrap/aws_service_quotas/) after `source .env`, with `FEATURE_GPU_ENABLED=true` in your `.env` file: without it, the bootstrap requests no GPU quota. AWS reviews some GPU quota requests manually, which can take a day or more.

Once AWS approves it, raise the matching limit in the `stack "gpu"` block of the stack file of your [environment](/docs/iac/#environments):
```hcl
stack "gpu" {
  values = {
    node_pool_spot_limits_cpu      = "8" # raise this
    node_pool_on_demand_limits_cpu = "8" # raise this
  }
}
```

Then deploy the change in the desired [environment](/docs/iac/#environments):
- `dev`: see [Dev Deployment](/docs/quickstart/deployment/).
- `staging` and `prod`: see [Edit the Live Configuration](/docs/iac/edit-live-configuration/).
