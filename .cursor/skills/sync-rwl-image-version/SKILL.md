---
name: sync-rwl-image-version
description: >-
  Explain the frozen runwhen-local chart when asked to sync its image version.
  The chart is deprecated; do not bump it for new RunWhen Local releases.
---

# RunWhen Local chart is frozen

`charts/runwhen-local` 0.8.1 is the final deprecation release. Do not update its
chart version, appVersion, workspace-builder image defaults or dependencies for
new RunWhen Local image releases. The final deprecation package is published
once by a maintainer; the release workflow handles only `charts/runner`.

Standalone RunWhen Local Docker and MCP discovery remain supported in
[runwhen-contrib/runwhen-local](https://github.com/runwhen-contrib/runwhen-local).
Use that project's release guidance for standalone images.

For workspace remote runners, use `charts/runner` and its separate runner image
release. Do not tie the runner image or appVersion to RunWhen Local releases,
and do not make development `v13-next-*` tags the public chart default.
