# Product

This repository publishes the Helm charts that run Sawmills in a customer's Kubernetes cluster. Terms follow [`GLOSSARY.md`](../GLOSSARY.md).

## What We Publish

Each chart is an OCI artifact at `oci://public.ecr.aws/s7a5m1b4/<published name>`.

| Directory under `helm-charts/` | Published name | Use it for |
| --- | --- | --- |
| `sawmills-collector` | `sawmills-collector-chart` | Workers, and optionally Load Balancers, HAProxy, and autoscaling |
| `sawmills-remote-operator` | `sawmills-remote-operator-chart` | Managed Releases: the operator installs and upgrades Collectors |
| `sawmills-remote-operator-manual` | `sawmills-remote-operator-manual-chart` | Manual Deployments: hot reload and Live Tail, without Helm operations |
| `sawmills-remote-operator*-compat` | the directory name plus `-chart` | Upgrading one old operator release in place |

A Compatibility Chart has a fixed source version: `-0163-` for 0.163.0, `-compat` for 2.0.5, `-2018-` for 2.0.18, and `-2023-` for 2.0.23.

## Who Consumes the Charts

* **The Remote Operator** upgrades Managed Releases. It passes `managedChartsValues` to the Collector Chart, and `managedChartsOverrides` can change the chart source or version.
* **Cluster users** run Helm directly, often with `--reuse-values`.
* **Argo CD and other offline renderers** run the templates without cluster access, so `lookup` returns nothing. They must supply `haproxy.stats.existingSecret` or a stable `haproxy.stats.auth`; otherwise each render generates a new credential.

A template change must work for all three.

## What We Guarantee

* **Old values still render.** A release upgraded with `--reuse-values` lacks every key added since its install. `tests/legacy_reuse_values_compatibility_test.yaml` holds the regression cases.
* **The Stable Headless Service keeps its name.** With the Load Balancer tier on, `<fullname>-headless` selects Load Balancers. Other workloads depend on that DNS name.
* **Resource names stay put.** The base name is `resourceBaseName`, or the Helm release name when that is empty.
* **An upgrade keeps autoscaled capacity.** With HPA or KEDA on, a live upgrade keeps the current replica count, and an offline render omits it.
* **Compatibility Charts match their archive.** Tests compare each render with the `.tgz` in the chart's `tests/`. Only the declared recovery changes may differ.

A change that breaks one of these needs a migration path and the `version:major` label.

## What We Do Not Guarantee

* **Rollback restores replica counts from the old revision.** Treat a rollback as a capacity change until the autoscaler settles.
* **Chart Version is not Image Version.** The Collector image comes from `image.tag` or `image.digest`, so a new chart can run an old image under reused values.
* **A green render is not a proven upgrade.** Tests here never contact a cluster.
