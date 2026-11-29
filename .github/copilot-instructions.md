# Copilot Instructions

## Repository Scope

This repository deploys LiteLLM Proxy as a Docker Compose stack. It is not an application source tree.

- `config.yaml`: LiteLLM model inventory, routing, fallback chains, and general settings.
- `docker-compose.yml`: LiteLLM, PostgreSQL, Prometheus, and Grafana services on `litellm-network`.
- `scripts/`: Python configuration validation, database backup/restore utilities, and the `hlm` CLI.
- `tests/`: stdlib `unittest` tests for `scripts/validate_config.py`.
- `collections/bruno/` and `collections/postman/`: live API test collections.
- `monitoring/`: Prometheus and Grafana provisioning.
- `tunnels/`: optional Cloudflare, ngrok, Tailscale, and port-forwarding overlays.
- `site/` and `docs/`: static documentation and integration material.

The deployed image is `ghcr.io/berriai/litellm:main-v1.82.3`. The gateway listens on port 4000 and PostgreSQL stores virtual keys, budgets, and usage.

## Build, Test, and Lint

No application build or package install step is required.

Initialize local environment configuration once:

```bash
cp .env.example .env
```

Main local check:

```bash
make test
```

`make test` runs `bash scripts/test_hlm.sh` and `python3 -m unittest discover -s tests`.

Run one Python test class or method by name:

```bash
python3 -m unittest discover -s tests -k <name_substring>
python3 -m unittest tests.test_validate_config.TestValidateConfig.test_valid_config_with_example_env
```

Run configuration validation:

```bash
make validate
python3 scripts/validate_config.py
python3 scripts/validate_config.py --strict
python3 scripts/validate_config.py --env .env.example --strict
python3 scripts/validate_config.py --json
```

Run the full lint entry point:

```bash
make lint
```

Useful focused checks:

```bash
bash scripts/test_hlm.sh
bash -n quickstart.sh
bash -n scripts/hlm
bash -n scripts/backup_db.sh
bash -n scripts/restore_db.sh
ruff check scripts/validate_config.py
yamllint -c .yamllint.yml .
docker compose config
```

Live-stack checks:

```bash
docker compose up -d
make health
make test-models
make test-api
curl http://localhost:4000/health/readiness
```

`make test-api` uses the Bruno collection and requires the stack on `localhost:4000`. The default Local environment uses the placeholder master key from `.env.example`.

CI uses Python 3.11 and runs YAML lint, Ruff, config validation, Bash syntax checks, `hlm` tests, stdlib unit tests with coverage, JSON validation, Markdown relative-link checks, `docker compose config`, and an ephemeral LiteLLM/Bruno smoke test.

## Architecture

The stack consists of four Compose services:

- `litellm` mounts `config.yaml`, connects to PostgreSQL, exposes the OpenAI-compatible API on port 4000, and serves `/metrics` and the admin UI.
- `db` is PostgreSQL 16.8 and is only exposed on the internal `litellm-network`; it is never published to the host.
- `prometheus` scrapes `litellm:4000/metrics`.
- `grafana` reads the Prometheus datasource and exposes its UI on host port 3001.

Service ports bind to `127.0.0.1` by default. PostgreSQL data and Grafana data persist in Docker volumes. `STORE_MODEL_IN_DB=True` is set for LiteLLM.

Model provider credentials stay in environment variables. The Compose file maps `MASTER_KEY` to LiteLLM's `LITELLM_MASTER_KEY`; database settings map to `DATABASE_URL`.

`scripts/hlm` is the operational wrapper for lifecycle, health, validation, backups, restores, API tests, and `dsh`. It resolves symlinks and changes to the repository root.

## Configuration Conventions

- Keep all secrets in `.env` or `.env.example` placeholders. Never add real credentials to YAML, Compose, scripts, documentation, tests, or commits.
- `.env` is gitignored. Use `.env.example` as the CI and placeholder-only template.
- Credential files and database dumps must remain owner-only.
- New model entries require `model_name`, `litellm_params.model`, and secret references in `api_key: os.environ/KEY_NAME` form.
- Use LiteLLM provider prefixes such as `openai/`, `anthropic/`, `gemini/`, `groq/`, `ollama/`, or `azure/`.
- Keep `router_settings.fallbacks` targets synchronized with `model_list.model_name`. The validator rejects fallback targets that do not exist.
- Use `host.docker.internal` for host-running local servers: Ollama, LM Studio, vLLM, and LocalAI.
- Preserve localhost bindings unless external access is explicitly requested.
- `make clean` and `docker compose down -v` delete persistent PostgreSQL and Grafana volumes. Take a backup before destructive restore or volume operations.

## Script and Documentation Conventions

- Shell scripts use Bash with `set -euo pipefail` and must pass `bash -n`.
- Python utilities use the standard library unless optional PyYAML is available. `scripts/validate_config.py` includes a fallback YAML parser.
- Python tests insert `scripts/` into `sys.path`; this repository does not use pytest or package metadata.
- YAML uses 2-space indentation and Markdown uses GFM.
- Commit messages use Conventional Commits.
- Release Please manages versions in `scripts/hlm`, `site/index.html`, `CHANGELOG.md`, and `.release-please-manifest.json`.
- Keep internal Markdown links resolvable. CI scans relative links across Markdown files.
- Database backup scripts support `.sql` and `.sql.gz` archives. Use `make backup`; restore with `make restore FILE=<path>` and confirm before replacing database state.
