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
- `on-demand`: costs more, and AWS never reclaims it. Use it for a job that can't restart.

Without the nodeSelector, the pod lands on either pool, in no set order.

For a complete example, see [`manifests/features/gpu/smoke-test/gpu-smoke-test-cronjob.yaml`](https://github.com/ConsciousML/eks-forge-app-of-apps/blob/main/manifests/features/gpu/smoke-test/gpu-smoke-test-cronjob.yaml).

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
                values: ["20479"] # more than 20 GiB
```

Karpenter then launches the cheapest allowed instance type that matches it and the pod's CPU and memory requests.

The value is in MiB, as AWS reports it, which is below the GPU's marketing size: an A10G or L4 sold as 24 GB reads `22888`, not `24576`. Pick your floor from the GPU memory of each family the NodePools allow:

| Family | GPU | `instance-gpu-memory` (MiB) | CUDA compute capability |
|--------|-----|------------------------------|-------------------------|
| `g4dn` | T4 | 16384 | 7.5 |
| `g5` | A10G | 22888 | 8.6 |
| `g6`, `gr6` | L4 | 22888 | 8.9 |
| `g7` | RTX PRO 4500 | 32768 | 12.0 |
| `g6e` | L40S | 45776 | 8.9 |
| `g7e` | RTX PRO 6000 | 98304 | 12.0 |

## Size the GPU Memory

Find the floor your workload needs by repeating these steps:
1. Estimate the GPU memory the workload needs, such as the size of the model's weights plus room for its inputs.
2. Set the `instance-gpu-memory` floor to that estimate, as in [Set a Minimum GPU Memory](#set-a-minimum-gpu-memory).
3. Run the workload under its usual load. In Grafana, open the **NVIDIA DCGM Exporter Dashboard** of the **GPU** folder, as in [Open a Dashboard](/docs/monitoring/get-started/metrics/#open-a-dashboard), and read the **GPU Framebuffer Mem Used** panel.
4. If the memory used is close to the GPU's memory, raise the floor. If it's far below, lower it to get a cheaper instance.

:::warning
Frameworks such as vLLM and PyTorch reserve GPU memory ahead of use, so the dashboard shows more than the workload needs. For them, read the memory the framework reports it uses instead.
:::

To set the pod's CPU and memory requests, see [Right-Size a Workload](/docs/compute/right-size-a-workload/).

## Protect a Long Job

To keep Karpenter from removing the node while a long job runs, add the `karpenter.sh/do-not-disrupt` annotation to the pod's metadata:
```yaml
metadata:
  annotations:
    karpenter.sh/do-not-disrupt: "true"
```

The annotation stops consolidation from removing the node. It delays drift and expiry only by the NodePool's `terminationGracePeriod`, which the `node_pool_termination_grace_period` value of the `stack "gpu"` block sets (`1h` by default). It doesn't stop AWS from reclaiming a spot node, so run a job that can't restart on `on-demand`.

## Deploy the Workload

Ship the change to your cluster by following [Edit an App](/docs/applications/add-edit-or-remove-an-app/#edit-an-app).

If the pod stays `Pending`, check that the GPU nodes work. With `kubectl` pointed at the cluster, run the `gpu-smoke-test`:
```bash
kubectl create job --from=cronjob/gpu-smoke-test gpu-smoke-test-manual -n gpu
kubectl wait --for=condition=complete job/gpu-smoke-test-manual -n gpu --timeout=15m
kubectl logs job/gpu-smoke-test-manual -n gpu
```

If the logs show `Test PASSED`, the GPU nodes work: check your pod's toleration, nodeSelector, and GPU memory floor against the sections above. For more about the test, see the [`gpu` Smoke Test Manifests](/docs/reference/manifests/features/gpu/smoke-test/) reference.

## Raise the GPU Capacity

Each GPU NodePool's CPU limit matches its account quota:

| NodePool | Limit in the `stack "gpu"` block | Quota |
|----------|----------------------------------|-------|
| `gpu-spot-node-pool` | `node_pool_spot_limits_cpu` | G and VT Spot (`L-3819A6DF`) |
| `gpu-on-demand-node-pool` | `node_pool_on_demand_limits_cpu` | G and VT On-Demand (`L-DB2E81BA`) |

Raise a pool's limit and its quota together. A limit above the quota lets Karpenter try nodes AWS refuses, and the pods stay `Pending`. The quotas are account-wide, shared by every environment on the account.

First, raise the quota: set `gpu_spot_desired_value` or `gpu_ondemand_desired_value` in [`pipelines/bootstrap/aws_service_quotas/terragrunt.stack.hcl`](https://github.com/ConsciousML/eks-forge-catalog/blob/main/pipelines/bootstrap/aws_service_quotas/terragrunt.stack.hcl) of your catalog fork, then submit the request as in [Increase EC2 Capacity](/docs/compute/increase-ec2-capacity/#check-quota-headroom-first). AWS reviews some GPU quota requests manually, which can take a day or more.

Once AWS approves it, raise the matching limit in the `stack "gpu"` block of the stack file of your [environment](/docs/iac/#environments):
```hcl
stack "gpu" {
  values = {
    node_pool_spot_limits_cpu      = "16" # raise this
    node_pool_on_demand_limits_cpu = "16" # raise this
  }
}
```

Then deploy the change in the desired [environment](/docs/iac/#environments):
- `dev`: see [Dev Deployment](/docs/quickstart/deployment/).
- `staging` and `prod`: see [Edit the Live Configuration](/docs/iac/edit-live-configuration/).
