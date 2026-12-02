# pkl-grafana

Grafana dashboard definitions in [Pkl](https://pkl-lang.org).

The package contains a template for each of Grafana's dashboard formats:

- `v1/Dashboard.pkl`: the classic dashboard JSON model, as accepted by Grafana's
  `/api/dashboards` HTTP API and by file provisioning.
- `v2/Dashboard.pkl`: dashboard schema v2 (Grafana 13+), as accepted by the
  `/apis/dashboard.grafana.app/v2/namespaces/<namespace>/dashboards` HTTP API.

A dashboard is a Pkl module that amends one of them. Evaluating it renders the
JSON to send to Grafana:

```sh
pkl eval my-dashboard.pkl > my-dashboard.json
```

See [examples/](examples) for complete dashboards.

## Usage

- Direct: amend the template by its package URI.

  ```pkl
  amends "package://pkg.crashbox.io/pkl-grafana/grafana@0.1.0#/v1/Dashboard.pkl"

  uid = "my-service"
  title = "My Service"

  panels {
    new TimeSeriesPanel {
      title = "Requests"
      datasource = new Prometheus { uid = "prometheus" }
      targets {
        new PrometheusTarget { expr = "sum(rate(http_requests_total[5m]))" }
      }
      fieldConfig { defaults { unit = "reqps" } }
    }
  }
  ```

- As a dependency: declare the package in your `PklProject`, run
  `pkl project resolve`, and refer to it as `@grafana`.

  ```pkl
  // PklProject
  amends "pkl:Project"

  dependencies {
    ["grafana"] { uri = "package://pkg.crashbox.io/pkl-grafana/grafana@0.1.0" }
  }
  ```

  ```pkl
  // my-dashboard.pkl
  amends "@grafana/v2/Dashboard.pkl"

  metadata { name = "my-service" }

  spec {
    title = "My Service"
    layout {
      items {
        new TimeSeriesPanel {
          title = "Requests"
          data {
            queries {
              new PrometheusQuery {
                datasource { name = "prometheus" }
                expr = "sum(rate(http_requests_total[5m]))"
              }
            }
          }
          fieldConfig { defaults { unit = "reqps" } }
        }
      }
    }
  }
  ```

Panels are laid out, and given ids and query refIds, automatically when
rendering. Details are in the doc comments at the top of each template.

## Development

```sh
cd grafana && pkl test  # run the tests
scripts/release         # publish the version set in grafana/PklProject
```
