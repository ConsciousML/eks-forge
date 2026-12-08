---
sidebar_position: 2
title: How Autoscaling Works
diataxis-tag: explanation
description: Why and how EKS Forge scales pods and nodes. Covers when to autoscale, why KEDA, the chain from a ScaledObject to a new node, what caps a scale out, scale down and disruption, and failure modes.
---

# How Autoscaling Works

EKS Forge scales an app at two levels. A [HorizontalPodAutoscaler](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/) (HPA), often created by [KEDA](https://keda.sh/), adds and removes pods. [Karpenter](https://karpenter.sh/) adds and removes the nodes they run on. This page explains when an app should autoscale, why KEDA is there, how the two levels chain, and what limits and breaks them.
For the steps to autoscale your own app, see [Autoscale an Application](/docs/applications/load-testing/autoscale-an-application/).

## Pods and Nodes Scale Separately
The HPA and Karpenter don't know about each other. The HPA watches a metric, and changes the `replicas` of a `Deployment` to keep that metric at its target. Karpenter watches for `Pending` pods, and launches a node for those that don't fit anywhere. The only link between them is a pod with no room: the HPA creates it, the scheduler can't place it, and Karpenter sees it.

```mermaid
flowchart LR
    so["ScaledObject"] -->|"read by"| keda["KEDA"]
    keda -->|"creates and feeds"| hpa["HPA"]
    hpa -->|"sets replicas of"| deploy["Deployment"]
    deploy -->|"creates"| pending["Pending pod"]
    pending -->|"seen by"| karpenter["Karpenter"]
    karpenter -->|"launches"| node["Node"]
```

Both read the same numbers: the containers' `requests`. Karpenter picks a node size from the `requests` of the pods waiting for it, and an HPA on CPU measures usage as a share of the CPU `requests`. Wrong `requests` mislead both, so an app is right-sized before it autoscales (see [Right-Size Under Load](/docs/applications/load-testing/load-test-an-application/#right-size-under-load)).

Right-sizing moves the target too. New `requests` change how much load one pod handles, and an HPA on CPU measures against them, so a capacity measured before right-sizing no longer holds: load test again after. The VPA behind [Goldilocks](https://goldilocks.docs.fairwinds.com/) only recommends, and never changes a pod, so it never fights the HPA.

## When to Autoscale
A new app starts with a fixed number of replicas, set in its `Deployment`, or per environment for a Helm chart (see [Configure an App per Environment](/docs/applications/configure-an-app-per-environment/)). It gets an autoscaler once a load test shows its traffic needs more pods than that at peak (see [Load Test an Application](/docs/applications/load-testing/load-test-an-application/)).

An autoscaler isn't free. It adds a metric to keep healthy, a target to measure and maintain, and new ways for the app to fail, covered in [When Something Fails](#when-something-fails). A fixed count has none of these, and costs only the idle pods.

An autoscaler is only as good as its metric, which must grow with the load. CPU does for CPU-bound work, like encoding. For an app that waits on its database, it doesn't: its pods use little CPU while its latency breaks the SLO, so it scales on requests or a queue instead. The metric for each kind of workload is in [Pick the Scaling Metric](/docs/applications/load-testing/autoscale-an-application/#pick-the-scaling-metric).

podinfo is CPU-bound, yet it scales on its requests per second. This is deliberate: podinfo is the template your apps start from, and most real apps aren't CPU-bound.

## Why KEDA
A plain HPA reads CPU and memory out of the box. Any other metric, like requests per second from Prometheus or the depth of an SQS queue, needs an adapter that serves it through the Kubernetes metrics APIs. KEDA is that adapter, with [scalers](https://keda.sh/docs/latest/scalers/) for many sources built in. It also adds what a plain HPA lacks: a `fallback` when the metric can't be read, and pausing the autoscaler at a fixed count.

KEDA doesn't replace the HPA, it drives one. The KEDA operator turns each `ScaledObject` into an HPA named `keda-hpa-<name>`, and owns it. The KEDA metrics API server serves the HPA the trigger's metric, which it gets from the operator, which queries the source. The HPA still computes the number of replicas, as it would for CPU.

```mermaid
---
title: The HPA reading podinfo's requests per second
---
sequenceDiagram
    autonumber
    participant hpa as HPA keda-hpa-podinfo
    participant metrics as KEDA metrics API server
    participant operator as KEDA operator
    participant prom as Prometheus
    hpa->>metrics: Asks for the metric
    metrics->>operator: Forwards the request
    operator->>prom: Runs the trigger's query
    prom->>operator: Total requests per second
    operator->>metrics: The metric, or the fallback's value
    metrics->>hpa: The metric
    hpa->>hpa: Computes the replicas from the target per pod
```

Since the HPA owns `replicas`, the app's `Deployment` sets none. ArgoCD reverts whatever drifts from git, so a number in the manifest would be put back on every sync, against the HPA.

KEDA runs locked down, at a cost for apps (see the [`keda` Helm Chart](/docs/reference/helm_charts/scaling/keda/) reference):
- A `ScaledObject` can only target a `Deployment` or a `StatefulSet`, so KEDA needs no read access to every resource in the cluster.
- KEDA only reads Secrets in the `keda` namespace, so a trigger can't take its credentials from a Secret in the app's namespace.
- The operator's network policy only allows egress to Prometheus, so a trigger on another source, like SQS, first needs an egress rule there.

Scale to zero is out of scope. At zero replicas the app's series vanish, so a Prometheus trigger reads nothing and the `fallback` brings a pod back. And scaling an HTTP app from zero needs the KEDA HTTP add-on, which isn't installed. GPU NodePools are out of scope of this page too.

## From a Scale Out to a New Node
New pods arrive late. Between a rise in traffic and a new pod serving it, a chain of steps runs, and each takes its own time:
1. **The metric catches up.** Prometheus scrapes the app on an interval, and the trigger's query averages over a window, like the `[2m]` of a `rate()`. A short window reacts faster but is noisier.
2. **The HPA reads it.** The HPA controller checks every HPA on a sync period set by the control plane, and asks KEDA for the metric each time. KEDA's own `pollingInterval` doesn't add to it: above `0` replicas, it only sets the `ScaledObject`'s status, and with `useCachedMetrics` off, its default, each read of the HPA goes to the source.
3. **The HPA adds pods.** Its scale-up policy caps how many pods it adds per period, so a large jump takes several steps.
4. **Karpenter launches a node.** A pod that fits on an existing node skips this step. Otherwise Karpenter batches the `Pending` pods, launches an EC2 instance, and the node holds pods off with the Cilium startup taint until Cilium is ready on it (see [The Managed Node Group](/docs/compute/how-pods-are-scheduled/#the-managed-node-group)).
5. **The pod starts.** The node pulls the image, the container starts, and the `readinessProbe` passes. Only then does the `Service` send it traffic.

The traffic keeps coming during all of it, onto the pods already there. That's why the target sits at about 70% of one pod's capacity, not 100%: the remaining 30% absorbs the load that arrives before the new pods serve. A step that takes longer, like a slow image pull or a long startup, calls for a lower target or a higher minimum.

## What Caps a Scale Out
Four limits stop a scale out, each set in a different place:
- **`maxReplicas`** (or `maxReplicaCount`), in the app's autoscaler. It's set from what the slowest downstream dependency can take: each new pod opens its own connections, and more pods don't make a database serve more.
- **The NodePool's `limits_cpu`**, in the stack file of the environment (e.g. the [`prod` stack file](https://github.com/ConsciousML/eks-forge-live/blob/main/live/prod/eks/stack/terragrunt.stack.hcl)). It caps the CPUs of all the nodes Karpenter runs for that NodePool, so every app on the `elastic` NodePool shares it. Past it, Karpenter launches nothing, and new pods stay `Pending` even below `maxReplicas`.
- **The account's EC2 vCPU quota**, shared by every environment on the account. Past it, Karpenter asks for an instance and EC2 refuses. See [Increase EC2 Capacity](/docs/compute/increase-ec2-capacity/) to raise both this quota and `limits_cpu`.
- **The cost.** At most, an app costs `maxReplicas` times its pods' `requests`, in nodes. `maxReplicas` is the budget as much as a safety limit.

`maxReplicas` and the cost are per app, the NodePool limit and the quota are shared. An app that scales out within its `maxReplicas` can still leave another app's pods `Pending`, by filling the NodePool first.

## Scale Down and Disruption
Scaling down is slower than scaling up on purpose. The HPA only removes pods once the metric has stayed low for its scale-down stabilization window, a few minutes by default, so a short dip doesn't remove pods needed a minute later. podinfo shortens it for its load test demo (see [What the Load Triggers](/docs/applications/load-testing/how-load-testing-works/#what-the-load-triggers)).

Karpenter then removes the nodes left underused. The [`elastic` NodePool](/docs/compute/how-pods-are-scheduled/#elastic-nodepool) runs on spot instances and consolidates fast, many nodes at once. EC2 can also reclaim a spot node at short notice. Either way, the node's pods have to move, within the limits below.

An app's replicas can share a node, or sit on nodes drained together. Without a [`PodDisruptionBudget`](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/), nothing stops Karpenter from evicting all of them at once, and the app is down until they restart elsewhere. A budget protects the app unevenly:
- **Consolidation** never picks a node whose pods' budget allows no eviction, however long it waits.
- **Other drains**, like a node replaced on drift or expiry, respect the budget only until the NodePool's termination grace period has passed, which is short on the `elastic` NodePool. Past it, Karpenter evicts the pods anyway.
- **A spot reclaim** ignores the budget: EC2 takes the node back regardless.

No app ships one by default, and [Prepare for the Scale Out](/docs/applications/load-testing/autoscale-an-application/#prepare-for-the-scale-out) adds it.

## When Something Fails
Most failures leave the app at its current number of pods: it stops scaling, but doesn't lose pods it needs. That's the point of the `fallback` in podinfo's [`ScaledObject`](https://github.com/ConsciousML/eks-forge-app-of-apps/blob/main/manifests/podinfo/podinfo-scaledobject.yaml): an empty or failed query never reads as `0`, and the app never scales down while KEDA can't see its load. The cost is that it can't scale up either, until the metric comes back.

| Failure | What happens | What to watch |
|---|---|---|
| **The metric is missing, Prometheus is down, or the scaler errors** | KEDA can't read the metric. After a few errors in a row, the `fallback` holds the current replicas | `KedaScaledObjectErrors`, and `Fallback=True` on the `ScaledObject` |
| **The KEDA operator or metrics API server is down** | The HPA gets no metric, so it can't compute the replicas and keeps the current count. The `fallback` doesn't apply, since KEDA computes it | `ScalingActive=False` on the HPA, and `TargetDown` for the operator. The metrics API server has no alert of its own |
| **The app reaches `maxReplicas`** | The HPA stops adding pods, and the existing ones take the rest of the load | `KubeHpaMaxedOut`, `ScalingLimited=True` on the HPA, and the app's latency |
| **The NodePool reaches its `limits_cpu`** | Karpenter launches no node, and new pods stay `Pending` | `KarpenterNodepoolNearCapacity`, before the limit |
| **The account reaches its vCPU quota** | EC2 refuses the instance, and new pods stay `Pending` | `KarpenterCloudProviderErrors` |

The KEDA and Karpenter alerts are in [`charts/monitoring/prometheus-rules/`](https://github.com/ConsciousML/eks-forge-app-of-apps/tree/main/charts/monitoring/prometheus-rules). `TargetDown` and `KubeHpaMaxedOut` are default rules of [`kube-prometheus-stack`](/docs/reference/helm_charts/monitoring/kube-prometheus-stack/). All have the `k8s` component, so they post to the `#<environment>-k8s-warning` channel (see [How Alerting Works](/docs/monitoring/alerting/how-alerting-works/)).
