# github-actions-demo

A minimal Python project used as a playground for exploring distinct GitHub Actions
patterns — one workflow at a time, added incrementally under `.github/workflows/`.

## Project layout

```
.
├── hello.py            # the "app" under test/build/deploy
├── tests/
│   └── test_hello.py   # pytest unit test
├── requirements.txt
└── .github/
    └── workflows/       # each file demos a different Actions concept
```

## Run locally

```bash
pip install -r requirements.txt
python hello.py
pytest
```

## Workflow log

Track what each workflow demonstrates as you add them:

| Workflow file | Demonstrates |
|---|---|
| `lint.yml` | PR-triggered lint job (ruff), least-privilege `permissions`, SHA-pinned actions |
| `docker-build.yml` | buildx, GHA layer caching, pushing to GHCR with the built-in `GITHUB_TOKEN` |
| `trivy-scan.yml` | Filesystem vuln scan, SARIF upload to the repo's Security tab |
| `reusable-python-tests.yml` + `ci-call-reusable.yml` | Reusable workflow (`workflow_call`) fanned out across a version matrix |
| `oidc-azure-login.yml` | Federated OIDC auth to Azure - no client secret stored in GitHub |
