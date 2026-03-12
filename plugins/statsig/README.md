# Statsig Plugin

This plugin packages the public Statsig app integration together with the
publicly available Statsig skills from
`https://github.com/statsig-io/agent-skills`.

Bundled skills:

- `statsig`
- `statsig-dashboard`
- `statsig-create-cloud-metric`

The plugin remains app-backed through `.app.json`. The bundled skills are
vendored from the public Statsig agent-skills repo so the plugin only includes
publicly available skill content.
