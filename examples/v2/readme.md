# Example: dashboard schema v2

[service.pkl](service.pkl) is the dashboard of the [v1 example](../v1), rebuilt
with dashboard schema v2 (`grafana/v2/Dashboard.pkl`, Grafana 13+). It shows:

- template variables: a Prometheus data source picker (`$datasource`) and a
  multi-value `$job` selector
- tabs: "Overview" and "Traffic"
- an auto grid on the "Overview" tab, which sizes the stat, gauge and text
  panels to fit the screen
- rows on the "Traffic" tab: one with a grid of time series and a heatmap, and a
  collapsed one with a table
- conditional rendering: the table is only shown when its query returns data
- panels written directly in the layout; rendering collects them into
  `spec.elements` and refers to them by name

[service.json](service.json) is the rendered output. The tests check that it is up
to date.

## Rendering

From the repository root:

```sh
pkl eval examples/v2/service.pkl > examples/v2/service.json
```

The output is the dashboard in `spec`, with `apiVersion`, `kind` and `metadata`
around it, as Grafana's dashboard API expects. `metadata.name`
(`example-service-v2`) is the dashboard's uid.

## Provisioning

Dashboards in schema v2 can only be provisioned through Grafana's dashboard API,
at `/apis/dashboard.grafana.app/v2/namespaces/<namespace>/dashboards`. The
namespace is `default` for the main organization of a self-hosted Grafana; on
Grafana Cloud, it is `stacks-<stack id>`.

The dashboard needs a Prometheus data source in Grafana; pick it with the
`$datasource` variable after loading the dashboard. It goes into the folder with
uid `services` (`metadata.folder` in `service.pkl`), which the script below
creates; remove that line to use the General folder.

Authenticate with a
[service account token](https://grafana.com/docs/grafana/latest/administration/service-accounts/)
that has the Editor role.

```sh
GRAFANA_URL=https://grafana.example.com
GRAFANA_TOKEN=glsa_...

curl -X PUT "$GRAFANA_URL/apis/folder.grafana.app/v1beta1/namespaces/default/folders/services" \
  -H "Authorization: Bearer $GRAFANA_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{"metadata": {"name": "services"}, "spec": {"title": "Services"}}'

curl -X PUT "$GRAFANA_URL/apis/dashboard.grafana.app/v2/namespaces/default/dashboards/example-service-v2" \
  -H "Authorization: Bearer $GRAFANA_TOKEN" \
  -H "Content-Type: application/json" \
  --data @examples/v2/service.json
```

- `PUT` to `.../dashboards/<name>` creates the dashboard, or replaces an
  existing one, including any changes made to it in the UI.
- Existing classic dashboards can be read through the same API; Grafana converts
  them to v2 on the fly.
