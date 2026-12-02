# Example: classic dashboard (v1)

[service.pkl](service.pkl) defines a dashboard for an HTTP service monitored with
Prometheus, using the classic dashboard JSON model (`grafana/v1/Dashboard.pkl`).
It shows:

- template variables: a Prometheus data source picker (`$datasource`) and a
  multi-value `$job` selector
- stat, gauge and text panels sized with `width`/`height` and laid out
  automatically
- a "Traffic" row with time series and a heatmap of a Prometheus histogram
- a collapsed "Details" row with a table, value mappings and a transformation
- thresholds, units, legend options and a field override

[service.json](service.json) is the rendered output. The tests check that it is up
to date.

## Rendering

From the repository root:

```sh
pkl eval examples/v1/service.pkl > examples/v1/service.json
```

## Provisioning

The dashboard needs a Prometheus data source in Grafana; pick it with the
`$datasource` variable after loading the dashboard. The dashboard's `uid`
(`example-service`) identifies it, so provisioning it again updates it instead
of creating a copy.

### HTTP API

Send the dashboard to Grafana's dashboard API, wrapped in an object that names it
and says which folder to put it in. Authenticate with a
[service account token](https://grafana.com/docs/grafana/latest/administration/service-accounts/)
that has the Editor role.

```sh
GRAFANA_URL=https://grafana.example.com
GRAFANA_TOKEN=glsa_...

curl -X PUT "$GRAFANA_URL/apis/folder.grafana.app/v1beta1/namespaces/default/folders/services" \
  -H "Authorization: Bearer $GRAFANA_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{"metadata": {"name": "services"}, "spec": {"title": "Services"}}'

jq '{metadata: {name: .uid, annotations: {"grafana.app/folder": "services"}}, spec: .}' \
  examples/v1/service.json |
curl -X PUT "$GRAFANA_URL/apis/dashboard.grafana.app/v1beta1/namespaces/default/dashboards/example-service" \
  -H "Authorization: Bearer $GRAFANA_TOKEN" \
  -H "Content-Type: application/json" \
  --data @-
```

- The namespace is `default` for the main organization of a self-hosted Grafana;
  on Grafana Cloud, it is `stacks-<stack id>`.
- `PUT` to `.../folders/<uid>` and `.../dashboards/<uid>` creates the folder or
  dashboard, or replaces an existing one, including any changes made to it in
  the UI.
- Leave out the folder request and the `grafana.app/folder` annotation to use
  the General folder.

### Files

Grafana can also load dashboards from a directory on the Grafana server. Add a
provider, for example `/etc/grafana/provisioning/dashboards/pkl.yaml`:

```yaml
apiVersion: 1
providers:
  - name: pkl
    folder: Services
    type: file
    allowUiUpdates: false
    options:
      path: /var/lib/grafana/dashboards/pkl
```

and copy the rendered JSON into that directory:

```sh
cp examples/v1/service.json /var/lib/grafana/dashboards/pkl/
```

Grafana picks up new and changed files on its own, and removes a dashboard when
its file is deleted. With `allowUiUpdates: false`, the dashboard can't be
changed in the UI, so it always matches the file.
