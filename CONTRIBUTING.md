# Contributing

`main` accepts only signed commits through a pull request, which is squash
merged. That includes the pull requests Grafana opens (`dashboard/…`,
`import/…`, and `bulk-delete/…` branches).

Do not copy dashboards from
[grafana.com](https://grafana.com/grafana/dashboards/): its terms give no license
to redistribute them. For a dashboard adapted from elsewhere, add its license
text to `LICENSES/` and a row to the [README's table](README.md#licenses).

## Layout

| Path | Holds |
| --- | --- |
| `Dashboards/<folder>/…/<name>.json` | A dashboard (`dashboard.grafana.app`) |
| `Dashboards/<folder>/…/_folder.json` | The folder's unique identifier and title (`folder.grafana.app`); every directory needs one |
| `LICENSES/` | License texts of the adapted dashboards |

Under `Dashboards/`, only `.json` and `README.md` files are allowed. Each `.json`
file needs a `spec.title` and a `metadata.name` that no other dashboard, or no
other folder, uses.

## Checks

The pre-push hook needs gitleaks (`brew install gitleaks`).

```sh
python3 -m venv .venv
.venv/bin/pip install -r ci/requirements.txt
export PATH="$PWD/.venv/bin:$PATH"
python3 scripts/check-dashboards.py
yamllint --strict .
pre-commit run --all-files
pre-commit install
```

## Continuous integration

The continuous integration (CI) workflow, `.github/workflows/ci.yaml`, runs on
pull requests to `main`, pushes to `main`, weekly, and by hand.

| Job | Does |
| --- | --- |
| CI | The checks above, and gitleaks over the full history. Must pass before any merge, Grafana's pull requests included |
| Tool drift | Weekly; opens an issue when gitleaks or Python is behind |

Dependabot updates `ci/requirements.txt`, the pre-commit hooks, and the actions.
Update gitleaks (version and checksum) and Python by hand in `ci.yaml`.
