---
sidebar_position: 1
title: How the Infrastructure Tests Work
diataxis-tag: explanation
description: How Terratest deploys, tests, and destroys the staging stack, and checks prod after each apply. Covers why the apply waits for ArgoCD, what a passing check proves, the Tailscale reconnect, why a failed prod test doesn't roll back, and when staging isn't destroyed.
---

# How the Infrastructure Tests Work

The infrastructure tests deploy the whole `staging` stack, test it end to end, then destroy it. CD runs the same checks on `prod` after each apply. This page explains how they work.
For the steps to add a check, see [Add an Infrastructure Test](/docs/ci-cd/testing/add-an-infrastructure-test/).

## One Test for the Whole Stack
The tests are written with [Terratest](https://terratest.gruntwork.io/), a [Go](https://go.dev/) library for testing infrastructure code. A Terratest test is a regular Go test, so `go test` runs it, on your machine as in CI. EKS Forge uses it to run Terragrunt on the `staging` stack. The checks themselves are plain Go: HTTP requests to the tools, and `kubectl` commands against the cluster. The tests are in the [`tests/`](https://github.com/ConsciousML/eks-forge-live/tree/main/tests) directory of the live repository.

There is no test per module or per unit. The [catalog CI](/docs/ci-cd/#three-pipelines) already validates and plans them, and a unit on its own proves little: an IAM role, a DNS record, or a Helm release only shows it works once the units around it use it. So the tests are functional: a single test deploys the stack and checks what comes out of all of them together.

The trade-off is time. A run builds a full cluster, and that's why CI only runs the tests on a pull request with the [`run-terratest` label](/docs/ci-cd/#why-terratest-needs-a-label).

## What the Tests Check
In CI, the `terratest` job runs `TestStack`, which:
1. Applies the `staging` stack, which returns once ArgoCD has deployed every application (see [Why the Apply Waits for ArgoCD](#why-the-apply-waits-for-argocd)).
2. Runs the endpoint checks.
3. Destroys the stack, even when a step failed.

```mermaid
---
title: One run of TestStack
---
sequenceDiagram
    autonumber
    participant test as TestStack
    participant ts as Tailscale client
    participant tg as Terragrunt
    participant argo as ArgoCD
    participant tools as Tools
    test->>ts: Disconnects
    test->>tg: Applies the staging stack
    tg->>argo: Waits for every Application to be Synced and Healthy
    test->>ts: Reconnects, flushes the DNS cache
    test->>tools: Runs the endpoint checks
    test->>ts: Disconnects
    test->>tg: Destroys the staging stack
```

In CD, the `Run Terratest on prod` step runs `TestProdStack` once the `prod` apply is done. It runs step 2 only, against `prod`: it never applies or destroys anything.

The existing checks are the entries of `endpointChecks`, in [`tests/endpoint_checks_test.go`](https://github.com/ConsciousML/eks-forge-live/blob/main/tests/endpoint_checks_test.go).

For what the tests can't catch, see [Limitations](/docs/ci-cd/limitations-and-improvements/#limitations).

## Why the Apply Waits for ArgoCD
Terragrunt installs ArgoCD and creates its `app-of-apps-core` Application, but most of the tools the tests check are deployed afterwards by ArgoCD, from the [app of apps repository](https://github.com/ConsciousML/eks-forge-app-of-apps). If the apply returned there, the checks would run against a cluster still deploying.

So the apply itself waits. It returns only once `app-of-apps-core` and every Application it creates are `Synced` and `Healthy` (see [Waiting for the Root Apps](/docs/applications/how-the-app-of-apps-works/#waiting-for-the-root-apps)). The tests then need no wait of their own, and a new application is covered without any change to them.

An application that doesn't deploy fails the apply, not a check. The trade-off is time: the apply waits up to 30 minutes for it before failing.

## What a Passing Check Proves
An endpoint check requests the tool's hostname from outside the cluster, the way you would from a browser. For the tool to answer, its DNS record, its certificate, its load balancer, its route, its network policies, and its pods all have to work. One `200` covers the whole chain, with no check written for any of its parts.

The tests hardcode no hostname and no password. They read each hostname from the output of the tool's `domain_name_<tool>` unit, and each admin password from the [Secrets Manager](https://aws.amazon.com/secrets-manager/) secret its unit created. The checks then follow whatever domain your fork is configured with, and that's why a tool needs a domain name unit before it can be checked (see [Add a Domain Name Unit](/docs/iac/add-a-domain-name-unit/)).

The trade-off is depth. A check proves a tool answers, and for ArgoCD and Grafana that it accepts its password, not that it does its job: Prometheus can answer `Healthy` while scraping nothing.

## Why Tailscale Disconnects and Reconnects
Every tool but podinfo has a private hostname, which only resolves through Tailscale (see [Connector and Split DNS](/docs/networking/tailscale/#4-connector-and-split-dns)). Those DNS records are created during the run, so the test reconnects Tailscale and flushes the machine's DNS cache before the endpoint checks. It stays disconnected during the apply and the destroy, while the cluster's Tailscale connector isn't there.

The `prod` test applies and destroys nothing, so it only reconnects and flushes the DNS cache before its checks.

The test runs the `tailscale` commands itself. That's why a full run on your machine asks you to leave Tailscale alone until it ends.

## Existing Tests
There are three tests, and each runs in one place:

| Test | Runs | Environment | Applies and destroys |
|---|---|---|---|
| `TestStack` | In CI | `staging` | Yes |
| `TestProdStack` | In CD | `prod` | No |
| `TestStackExists` | On your machine | `staging` by default | No |

All three run the same checks, through the same `assertStack` function. A check added to `assertStack` then runs in CI, in CD, and against a cluster you deployed yourself, with no second copy to keep in sync. It also means every check has to pass on `prod`, not only on `staging`.

`TestStackExists` exists for writing checks. A new check rarely passes on the first attempt, and against a deployed `staging` each attempt takes minutes, not the hour of a full run. It has no use in CI, where no cluster is left between runs, so it skips itself there. It checks `staging` unless the `TERRATEST_TARGET_ENVIRONMENT` environment variable names another environment, such as `prod`.

## Optional Feature Checks
The checks of an [optional feature](/docs/optional-features/) run only when its `FEATURE_<NAME>_ENABLED` toggle is `true` in the test's environment. Otherwise, they log that the feature is disabled and pass. CI and CD export the toggles that the [Feature Toggles Bootstrap](/docs/optional-features/feature-toggles-bootstrap/) stored, so the tests check the same features that the apply deployed.

The `gpu` feature's check creates a Job from the suspended `gpu-smoke-test` CronJob, and fails unless the Job completes (see [Why the Smoke Test Is a Suspended CronJob](/docs/optional-features/gpu-support/how-gpu-support-works/#why-the-smoke-test-is-a-suspended-cronjob)). The run waits for Karpenter to launch a GPU node, so it makes the tests take longer.

A fork that never turns a feature on doesn't fail on checks for something it didn't deploy. The trade-off is that a skipped check proves nothing: if CI's toggles drift from your `.env` file, a feature you run in `prod` goes untested (see [CI Deploys What You Enabled](/docs/optional-features/how-optional-features-work/#ci-deploys-what-you-enabled)).

## Why a Failed Prod Test Doesn't Roll Back
The change was already gated by CI: its pull request passed the tests on `staging` before it merged. So the `prod` test isn't a second gate. It's an alert: a failing check fails the CD run to tell you something went wrong on `prod`.

When `TestProdStack` starts, the apply is already done, and nothing reverts it: `prod` keeps the change. A rollback is possible, but EKS Forge doesn't implement one by default. That leaves you free to either roll back, or fix the error by going through the release process again (see [Release a Change to Production](/docs/deployment/release-a-change-to-production/)).

## When Staging Isn't Destroyed
The destroy runs when the test ends, whether it passed or failed. A failed run therefore leaves no cluster to inspect: its log is all that's left, and reproducing the failure means deploying `staging` again (see [Reproduce the Failure on Staging](/docs/ci-cd/per-repository/troubleshoot-live-ci/#reproduce-the-failure-on-staging)).

Two cases skip the destroy: a run that reaches its timeout, and a run that's cancelled or interrupted. In both, the test process is stopped before it gets to the destroy. The `staging` cluster then keeps running and being billed, and the next run fails on it, until you destroy it by hand (see [Destroy a Leftover Staging](/docs/ci-cd/per-repository/troubleshoot-live-ci/#destroy-a-leftover-staging)).

