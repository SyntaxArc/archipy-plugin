# ArchiPy Plugin

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![ArchiPy Docs](https://img.shields.io/badge/docs-ArchiPy-blue.svg)](https://syntaxarc.github.io/ArchiPy/)
[![ArchiPy](https://img.shields.io/badge/library-SyntaxArc%2FArchiPy-0F172A.svg)](https://github.com/SyntaxArc/ArchiPy)

Rules and skills for **application teams that build
with [ArchiPy](https://github.com/SyntaxArc/ArchiPy)**. Works with **Codex**, **Cursor**, and **Claude Code**.

## What this is

This plugin helps AI agents follow ArchiPy clean-architecture patterns when working in **your** service repos: layer
boundaries, adapters, helpers (utils / decorators / interceptors), configuration, and DI.

It ships:

- **Rules** — persistent guidance while editing matching files
- **Agents** — `archipy-reviewer` for architecture reviews of app diffs
- **Skills** — scaffolding and docs workflows, invocable as Codex `$skill-name` or Cursor / Claude slash commands

It is **not** for maintaining the ArchiPy library itself (no library changelog or core BDD internals).

## Requirements

- [Codex](https://developers.openai.com/plugins/build/plugins), [Cursor](https://cursor.com/) with plugin support, or [Claude Code](https://code.claude.com/) with plugin support
- **Python 3.14+** for apps and plugin hooks. Install with `uv python install 3.14` and ensure your editor can find `uv` on PATH. Hooks run offline without syncing the app environment.
- [`uv`](https://docs.astral.sh/uv/) package manager
- PyPI package [`archipy`](https://pypi.org/project/archipy/) (install the extras your service needs)

## Install

### Cursor — Local (development / personal)

```bash
# From a clone of this repo:
mkdir -p ~/.cursor/plugins/local
ln -sfn "$(pwd)" ~/.cursor/plugins/local/archipy
```

Then run **Developer: Reload Window** in Cursor (or restart Cursor).

Verify under **Customize** that the `archipy` plugin loaded (rules, skills).

### Cursor — Team marketplace (Teams / Enterprise)

1. Open **Dashboard → Plugins → Team Marketplaces**
2. **Import from Repo** and point at `https://github.com/SyntaxArc/archipy-plugin`
3. Set access and install mode (Default Off / Default On / Required)

### Cursor — Cursor Marketplace

1. After this plugin is listed, open **Customize** or [cursor.com/marketplace](https://cursor.com/marketplace)
2. Search for **archipy** and install
3. Optionally scope install to the current workspace

### Claude Code — Local (development / personal)

```bash
# From a clone of this repo:
mkdir -p ~/.claude/plugins/local
ln -sfn "$(pwd)" ~/.claude/plugins/local/archipy
```

Then restart Claude Code or run `/reload-plugins`.

### Claude Code — Marketplace

```bash
/plugin marketplace add SyntaxArc/archipy-plugin
/plugin install archipy@archipy
```

### Codex — GitHub marketplace

```bash
codex plugin marketplace add SyntaxArc/archipy-plugin
codex plugin add archipy@archipy
```

Restart Codex or start a new session after installation. Invoke skills as `$skill-name` (for example, `$scaffold-app`).
Codex asks you to review and trust the bundled hooks before running them. Codex loads skills and hooks; the
`archipy-reviewer` subagent remains available only in Cursor and Claude Code.

### Companion plugin: pr-steward

The issue, branch, PR, checklist and merge workflow is not part of this plugin. Install
[`pr-steward`](https://github.com/SyntaxArc/pr-steward) next to it and use its skills (`new-issue`, `split-issue`,
`open-pr`, `tick-checklist`, `merge-pr`) for the git and PR flow in your app:

```bash
/plugin marketplace add SyntaxArc/pr-steward
/plugin install pr-steward@pr-steward
```

## What’s included

### Rules (16)

| Rule file                        | Applies when                                     |
|----------------------------------|--------------------------------------------------|
| `rules-index-for-apps.mdc`       | Always                                           |
| `architecture-for-apps.mdc`      | Always                                           |
| `python-code-style-for-apps.mdc` | Always                                           |
| `security-for-apps.mdc`          | Always                                           |
| `tooling-for-apps.mdc`           | Always                                           |
| `typing-for-apps.mdc`            | `**/*.py`                                        |
| `using-archipy-adapters.mdc`     | `**/repositories/**/adapters/**/*.py`            |
| `using-archipy-utils.mdc`        | `**/helpers/utils/**/*.py`                       |
| `using-archipy-decorators.mdc`   | `**/helpers/decorators/**/*.py`                  |
| `using-archipy-interceptors.mdc` | `**/helpers/interceptors/**/*.py`                |
| `config-and-di.mdc`              | `**/configs/**/*.py`                             |
| `using-archipy-models.mdc`       | `**/models/{entities,errors,types,dtos}/**/*.py` |
| `using-archipy-repositories.mdc` | `**/repositories/**/*.py`                        |
| `using-archipy-logics.mdc`       | `**/logics/**/*.py`                              |
| `using-archipy-services.mdc`     | `**/services/**/*.py`, `**/manage.py`            |
| `testing-bdd-for-apps.mdc`       | `**/features/**/*`                               |

### Skills (22)

Cursor and Claude Code expose skills as slash commands (Claude Code namespaces them as `/archipy:<name>`); Codex
invokes them as `$skill-name`.
`docs-*` skills set `disable-model-invocation: true`: they are user shortcuts into `archipy-docs`, so the model sees
each workflow once.

| Skill                    | Cursor / Claude command   | Invoked by  | When to use                                                             |
|--------------------------|---------------------------|-------------|-------------------------------------------------------------------------|
| `scaffold-app`           | `/scaffold-app`           | Model + you | Bootstrap a new ArchiPy-based service layout                            |
| `scaffold-domain`        | `/scaffold-domain`        | Model + you | Full domain slice (models, repo, logic, service)                        |
| `scaffold-models`        | `/scaffold-models`        | Model + you | Domain/repository DTOs, errors, optional entities under `models/`       |
| `scaffold-adapter`       | `/scaffold-adapter`       | Model + you | Domain adapter under `repositories/{domain}/adapters/`                  |
| `scaffold-logic`         | `/scaffold-logic`         | Model + you | Use-case under `logics/{domain}/` with `*_sqlalchemy_atomic`  |
| `scaffold-service`       | `/scaffold-service`       | Model + you | Thin FastAPI/gRPC service under `services/{domain}/v{n}/`               |
| `scaffold-bdd`           | `/scaffold-bdd`           | Model + you | Behave tests via REST/gRPC + testcontainers                             |
| `scaffold-utils`         | `/scaffold-utils`         | Model + you | Wire or create `helpers/utils`                                          |
| `scaffold-decorator`     | `/scaffold-decorator`     | Model + you | Wire or create `helpers/decorators`                                     |
| `scaffold-interceptor`   | `/scaffold-interceptor`   | Model + you | Wire or create `helpers/interceptors`                                   |
| `scaffold-health-checks` | `/scaffold-health-checks` | Model + you | FastAPI/gRPC health checks and optional K8s probe YAML                  |
| `scaffold-observability` | `/scaffold-observability` | Model + you | ArchiPy 5.x OpenTelemetry traces, metrics, logs                         |
| `redis-search`           | `/redis-search`           | Model + you | RediSearch full-text, vector search, and search-cache adapters          |
| `archipy-docs`           | —                         | Model       | Answer “how do I… with ArchiPy?” from the bundled reference + live docs |
| `docs-quickstart`        | `/docs-quickstart`        | You         | Quickstart + bundled reference                                          |
| `docs-adapters`          | `/docs-adapters`          | You         | Adapter patterns + docs links                                           |
| `docs-helpers`           | `/docs-helpers`           | You         | Utils / decorators / interceptors                                       |
| `docs-config`            | `/docs-config`            | You         | BaseConfig + DI docs                                                    |
| `docs-errors`            | `/docs-errors`            | You         | Error handling docs                                                     |
| `docs-testing`           | `/docs-testing`           | You         | BDD testing docs                                                        |
| `docs-observability`     | `/docs-observability`     | You         | Observability docs                                                      |
| `docs-health-checks`     | `/docs-health-checks`     | You         | HTTP/gRPC health checks (liveness/readiness/startup)                    |

There is **no** `/scaffold-helper` — use the three helper-specific skills.

### Agents (1)

| Agent              | When to use                                                                                                  |
|--------------------|--------------------------------------------------------------------------------------------------------------|
| `archipy-reviewer` | Read-only review of an ArchiPy app diff (including untracked files) against layers, UoW, errors, and config |

Both Cursor and Claude Code load subagents from `agents/`. Ask for a review, or let the agent pick it up after scaffolding:
the layer-producing scaffold skills run it in their `## Verify` step. Claude Code limits it to read-only tools via
`tools:`; it also sets `readonly: true` for Cursor (unknown keys are ignored), and its prompt forbids edits in both.
`scripts/check_catalog.py` fails if its checklist drifts from the rules.

## Quick start

1. Install the plugin above. For Codex, restart Codex or start a new session after installation.
2. Open an application workspace (empty or existing Python service).
3. In Agent chat, invoke `$scaffold-app` in Codex or `/scaffold-app` in Cursor / Claude Code — answer package name and extras (e.g. `redis`).
4. Invoke `$docs-quickstart` in Codex or `/docs-quickstart` elsewhere to confirm config + first adapter steps.
5. Expect: `AppConfig`, models stub, `repositories/<domain>/`, optional `manage.py` (if `fastapi`), helpers tree,
   `.env.example`.

## Skills deep dive

### `/scaffold-app`

- **Purpose:** Create a minimal ArchiPy app package tree.
- **Asks:** Package name, extras, optional first domain.
- **Outcome:** `configs/app_config.py`, models stub, `repositories/<domain>/`, optional helpers, `manage.py` when
  FastAPI, `.env.example`.

### `/scaffold-domain`

- **Purpose:** Full domain slice composing models + adapter + logic + service.
- **Asks:** Domain, extras, transport.
- **Outcome:** DTOs/errors, repository adapters, one logic, one service v1, DI notes.

### `/scaffold-models`

- **Purpose:** Data-only models — domain/repository DTOs, errors, optional entities/types.
- **Asks:** Domain / operation names; entities or types only when needed.
- **Outcome:** `models/dtos/<domain>/…`, `models/errors/`, optional `entities/` / `types/`.

### `/scaffold-adapter`

- **Purpose:** Add a domain adapter under the domain repository.
- **Asks:** Domain, purpose, sync/async, mocks yes/no, wrap ArchiPy vs new client.
- **Outcome:** `repositories/<domain>/adapters/<domain>_<purpose>_adapter.py` (+ repository stub if missing).

### `/scaffold-logic`

- **Purpose:** Use-case class with unit-of-work decorator.
- **Asks:** Domain, logic name, sync/async atomic.
- **Outcome:** `logics/<domain>/<name>_logic.py`.

### `/scaffold-service`

- **Purpose:** Thin FastAPI router or gRPC servicer.
- **Asks:** Domain, version, FastAPI vs gRPC.
- **Outcome:** `services/<domain>/v{n}/<domain>_service.py` + AppUtils bootstrap notes.

### `/scaffold-bdd`

- **Purpose:** Behave scenarios that drive the `AppUtils`-built app over REST (`TestClient`) and gRPC against
  testcontainers (databases, queues, Temporal).
- **Asks:** Feature name (tags and harness hooks are derived from the app).
- **Outcome:** `environment.py`, `test_containers.py`, `app_harness.py`, scenario context + pool, `test_helpers.py`,
  `.env.test`, feature/steps.

### `/scaffold-utils`

- **Purpose:** Prefer ArchiPy utils; otherwise scaffold a pure util.
- **Asks:** Purpose; built-in vs custom.
- **Outcome:** Usage snippet or `helpers/utils/<name>_utils.py`.

### `/scaffold-decorator`

- **Purpose:** Prefer ArchiPy decorators (`ttl_cache`, `postgres_sqlalchemy_atomic`,
  `trace_span` / `trace_root`, `measure_duration` / `count_calls`, …).
- **Asks:** Purpose; sync/async; built-in vs custom.
- **Outcome:** Usage snippet or `helpers/decorators/<name>.py` with example.

### `/scaffold-interceptor`

- **Purpose:** Prefer ArchiPy FastAPI/gRPC interceptors; custom stays cross-cutting.
- **Asks:** Framework; sync/async; built-in vs custom.
- **Outcome:** Interceptor module + wiring notes (DI / framework).

### `/scaffold-health-checks`

- **Purpose:** Create app-level liveness/readiness health for FastAPI and/or gRPC.
- **Asks:** Package name, transport (FastAPI / gRPC / both), readiness dependencies, optional heartbeat liveness,
  optional K8s probe YAML.
- **Outcome:** Shared check helpers + `health_service.py` and/or `health_grpc_service.py` (`grpc.health.v1`) + optional
  `deploy/k8s-probes.yaml` (`httpGet` / `grpc`).

### `/scaffold-observability`

- **Purpose:** Configure ArchiPy 5.x OpenTelemetry traces, metrics, logs, and stack-specific instrumentation.
- **Asks:** Only unresolved signals, OTLP endpoint/protocol, service name, sampling, and log-level choices.
- **Outcome:** Matching `otel*` extras, `OTEL__*` config documentation, early `OtelUtils` bootstrap, and focused
  verification.

### `/redis-search`

- **Purpose:** Add Redis full-text (RediSearch), vector, or search-cache adapters under a domain repository.
- **Asks:** Search type, domain, data structure, sync/async, patterns.
- **Outcome:** `repositories/<domain>/adapters/<domain>_*_adapter.py` (+ repository stub) wired via DI.

### `/docs-quickstart` / `/docs-adapters` / `/docs-helpers` / `/docs-config` / `/docs-errors` / `/docs-testing` /

`/docs-observability` / `/docs-health-checks`

- **Purpose:** Orient the agent using the bundled ArchiPy 5.x reference and live docs; version-sensitive topics use live
  docs first.
- **Outcome:** Short guidance + links; may suggest a `/scaffold-*` follow-up.

## Rules deep dive

### `architecture-for-apps`

Always-on layer map, call flow (`services → logics → repositories → adapters`), and one-way imports.

- **Do:** Keep models free of I/O; UoW on logics; cross-domain via logics only.
- **Don’t:** Import repositories/adapters from `models/`; invent a top-level app `adapters/` package.

### Cross-cutting app rules

`python-code-style-for-apps`, `typing-for-apps`, `security-for-apps`, and `tooling-for-apps` carry the consumer-safe parts of ArchiPy's core standards: Python 3.14 style, complete typing,
runtime-evaluated type safety, secrets/logging controls, parameterized queries, and `uv`. The commit, branch, PR and merge workflow lives in the
`pr-steward` plugin (`SyntaxArc/pr-steward`). App
tooling wins when stricter; library-only Make targets and per-file exemptions are not copied.

### `using-archipy-adapters`

Prefer ArchiPy extras and thin domain wrappers under `repositories/{domain}/adapters/`.

- **Do:** Map specific driver errors to domain errors with `raise ... from e`.
- **Don’t:** Mix sync and async in one class; leak raw driver exceptions.

### `using-archipy-utils`

Pure utilities; prefer ArchiPy utils. **AppUtils** for FastAPI/gRPC factories.

- **Do:** Use `create_fastapi_app` / `create_grpc_app` / `create_async_grpc_app`; drive uvicorn with `AppUtils.uvicorn_config()` (`config.UVICORN`, archipy >= 5.25.0).
- **Don’t:** Hand-roll bare `FastAPI()` / `grpc.server()`; open DB/Redis clients in utils.

### `using-archipy-decorators`

Prefer ArchiPy decorators; UoW decorators belong on **logics**.

- **Do:** Preserve wrapped signatures (`functools.wraps`); use `postgres_sqlalchemy_atomic` on logics.
- **Don’t:** Construct adapters inside decorator modules.

### `using-archipy-interceptors`

Cross-cutting hooks only; prefer AppUtils auto-registration for stock interceptors.

- **Do:** Keep interceptors free of use-case writes.
- **Don’t:** Register interceptors by importing them from adapters at module level.

### `config-and-di`

`BaseConfig`, `FastAPIConfig`, `customize()`, DI wire order `ports → adapters → repositories → logics → services`.

- **Do:** Call `BaseConfig.set_global` once; set FastAPI defaults via `config.FASTAPI` and uvicorn defaults via `config.UVICORN`.
- **Don’t:** Commit secrets or scatter `os.environ` outside config.

### `using-archipy-models`

DTOs/entities/errors layout and naming (`*InputDTO` / `*CommandDTO` / …).

- **Do:** Version domain DTOs under `domain/v{n}/`; subclass ArchiPy errors.
- **Don’t:** Put I/O or business rules in models.

### `using-archipy-repositories`

Domain data access; adapters under `repositories/{domain}/adapters/`.

- **Do:** Orchestrate in `{domain}_repository.py`; map to repository DTOs; isolate domains.
- **Don’t:** Call another domain’s repository; put atomic / UoW decorators here.

### `using-archipy-logics`

Business rules + unit of work; domain isolation.

- **Do:** Domain DTO in/out; `*_sqlalchemy_atomic` on public methods; call other logics for cross-domain.
- **Don’t:** Import another domain’s repository; import FastAPI/gRPC.

### `using-archipy-services`

Thin transport; AppUtils bootstrap; uvicorn from `UvicornConfig` through `AppUtils.uvicorn_config()`.

- **Do:** Map errors to HTTP/gRPC status; version routers under `v{n}/`.
- **Don’t:** Put atomic / UoW decorators or business rules in services; hardcode host/port.

### `testing-bdd-for-apps`

Behave through the services layer (REST `TestClient`, gRPC stubs) on an `AppUtils`-built app; `@needs-*`
testcontainers for databases, queues, and Temporal.

- **Do:** Build the app with `AppUtils`; run real containers; reset data per scenario.
- **Don’t:** Call logics/repositories from steps; mock owned infrastructure; use pytest as the primary style.

## Project layout

```text
archipy-plugin/
├── .claude-plugin/
│   ├── plugin.json          # Claude Code plugin manifest
│   └── marketplace.json     # Claude Code marketplace catalog
├── .cursor-plugin/
│   ├── plugin.json          # Cursor plugin manifest
│   └── marketplace.json     # Cursor marketplace catalog
├── hooks/                   # Cursor hooks.json + Claude claude-hooks.json
├── .codex-plugin/           # Codex manifest and hooks
├── scripts/                 # Catalog checks + hook scripts
├── rules/                   # .mdc rules
├── skills/                  # SKILL.md directories (+ docs reference)
├── agents/                  # Subagents (archipy-reviewer)
├── evals/                   # claude plugin eval suite
├── assets/logo.jpg
├── AGENTS.md
├── CONTRIBUTING.md
├── README.md
├── LICENSE
└── CHANGELOG.md
```

Cursor loads `rules/` (`.mdc`), `skills/`, and `hooks/hooks.json`. Claude Code loads `skills/` and
`hooks/claude-hooks.json`. Codex loads `skills/` and the hooks declared in `.codex-plugin/plugin.json`; it does not
load Cursor `.mdc` rules natively. In projects that depend on `archipy`, all three clients add a reminder and the
app's ArchiPy version at session start. Claude Code and Codex also inject always-on and path-matched rule text. The
adapter guard handles Claude `Write` and Codex `apply_patch` operations. See `CONTRIBUTING.md` § Hooks.
Only the `docs-*` shortcuts set `disable-model-invocation: true`.

## ArchiPy docs map

| Plugin entry                                 | Live documentation                                                                                                                                                         |
|----------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `/docs-quickstart`, `scaffold-app`   | [Quickstart](https://syntaxarc.github.io/ArchiPy/getting-started/quickstart/), [Project structure](https://syntaxarc.github.io/ArchiPy/getting-started/project_structure/) |
| `/scaffold-models`, `scaffold-models` | [Project structure](https://syntaxarc.github.io/ArchiPy/getting-started/project_structure/), [Error handling](https://syntaxarc.github.io/ArchiPy/tutorials/error_handling/) |
| `/docs-adapters`, `scaffold-adapter` | [Adapters](https://syntaxarc.github.io/ArchiPy/tutorials/adapters/), [API adapters](https://syntaxarc.github.io/ArchiPy/api_reference/adapters/)                           |
| `/redis-search`                              | [Adapters](https://syntaxarc.github.io/ArchiPy/tutorials/adapters/) + bundled Redis search skill stubs                                                                     |
| `/docs-helpers`, helper scaffolds            | [Helpers](https://syntaxarc.github.io/ArchiPy/tutorials/helpers/), [Observability](https://syntaxarc.github.io/ArchiPy/tutorials/observability/)                           |
| `/docs-config`                               | [Config](https://syntaxarc.github.io/ArchiPy/tutorials/config_management/), [DI](https://syntaxarc.github.io/ArchiPy/tutorials/dependency_injection/)                      |
| `/docs-errors`                               | [Error handling](https://syntaxarc.github.io/ArchiPy/tutorials/error_handling/)                                                                                            |
| `/docs-testing`, `scaffold-bdd`      | [Testing strategy](https://syntaxarc.github.io/ArchiPy/tutorials/testing_strategy/)                                                                                        |
| `/docs-observability`, OTel scaffold         | [Observability](https://syntaxarc.github.io/ArchiPy/tutorials/observability/) + `/scaffold-observability`                                                                  |
| `/docs-health-checks`, health scaffold       | Bundled `reference.md` Health checks + `/scaffold-health-checks`                                                                                                           |
| `archipy-docs` / `reference.md`              | [Docs home](https://syntaxarc.github.io/ArchiPy/), [API reference](https://syntaxarc.github.io/ArchiPy/api_reference/)                                                     |

## Developing / contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full checklist (version bump across five JSON files, catalog sync, CI).

1. Clone this repo and install it in your client using the steps above (Codex, Cursor, or Claude Code).
2. Edit rules (`.mdc` frontmatter: `description`, `alwaysApply` / `globs`), skills (`name` + `description` matching
   folder name), `docs-*` skills also set
   `disable-model-invocation: true`.
3. Reload the editor window after changes.
4. Keep consumer focus: apps using PyPI `archipy`, not ArchiPy monorepo maintainers.
5. Run `python scripts/check_catalog.py` before opening a PR.
6. Open a PR with a clear summary; update `CHANGELOG.md` for user-facing changes.
7. Bump `version` in both `plugin.json` **and** both `marketplace.json` files when publishing a release.

## Marketplace / security

- This repository is **open source** (MIT).
- Ships **no MCP servers** and **no plugin variables / secrets**. Bundled hooks are hygiene-only (no network).
- Cursor Marketplace submissions are **manually reviewed**; updates are re-reviewed.
- Claude Code marketplace: `/plugin marketplace add SyntaxArc/archipy-plugin`
- Do not add API tokens or credentials to the plugin tree.

Publish:

- Cursor: [cursor.com/marketplace/publish](https://cursor.com/marketplace/publish)
- Claude Code: `/plugin marketplace add SyntaxArc/archipy-plugin`

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE) © SyntaxArc

## Related

- [ArchiPy library](https://github.com/SyntaxArc/ArchiPy) — Python package (Apache-2.0)
- [ArchiPy documentation](https://syntaxarc.github.io/ArchiPy/)
- Contributing to **ArchiPy core** → use
  the [ArchiPy CONTRIBUTING](https://syntaxarc.github.io/ArchiPy/community/contributing/) guide
- Contributing to **this plugin** → [CONTRIBUTING.md](CONTRIBUTING.md)
