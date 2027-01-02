# Sawmills Collector Helm Chart

A comprehensive Helm chart for deploying the Sawmills OpenTelemetry Collector with advanced observability features, autoscaling, and load balancing capabilities.

## Shared telemetry trust for load balancers

If the collector images trust different certificate authorities (CAs), set `loadBalancer.telemetryTrust.caBundlePem` to their public CA bundle.
Both containers trust this bundle through a read-only mount of `/etc/otel/certs/ca-cert.pem`.
Their server certificates and private keys stay inside their images.
The empty default preserves the existing image trust files.

Include the CA certificates needed by both image versions during upgrade and rollback.
Use only public CA certificates. Never put a private key in this value.
Before deployment, make sure that each certificate has the expected fingerprint and a valid expiry date.
The chart rejects malformed PEM blocks, private-key input, and bundles larger than 32 KiB.
It does not perform cryptographic validation of certificate contents.

You can supply the file with `--set-file loadBalancer.telemetryTrust.caBundlePem=/path/to/public-ca-bundle.pem`.
A bundle checksum changes the LB Pod template because existing single-file mounts do not refresh.
Each bundle has an immutable, retained ConfigMap so older Pods keep their own trust file during a rollout.
Remove an unused trust ConfigMap only after no Pod or retained ReplicaSet references it.
Apply the change through your guarded rollout process. Worker Pods do not receive the bundle.
Keep both CAs until rollback can no longer use either server identity.
Each new image digest needs the mixed-version trust tests again.

The regression uses exact arm64 v1.1223.0 and v1.1260.0 images, with public CA fixtures from those images.
Run `python3 scripts/test-telemetry-trust-pairs.py --output /tmp/telemetry-trust-proof` on a native arm64 Docker host.
It checks both mixed-version directions and both same-version controls through the rendered chart mounts.

## Overview

The Sawmills Collector is a production-ready OpenTelemetry Collector distribution that collects, processes, and exports telemetry data (metrics, logs, and traces) to the Sawmills platform. This chart provides a complete deployment solution with enterprise-grade features.

> **Note**: In typical deployments, the Sawmills Collector is managed by the [Sawmills Remote Operator](../sawmills-remote-operator/README.md), which maintains a bidirectional gRPC session with the Sawmills controller and handles collector lifecycle management. This chart can also be deployed standalone for advanced use cases or custom configurations.

## Features

- **Multiple Deployment Modes**: Supports both Deployment and DaemonSet modes
- **Autoscaling**: Built-in support for Kubernetes HPA and KEDA-based autoscaling
- **Load Balancing**: Optional HAProxy integration for advanced load balancing
- **High Availability**: Optional pod anti-affinity (disabled by default) and topology spread constraints
- **Telemetry Collection**: Dedicated telemetry collector for internal metrics
- **Proxy Support**: HTTP/HTTPS proxy configuration for outbound traffic
- **Flexible Configuration**: S3-based or direct YAML configuration
- **Service Mesh Ready**: Compatible with service mesh architectures
- **Monitoring**: Prometheus metrics and ServiceMonitor support

## Prerequisites

- Kubernetes cluster (v1.19+)
- Helm 3.x
- Access to Sawmills container registry (`public.ecr.aws/s7a5m1b4`)
- (Optional) KEDA installed if using KEDA autoscaling
- (Optional) Prometheus Operator if using ServiceMonitor

## Installation

### Basic Installation

```bash
helm install my-collector ./helm-charts/sawmills-collector \
  --namespace sawmills-system \
  --create-namespace \
  --set prometheusremotewrite.endpoint="https://ingress.sawmills.ai" \
  --set-string appVersion="latest"
```

### With API Key Secret

```bash
helm install my-collector ./helm-charts/sawmills-collector \
  --namespace sawmills-system \
  --create-namespace \
  --set prometheusremotewrite.endpoint="https://ingress.sawmills.ai" \
  --set apiSecret.name="sawmills-secret" \
  --set apiSecret.key="api-key"
```

## Configuration

### Deployment Mode

The chart supports two deployment modes:

#### Deployment Mode (Default)

Standard Kubernetes Deployment with configurable replicas:

```yaml
mode: deployment
replicaCount: 3
```

#### DaemonSet Mode

Runs a collector pod on every node (or nodes matching nodeSelector):

```yaml
mode: daemonSet
# replicaCount is ignored in DaemonSet mode
```

### Basic Configuration

```yaml
# Collector identification
collectorName: sawmills-collector
collectorId: sawmills-collector-id

# Optional stable Kubernetes resource base name.
# Useful when this chart is embedded under an umbrella or monochart release.
# Must be a DNS label no longer than 32 characters.
resourceBaseName: ""

# Prometheus Remote Write endpoint
prometheusremotewrite:
  endpoint: https://ingress.sawmills.ai
  external_labels:
    pod_name: ${env:MY_POD_NAME}
    collector_name: ${env:COLLECTOR_NAME}
    collector_id: ${env:COLLECTOR_ID}

# Collector Gateway endpoint
collector_gateway:
  endpoint: https://ingress.sawmills.ai

# Runtime values used by generated remote collector configs
collectorConfig:
  folderName: SAWMILLS_ORG
  s3Bucket: sawmills-plat-ue1-prod-quotas
```

Set `resourceBaseName` when the Helm release name is owned by a parent chart but the collector needs stable resource names. For example, `resourceBaseName: coinbase-logs` renders the regular collector as `coinbase-logs`, the load balancer as `coinbase-logs-lb`, the backend service as `coinbase-logs-backend`, and the load-balancer headless service as `coinbase-logs-headless`. The value is capped at 32 characters so the longest generated name, `<base>-load-balancer-telemetry-config`, stays within Kubernetes DNS label limits.

Changing `resourceBaseName` on an existing release changes rendered resource names. Use it for fresh installs, or plan a rename migration when adopting it on an already-installed release.

When setting `affinity` or `loadBalancer.affinity` with `resourceBaseName` set, use the selector label values rendered by the chart: `<resourceBaseName>` for the collector and `<resourceBaseName>-lb` for the load balancer. The chart's built-in selector values (`sawmills-collector-chart` / `sawmills-collector-chart-lb`) are rewritten automatically; arbitrary custom selector values are not.

### DNS Load Balancer Membership

Set `loadBalancer.dnsMembership.enabled: true` to publish LB peer addresses
through a separate `<fullname>-lb-peers` headless Service. Long names are shortened
to keep the Service name within 63 characters. `resourceBaseName` still controls
the resource prefix. This option is off by default and requires a load balancer.

The membership Service sets `publishNotReadyAddresses: true`, so readiness changes
do not remove draining peers from discovery. The existing `<fullname>-headless`
traffic Service keeps its name, selector, ports and readiness behavior. DNS
membership does not enable EndpointSlice permissions.

Configure the collector's `central_queue.load_balancer_dns` separately, using this
Service's DNS name and the existing `MY_POD_IP` Downward API value as `self_ip`.
The collector image must support DNS membership. DNS caches can delay convergence;
a successful lookup does not prove an authoritative fresh view.

### Telemetry Sidecar Pprof

The main collector uses pprof port `1777`. When telemetry sidecar profiling is
needed, enable a separate pod-local pprof endpoint on port `1778`:

```yaml
telemetry:
  pprof:
    enabled: true
    port: 1778
    configSource: chart
```

Use `configSource: chart` for inline telemetry configs. Use
`configSource: external` only when both the main and LB telemetry configs are
loaded from S3 and already contain the pprof extension.

### Pin Images By Digest

Set `image.digest` to render the collector image as `repository@digest` instead of `repository:tag`:

```yaml
image:
  repository: public.ecr.aws/s7a5m1b4/sawmills-collector
  digest: sha256:...
```

Set `haproxy.image.digest` the same way for the optional HAProxy sidecar:

```yaml
haproxy:
  image:
    repository: public.ecr.aws/docker/library/haproxy
    digest: sha256:...
```

### Proxy Configuration

Customers that require all internet-bound traffic to pass through an HTTP/HTTPS proxy can set the `proxy` block. The chart wires these values into the `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` environment variables consumed by the collector so TLS sessions still terminate at Sawmills services.

```yaml
proxy:
  http: http://user:pass@corp-proxy.example.com:32281
  https: http://user:pass@corp-proxy.example.com:32281
  noProxy:
    - 10.0.0.0/8
```

If either `proxy.http` or `proxy.https` is set, the chart will automatically populate NO_PROXY with the following predefined values:

- `localhost`, `127.0.0.1`, `::1`, `kubernetes`, `kubernetes.default.svc`, `.svc`, `.svc.cluster.local`, `.cluster.local`
- `$(KUBERNETES_SERVICE_HOST)` and `$(MY_POD_IP)`

Use `noProxy` to extend that list with any additional domains or CIDRs that must bypass your proxy.

You can also set them via the CLI:

```bash
helm upgrade --install my-collector ./helm-charts/sawmills-collector \
  --set proxy.https="http://$USER:$HOSTNAME@bar.proxy.square:32281" \
  --set proxy.http="http://$USER:$HOSTNAME@bar.proxy.square:32281" \
  --set proxy.noProxy[0]="kubernetes.default.svc" \
  --set proxy.noProxy[1]="10.0.0.0/8"
```

When the values are empty (default), the collector connects directly without a proxy. Internal cluster calls (for example, Kubernetes API access) continue to bypass the proxy regardless of these settings.

### Resource Configuration

```yaml
resources:
  requests:
    memory: 512Mi
    cpu: 250m
  limits:
    memory: 2.5Gi
    cpu: 3000m
  disableLimits: false # Set to true to disable resource limits
```

### Autoscaling

#### Standard HPA

```yaml
autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 50
  # Optional absolute per-pod CPU target, e.g. 400m. When set, the HPA uses
  # Resource/AverageValue instead of CPU utilization.
  targetCPUAverageValue: ""
  targetCPUUtilizationPercentage: 80
  targetMemoryUtilizationPercentage: 80
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 120
      policies:
        - type: Percent
          value: 50
          periodSeconds: 120
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Percent
          value: 25
          periodSeconds: 120
```

#### KEDA Autoscaling

```yaml
keda:
  enabled: true
  minReplicas: 2
  maxReplicas: 100
  pollingInterval: 30
  cooldownPeriod: 0
  fallback:
    enabled: false
    failureThreshold: 3
    replicas: 10 # Must be greater than or equal to minReplicas.
  annotations: {}
  # For non-Helm-owned HPA ownership transfer:
  # annotations:
  #   scaledobject.keda.sh/transfer-hpa-ownership: "true"
  # advanced:
  #   horizontalPodAutoscalerConfig:
  #     name: <existing-hpa-name>
  #
  # For Helm-managed HPAs from this chart, use a two-step migration:
  # 1. Upgrade with autoscaling.enabled=false and keda.enabled=false to prune the standard HPA.
  # 2. Upgrade with keda.enabled=true after the standard HPA has been removed.
  scaling:
    cpu:
      enabled: true
      targetUtilization: 80
    memory:
      enabled: true
      targetUtilization: 80
    prometheus:
      enabled: false
      metricType: Value
      metadata:
        serverAddress: http://prometheus:9090
        query: sum(rate(http_requests_total[2m]))
        threshold: "100.50"
    external:
      enabled: false
      metricType: Value
      loadBalancerMetricType: AverageValue
      # Defaults to external for backward compatibility. Use metrics-api for
      # central compressed queue autoscaling. Valid values: external, metrics-api.
      loadBalancerTriggerType: external
      metadata:
        scalerAddress: '{{ include "sawmills-collector.kedaScalerSvcFQDN" . }}:{{ .Values.kedaScaler.service.kedaExternalScalerPort }}'
        query: >-
          quantile(0.9, (histogram_quantile(0.99, sum(rate(http_server_request_duration_bucket[10m])) by (le, method, instance)))) * 1000 > 6000
          or quantile(0.9, (histogram_quantile(0.99, sum(rate(http_server_request_duration_bucket[10m])) by (le, method, instance)))) * 1000 < 3500
          or vector(5000)
        targetValue: "5000"
      loadBalancerMetadata:
        scalerAddress: '{{ include "sawmills-collector.kedaScalerSvcFQDN" . }}:{{ .Values.kedaScaler.service.kedaExternalScalerPort }}'
        # targetValue is queued LB batches per desired collector pod.
        query: sum(otelcol_exporter_queue_size{exporter=~"(loadbalancing|load_balancing)(/.*)?"})
        targetValue: "300"
```

When collector autoscaling is enabled, live Helm upgrades preserve the current
Deployment replica count so Helm does not reset an actively scaled collector
while KEDA or the standard HPA reconciles. Client-side renders, where the live
Deployment is unavailable, leave `Deployment.spec.replicas` unset so GitOps
workflows do not fight the autoscaler.

Helm stores the preserved count in each release revision. A rollback can
therefore briefly restore that revision's historical count; rollback to a
pre-2.17.2 revision that omitted the field can briefly default the Deployment to
one replica. Treat rollback as a capacity-sensitive rollout: observe collector
readiness and queue age until the autoscaler has converged.

For central queue autoscaling, use KEDA's `metrics-api` scaler so KEDA can create the HPA from static trigger metadata and read queue values over the scaler pod's monitoring HTTP endpoint:

```yaml
keda:
  enabled: true
  minReplicas: 3
  maxReplicas: 20
  fallback:
    enabled: true
    failureThreshold: 3
    replicas: 10
  scaling:
    cpu:
      enabled: false
    memory:
      enabled: false
    external:
      enabled: true
      loadBalancerMetricType: AverageValue
      loadBalancerTriggerType: metrics-api
      loadBalancerMetadata:
        # targetValue is compressed central queue bytes per desired collector pod.
        query: sum(otelcol_loadbalancer_central_queue_compressed_bytes)
        targetValue: "10485760"
kedaScaler:
  enabled: true
```

For load balancer pod autoscaling, prefer `loadBalancer.keda.scaling.external` with the bundled Sawmills KEDA scaler. This mode does not require a separate Prometheus or VictoriaMetrics deployment:

```yaml
loadBalancer:
  enabled: true
  keda:
    enabled: true
    minReplicas: 3
    maxReplicas: 25
    pollingInterval: 15
    cooldownPeriod: 31
    scaling:
      cpu:
        enabled: false
      memory:
        enabled: false
      prometheus:
        enabled: false
      external:
        enabled: true
        metricType: AverageValue
        loadBalancerTriggerType: metrics-api
        useCachedMetrics: true # metrics-api only; requires KEDA >= 2.11.
        metadata:
          scalerAddress: '{{ include "sawmills-collector.kedaScalerSvcFQDN" . }}:{{ .Values.kedaScaler.service.kedaExternalScalerPort }}'
          query: sum(otelcol_loadbalancer_central_queue_compressed_bytes)
          targetValue: "10485760"
kedaScaler:
  enabled: true
```

Use `sum(otelcol_loadbalancer_central_queue_compressed_bytes)` with target `10485760` for byte-sized central queue scaling. The legacy item-sized fallback is `sum(otelcol_exporter_queue_size{exporter=~"(loadbalancing|load_balancing)(/.*)?"})` with target `300`; it matches both the legacy `loadbalancing` and the canonical `load_balancing` exporter type. Releases that set their own query, or upgrade with `--reuse-values`, keep their stored query and must update it themselves. Custom metrics must be forwarded through collector telemetry and allowed by `kedaScaler.telemetryConfig`.

### HAProxy Load Balancing

Enable HAProxy for advanced load balancing:

```yaml
haproxy:
  enabled: true
  image:
    repository: public.ecr.aws/docker/library/haproxy
    tag: "3.2.31"
    digest: ""
  securityContext:
    runAsNonRoot: true
    runAsUser: 99
    runAsGroup: 99
  max_connections: 60000
  error_limit: 3
  probes:
    liveness:
      type: http # http|tcp
      port: 13135
      path: /healthcheck
    readiness:
      type: http # http|tcp
      port: 13135
      path: /ready
  resources:
    requests:
      memory: 128Mi
      cpu: 50m
    limits:
      memory: 256Mi
      cpu: 100m
  prometheus:
    enabled: true
    port: 8405
  stats:
    enabled: true
    port: 8406
    uri: "/"
    refresh: "10s"
    auth: "" # Generate a per-release credential in a chart Secret.
    existingSecret: "" # Optional existing Secret with key auth (username:password).
  healthcheck:
    enabled: true
    port: 13135
    forwarding_health:
      enabled: false
      port: 13136
      path: /forwarding-health
      interval: 3000
      rise: 2
      fall: 2
```

With stats enabled and both `haproxy.stats.auth` and `haproxy.stats.existingSecret` empty, the chart creates an Opaque Secret named `<resource-base-name>-haproxy-stats` in the release namespace. The credential uses username `stats` and a random 32-character password. HAProxy reads `data.auth` through a Secret-backed environment variable; the ConfigMap contains only the variable reference. Helm reuses the installed Secret on upgrades through `lookup`. Offline rendering cannot read the cluster and generates a new credential for that render.

**GitOps rule:** Argo CD and other offline renderers must supply `haproxy.stats.existingSecret` or an explicit, stable `haproxy.stats.auth` before upgrading. Offline `lookup` cannot preserve an installed credential. With `existingSecret`, create a Secret in the release namespace whose `auth` key contains the full `username:password` credential. The chart references that Secret and does not create, update, or delete it. An explicit `auth` value takes precedence over `existingSecret`. If you rotate the existing Secret, restart HAProxy pods to load the new environment value.

The generated credential stays out of the HAProxy config checksum and the pod template. Repeated offline renders therefore do not restart LB pods merely because generation returns a different credential. This does not make generated credentials durable in GitOps; use one of the stable sources above.

**Migration:** the chart no longer supplies a fixed stats login. Scrapers that used the old default must use the generated credential or set `haproxy.stats.auth` explicitly to keep a fixed `username:password` login. An explicit value takes precedence and stays in the HAProxy ConfigMap. Treat it as sensitive configuration. Disabling stats removes the stats frontend and generated Secret. Switching to explicit auth also removes the generated Secret; switching back generates a new credential.

The HAProxy container defaults to numeric UID/GID `99` with `runAsNonRoot` so clusters enforcing non-root pod security can verify the official HAProxy image user. Override `haproxy.securityContext` when using a custom HAProxy image that requires a different numeric user or additional container hardening fields.

#### Request-Level Sibling Balancing

Long-lived ingress connections can pin uneven request volumes to individual LB pods. Enable active sibling balancing to distribute each HTTP request across pressure-ready LB collectors:

```yaml
loadBalancer:
  enabled: true
  service:
    headless:
      enabled: true
  pressureReadiness:
    enabled: true

haproxy:
  enabled: true
  local_backend_healthcheck:
    enabled: true
  sibling_fallback:
    enabled: true
    load_balance: true
    retries: 1
    slowstart: 30s
    max_servers: 10
  mapping:
    logs:
      from: 10000
      to:
        port: 10518
```

The peer target is the collector port (`mapping.<name>.to.port`), not the HAProxy frontend. The chart rejects active balancing when that port matches any HAProxy mapping frontend, health, readiness, stats, or Prometheus port. The peer health check must use the same port as `haproxy.local_backend_healthcheck`; recovered peers ramp in through `slowstart`. Set `retries: 0` to disable retry/redispatch attempts. Size `max_servers` at or above the maximum LB replica count.

Active sibling balancing applies to HTTP mappings. gRPC mappings retain backup-only sibling fallback, and TCP mappings retain their existing local/fallback behavior. Disabling `load_balance` restores backup-only sibling fallback without changing the stable headless Service name.

When sibling fallback is enabled and `fallback_endpoint` is configured, the external fallback server is isolated in a separate HAProxy backend so `option allbackups` cannot send normal traffic to the vendor. A forwarded request can make one bounded peer retry; a self-hop enters that peer tier and the retry uses a distinct hop value so it cannot recurse. The retry tier checks the same local collector health contract as the direct backend. If a second-hop peer cannot serve the request, its direct backend returns 503 so the retry tier can try another locally healthy peer before selecting the vendor backup. This changes its HAProxy `proxy` metric label to `logs_http_<from>_fallback` (or `logs_http_<from>_direct_fallback` for sibling-forwarded requests). Queries that include a proxy label must include these suffixes, for example `proxy=~"logs_http_10000(_direct)?(_fallback)?"`. HAProxy selects a backend when a request starts, so a request already retrying when its local server is marked down can return 503; new requests use the fallback backend once no server is available. Mappings without sibling fallback keep the existing in-backend vendor server and metric label.

#### Per-Port TLS Termination

Enable TLS termination for specific HAProxy port mappings. When TLS is enabled on any port, the service switches to LoadBalancer type with AWS internal annotations.

> **Note:** TLS termination uses HAProxy's `crt-store` directive, which requires **HAProxy 3.0 or newer**. The chart defaults to HAProxy 3.2, but if you override `haproxy.image` to an earlier version, TLS configuration will fail to parse.

**Prerequisites:**

1. Create a Kubernetes TLS secret:

   ```bash
   kubectl create secret tls collector-tls \
     --cert=tls.crt \
     --key=tls.key \
     -n <namespace>
   ```

2. Configure TLS per port mapping:
   ```yaml
   haproxy:
     enabled: true
     tls:
       secretName: "collector-tls"
       certPath: "/etc/haproxy/certs"
     mapping:
       http_4318:
         from: 10000
         to:
           port: 4318
           protocol: TCP
         tls:
           enabled: true
           port: 443
   ```

This creates:

- HTTP frontend on port 10000 (plain traffic)
- HTTPS frontend on port 443 (TLS terminated, forwards to same backend)
- LoadBalancer service exposing port 443

### Ingress Configuration

#### NGINX Ingress

```yaml
ingress:
  type: nginx
  nginx:
    enabled: true
    className: nginx
    port: 4318
    annotations:
      kubernetes.io/ingress.class: nginx
      nginx.ingress.kubernetes.io/ssl-redirect: "false"
    hosts:
      - host: sawmills-collector.local
        paths:
          - path: /
            pathType: Prefix
```

#### HAProxy Ingress

```yaml
ingress:
  type: haproxy
  haproxy:
    enabled: true
    className: haproxy
    port: 4318
    annotations:
      kubernetes.io/ingress.class: haproxy
      haproxy.ingress.kubernetes.io/ssl-redirect: "false"
    hosts:
      - host: sawmills-collector.local
        paths:
          - path: /
            pathType: Prefix
```

### Node Selection and Affinity

```yaml
# Node selector
nodeSelector:
  kubernetes.io/os: linux

# Tolerations
tolerations:
  - key: "key1"
    operator: "Equal"
    value: "value1"
    effect: "NoSchedule"

# Pod anti-affinity (opt-in; disabled by default) to spread pods across nodes
affinity:
  podAntiAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchExpressions:
              - key: app.kubernetes.io/name
                operator: In
                values:
                  - sawmills-collector-chart
          topologyKey: kubernetes.io/hostname

# Topology spread constraints
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app.kubernetes.io/name: sawmills-collector-chart
```

### OpenTelemetry Collector Configuration

#### S3-Based Configuration (Recommended)

```yaml
otelConfig:
  s3path: "s3://my-bucket/collector-config.yaml"
  encryptionKey: "your-encryption-key"
```

#### Direct YAML Configuration

```yaml
otelCollectorConfig:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: ${env:MY_POD_IP}:4317
        http:
          endpoint: ${env:MY_POD_IP}:4318
  processors:
    memory_limiter:
      check_interval: 1s
      limit_mib: 820
      spike_limit_mib: 100
    batch:
      send_batch_max_size: 1000
      send_batch_size: 100
      timeout: 10s
  exporters:
    prometheusremotewrite:
      endpoint: ${env:PROMETHEUS_REMOTE_WRITE_ENDPOINT}
      headers:
        X-API-KEY: ${env:PROMETHEUS_REMOTE_WRITE_API_KEY}
  service:
    pipelines:
      metrics:
        receivers: [otlp]
        processors: [memory_limiter, batch]
        exporters: [prometheusremotewrite]
```

### Additional Containers (Sidecars)

Add sidecar containers to the collector pod:

```yaml
additionalContainers:
  fluent-bit:
    image: fluent/fluent-bit:2.1
    imagePullPolicy: IfNotPresent
    command: ["/fluent-bit/bin/fluent-bit"]
    args: ["-c", "/fluent-bit/etc/fluent-bit.conf"]
    resources:
      requests:
        memory: "64Mi"
        cpu: "100m"
      limits:
        memory: "128Mi"
        cpu: "200m"
    volumeMounts:
      - name: fluent-bit-config
        mountPath: /fluent-bit/etc/

additionalVolumes:
  - name: fluent-bit-config
    configMap:
      name: fluent-bit-config
```

See [examples/additional-containers.yaml](./examples/additional-containers.yaml) for a complete example.

### Service Configuration

```yaml
service:
  type: ClusterIP
  headless:
    enabled: true # Recommended for StatefulSet-like behavior
  internalTrafficPolicy: "Local" # Route traffic to local endpoints
  annotations:
    service.kubernetes.io/topology-mode: "Auto"
```

#### Stable Headless Service Contract

`{{ fullname }}-headless` is a stable external service name used by workloads outside this chart.

- In LoadBalancer mode, do not rename or remove `{{ fullname }}-headless` without an explicit migration plan.
- Internal chart refactors must preserve that DNS contract even if implementation details change.
- Changes to this service name are breaking changes and must be called out as such in the PR and release notes.
- Upgrade note: clusters that briefly ran chart versions with the intermediate `{{ fullname }}-lb-headless` name should verify `{{ fullname }}-headless` exists again after upgrade and prune any orphaned `{{ fullname }}-lb-headless` Service if it remains.

### ServiceMonitor (Prometheus Operator)

```yaml
serviceMonitor:
  enabled: true
  labels:
    release: prometheus
  metricsEndpoints:
    - port: prometheus
      interval: 15s
```

### Rollout Strategy

```yaml
rollout:
  strategy: RollingUpdate
  rollingUpdate:
    maxUnavailable: null # defaults to 1 for ≤ 10 replicas, scales proportionally beyond that
    maxSurge: null # defaults to 2 for ≤ 10 replicas, scales proportionally beyond that
  minReadySeconds: 15
  terminationGracePeriodSeconds: null # 150s without LB drain, 135s with LB drain
  main:
    probes:
      liveness:
        initialDelaySeconds: 5
        periodSeconds: 5
        failureThreshold: 5
      readiness:
        initialDelaySeconds: 0
        periodSeconds: 5
      startup:
        enabled: true
        periodSeconds: 5
        failureThreshold: 24 # 120s budget for the 60s fail-closed startup config scan
    drain:
      enabled: true
      configSource: overlay
      port: 13137
      readinessPath: /ready
      drainPath: /drain
      healthCheckEndpoint: http://${env:MY_POD_IP}:13133/healthcheck
      serviceExtensions: [health_check, cgroup_runtime]
      duration: 100s
      shutdownReserve: 10s
      terminationGracePeriodSeconds: null # defaults to 135s for LB drain
    preStopSleepSeconds: 15
```

### LB Membership Discovery

Set `loadBalancer.membershipDiscovery.enabled: true` with a compatible membership-aware collector and generated configuration. Also set `automountServiceAccountToken: true` so that discovery can authenticate to the Kubernetes API. The default is `false`. With the load balancer enabled, this creates one namespace Role and RoleBinding for the collector workload service account. The Role grants only `list` and `watch` on `discovery.k8s.io/endpointslices`. It grants no Pod or Secret access and no cluster permissions. Older charts must not receive the collector discovery field from the producer.

The binding uses `serviceAccount.name`. When `serviceAccount.create` is `false` and no name is set, it uses the namespace's `default` ServiceAccount. Every workload using that account gains the same EndpointSlice access. Use a release-specific account for discovery: set `serviceAccount.create: true` and an explicit `serviceAccount.name`, or name an existing account dedicated to this release. The collector workers and load balancers share that account.

### Backend Drain Wiring For LB Topology

When `loadBalancer.enabled: true`, the chart can protect backend collector rollouts with a dedicated drain listener on the main collector:

```yaml
rollout:
  terminationGracePeriodSeconds: null
  main:
    drain:
      enabled: true
      configSource: overlay
      port: 13137
      readinessPath: /ready
      drainPath: /drain
      healthCheckEndpoint: http://${env:MY_POD_IP}:13133/healthcheck
      serviceExtensions: [health_check, cgroup_runtime]
      duration: 100s
      shutdownReserve: 10s
      terminationGracePeriodSeconds: null # defaults to 135s for LB drain
```

`rollout.main.drain.configSource` controls where the `backend_drain` extension config lives:

- `overlay` keeps the legacy chart-rendered extra ConfigMap and extra `--config` file. This remains the default for backward compatibility and unmanaged Helm users.
- `mainConfig` skips the extra overlay and expects `backend_drain` to already exist in the primary collector config, including S3-backed configs generated by collectors-service.

With that topology enabled, the chart:

- Adds a separate `backend_drain` config overlay as an extra `--config` only when `configSource: overlay`.
- Names the overlay ConfigMap with a collector image hash and keeps old copies so old ReplicaSets do not load config rendered for a newer collector binary.
- Preserves the main collector extension list by defaulting to `health_check`, `cgroup_runtime`, and appending `backend_drain` unless `otelCollectorConfig.service.extensions` already specifies a custom list.
- When using `configSource: overlay` with S3-backed main collector configs, mirror any extra `service.extensions` entries in `rollout.main.drain.serviceExtensions`, because the chart cannot inspect or merge the remote extension list for you.
- Configures the drain-aware readiness server to mirror the normal `health_check` endpoint until drain starts, so readiness still tracks real collector health.
- Switches the main collector readiness probe to the drain-aware endpoint.
- Uses a `preStop.httpGet` hook to call `/drain`, which flips readiness immediately and blocks for the configured drain duration.
- Leaves liveness and startup probes on the normal `health_check` endpoint (`13133`) so crash detection stays unchanged.

Keep `rollout.main.drain.duration + rollout.main.preStopSleepSeconds + rollout.main.drain.shutdownReserve` below the effective termination grace period. With both grace values unset, the chart uses 150 s for the no-load-balancer sleep path and 135 s for the measured LB drain path. Set either value to override the corresponding topology; the parent value overrides both when the drain-specific value is null.

### Pod Disruption Budget

```yaml
podDisruptionBudget:
  enabled: true
  minAvailable: null
  # Defaults to 5%; explicit budgets must retain the 5% disruption floor
  # at every reachable scale ≥ 10.
  maxUnavailable: null
  unhealthyPodEvictionPolicy: AlwaysAllow
```

Worker and load balancer PDBs default to `maxUnavailable: 5%`, for both static
and autoscaled fleets. Explicit budgets must allow at least
`max(1, ceil(5% * N))` disruptions at every reachable desired scale `N >= 10`.
This sets a bounded healthy-pod eviction budget during voluntary disruptions
and prevents a node drain from removing too much of a large ingest tier at once.
On
Kubernetes 1.27+, `unhealthyPodEvictionPolicy: AlwaysAllow` lets an
already-unhealthy pod be evicted without consuming the healthy-pod budget,
preventing drains from deadlocking behind a failed pod.

Explicit `minAvailable` or `maxUnavailable` values override the default. For autoscaled workloads only, the deprecated `autoscaledMaxUnavailable` key remains a lower-precedence compatibility alias for existing releases; use `maxUnavailable` for new configuration. Static workloads ignore the legacy alias. Raising the value makes planned node maintenance faster at the direct cost of more simultaneous ingest capacity loss. PDBs govern Eviction API requests such as node drains and Karpenter consolidation; they do not limit Deployment or StatefulSet rolling updates, which are controlled by each workload's rollout strategy. Involuntary node loss, including an expired Spot interruption window, can bypass a PDB.

Upgrade note: an explicit budget below the 5% floor now fails Helm rendering at
reachable desired scales of 10 or more. Update that value before upgrading;
the chart intentionally has no opt-out for a restrictive budget.

When `kedaScaler.enabled: true`, the chart protects the single-replica KEDA otel scaler with a `karpenter.sh/do-not-disrupt: "true"` pod annotation by default, because losing the scaler leaves the HPA without its external metric. The scaler intentionally remains single-replica: it holds an in-memory metric store, so multiple replicas behind the Service would split OTLP streams and undercount the fleet. Its PDB defaults to `maxUnavailable: 1` and, on Kubernetes 1.27+, `unhealthyPodEvictionPolicy: AlwaysAllow`, allowing deliberate node drains and upgrades even when the scaler is unhealthy instead of making its node permanently undrainable. The chart automatically omits the newer field on older supported clusters. At one replica, this PDB does not block eviction of a healthy scaler; the Karpenter annotation provides the default voluntary-disruption protection. Generic `podAnnotations` cannot override that shield; set `kedaScaler.doNotDisrupt: false` to opt out explicitly. Explicit `minAvailable` or `maxUnavailable` values override the PDB default, and an empty `unhealthyPodEvictionPolicy` omits that field.

## Examples

### Minimal Configuration

```yaml
prometheusremotewrite:
  endpoint: https://ingress.sawmills.ai

collector_gateway:
  endpoint: https://ingress.sawmills.ai

collectorConfig:
  folderName: MY_ORG
  s3Bucket: my-bucket
```

### Production Configuration

```yaml
mode: deployment
replicaCount: 5

resources:
  requests:
    memory: 1Gi
    cpu: 500m
  limits:
    memory: 4Gi
    cpu: 4000m

autoscaling:
  enabled: true
  minReplicas: 5
  maxReplicas: 20
  targetCPUUtilizationPercentage: 70
  targetMemoryUtilizationPercentage: 80

affinity:
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      - labelSelector:
          matchExpressions:
            - key: app.kubernetes.io/name
              operator: In
              values:
                - sawmills-collector-chart
        topologyKey: kubernetes.io/hostname

haproxy:
  enabled: true
  max_connections: 100000
```

### DaemonSet Configuration

```yaml
mode: daemonSet

nodeSelector:
  node-role.kubernetes.io/worker: ""

tolerations:
  - effect: NoSchedule
    operator: Exists
```

## Advanced Features

### Load Balancer Component

`loadBalancer.telemetryNativeSidecar` defaults to `false`. To enable it, set both
`loadBalancer.enabled: true` and `loadBalancer.telemetryNativeSidecar: true` on Kubernetes 1.33 or newer.
On older Kubernetes versions, the chart rejects an enabled LB with this value.
With the default value, the chart still supports Kubernetes 1.19 or newer.

The enabled mode places telemetry in `initContainers` with `restartPolicy: Always`.
Kubernetes keeps this native sidecar alive until the main container stops, so it can receive
main's final meter export at `127.0.0.1:14317`.
Telemetry's exec `preStop` uses `rollout.telemetry.preStopSleepSeconds` (default 10) and leaves its receivers open.
The Sawmills collector image supplies `/bin/sleep`. Custom images must also supply it.
Native sidecars became beta in Kubernetes 1.29 and GA in 1.33. This value requires the GA version.
The Pod termination grace period must cover main's shutdown and telemetry's cleanup.
Forced termination, grace expiry, or a failed telemetry process can still interrupt the export.

Enable a separate load balancer deployment:

```yaml
loadBalancer:
  enabled: true
  replicas: 3
  autoscaling:
    enabled: true
    minReplicas: 3
    maxReplicas: 50
    # Optional absolute per-pod CPU target, e.g. 400m. When set, the HPA uses
    # Resource/AverageValue instead of CPU utilization.
    targetCPUAverageValue: ""
    targetCPUUtilizationPercentage: 80
    # Optional absolute per-pod memory target, e.g. 512Mi. When set, the HPA uses
    # Resource/AverageValue instead of memory utilization.
    targetMemoryAverageValue: ""
    targetMemoryUtilizationPercentage: 80
  minReadySeconds: 15
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  resources:
    requests:
      memory: 128Mi
      cpu: 250m
    limits:
      memory: 512Mi
      cpu: 500m
  storage:
    enabled: true
    size: 1Gi
    className: "standard"
```

`loadBalancer.autoscaling` renders a Kubernetes `HorizontalPodAutoscaler` with CPU and memory resource metrics, so the cluster must provide `metrics.k8s.io` data. Prefer `loadBalancer.keda.scaling.external` with the bundled Sawmills KEDA scaler when resource metrics are not enough. `loadBalancer.keda.scaling.prometheus` remains available as an alternative configuration path:

When load balancer autoscaling is enabled, live Helm upgrades preserve the
current Deployment or StatefulSet replica count while the HPA or KEDA
reconciles. Client-side renders leave `spec.replicas` unset. A rollback to a
pre-2.17.3 chart can briefly default an autoscaled load balancer Deployment or
StatefulSet to one replica, so observe load balancer readiness and queue age
until the autoscaler has converged.

The LB PDB uses the same `maxUnavailable: 5%` default as the worker tier. Set
`loadBalancer.podDisruptionBudget.minAvailable` or
`loadBalancer.podDisruptionBudget.maxUnavailable` explicitly only when the
maintenance-throughput trade-off is understood.

```yaml
loadBalancer:
  enabled: true
  podDisruptionBudget:
    minAvailable: 2
  keda:
    enabled: true
    minReplicas: 3
    maxReplicas: 25
    scaling:
      prometheus:
        enabled: false
        metricType: Value
        metadata:
          serverAddress: http://thanos-operator-query-frontend.monitoring:9090
          query: "histogram_quantile(0.999, sum(rate(http_server_duration_bucket[1m])) by (le))"
          threshold: "8000"
      external:
        enabled: true
        metricType: AverageValue
        metadata:
          query: sum(otelcol_loadbalancer_central_queue_compressed_bytes)
          targetValue: "10485760"
      cpu:
        enabled: false
      memory:
        enabled: false
kedaScaler:
  enabled: true
```

#### Load Balancer Queue Compression Modes

Configure these options in `loadBalancer.otelCollectorConfig.exporters.<loadbalancing-exporter>.sending_queue`:

- `payload_compression`: `none`, `snappy`, or `zstd`
- `compress_in_memory`: boolean (for in-memory queue payload compression)

In-memory queue compression (no persistent storage):

```yaml
loadBalancer:
  enabled: true
  otelCollectorConfig:
    exporters:
      loadbalancing:
        sending_queue:
          enabled: true
          queue_size: 2000
          payload_compression: zstd
          compress_in_memory: true
```

Persistent queue + compression (disk-backed queue):

```yaml
loadBalancer:
  enabled: true
  storage:
    enabled: true
    size: 1Gi
    className: standard
  otelCollectorConfig:
    extensions:
      file_storage/otc:
        directory: /data/storage/otc
    exporters:
      loadbalancing:
        sending_queue:
          enabled: true
          queue_size: 2000
          storage: file_storage/otc
          payload_compression: zstd
    service:
      extensions: [health_check, file_storage/otc]
```

Validation guardrails in this chart:

- `sending_queue.storage` requires `loadBalancer.storage.enabled: true`
- `compress_in_memory: true` requires `sending_queue.enabled: true`
- `compress_in_memory: true` requires `payload_compression: snappy|zstd`

LB storage mode uses the existing StatefulSet identity. It retains each ordinal's
claim after scale-in or StatefulSet deletion. Kubernetes 1.27 and later receive an
explicit retention policy. Earlier supported versions use their default Retain behavior.
A retained claim still needs a recovery owner; retention does not prove delivery.
Restore the original ordinal and drain its queue before retiring that owner.
For `central_queue.storage`, use a compatible collector release and configure
`file_storage` with `fsync: true` on the mounted `/data` volume.
The default LB remote-write filter forwards durable ownership, rejection and storage-failure
metrics. Preserve those metrics when you supply a custom telemetry configuration.

#### Load Balancer Shutdown Budget

`loadBalancer.shutdownBudget.enabled` defaults to `false`. With this switch off,
the chart preserves the existing Pod output, including the legacy 60s grace.
It does not reject an existing shutdown budget that exceeds that grace.

With the switch on, an unset `loadBalancer.terminationGracePeriodSeconds` computes
the grace from preStop + all sequential central queue drains + telemetry export
+ cleanup reserve. An explicit grace must cover that total or rendering fails.
Reused Helm values that contain `terminationGracePeriodSeconds: 60` remain explicit.
Set that value to `null` to select automatic computation.

Inline configuration supplies the actual queue timeouts. An enabled queue without
an explicit timeout uses the collector's 5m default. With S3 configuration, supply
`centralQueueDrain` as the sum of all enabled central queue timeouts. Helm cannot
inspect that external file. For example, one external queue with a 5m timeout uses:

```yaml
loadBalancer:
  enabled: true
  terminationGracePeriodSeconds: null
  shutdownBudget:
    enabled: true
    centralQueueDrain: 5m
    telemetryExport: 30s
    cleanupReserve: 10s
```

With the default 20s preStop, this computes 360s. Two such queues compute 660s.
Fractional duration values round upward to a whole second. Queue-aware preStop
uses its actual request budget, including the existing five-second request margin.
Automatic grace also honors the existing pressure-readiness `shutdownReserve` floor.
Cleanup reserve must cover batch flush, child exporters, extensions and
kubelet work. Older batch implementations can ignore cancellation, so these
configured allowances do not prove live exit-0 acceptance or loss-free draining.

For 24 LBs with one-at-a-time shutdown, 24 x 360s is 144 minutes and 24 x 660s is
264 minutes, before startup and readiness. A default 15s `minReadySeconds` can
add six minutes across 24 serial replacements. `maxUnavailable: 1` alone does
not serialize every terminating Pod or bound readiness failures. The actual
rollout can overlap shutdowns or remain stalled. Review this cost before opting in.

#### Load Balancer Pressure Readiness

`loadBalancer.removalProtection.disableScaleDown` disables normal HPA scale-down
for both HPA and KEDA. `loadBalancer.removalProtection.preventConsolidation` adds
Karpenter's `karpenter.sh/do-not-disrupt: "true"` pod annotation. Both options are
off by default and must be enabled per collector. They retain idle LB capacity,
including empty LBs, and prevent consolidation of nodes with protected LBs.
HPA maximum-limit enforcement, manual deletion, forced disruption, node loss,
and other eviction systems can bypass these protections. A PDB does not stop
HPA deletion. These settings do not provide durable queue recovery.

Collector `v1.1209.0` is the first verified image for queue-aware shutdown.
Its released arm64 image accepts the complete LB configuration through CLI
validation and contains the bounded shutdown exporter. It includes
[collector PR 1275](https://github.com/Sawmills/sawmills-collector/pull/1275)
and the [release dependency fix](https://github.com/Sawmills/sawmills-collector/pull/1277).
Collector `v1.1208.0` is incompatible: its packaged exporter rejects
`central_queue.shutdown_timeout`. Older drain implementations
ignore `wait_for_queue` and can return HTTP 200 after a fixed delay while the
queue still holds items. Verify
the released image digest and timestamped metrics endpoint before enabling
`loadBalancer.pressureReadiness.waitForQueue` with pressure readiness enabled.
The preStop hook waits for `/drain?wait_for_queue=true` rather than killing the
helper after `preStopSleepSeconds`. `drainDuration` bounds the queue wait;
HTTP 503 means completion was not established. Keep termination grace large
enough for preStop, `central_queue.shutdown_timeout` (default five minutes),
and cleanup. `shutdownReserve` defaults to 310 seconds and must cover the actual
exporter timeout plus cleanup, including S3-backed configs. Rendering rejects a
grace period that cannot cover the hook and reserve. For example, use 360 seconds
for a 15-second endpoint budget,
20-second propagation sleep, and five-minute exporter budget. All options remain
off by default. Enable them on customer collectors only with separate approval.

Queue-aware completion requires explicit producer timestamps, with two distinct
observations newer than drain start. The chart enables `send_timestamps` on its
pressure metrics exporter for this mode. External telemetry configs must supply
the same timestamps; missing or stale timestamps keep drain incomplete. Allow
two producer collection intervals plus forwarding delay in `drainDuration`.
For a 15-second producer interval, use a 60-second drain duration and at least
390 seconds of termination grace with the default shutdown reserve.

The LB telemetry allowlist includes
`otelcol_loadbalancer_central_queue_shutdown_dropped_items` (and its `_total`
Prometheus form). A final scrape can be lost during termination, so an absent
counter cannot establish zero loss.

KEDA scale-to-zero bypasses HPA behavior, so `disableScaleDown` requires
`loadBalancer.keda.minReplicas` greater than zero when KEDA is enabled.

`loadBalancer.pressureReadiness.enabled: true` adds the Sawmills `backend_drain` extension to LB collector pods and points the LB collector Kubernetes readiness probe at `backend_drain` `/ready`. Liveness stays on the collector `health_check` endpoint.

When pressure readiness is enabled, the LB preStop hook also calls its drain endpoint. The local request bypasses HTTP proxies, including lowercase proxy environment variables. The hook retains the configured `rollout.loadBalancer.preStopSleepSeconds` window and ends the HTTP request when that window expires. This marks the backend unready before SIGTERM without letting a stalled drain request consume the entire pod grace period. During shutdown, the collector must then drain accepted queue work. The readiness endpoint alone does not verify queue completion. Abrupt node loss still requires replay or durable buffering.

Before upgrading a legacy release, inspect its stored manifest for lifecycle `$patch` markers. Plain Helm upgrades from those releases can fail with an invalid `$patch: null` directive. For affected releases, test a one-time Helm migration and rollback against the installed release before rollout. This chart does not require a remote operator upgrade.

```yaml
loadBalancer:
  enabled: true
  pressureReadiness:
    enabled: true
    queueSaturationFailThreshold: 0.85
    queueSaturationRecoverThreshold: 0.60
    inflightSaturationFailThreshold: 0.85
    inflightSaturationRecoverThreshold: 0.60
    memorySaturationFailThreshold: 0.85
    memorySaturationRecoverThreshold: 0.70
    capacityWarningThreshold: 0.60
    checkInterval: 1s
    rejectedQuietDuration: 1m
    oldestItemAgeFailThreshold: 1m
    oldestItemAgeRecoverThreshold: 20s
```

When `memoryLimitBytes` is unset, the chart derives it from `loadBalancer.resources.limits.memory`; set `memoryLimitBytes: 0` to disable memory pressure gating for pods without memory limits. The rendered `backend_drain` config preserves configured LB `service.extensions` and appends `backend_drain`.

`oldestItemAgeRecoverThreshold` adds queue-age hysteresis after readiness fails. It must be less than or equal to `oldestItemAgeFailThreshold`. When unset, recovery uses the failure threshold for backward-compatible behavior.

By default, pressure readiness scrapes a small LB telemetry collector Prometheus endpoint on `telemetry.pressurePrometheus.port` (`19466`) instead of the full telemetry Prometheus endpoint. That endpoint keeps only the backend outcome, queue, inflight, memory, rejected/refused, and queue-age metrics needed by `backend_drain`. S3-backed LB telemetry configs and standalone custom LB telemetry configs without the shared telemetry base default readiness to the regular telemetry endpoint unless `metricsEndpoint` is explicitly set, because the chart cannot inject or validate the pressure exporter in external configs. If you set `metricsEndpoint` to the pressure endpoint with an external/S3 telemetry config, ensure that config defines `prometheus/pressure_readiness`. HAProxy `forwarding_health` defaults to the regular telemetry endpoint because it needs backend resolver metrics that are intentionally excluded from the pressure endpoint.

Pressure readiness is observable through the collector's own metrics. Use `otelcol_backend_drain_pressure_warning{reason="..."}` for the warning band between `capacityWarningThreshold` and fail thresholds, `otelcol_backend_drain_pressure_ready{reason="..."}` for the current pressure readiness state, and `otelcol_backend_drain_pressure_transitions_total{state="...",reason="..."}` for ready/not-ready transitions. Reason labels are stable categories such as `queue_compressed_warning`, `queue_compressed_saturated`, `inflight_uncompressed_saturated`, `memory_saturated`, `queue_age_saturated`, `rejected_or_refused_records_increased`, and `metrics_scrape_failed`.

### Remote Operator OTLP Ingest (LB Tier)

When `loadBalancer.enabled: true`, the chart now configures the LB telemetry collector to accept OTLP/HTTP metrics from remote-operator on port `14319` and exposes it on the LB service as `ro-otlp-http`.

Endpoint format:

```text
http://<release-name>:14319/v1/metrics
```

### KEDA Scaler

Enable the KEDA scaler component:

```yaml
kedaScaler:
  enabled: true
  resources:
    limits:
      cpu: 2
      memory: 256Mi
    requests:
      cpu: 500m
      memory: 128Mi
```

## Troubleshooting

### Common Issues

#### Pods Not Starting

- Check resource limits and requests
- Verify image pull secrets if using private registry
- Review pod events: `kubectl describe pod <pod-name>`
- Check logs: `kubectl logs <pod-name>`

#### Configuration Errors

- Validate YAML syntax: `helm template . --debug`
- Check for missing required values
- Verify S3 access if using S3-based configuration
- Review collector logs for configuration parsing errors

#### Autoscaling Not Working

- Verify HPA/KEDA resources exist: `kubectl get hpa`
- Check metrics availability: `kubectl top pods`
- Review autoscaling events: `kubectl describe hpa <name>`

#### Proxy Issues

- Verify proxy URL format: `http://[user:pass@]host:port`
- Check NO_PROXY settings for internal services
- Review collector logs for connection errors

### Debugging Commands

```bash
# Check pod status
kubectl get pods -n sawmills-system

# View collector logs
kubectl logs -f deployment/my-collector-sawmills-collector -n sawmills-system

# Check configuration
kubectl get configmap my-collector-sawmills-collector-config -n sawmills-system -o yaml

# Validate Helm template
helm template my-collector ./helm-charts/sawmills-collector --debug

# Dry-run installation
helm install my-collector ./helm-charts/sawmills-collector --dry-run --debug
```

## Upgrading

### Upgrade Chart

```bash
helm upgrade my-collector ./helm-charts/sawmills-collector \
  --namespace sawmills-system \
  --reuse-values
```

### Upgrade with New Values

```bash
helm upgrade my-collector ./helm-charts/sawmills-collector \
  --namespace sawmills-system \
  --set prometheusremotewrite.endpoint="https://new-endpoint.sawmills.ai"
```

## Uninstallation

```bash
helm uninstall my-collector --namespace sawmills-system
```

## Additional Resources

- [Main README](../../README.md) - Repository overview and contribution guidelines
- [Configuration Examples](./examples/) - Example configurations
- [Helm Documentation](https://helm.sh/docs/)
- [OpenTelemetry Collector Documentation](https://opentelemetry.io/docs/collector/)
- [Sawmills Platform Documentation](https://docs.sawmills.ai)

## Support

For issues, questions, or contributions, please:

- Create an issue in this repository
- Tag `@sawmills/engineers` in discussions
- Contact Sawmills support for urgent issues

## Optional Worker CPU Observation

`workerCPUObserver.enabled` defaults to `false`. To enable the observer, configure
an immutable `image` digest, an explicit `organizationId`, and an exact
`allowedCollectorIds` list. The release's `collectorId` must be in that list and
its `collectorName` must start with `production-`. Keep tenant-specific settings
in private deployment values.

The dedicated CronJob and namespaced Role permit GET only on the release's exact
worker ScaledObject and HPA. The job runs once per minute, cannot overlap, and
stops after 30 seconds without retry. It uses the existing collector telemetry
Secret reference and remote-write endpoint. The worker Deployment template and
scaling configuration stay unchanged.

CPU-target absence and read success are separate gauges. Failed or stale reads
remain unknown. Bind the declared organization to the actual release and its
telemetry credential before installation; Kubernetes cannot verify tenant identity.
Outbound HTTP/HTTPS proxies are unsupported and cause rendering to stop.

## Pod Security Defaults

| Value | Default | Purpose |
| --- | --- | --- |
| `podSecurityContext.runAsNonRoot` | `true` | Require non-root containers without a container-level override. |
| `podSecurityContext.seccompProfile.type` | `RuntimeDefault` | Use the container runtime's default system-call filter. |

Pods use `podSecurityContext.runAsNonRoot: true` and `podSecurityContext.seccompProfile.type: RuntimeDefault` by default. Existing container security settings take precedence. The chart does not add pod UID, GID or volume-group defaults.

pod runAsNonRoot is now true by default; a custom root sidecar must set its own runAsUser or the release fails to start

Use a non-zero numeric `securityContext.runAsUser` for a custom sidecar, or an image with a numeric non-root `USER`. Recheck this requirement when you override an image or container security settings. Arbitrary `additionalContainers` images are outside the chart's default-container startup proof.

Set `podSecurityContext.runAsNonRoot: false` only for a reviewed security exception. This override remains a scan finding. Existing container contexts still enforce their own settings.

With load-balancer storage enabled, its existing `fsGroup: 10001` remains unless the pod map explicitly overrides it. Other Pods gain no volume group. The scaler merges these defaults with `kedaScaler.podSecurityContext`; scaler-specific settings take precedence.

## Optional Egress NetworkPolicy

`networkPolicy.enabled` defaults to `false`. Enable it with an explicit `networkPolicy.egress` list to restrict outbound traffic for this release. An enabled policy with no rules denies all egress. Inbound traffic is unchanged by this policy.

See [NetworkPolicy configuration](../../docs/network-policy.md) for required destinations, DNS and Kubernetes API rules, and cluster-specific limits. No internet, API, or DNS allowance is added automatically.

## Service-Account Token Mounting

Worker Deployment/DaemonSet, load-balancer and scaler Pods set `automountServiceAccountToken: false` by default. This keeps cluster credentials out of Pods that do not use the Kubernetes API. Service-account names and RBAC remain unchanged.

| Value | Default | Purpose |
| --- | --- | --- |
| `automountServiceAccountToken` | `false` | Mount cluster credentials for collector configurations that require them. |

Set the value to `true` for API-dependent components, including Kubernetes receivers, k8sattributes, Kubernetes observers, Prometheus Kubernetes discovery and Kubernetes load-balancing resolvers. This is a release-level switch: enabling it mounts a token in all worker, load-balancer and scaler Pods. Custom components and manually supplied or S3-hosted configurations require the same review; Helm cannot inspect opaque S3 configuration.

`loadBalancer.membershipDiscovery.enabled=true` requires this switch to be `true`; otherwise rendering fails. DNS-only membership does not require a token. The opt-in CPU observer keeps its dedicated API-enabled service account.

Use a collectors-service generator that supports this chart's token switch before adopting this chart. The matching generator derives the switch from worker, load-balancer and telemetry configurations before replacing them with S3 references. For manually managed values, set the switch explicitly when the configuration needs Kubernetes API credentials.
