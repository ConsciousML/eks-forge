---
sidebar_position: 2
title: Run Your First GPU Workload
diataxis-tag: tutorial
hands-on-time: 15
description: Run the GPU smoke test in dev, watch Karpenter launch a GPU node, read the GPU dashboard in Grafana, and watch the node go away.
---

# Run Your First GPU Workload

Now that you've completed [Enable GPU Support](/docs/optional-features/gpu-support/get-started/enable-gpu-support/), you'll run a CUDA sample on a GPU node of your `dev` cluster, watch [Karpenter](https://karpenter.sh/) launch that node, find the GPU in Grafana, and watch Karpenter remove the node once it's empty.

Before starting, make sure your `dev` cluster is still running, with the `gpu` feature deployed and its G and VT quotas approved.

## Find the Smoke Test
EKS Forge ships a GPU smoke test in the `gpu` namespace: a suspended [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) named [`gpu-smoke-test`](/docs/reference/manifests/features/gpu/smoke-test/). It never runs on its own, so you'll trigger it by hand.

Check that it's there with:
```bash
kubectl get cronjob gpu-smoke-test -n gpu
```

You should see an output similar to:
```text
NAME             SCHEDULE    TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
gpu-smoke-test   0 0 1 1 *   <none>     True      0        <none>          2d
```

Notice `SUSPEND` is `True`: its schedule never fires.

## Run the Smoke Test
Create a Job from the CronJob:
```bash
kubectl create job --from=cronjob/gpu-smoke-test my-first-gpu-test -n gpu
```

You should see `job.batch/my-first-gpu-test created`.

## Watch the Pod Wait for a GPU Node
Watch the pod of the Job:
```bash
kubectl get pods -n gpu -w
```

You should see one `my-first-gpu-test-<suffix>` pod in the `Pending` state. No node of your cluster has a GPU yet, so the pod has nowhere to run. Leave the command running.

## Watch Karpenter Launch a GPU Node
In a second terminal, watch Karpenter's [NodeClaims](https://karpenter.sh/docs/concepts/nodeclaims/):
```bash
kubectl get nodeclaims -w --output-watch-events
```

Within a few seconds, you should see an `ADDED` line for a new NodeClaim, similar to:
```text
EVENT      NAME                       TYPE          CAPACITY   ZONE         NODE   READY     AGE
ADDED      gpu-spot-node-pool-x7k2p   g4dn.xlarge   spot       us-east-1a          Unknown   3s
```

The smoke test pod fits both GPU NodePools, but Karpenter tries `gpu-spot-node-pool` first, so its `CAPACITY` should read `spot`. It falls back to `gpu-on-demand-node-pool` only when no spot instance is available. Notice its `TYPE` column, a small GPU instance type. The first lines can show `TYPE` and `CAPACITY` empty, until the instance launches.

After a few minutes, a `MODIFIED` line shows the `NODE` column filled in and `READY` set to `True`: the GPU node has joined your cluster.

:::warning
If the `NODE` column stays empty, check that AWS approved both GPU quotas, as in [Request the GPU Quotas](/docs/optional-features/gpu-support/get-started/enable-gpu-support/#request-the-gpu-quotas). Until it does, your pod stays `Pending`, and Karpenter logs `MaxSpotInstanceCountExceeded` (spot) or `VcpuLimitExceeded` (on-demand).
:::

Back in the first terminal, notice two more pods appearing next to yours: `gpu-nvidia-device-plugin-<suffix>` and `gpu-dcgm-exporter-<suffix>`. Their DaemonSets, at `0` pods in [Enable GPU Support](/docs/optional-features/gpu-support/get-started/enable-gpu-support/#check-the-feature), now have a GPU node to run on.

## Wait for the Test to Pass
Once your pod leaves `Pending`, stop the watch of the first terminal with `Ctrl+C`, then wait for the Job to complete:
```bash
kubectl wait --for=condition=complete job/my-first-gpu-test -n gpu --timeout=15m
```

You should see `job.batch/my-first-gpu-test condition met`.

Read its logs:
```bash
kubectl logs job/my-first-gpu-test -n gpu
```

The sample adds two vectors on the GPU. You should see:
```text
[Vector addition of 50000 elements]
Copy input data from the host memory to the CUDA device
CUDA kernel launch with 196 blocks of 256 threads
Copy output data from the CUDA device to the host memory
Test PASSED
Done
```

Your pod got a GPU node and a working GPU.

## Find the GPU in Grafana
Leave the second terminal running, and open Grafana while the GPU node is still up: Karpenter removes it about 5 minutes after the test ends. Connect to Tailscale and log in to `https://grafana.private.dev.<base_domain>`, as in [Log In to Grafana](/docs/monitoring/get-started/metrics/#log-in-to-grafana).

In the left menu, click **Dashboards**, open the **GPU** folder, and open **NVIDIA DCGM Exporter Dashboard**.

You should see your GPU in the **GPU Temperature**, **GPU Power Usage**, and **GPU Framebuffer Mem Used** panels. The lines start shortly after the node joined your cluster.

Look at the **GPU Utilization** panel. Notice it shows no spike: the sample finishes in about a second, too fast to show up on the dashboard. A real workload, such as a model serving requests, keeps this panel up for as long as it runs.

## Watch Karpenter Remove the Node
Back in the second terminal, keep watching the NodeClaims. The GPU node now runs no workload, so Karpenter removes it once it has been empty for 5 minutes. You should see a `DELETED` line for the GPU NodeClaim.

Stop the watch with `Ctrl+C`. In Grafana, refresh the dashboard, and notice the GPU lines stop when the node went away.

## Clean Up
The Job is deleted an hour after it finishes. To delete it now, run:
```bash
kubectl delete job my-first-gpu-test -n gpu
```

## What's Next
You've run your first GPU workload: Karpenter launched a GPU node for a pod that requested a GPU, the pod used it, and Karpenter removed the node once it was empty.

To run your own workload on a GPU node, and pick spot or on-demand, see [Run a GPU Workload](/docs/optional-features/gpu-support/run-a-gpu-workload/).

To learn how the GPU nodes and their tools fit together, see [How GPU Support Works](/docs/optional-features/gpu-support/how-gpu-support-works/).

When you're done with your `dev` cluster, go back to [Destroy the Infrastructure](/docs/quickstart/deployment/#destroy-the-infrastructure).
