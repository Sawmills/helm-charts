---
name: verify
description: Verify a helm-charts change. Use before calling a change done, committing it, or opening a PR.
---

# Verify a Chart Change

1. Run `./scripts/verify`. It must exit 0. A `SKIP` line means helm is missing and nothing was linted: install Helm 3 and rerun, or report lint as not run.
2. For each chart directory you changed, run its own tests:
   * If it has `tests/run-tests.sh`, run that from the chart directory. It installs the `helm-unittest` plugin when absent.
   * If it has `tests/test_*.py`, run each with `python3` (needs PyYAML). These compare the render with the archived chart.
3. For a template or values change in `sawmills-collector`, render every mode the change can reach, and read the changed manifests:

   ```bash
   helm template t helm-charts/sawmills-collector --set haproxy.enabled=true
   helm template t helm-charts/sawmills-collector --set keda.enabled=true
   helm template t helm-charts/sawmills-collector --set mode=daemonSet
   helm template t helm-charts/sawmills-collector --set loadBalancer.enabled=true
   ```

4. For a change to telemetry TLS or CA trust, run `python3 scripts/test-telemetry-trust-pairs.py --output <new-dir>`. It needs a native arm64 host with Docker; elsewhere, rely on the arm64 CI job and say so.

Verification is complete when every step that applies has passed. Report each command with its result, and name any step that you skipped.
