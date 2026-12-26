# Patching guidelines

## Build and test baseline

| Command | Source | Status | Baseline observation |
| --- | --- | --- | --- |
| `make local` | `Makefile`, `README.md` | read from repository (not run) | Starts the Go program with a local kubeconfig; needs a live Kubernetes connection. |
| `make image` | `Makefile`, `README.md` | read from repository (not run) | Builds the Docker image; `Dockerfile` downloads modules and installs a build dependency. |
| `make run` | `Makefile`, `README.md` | read from repository (not run) | Builds and runs the image on port 9000. |
| `go mod download` | `Dockerfile` | read from repository (not run) | Downloads dependencies; not an offline check. |
| `GOARCH=${TARGETARCH} GOOS=linux GOTOOLCHAIN=auto go build -ldflags "-s" -o run` | `Dockerfile` | read from repository (not run) | Image build step from `/sources/cmd`; requires the image build environment. |
| Unit tests, lint, type check | No test files or test/lint/type-check targets in `Makefile`, `.github/workflows/`, or the Go directories | not found | No repository command or local test baseline. |

No build or test was run offline: the Go and Docker executables are unavailable here. CodeQL uses an autobuild, not a repository test command (`.github/workflows/codeql.yml`). A clean local build/test result is **UNKNOWN**. The documented normal use is `make local` with a working kubeconfig, then an HTTP scrape of `/metrics` after node statistics have been collected (`README.md`, `Makefile`, `cmd/main.go`, `internal/internal.go`). Keep `/up` returning `up` for the chart's probes.

## Reproduce before changing

Show a failing case at the affected boundary, then the same case after the fix. For startup errors, use an invalid kubeconfig path and check the reported failure without printing credentials (`cmd/main.go`). For HTTP changes, send a request to `/metrics` or `/up` and check the response and resource behavior (`cmd/main.go`). For metric parsing, use a synthetic node stats JSON response with pod references and `ephemeral-storage.usedBytes`; check the gauge labels and value (`internal/internal.go`). For RBAC or deployment changes, compare rendered chart resources and confirm that node statistics are still readable with the resulting role (`chart/kube-ephemeral-storage-exporter/templates/clusterrole.yaml`, `deployment.yaml`). For release changes, review the action and plugin references and the token boundary (`.github/workflows/release.yaml`). Do not claim an end-to-end cluster result without running it.

## Fix scope and invariants

Make the smallest change in the affected Go component, chart template, or workflow. Follow the existing Go and Helm style. Do not refactor unrelated code. There are no existing test files; add focused Go tests next to the Go code they cover, or focused chart checks next to the chart if a chart fix needs them. Keep the CLI flags and defaults (`internal/internal.go:ParseInputArguments`), `/metrics` and `/up` (`cmd/main.go`), metric name and `pod`, `node`, `namespace` labels (`internal/internal.go:RegisterPrometheusMetrics`), and the JSON stats fields consumed from the API (`internal/internal.go:PodRef`, `Node`). Keep per-node refresh and metric cleanup behavior (`internal/internal.go:MetricsProcessing`). The chart defaults to one replica, a ClusterIP service and port 9000 (`chart/kube-ephemeral-storage-exporter/values.yaml`). Avoid extra API polling or high-cardinality labels without review. Any change to the node-proxy request must still permit per-pod storage collection; kubelet statistics do not provide per-container values here (`README.md`, `internal/internal.go:ProcessSingleNodeMetrics`).

## Review and approval

A pull request should show a red/green reproduction, the benign scrape and probe result, exact build/test commands and results (or why they could not run), and any changed chart permissions, workflow references, or deployment behavior. Changes to authentication, authorization, data stores, deployment, or secrets need owning-team review. Never include or request a real secret; use synthetic test input and credential names only.
