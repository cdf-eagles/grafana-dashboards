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

Under `Dashboards/`, only `.json` and `README.md` files are allowed. File and
directory names may hold only letters, digits, spaces, `_`, `.`, and `-`, and may
not start with a dot: Grafana ignores any other path. Each `.json` file needs a
`spec.title` and a `metadata.name` that no other dashboard, or no other folder,
uses.

## Checks

```sh
export PIP_UPLOADED_PRIOR_TO=P7D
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

### Package cooldown

CI installs no Python package released less than seven days ago
(`PIP_UPLOADED_PRIOR_TO` in `ci.yaml`), and Dependabot's version updates wait the
same seven days.

Its security updates do not wait, so CI fails on one for a Python package until
the release is seven days old. To merge it sooner, push a commit to its branch
that sets `PIP_UPLOADED_PRIOR_TO` to `P0D` in `ci.yaml`, and restore `P7D` once
the release is seven days old.
