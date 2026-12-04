# runner

The supported Helm chart for a **workspace remote runner** and its bundled
OpenTelemetry collector. It deploys no workspace builder or discovery service.
Org runners stay in the platform chart; workspace hosted runners are
provisioned directly by the platform without this chart.

## Install

Use the complete install instructions supplied by the RunWhen workspace. They
create a registration Secret before installing the chart. For release
`runwhen-runner` in namespace `runwhen-runner`, the Secret is
`runwhen-runner-runner-registration-token`, with the token under key `token`.
Never put the registration token in Helm values.

```console
helm repo add runwhen-contrib https://runwhen-contrib.github.io/helm-charts
helm repo update
helm upgrade --install runwhen-runner runwhen-contrib/runner --version 0.1.3 \
  --namespace runwhen-runner --create-namespace --set runner.enabled=true
```

The token carries the workspace identity and runner-control address.
`workspaceName` and `runner.locationName` are not runner chart settings.
`runner.image` defaults to a published runner release; development images must
be explicit operator overrides.

## What it deploys

- **runner** — `Deployment`, `ServiceAccount` + `Role`/`RoleBinding`, relay and
  metrics `Service`s, and the runner `ConfigMap`.
- **opentelemetry-collector** — the bundled collector, enabled by
  `runner.otelCollector.enabled`. Set it to `false` only when an external
  collector with the expected configuration, address and permissions is
  provided. To disable this entire chart, set both `runner.enabled: false`
  and `runner.otelCollector.enabled: false`; disabling only the runner leaves
  the dependency enabled without its parent-managed ConfigMap and account.

## Runner configuration comes from the platform

The runner reads `{prefix}runner-registration-token`, registers once, and
persists its credentials in `{prefix}runner-creds`. The platform supplies its
runtime configuration:

- `runner-control` address comes from the registration token's
  `runner_control_addr` claim or persisted credentials. `runner.controlAddr`
  is an explicit override.
- The platform supplies the PAPI URL and runtime configuration for worker and
  task pods, including secret access and the MCP stream address.
- The runner owns the collector's `data.relay` configuration, including
  telemetry destinations and worker scrape jobs. Helm preserves an existing
  runner-written relay configuration on upgrade. An offline `helm template`
  cannot read that existing ConfigMap and shows the bootstrap configuration.

The bootstrap collector accepts OTLP metrics and uses the `debug` exporter
until the runner configures it. `runner.metrics.url` still sets the runner's
`metricsAddr`, but does not configure the collector's exporters.
`runner.metrics.otlp.*`, `runner.metrics.mtls.*` and logs destination settings
are retained values, not collector destination configuration. Configure onward
telemetry destinations through the platform.

`runner.logs.otlp.enabled` defaults to `true` and enables log environment
variables on the runner. It is independent of the metrics switch; the runner
must configure the collector's logs pipeline before logs can be forwarded.
`runner.codeCollections` remains a chart value for worker configuration.

## Multi-release naming

`{prefix}` is the release name truncated to 32 characters, with trailing dashes
removed, followed by `-`. For example, release `runwhen-runner` uses prefix
`runwhen-runner-`. The chart passes it as `RUNNER_RESOURCE_PREFIX`; registration
and credentials Secrets must use the same prefix. Multiple releases can share
a namespace. Choose release names with different first 32 characters.

`fullnameOverride` sets Deployment/Service/runner ConfigMap names independently
of the resource prefix. `runner.serviceAccount.name` can preserve a pre-existing
service account identity.

## Migrating from runwhen-local

`runwhen-local` 0.8.1 is the final deprecated combined chart. Standalone
[RunWhen Local Docker and MCP discovery](https://github.com/runwhen-contrib/runwhen-local)
remain supported. A Kubernetes discovery-only chart is a separate product
question; this runner chart does not replace workspace-builder discovery.

Before changing an existing Helm release:

1. Record the current release name, namespace, rendered resource names,
   `RUNNER_RESOURCE_PREFIX`, registration/credentials Secret names and service
   account identity. Back up any discovery configuration and identify workloads
   that depend on builder-generated kubeconfigs or uploads.
2. Keep the release name and namespace. Render `runner` with the same runner
   image, control address, environment, workload identity, runtime configuration
   and telemetry requirements. Use `fullnameOverride`,
   `runner.configMap.name` and `runner.serviceAccount.name` where needed to
   preserve existing names. Compare the complete old/new resource inventory.
3. Verify the new release-derived prefix matches the installed runner's prefix
   before upgrading. If it differs, arrange an explicit credential/registration
   migration with the operator first. Never silently register a second runner
   identity or rely on an unprefixed Secret fallback.
4. Remove builder-only values only after replacing any required discovery,
   kubeconfig and upload behavior. Review collector changes: the dedicated
   runner chart uses runtime-owned relay configuration rather than the combined
   chart's Helm-generated exporter configuration.
5. Upgrade the existing release to the pinned runner chart, then verify the
   same runner identity reconnects, task execution works and telemetry arrives.
   Keep the previous values/chart version available for an operator rollback.
