# Threat model (draft for owning team review)

## System and entry points

This is a Go Prometheus exporter for per-pod ephemeral storage use. It runs as a local process or a Kubernetes Deployment installed with the Helm chart. It reads node statistics through the Kubernetes API and exposes metrics over HTTP (`README.md`, `Makefile`, `cmd/main.go`, `chart/kube-ephemeral-storage-exporter/templates/deployment.yaml`).

- CLI: `main` reads `--kubeconfig`, `--port`, `--refresh-interval`, and `--plain-logs` (`cmd/main.go`, `internal/internal.go:ParseInputArguments`). The image starts the same executable (`Dockerfile`); the chart passes the last three flags (`chart/kube-ephemeral-storage-exporter/templates/deployment.yaml`).
- HTTP: `GET /metrics` uses the Prometheus handler; `/up` writes `up` and is also used by the chart probes (`cmd/main.go`, `internal/internal.go:UpEndpointHandler`, `chart/kube-ephemeral-storage-exporter/templates/deployment.yaml`). The handlers do not check the HTTP method. No other route is registered here.
- Kubernetes informer: node add starts a per-node metrics loop; node delete cancels it. Each loop polls `nodes/{name}/proxy/stats/summary` at the configured interval and removes stale metrics (`internal/internal.go:CreateNodeInformer`, `MetricsProcessing`, `ProcessSingleNodeMetrics`). There is no queue consumer in the Go code.
- Repository workflows: CodeQL runs on push and pull request to `main` and on a cron for the 31st day of the month; release runs on push to `main`. Weekly Go module update proposals are configured in `.github/dependabot.yml` (`.github/workflows/codeql.yml`, `.github/workflows/release.yaml`).

## Inputs, boundaries, and assets

- HTTP clients can reach `/metrics` and `/up` wherever the configured port is exposed. The chart creates a Service and optionally a ServiceMonitor; it defaults to `ClusterIP` and port 9000 (`cmd/main.go`, `chart/kube-ephemeral-storage-exporter/templates/service.yaml`, `servicemonitor.yaml`, `values.yaml`). No application authentication or authorization is performed on either handler (`cmd/main.go`). Network access controls outside this chart are **UNKNOWN**.
- Operators control flags and chart values, including service exposure, image settings, resource limits, service account annotations, and `imagePullSecrets` (`internal/internal.go:ParseInputArguments`, `chart/kube-ephemeral-storage-exporter/values.yaml`, `deployment.yaml`). A kubeconfig path is passed to the Kubernetes client builder, or the client uses its default configuration path (`cmd/main.go`). The contents and handling of credentials outside this code are **UNKNOWN**. The startup configuration is logged (`cmd/main.go`).
- Node objects and the JSON returned from the node proxy cross from the Kubernetes API into the exporter. Node names select the proxy request; `podRef.name`, `podRef.namespace`, and `ephemeral-storage.usedBytes` supply the metric labels and value. JSON is unmarshaled before use; `usedBytes` is only set when it is a number (`internal/internal.go:CreateNodeInformer`, `ProcessSingleNodeMetrics`). The metric is `pod_ephemeral_storage_utilization_bytes` with `pod`, `node`, and `namespace` labels (`internal/internal.go:RegisterPrometheusMetrics`).
- The chart's ServiceAccount is bound to a cluster-wide ClusterRole: `list` and `watch` nodes, and `get` nodes/proxy. This authorizes Kubernetes API access across a stronger boundary than the public metrics interface (`chart/kube-ephemeral-storage-exporter/templates/serviceaccount.yaml`, `clusterrole.yaml`, `clusterrolebinding.yaml`, `internal/internal.go:ProcessSingleNodeMetrics`). Preserve the distinction between a client reaching HTTP and someone controlling the workload or its service account.
- Release workflow dependencies and plugins cross into a job with `GITHUB_TOKEN` and `NPM_TOKEN` in its environment (`.github/workflows/release.yaml`). These token names, Kubernetes client credentials, the ServiceAccount's cluster role, node and pod identities, and usage metrics are security-relevant assets. Actual token scopes, external secret handling, and deployment topology are **UNKNOWN**.

## Assessment findings in this repository

These are assessment findings, not all confirmed live. Scope and reach in any particular deployment are **UNKNOWN**.

- **Medium — Cluster-wide nodes/proxy access reaches the kubelet API.** The chart grants `get` on `nodes/proxy` for every node rather than only the statistics path (`chart/kube-ephemeral-storage-exporter/templates/clusterrole.yaml`; used by `internal/internal.go:ProcessSingleNodeMetrics`).
- **Low — Mutable release action and plugins in a token-bearing job.** The action uses a version tag and extra plugins have no fixed versions (`.github/workflows/release.yaml`).
- **Low — Bare HTTP metrics server without timeouts, TLS, or authentication; no chart NetworkPolicy.** The server uses `http.ListenAndServe` with the default mux (`cmd/main.go`; `chart/kube-ephemeral-storage-exporter/templates/`).
- **Informational — Kubeconfig build error is discarded; startup error checks use a stale error.** The Kubernetes client can fail after the real error is ignored, and the listen error log reports the old error (`cmd/main.go`).

## Limits and assumptions

The assessment also discusses another controller; its code and deployments are out of scope. This model covers only this repository's executable, chart, and workflows. The running cluster's network policy, RBAC overrides, actual service exposure, workflow token permissions, identity of HTTP clients, and whether assessment paths remain exploitable are **UNKNOWN**. Do not assume that an unauthenticated HTTP caller can use the Kubernetes client or release tokens; those require a separate foothold or control boundary.
