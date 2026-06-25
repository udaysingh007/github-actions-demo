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
| _(none yet)_ | |
