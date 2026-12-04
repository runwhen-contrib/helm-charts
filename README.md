[![Artifact Hub](https://img.shields.io/endpoint?url=https://artifacthub.io/badge/repository/runwhen-contrib)](https://artifacthub.io/packages/search?repo=runwhen-contrib)

# helm-charts

Helm charts for RunWhen's open-source and community components.

## Charts

| Chart | Description | Docs |
|---|---|---|
| [`charts/runner`](charts/runner/) | Installs a workspace remote runner and its OpenTelemetry collector. | [`README`](charts/runner/README.md) · [`values.yaml`](charts/runner/values.yaml) |
| [`charts/runwhen-local`](charts/runwhen-local/) | Deprecated combined discovery/runner chart; final version 0.8.1. | [`Migration guidance`](charts/runner/README.md#migrating-from-runwhen-local) |

## Quickstart

Create the registration Secret using the install instructions supplied by your
RunWhen workspace, then install the pinned runner chart:

```console
helm repo add runwhen-contrib https://runwhen-contrib.github.io/helm-charts
helm repo update
helm upgrade --install runwhen-runner runwhen-contrib/runner --version 0.1.3 \
  -n runwhen-runner --create-namespace --set runner.enabled=true
```

The release above uses `runwhen-runner-runner-registration-token` (key `token`)
in namespace `runwhen-runner`. See the [runner README](charts/runner/README.md)
for registration, configuration and migration details.

Org runners remain part of the platform chart; workspace hosted runners are
provisioned directly by the platform. Only workspace remote runners use this
chart. Standalone [RunWhen Local Docker and MCP discovery](https://github.com/runwhen-contrib/runwhen-local)
remain supported.

## Releases

The automated release workflow packages only `charts/runner`.
`runwhen-local` 0.8.1 is the final deprecation release and must be packaged and
published once by a maintainer, including updating the Helm repository index.
It is intentionally excluded from automated releases and dependency updates.
Do not bump its images, appVersion, chart version or dependencies afterward.

## Archived combined-chart log configuration

The workspace-builder settings below apply only to the deprecated combined
chart. New runner installs use `runner.log.level` or `runner.debugLogs`.

The workspace builder supports granular log level control via environment variables. Each module (indexers, enrichers, renderers, core) can be set independently, or you can toggle debug logging globally.

### Quick toggle

Enable debug logging for all workspace builder modules:

```console
helm upgrade my-runwhen runwhen-contrib/runwhen-local --version 0.8.1 \
  --set workspaceBuilder.debugLogs=true
```

This sets `DEBUG_LOGGING=true`, which overrides all per-module levels to `DEBUG`.

### Per-module log levels

For finer control, use `workspaceBuilder.extraEnv` to set specific modules. All values default to `INFO`.

```yaml
workspaceBuilder:
  extraEnv:
    - name: LOG_LEVEL_ROOT
      value: "INFO"
    - name: LOG_LEVEL_INDEXERS
      value: "DEBUG"
    - name: LOG_LEVEL_ENRICHERS
      value: "DEBUG"
    - name: LOG_LEVEL_RENDERERS
      value: "INFO"
    - name: LOG_LEVEL_WORKSPACE_BUILDER
      value: "INFO"
```

Available variables:

| Variable | Controls | Default |
|---|---|---|
| `LOG_LEVEL_ROOT` | All modules (fallback) | `INFO` |
| `LOG_LEVEL_INDEXERS` | Resource discovery indexers | `LOG_LEVEL_ROOT` |
| `LOG_LEVEL_ENRICHERS` | Resource enrichment | `LOG_LEVEL_ROOT` |
| `LOG_LEVEL_RENDERERS` | Output rendering | `LOG_LEVEL_ROOT` |
| `LOG_LEVEL_WORKSPACE_BUILDER` | Workspace builder core | `LOG_LEVEL_ROOT` |
| `LOG_FORMAT` | Console output: `json` or `simple` | `json` |
| `DEBUG_LOGGING` | Set all modules to `DEBUG` | `false` |

### Runner log level

Runner debug logging is controlled separately:

```yaml
runner:
  debugLogs: true    # sets RUNNER_LOG_LEVEL=DEBUG
  log:
    level: info      # default runner log level
```

## Security Scanning

Container images referenced by this chart are scanned for CRITICAL and HIGH vulnerabilities using [Trivy](https://trivy.dev/latest/) on every PR, on a schedule, and on-demand. Results are uploaded as workflow artifacts — review the latest scan in the [Trivy Scan for Critical Vulnerabilities](https://github.com/runwhen-contrib/helm-charts/actions/workflows/scanner.yaml) workflow runs.
