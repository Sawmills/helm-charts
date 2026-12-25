# Repository Guidelines for AI Agents

Helm charts that run the Sawmills Collector and Remote Operator. Use the domain terms in `GLOSSARY.md`; for cross-service architecture, read the `sawmills-platform` skill.

Before changing what a chart promises, how it renders, or what it can access, read `docs/PRODUCT.md`, `docs/DESIGN.md`, or `docs/SECURITY.md` respectively.

## Verification

Before calling a change done or opening a PR, follow `.agents/skills/verify/SKILL.md`. The commands it draws on:

```bash
./scripts/verify                  # contract checks + helm lint of both main charts
helm unittest helm-charts/sawmills-collector -f 'tests/deployment_affinity_test.yaml'   # one suite
(cd helm-charts/sawmills-collector && ./tests/run-tests.sh)                             # all suites
python3 scripts/test-telemetry-trust-pairs.py --output <new-dir>                        # telemetry CA trust
```

## Charts

* `helm-charts/sawmills-collector`: Workers, the optional Load Balancer tier, HAProxy, and KEDA scaling.
* `helm-charts/sawmills-remote-operator`: the standard operator. `-manual` is its variant for Manual Deployments.
* `helm-charts/sawmills-remote-operator*-compat`: each upgrades one old release. Keep its resource names, selectors, and values behavior equal to the archived chart in its `tests/`.

## Invariants

* **Merging publishes.** A merged PR that touches a chart directory bumps, tags, and publishes that chart. The bump comes from the `version:major|minor|patch` PR label (none means patch); leave `version:` in `Chart.yaml` to the workflow.
* **Old values must still render.** Upgrades use `--reuse-values`, so a new key is absent from existing releases. Guard new keys with `default` and add a case to `tests/legacy_reuse_values_compatibility_test.yaml`.
* **Boolean helpers return strings.** `"false"` is truthy in a template, so compare: `eq (include "sawmills-collector.haproxyTlsEnabled" .) "true"`.
* **HAProxy binds.** TLS uses `crt-store` (HAProxy 3.0+). gRPC over TLS binds with `alpn h2`; cleartext HTTP/2 binds with `proto h2`.

## Stable Service Contracts

* Treat `{{ fullname }}-headless` in `sawmills-collector` LoadBalancer mode as an external compatibility contract, not an internal implementation detail.
* Do not rename, remove, or retarget that Service without an explicit migration plan and a clearly marked breaking-change review.
* If a PR touches headless Service naming or sibling-fallback DNS, add or update regression tests that lock the stable service name in place.
