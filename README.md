# grafana-dashboards

The homelab Grafana's dashboards, synced by Grafana Git Sync. Grafana reads
`Dashboards/` from `main` as its source: each directory is a Grafana folder
and each JSON file a dashboard or folder resource. Dashboards in these folders
cannot be saved through the Grafana API; a change is a commit here.

## What writes here

- **Grafana.** Saving, creating or deleting a dashboard in a synced folder
  opens a pull request from a Grafana branch (`dashboard/…`, `import/…`,
  `bulk-delete/…`). Grafana signs its commits, and the pull request is
  squash-merged like any other.
- **Hand-written changes**, on a branch, as a pull request.

`main` accepts only signed commits through a pull request.

## Layout

| Path | Holds |
| --- | --- |
| `Dashboards/<folder>/…/<name>.json` | a dashboard (`dashboard.grafana.app`) |
| `Dashboards/<folder>/…/_folder.json` | the folder's UID and title (`folder.grafana.app`) |
| `LICENSES/` | the license texts of the upstream projects whose dashboards were adapted |

## Checks

CI (`.github/workflows/ci.yaml`) runs on every pull request to `main`, every
push to `main`, and weekly. It runs, once each:

- gitleaks over the full history;
- `scripts/check-dashboards.py`, the rules Grafana needs and a linter cannot
  express: only JSON files (and README files) under `Dashboards/`, each a
  JSON object that is a Dashboard or a Folder resource, Folders only in
  `_folder.json`, a non-empty `metadata.name` unique within its kind, a
  non-empty `spec.title`, a `_folder.json` in every directory, and at least
  one dashboard;
- `yamllint --strict` (`.yamllint.yaml` checks mistakes, not style);
- the pre-commit hooks: workflow and Dependabot schemas, actionlint, and two
  private-key and secret scanners.

`CI` is a required status check on `main`, so a red run blocks the merge of
Grafana's pull requests too.

To run the checks locally:

```sh
python3 -m venv .venv
.venv/bin/pip install -r ci/requirements.txt
PATH="$PWD/.venv/bin:$PATH"
python3 scripts/check-dashboards.py
yamllint --strict .
pre-commit run --all-files
pre-commit install
```

`pre-commit install` also installs the pre-push gitleaks hook, which scans
the commits being pushed.

## Licenses

The files in this repository are under the [BSD 3-Clause license](LICENSE),
except the dashboards adapted from published dashboards, which keep their
upstream license. Each was changed for this repository after it was copied;
its upstream license text, with the upstream copyright notice, is in
`LICENSES/`:

| Dashboard | Adapted from | License | License text |
| --- | --- | --- | --- |
| `OS/Node Exporter Full.json`, `OS/Node Geom Exporter FreeBSD.json` | [rfmoz/grafana-dashboards](https://github.com/rfmoz/grafana-dashboards) | Apache 2.0 | [`LICENSES/rfmoz-grafana-dashboards.txt`](LICENSES/rfmoz-grafana-dashboards.txt) |
| `Applications/Prometheus.json` | [dotdc/grafana-dashboards-kubernetes](https://github.com/dotdc/grafana-dashboards-kubernetes) | Apache 2.0 | [`LICENSES/dotdc-grafana-dashboards-kubernetes.txt`](LICENSES/dotdc-grafana-dashboards-kubernetes.txt) |
| `Applications/Tailscale : Overview.json`, `OS/tailscale-overview.json` | tailscale-mixin in [adinhodovic/tailscale-exporter](https://github.com/adinhodovic/tailscale-exporter) | Apache 2.0 | [`LICENSES/adinhodovic-tailscale-exporter.txt`](LICENSES/adinhodovic-tailscale-exporter.txt) |
| `OS/FreeBSD gstat_exporter.json` | [tykling/gstat_exporter](https://github.com/tykling/gstat_exporter) | BSD 3-Clause | [`LICENSES/tykling-gstat_exporter.txt`](LICENSES/tykling-gstat_exporter.txt) |
| `Hardware/UniFi/` | [unpoller/dashboards](https://github.com/unpoller/dashboards) | MIT | [`LICENSES/unpoller-dashboards.txt`](LICENSES/unpoller-dashboards.txt) |
| `Applications/Mimir : Overview.json` | mimir-mixin in [grafana/mimir](https://github.com/grafana/mimir) (`operations/`), which descends from the cortex-mixin in [grafana/cortex-jsonnet](https://github.com/grafana/cortex-jsonnet) | Apache 2.0 | [`LICENSES/grafana-cortex-jsonnet.txt`](LICENSES/grafana-cortex-jsonnet.txt) |

Every other dashboard was written for this repository and is under the BSD
3-Clause license. Dashboards copied from
[grafana.com](https://grafana.com/grafana/dashboards/), whose terms give no
license to redistribute them, were replaced on 2026-12-05 by dashboards
written from the metrics and logs this account collects.
