# Design

How the charts turn values into resources, and how a change is verified. Product guarantees are in [`PRODUCT.md`](PRODUCT.md).

## Collector Chart Structure

Paths are under `helm-charts/sawmills-collector/templates/`.

| Concern | Files | Rendered when |
| --- | --- | --- |
| Workers | `deployment.yaml` | always; `mode` selects a Deployment or a DaemonSet |
| Load Balancer tier | `load-balancer.yaml` | `loadBalancer.enabled`; a StatefulSet when `loadBalancer.storage.enabled` |
| HAProxy | `_haproxy.tpl`, and `haproxyContainer` in `_helpers.tpl` | `haproxy.enabled` |
| HPA | `hpa.yaml`, `load-balancer-hpa.yaml` | `autoscaling.enabled` for that tier, unless KEDA is on |
| KEDA | `keda-hpa.yaml`, `load-balancer-keda-hpa.yaml` | `keda.enabled` for that tier |
| KEDA scaler | `keda-scaler-*.yaml` | `kedaScaler.enabled`; one replica, because it holds fleet metrics in memory |
| Shared logic | `_helpers.tpl` | names, labels, images, Secret references, validation |

Two behaviors are easy to miss:

* **The headless name moves.** `<fullname>-headless` selects Workers in a single-tier release. With the Load Balancer tier on, it selects Load Balancers, and Workers use `<fullname>-backend-headless`.
* **Hash-named ConfigMaps belong to a revision.** Backend drain config is named by image, and telemetry trust by CA bundle, so old Pods keep the config they started with.

The operator charts are flat: one Deployment, its RBAC, and an optional Secret. The standard and manual charts add an optional NetworkPolicy.

## Values Layering

1. `values.yaml` supplies defaults, and `values.schema.json` checks types where a chart has one.
2. Release values override them. Under `--reuse-values`, the old release's values replace the new defaults, so templates need their own `default`.
3. For a Managed Release, the operator supplies release values from `managedChartsValues` (`managedCharts` is the deprecated alias).
4. Helpers resolve aliases. For example, `apiSecret` wins over `prometheusremotewrite.api_key_secret`.
5. Load Balancer keys combine with top-level keys in two ways: `loadBalancer.telemetryConfig` is merged over `telemetryConfig`, while `loadBalancer.additionalVolumes` replaces `additionalVolumes`.

Collector Configuration is inline (`otelCollectorConfig`) or remote (`otelConfig.s3path`). Combinations that cannot work stop the render with `fail`, so add a guard there instead of documenting a trap.

## Verification Flow

| Check | Where it runs | What it proves |
| --- | --- | --- |
| `scripts/verify --ci-contract` | local, and CI in `verify-contract.yml` | agent docs are intact |
| `helm lint` | local through `scripts/verify`, and CI in `helm-test.yml` | chart structure is valid |
| `tests/run-tests.sh` | local and CI | `helm unittest` suites pass for that chart |
| Mode renders in `helm-test.yml` | CI | HAProxy, KEDA, DaemonSet, and Load Balancer modes render |
| `tests/test_compatibility*.py` | local and CI | Compatibility Charts match their archives |
| `scripts/test-telemetry-trust-pairs.py` | native arm64 with Docker, and CI | both Load Balancer collectors trust each other across versions |

The telemetry trust test renders the chart, then runs pinned images with the rendered mounts on an internal Docker network. It covers four pairs of main collector and Telemetry Sidecar: new with old, old with new, and each version with itself. A pair passes when fresh main-collector metrics reach the test receiver with no `x509:` errors.
