# LedgerFlux: notes for coding agents

Python 3.12 market-data pipeline: Coinbase WebSocket → ingestor → NATS JetStream → normalizers →
snapshotters → PostgreSQL, with a FastAPI gateway. Services are in `services/`
(`common`, `ingestor`, `normalizer`, `snapshotter`, `gateway`), tests in `tests/unit`.
Read `README.md` for the architecture. The `k8s/` manifests are deployed with skaffold.

## Environment

Dependencies are managed with `uv` (Python 3.12, see `.python-version`). Run `uv sync` once
(`make install` does the same plus a check), then call tools through `uv run`.
If `uv sync` cannot reach PyPI, report that instead of working around it.

## Build, test, lint

Before you finish, run what CI runs:

```bash
uv run ruff check .
uv run ruff format --check .
uv run mypy --strict services/
uv run pytest tests/unit
```

Use `pytest` directly. Do **not** use `make test`, which opens a browser. `pytest.ini` turns
warnings into errors and sets a 10 second per-test timeout. Fix formatting with `uv run ruff format <files>`.
Add or update unit tests in `tests/unit/<service>/` for any behavior you change.

## What you cannot run here

- **The cluster** (`make up`, minikube, kind, skaffold, `kubectl`). Check manifests by reading
  them and, where possible, with a YAML parse. Say in your final message that they were not deployed.
- **Integration tests** (`-m integration`) need NATS and PostgreSQL, which are not in the sandbox.
  If you change code that talks to either, say that the integration tests did not run.
- **Grafana, Prometheus and the live Coinbase feed.**

## Conventions

- `snake_case` for files and identifiers. Type annotations are required: `mypy --strict` runs on `services/`.
- Do not add dependencies (`pyproject.toml`, `uv.lock`) unless the task says so.
- Cratchet (the C++ ingestor) follows a contract with this repo's NATS subjects and message shapes.
  Do not change subject names or message fields unless the task says so.

## Scope

Do only what the task card says. Do not change `.github/` unless the card names it. If a task
seems to need a change outside its scope, stop and report instead of making it.

## Working rules

- Work on your assigned branch; never touch `main`. You have no git credentials, so do not
  try to push. Commit your work and stop.
- Keep changes small and focused. Do not reformat files you are not otherwise changing.
- If tests fail for reasons unrelated to your change, report that rather than "fixing" them.
