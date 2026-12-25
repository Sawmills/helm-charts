# Security

What the charts protect, the access they request, and the rules for changing either. To limit outbound traffic, see [`network-policy.md`](network-policy.md).

## Threat Model

The charts run inside a customer's cluster, next to workloads we do not own.

| Risk | Control in the charts |
| --- | --- |
| A compromised pod uses the Kubernetes API | Collector Pods mount no ServiceAccount token by default |
| A compromised container escalates | Collector and operator containers run as non-root, drop all capabilities, and use a read-only root filesystem |
| Credentials leak through values or manifests | Secret references for the API key, HAProxy stats login, and TLS key |
| An image or chart is replaced | Optional `image.digest` pins; build provenance for the published Collector Chart |
| A pod sends data to an unexpected destination | Optional egress NetworkPolicy, off by default |

Two exceptions: HAProxy and the KEDA scaler only run as non-root with the `RuntimeDefault` seccomp profile, and the Compatibility Charts keep a writable root filesystem.

## Cluster Permissions

| Identity | Access |
| --- | --- |
| Collector | none by default; `loadBalancer.membershipDiscovery.enabled` adds list and watch on EndpointSlices |
| Worker CPU observer (optional) | `get` on one named HPA and one named ScaledObject, through its own ServiceAccount |
| Standard operator | a namespaced Role that can write workloads, Secrets, Roles, and RoleBindings |
| Manual operator | a namespaced Role: write ConfigMaps, `get` Services, read Pods |

A compromised standard operator can control its namespace, so prefer the manual chart where Managed Releases are not needed. The only cluster-wide grant is `rbac.storageClassDiscovery.enabled`: off by default, read-only, and limited to StorageClasses.

When you add a permission, put it behind a value that defaults to off, scope it to the namespace, and assert the exact rule in a test. Compatibility Charts keep their old Role unchanged.

## Secrets and TLS

* **Reference existing Secrets.** Use `apiKeyExistingSecret`, `haproxy.stats.existingSecret`, and `haproxy.tls.secretName`. Inline alternatives (`apiKey`, `haproxy.tls.privateKey`) are stored in the Helm release.
* **Two values reach readable manifests.** `haproxy.stats.auth` is written to a ConfigMap, and `otelConfig.encryptionKey` to container arguments.
* **HAProxy TLS** is set per port in `haproxy.mapping`. The Secret is mounted read-only, and the render fails if TLS is on without a certificate source.

## Telemetry Trust Invariants

A Load Balancer pod runs two collectors that talk over local TLS. `loadBalancer.telemetryTrust.caBundlePem` gives both the same CA bundle.

* The bundle holds public certificates only. The chart rejects private keys, malformed PEM blocks, and bundles over 32 KiB. It does not check expiry or signatures.
* Keep the CAs of both image versions until rollback to the older image is no longer possible.
* Each bundle has its own immutable, retained ConfigMap. Delete one only when no Pod or ReplicaSet uses it.
* A new image digest needs a new run of `scripts/test-telemetry-trust-pairs.py`.

## Safe Tests and Examples

* Use obvious placeholders: `render-test-existing` for a Secret name, `SYNTHETIC` for a key, `fixture.invalid` for a host.
* Commit no real secrets, private keys, 12-digit AWS account IDs, customer names, or organization IDs. CI reads its AWS settings from repository variables.
* Commit only public CA certificates as fixtures, and bind each to its SHA-256 in `images.json`.
* Tests render charts or run local containers. They never use a live cluster or customer data.
* Pin third-party GitHub Actions to a full commit SHA.
