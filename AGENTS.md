# AGENTS.md

Guidance for coding agents working in this repository.

## What this repo is

This is not an application source tree. It is a self-hosted deployment of the
**LiteLLM Proxy** (`ghcr.io/berriai/litellm:main-v1.82.3`, OpenAI-compatible
gateway on port 4000) with PostgreSQL 16.8, Prometheus, and Grafana, wired
together with Docker Compose. The only first-party code is:

- `config.yaml` - LiteLLM model list, router fallbacks, general settings
- `docker-compose.yml` - services `litellm`, `db`, `prometheus`, `grafana` on network `litellm-network`
- `scripts/` - bash + Python utilities, including the `hlm` CLI (`scripts/hlm`)
- `tests/` - stdlib `unittest` tests for `scripts/validate_config.py` (no pytest, no package metadata)

## Verification commands

- `make test` - `bash scripts/test_hlm.sh` then `python3 -m unittest discover -s tests`. No Docker, no running stack needed. This is the main check.
- Single Python test: `python3 -m unittest discover -s tests -k <name_substring>`.
- Single hlm check: `bash scripts/test_hlm.sh` (all hlm checks together; no per-test filter).
- `make validate` - `python3 scripts/validate_config.py`. Validates `config.yaml`, checks every `router_settings.fallbacks` target exists in `model_list`, audits `os.environ/KEY` refs against `.env`, then OS env (uses `.env.example` if `.env` is missing; `--env` overrides). Exits 0 with warnings unless `--strict`. Extra flags: `--strict`, `--json`, `--quiet`, `--config`, `--env`. Also `python3 scripts/validate_config.py --env .env.example --strict` (CI + pre-commit use `.env.example`).
- `make lint` - `pre-commit run --all-files` (`.pre-commit-config.yaml`: whitespace/EOF, check-yaml/json, yamllint `.yamllint.yml`, shellcheck `-e SC1091`, ruff `--fix`, ruff-format, hlm tests, config validation; pinned hook versions, not the local ruff). Falls back to `python3 scripts/validate_config.py` if `pre-commit` is not installed. `ruff check scripts/validate_config.py` is what CI runs directly; there is no ruff config file.
- NOTE: `make lint` currently exits non-zero on a clean tree. Hooks auto-fix in place (whitespace, EOF, ruff-format reformats `scripts/validate_config.py`, re-run after; check `git diff`) and shellcheck still reports issues in `completions/hlm.bash`/`completions/hlm.zsh`. `make validate` and `make test` are clean. CI (`.github/workflows/ci.yml`, Python 3.11) does NOT run `make lint`; it runs yamllint, `ruff check scripts/validate_config.py`, the config validator, `bash -n`, `scripts/test_hlm.sh`, `python3 -m coverage run -m unittest discover -s tests`, JSON checks, a markdown relative-link check over all `**/*.md`, `docker compose config` after `cp .env.example .env`, and a Bruno smoke test.
- `make test-api` - Bruno tests in `collections/bruno` (`bru run --env Local`, or `npx @usebruno/cli`). Needs the live stack on `localhost:4000`; Local env `master_key` = `sk-your-secure-and-long-master-key-here`, matching `.env.example`. Not part of `make test`.
- `make test-models`, `make health`, `make logs*`, `make backup`, `make restore` need a running stack. Readiness: `curl http://localhost:4000/health/readiness`.
- `make doctor` = `scripts/hlm doctor`; `make help` is the default target; `make dsh`, `make quickstart`, `make install-cli` exist.

Shell scripts use `set -euo pipefail`; syntax-check with `bash -n <script>`. Python is stdlib-only plus optional PyYAML (`scripts/validate_config.py` has a pure-Python fallback YAML parser when `yaml` cannot be imported). Python tests insert `scripts/` into `sys.path`. Local env: `.venv` (Python 3.14 here); `python3` is used by the Makefile; CI uses 3.11, devcontainer `.devcontainer` uses 3.12 with docker-in-docker + node. No install step for the scripts; devcontainer runs `pip install pyyaml yamllint ruff`.

## config.yaml conventions

- New models go in `model_list` with `model_name`, `litellm_params.model`, and `api_key: os.environ/KEY_NAME` (secrets via env indirection, never inline). Provider format is `provider/model`, e.g. `openai/gpt-4o`, `anthropic/...`, `gemini/...`, `groq/...`, `ollama/...`.
- Keep fallback targets in sync: `router_settings.fallbacks` entries like `- gpt-4o: ["gemini-2.0-flash", "claude-3-5-sonnet"]` must reference existing `model_name`s (`num_retries`, `timeout` siblings). `make validate` catches breakage.
- `general_settings.master_key` is `os.environ/MASTER_KEY`; `json_logs: true`; `prometheus: true`. Container command is `--config /app/config.yaml --port 4000`; `./config.yaml` is mounted at `/app/config.yaml`. `STORE_MODEL_IN_DB=True`. `.env` is passed via `env_file` with `required: false`.
- Env keys read via `os.environ/...` must exist in `.env` (template `.env.example`). `MASTER_KEY` becomes `LITELLM_MASTER_KEY` in compose. Local servers use `host.docker.internal` (`OLLAMA_API_BASE`, `LMSTUDIO_API_BASE`, `VLLM_API_BASE`, `LOCALAI_API_BASE`). Postgres `DATABASE_URL` defaults to `postgresql://$POSTGRES_USER:$POSTGRES_PASSWORD@db:5432/$POSTGRES_DB`. Placeholder-looking values (`your_`, `_here`, `changeme`, `example`, ...) are flagged by the validator; `is_placeholder_value` is substring-based.

## Environment and secrets

- `.env` is gitignored (`.gitignore` ignores `.env`, `.env.*`, keeps `!.env.example`); `cp .env.example .env`. Never commit `.env`. Credential files are `0600`, backups `umask 077`. `.env` is `source`d (`set -a`) by `scripts/backup_db.sh`/`restore_db.sh`. `.env.example` stays placeholder-only.
- No app code needs building; nothing codegens. `backups/`, `.venv/`, `__pycache__` are ignored. `.run/` holds IDE run configs. `site/` is the static GitHub Pages site; `pages.yml` deploys `./site` but only triggers on `docs/**` or `pages.yml` changes (not `site/` changes).

## Stack operations

- `docker compose up -d` / `make up`; `make down`, `make restart`, `make build`, `make ps`. Service names `litellm`, `db`, `prometheus`, `grafana`; `docker compose logs -f litellm`.
- Ports bind `127.0.0.1` by default (`LITELLM_HOST`, `PROMETHEUS_HOST`, `GRAFANA_HOST`); set `0.0.0.0` explicitly for LAN. LiteLLM `4000`, Prometheus `9090`, Grafana `3001` (admin/admin default); LiteLLM UI `http://localhost:4000/ui` with `MASTER_KEY`; `/metrics`. Postgres `5432` is never published to host; DB on internal network only. Auth header `Authorization: Bearer $MASTER_KEY`.
- `make clean` = `docker compose down -v` DELETES the `postgres_data` volume (all keys/spend). `make restore FILE=...` = `scripts/restore_db.sh` (asks for confirmation unless `-f`; `make restore` does not pass `-f`; restores `.sql`/`.sql.gz`; needs `litellm-db` container running). `make backup` -> `backups/*.sql.gz`, `scripts/backup_db.sh [-d DIR] [-k N] [-q] [--no-compress]`, default keep 10. Take a backup before restoring. `.sql.gz` backups are binary.

## hlm CLI

- `scripts/hlm <cmd>`; `make install-cli` symlinks to `~/.local/bin/hlm`. Resolves symlinks and `cd`s to repo root. `NO_COLOR=1` disables color. Commands wrap compose + `scripts/backup_db.sh`/`restore_db.sh` + `scripts/validate_config.py`; `hlm test-api`, `hlm dsh`, `hlm version`. `scripts/hlm` version line `x-release-please-version` is managed by Release Please. Completions in `completions/`. Tests: `scripts/test_hlm.sh`.

## Conventions (from CONTRIBUTING.md, .editorconfig, .gitattributes, hooks, CI)

- Conventional Commits on `main`; Release Please (`release-please-config.json`, `.release-please-manifest.json`, type `simple`, version in `scripts/hlm` + `site/index.html`, CHANGELOG). `make validate` then `make lint` before PR (see lint note above). `.github/CODEOWNERS` `* @AtaCanYmc`.
- `.editorconfig`: UTF-8, LF, final newline, trim trailing whitespace, 2-space indent, 4-space Python, markdown keeps trailing whitespace; `.gitattributes` normalizes LF, `*.sql.gz` binary. No emojis/buzzwords/fragmented em-dashes in docs; GFM; `.markdownlint.json` + `.yamllint.yml`. `bash` scripts Google style; CI also `bash -n`s `quickstart.sh`, `scripts/{backup_db.sh,restore_db.sh,hlm,test_hlm.sh}`, `tunnels/*/start-*.sh`. `make quickstart` / `quickstart.sh [-y]` interactive wizard; `make dsh` -> `npx @deepseek-ai/dsh web --patch docs/homelitellm.patch.yml`.
- Tunnels in `tunnels/` (cloudflare/ngrok/tailscale/port-forwarding overlays); observability in `monitoring/` (`prometheus.yml`, `monitoring/prometheus/alerts.yml`, grafana provisioning + `litellm-gateway.json`); API collections `collections/bruno`, `collections/postman`; docs `docs/INTEGRATION_GUIDE.md`, `docs/homelitellm.patch.yml`, `docs/diagrams`; CI `.github/workflows/ci.yml`, release `release-please.yml`, pages `pages.yml`.

## Pointers

- Existing docs to read, not duplicate here: `README.md`, `CONTRIBUTING.md`, `scripts/README.md`, `collections/README.md`, `tunnels/README.md`, `docs/INTEGRATION_GUIDE.md`, `SECURITY.md`, `SUPPORT.md`, `.pre-commit-config.yaml`, `.github/workflows/ci.yml`.
