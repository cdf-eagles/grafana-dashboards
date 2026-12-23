# grafana-dashboards

[![CI](https://github.com/cdf-eagles/grafana-dashboards/actions/workflows/ci.yaml/badge.svg)](https://github.com/cdf-eagles/grafana-dashboards/actions/workflows/ci.yaml)
[![License](https://img.shields.io/github/license/cdf-eagles/grafana-dashboards)](LICENSE)

The homelab Grafana's dashboards. Grafana Git Sync reads `Dashboards/` from
`main`: each directory is a Grafana folder, and each JavaScript Object Notation
(JSON) file a dashboard or folder.

## Change a dashboard

- **In Grafana:** save, create, or delete it in a synced folder. Grafana opens a
  pull request from its own branch.
- **By hand:** open a pull request. See [Contributing](CONTRIBUTING.md) for the
  layout and the checks.

The Grafana application programming interface (API) cannot save dashboards in
these folders.

## Licenses

The files in this repository are under the [BSD 3-Clause license](LICENSE),
except the dashboards below, which keep their upstream license. Each was changed
after it was copied. `LICENSES/` holds the upstream license texts and copyright
notices.

| Dashboard | Adapted from | License | License text |
| --- | --- | --- | --- |
| `OS/Node Exporter Full.json`, `OS/Node Geom Exporter FreeBSD.json` | [rfmoz/grafana-dashboards](https://github.com/rfmoz/grafana-dashboards) | Apache 2.0 | [`LICENSES/rfmoz-grafana-dashboards.txt`](LICENSES/rfmoz-grafana-dashboards.txt) |
| `Applications/Prometheus.json` | [dotdc/grafana-dashboards-kubernetes](https://github.com/dotdc/grafana-dashboards-kubernetes) | Apache 2.0 | [`LICENSES/dotdc-grafana-dashboards-kubernetes.txt`](LICENSES/dotdc-grafana-dashboards-kubernetes.txt) |
| `Applications/Tailscale : Overview.json`, `OS/tailscale-overview.json` | tailscale-mixin in [adinhodovic/tailscale-exporter](https://github.com/adinhodovic/tailscale-exporter) | Apache 2.0 | [`LICENSES/adinhodovic-tailscale-exporter.txt`](LICENSES/adinhodovic-tailscale-exporter.txt) |
| `OS/FreeBSD gstat_exporter.json` | [tykling/gstat_exporter](https://github.com/tykling/gstat_exporter) | BSD 3-Clause | [`LICENSES/tykling-gstat_exporter.txt`](LICENSES/tykling-gstat_exporter.txt) |
| `Hardware/UniFi/` | [unpoller/dashboards](https://github.com/unpoller/dashboards) | MIT | [`LICENSES/unpoller-dashboards.txt`](LICENSES/unpoller-dashboards.txt) |
| `Applications/Mimir : Overview.json` | mimir-mixin in [grafana/mimir](https://github.com/grafana/mimir) (`operations/`), which descends from the cortex-mixin in [grafana/cortex-jsonnet](https://github.com/grafana/cortex-jsonnet) | Apache 2.0 | [`LICENSES/grafana-cortex-jsonnet.txt`](LICENSES/grafana-cortex-jsonnet.txt) |

Every other dashboard was written for this repository.
