# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.26.2] - 2026-12-29

### Changed

- Added ArchiPy 6.6.0 examples and review checks for Keycloak MCP resources, templates, prompts, actor and owner context, caching and transformed access.

## [0.26.1] - 2026-12-28

### Changed

- Added beta MCP setup and shared Keycloak policy examples for ArchiPy 6.5+. Review guidance covers tool discovery, invocation and ownership across multiple servers.

## [0.26.0] - 2026-12-20

### Changed

- Require Python 3.14+ for hooks in Codex, Cursor, and Claude Code. Install it with `uv python install 3.14` and make `uv` available on the editor's PATH.

### Fixed

- Skip consumer guidance and adapter checks in the ArchiPy library, even when its lockfile lists ArchiPy itself.

## [0.25.0] - 2026-11-07

### Added

- Codex plugin support with a Codex manifest and hooks ([PR #23](https://github.com/SyntaxArc/archipy-plugin/pull/23), [issue #22](https://github.com/SyntaxArc/archipy-plugin/issues/22)).

## [0.24.0] - 2026-11-01

### Changed

- Rules, skills, the cheat sheet, README, `AGENTS.md` and `archipy-reviewer` follow ArchiPy 5.25: uvicorn runs with
  `AppUtils.uvicorn_config()` from the new `UVICORN` config section (`archipy>=5.25.0`), host and port stay on
  `FASTAPI.SERVE_HOST` and `SERVE_PORT`, `RELOAD` is set on `UVICORN`, and the reviewer flags reads of the deprecated
  uvicorn fields of `FASTAPI`.

## [0.23.0] - 2026-10-27

### Changed

- README and `AGENTS.md` point to the companion `pr-steward` plugin for the issue, branch, PR and merge workflow.

### Removed

- `contributing-for-apps.mdc`: the commit, branch, PR and merge workflow moved to the `pr-steward` plugin.

## [0.22.0] - 2026-10-18

### Changed

- Rules, skills, the cheat sheet and `archipy-reviewer` follow ArchiPy 5.16: unit of work is
  `postgres_sqlalchemy_atomic` (and the mysql/sqlite/starrocks/generic variants) imported from
  `archipy.adapters.base.sqlalchemy.atomic`, and one name serves sync and async logics
- Decorator guidance uses the suffix-less names (`retry`, `timeout`, `timing`, `singleton`, `ttl_cache`,
  `grpc_rate_limit`) and says that decorators detect `async def`
- FastAPI telemetry is installed with `archipy[otel,fastapi]`; the `otel-fastapi` extra no longer exists
- gRPC server metrics are `rpc.server.call.duration`
- Keycloak guards are `fastapi_auth` / `grpc_auth` from `archipy.adapters.keycloak.auth`; the actor is also readable
  through `AuthContextManager`, not `request.state`
- `scaffold-observability` lists the OTel tuning options (sampler, B3 propagation, compression, batching, resource
  detectors, standard `OTEL_*` variables)
- The cheat sheet is verified against `archipy` 5.16.x

### Added

- `archipy-reviewer` flags names deprecated in ArchiPy 5.10 to 5.16 (removed in 6.0.0), and dashboards still using the
  old RPC metric names
- `scripts/check_catalog.py` rejects `otel-fastapi` and `KeycloakUtils` in the cheat sheet

## [0.21.0] - 2026-10-14

### Added

- "Paged search DTOs: ArchiPy first" section in `using-archipy-models.mdc`: use `PaginationDTO`, `SortDTO`,
  `SearchInputDTO`, and `SearchOutputDTO` / `ExactSearchOutputDTO` (`archipy>=5.14.0`, `total_count_estimated`) instead
  of hand-written page, sort, and total fields, and take the page depth from `PAGINATION__MAX_ITEMS`
- `archipy-reviewer` flags hand-written paging shapes and search outputs that extend `BaseDTO` instead of
  `SearchOutputDTO`, reported as **Should fix**

### Changed

- `/scaffold-models` and the `archipy-docs` cheat sheet name the ArchiPy paging DTOs and the `PAGINATION` config

## [0.20.1] - 2026-10-14

### Changed

- `archipy-reviewer` reports a bound filter on a partial index predicate column as **Must fix** instead of
  **Should fix**

## [0.20.0] - 2026-10-14

### Added

- Partial-index rule: a filter on a column named in a partial index predicate renders its enum values inline with
  `literal(..., literal_execute=True)`, since a bound parameter stops matching the index once Postgres switches the
  prepared statement to a generic plan; covered in `using-archipy-adapters.mdc` and an `archipy-reviewer` check
  reported as **Should fix**; the rule documents the psycopg 3 prepare timing, links the PostgreSQL `plan_cache_mode`
  docs, and names `force_custom_plan` as the session-wide alternative

## [0.19.1] - 2026-10-10

### Fixed

- `scaffold-bdd` template `environment.py` no longer calls `logging.basicConfig`, which bypassed Behave's log capture
  and printed warnings/errors for passing scenarios; the skill and `testing-bdd-for-apps.mdc` now set
  `capture_log` + `logging_clear_handlers` under `[tool.behave]`
- `archipy-reviewer` flags `logging.basicConfig` / stderr handlers in `features/` as **Must fix**, and missing log-capture
  settings in `[tool.behave]` as **Should fix**

## [0.19.0] - 2026-10-04

### Added

- Health-check rule: responses reveal nothing about the service (no dependency names, versions, hosts, uptime, or error
  text); per-check detail goes to server logs only. Probes go logic -> `HealthCheckRepository` -> one adapter file per
  dependency raising `UnavailableError`; covered in `security-for-apps.mdc`, `scaffold-health-checks`, the health-checks
  reference, and an `archipy-reviewer` section

### Changed

- `archipy-reviewer` import-direction check now spells out the arrow (models may import configs, not helpers) and no
  longer flags composition-root containers or dispatchers placed in `configs/` by the app's own rules
- `archipy-reviewer` no longer flags domain adapters that delegate to ArchiPy adapters for missing driver-error mapping

## [0.18.0] - 2026-10-04

### Added

- DTO validation rule: DTOs enforce invariants with `@field_validator` / `@model_validator(mode="after")` (and
  discriminated unions) so invalid states are unrepresentable and the test state space shrinks; covered in
  `using-archipy-models.mdc`, `scaffold-models`, and an `archipy-reviewer` check
- `BaseProtobufDTO` guidance for gRPC: `from_proto` as validation boundary, proto3 unset-scalar defaults,
  `ValidationError` → `InvalidArgumentError` mapping, `to_proto` `SecretStr` masking; in models rule, `scaffold-models`,
  `scaffold-service`, and the reviewer

## [0.17.0] - 2026-10-03

### Added

- Repository DTO-parameter rule: a repository method with two or more parameters takes one `*CommandDTO` / `*QueryDTO`;
  covered in `using-archipy-repositories.mdc`, `scaffold-models`, `scaffold-domain`, and an `archipy-reviewer` check
  reported as **Should fix**

## [0.16.0] - 2026-10-03

### Added

- JWT-auth audit-column rule (Keycloak or any JWT issuer): `created_by*` / `updated_by*` are filled from the actor (`current_actor.id` / `act`) first, then the
  access-token `user_id`, never from a path owner uuid (customer, merchant, admin, user…); covered in `using-archipy-services.mdc`, `scaffold-service`,
  `scaffold-models`, the docs reference, and an `archipy-reviewer` check

## [0.15.0] - 2026-10-03

### Changed

- `scaffold-models` and `using-archipy-models.mdc` now prefer Pydantic constrained/secret types (`PositiveInt`,
  `NonNegativeInt`, `SecretStr`, `HttpUrl`, `EmailStr`, `UUID4`) and specific date/time types (`NaiveDatetime`,
  `PastDatetime`, `FutureDatetime`, `PastDate`, `FutureDate`), plus `pydantic-extra-types`, over bare primitives with
  `Field(...)` bounds or hand-rolled validators
- `archipy-reviewer` gains a "DTO field types" checklist: flags bare primitives, plain-`str` secrets, and bare `datetime`,
  and suggests the concrete Pydantic / `pydantic-extra-types` replacement

## [0.14.0] - 2026-09-29

### Added

- "Hand-rolled code → ArchiPy util" table (with real method names, verified on `archipy` 5.5.1) in
  `using-archipy-utils.mdc` and `archipy-docs/reference/helpers.md`
- Always-on reuse nudge in `python-code-style-for-apps.mdc` and the session-start hard rules, so it reaches logics,
  services, and repositories rather than only `helpers/utils/` (Cursor and Claude Code)
- `scaffold-logic`, `scaffold-domain`, `scaffold-service`, `scaffold-models` now read `using-archipy-utils.mdc`
- `archipy-reviewer` flags hand-rolled datetime, password, JWT, TOTP, string, and app-bootstrap code
- REST resource path convention for FastAPI services (`/api/v1/users/{user_uuid}/campaigns/{campaign_uuid}/...`):
  kebab-case segments, plural collections, `UUID` path params, version in router prefix; in
  `using-archipy-services.mdc`, `scaffold-service`, the bundled services reference, and `archipy-reviewer`
- Apps must use `polars` instead of `pandas` for DataFrames (`python-code-style-for-apps.mdc`, `archipy-reviewer`)
- BDD: process/task projects (no REST/gRPC surface) may use the logic layer as the test seam via `process_logic` and
  `build_process_container()`; every app with a services layer keeps the services layer for all scenarios
  (`testing-bdd-for-apps.mdc`, `scaffold-bdd`, reviewer)

## [0.13.0] - 2026-09-26

### Added

- `archipy-reviewer` checks for centralized `AppUtils` error mapping, broad `except Exception` without a reasoned
  `# noqa: BLE001`, missing atomic decorators on SQLAlchemy logic paths, OTel init order, function-scoped imports,
  removed ArchiPy 4.x APIs, and missing Behave scenarios; plus a "Not findings" list to cut false positives
- Catalog check that fails when the reviewer checklist and the rules it mirrors drift apart
- Evals `06-reviewer-violations` and `07-reviewer-clean-diff` for the reviewer
- Layer-producing scaffold skills run `archipy-reviewer` in their `## Verify` step
- `/scaffold-bdd` now drives every scenario through the services layer against real testcontainers: new
  `app_harness.py` (app created with `AppUtils`, FastAPI `TestClient`, real gRPC server + channel for sync and async
  servicers, Temporal worker on a background loop, schema/reset hooks), `test_containers.py` (Postgres, MySQL, Redis,
  Kafka, Temporal, MinIO, Elasticsearch, Keycloak, Vault, ScyllaDB with lazy imports), `.env.test`, and an example
  REST + gRPC feature. Verified end to end with Postgres, Temporal, Redis, Kafka, and sync/async gRPC
- `register_<domain>_v{n}_servicers(server, container)` convention for gRPC services, shared by the entrypoint and
  the BDD harness
- `archipy-reviewer` flags logic/repository-level steps, test apps not built with `AppUtils`, `grpc_testing`, and
  mocked owned infrastructure

### Changed

- BDD guidance (`testing-bdd-for-apps.mdc`, `archipy-docs` testing reference, `/docs-testing`, adapter and DI rules)
  drops mock-first testing: owned infrastructure always runs in testcontainers; only third-party APIs without a
  container may be faked at the adapter port
- Containers are session-scoped and start before the app is built (ArchiPy session managers bind once per run);
  data is reset after each scenario

### Fixed

- `archipy-reviewer` now reviews untracked files (fresh scaffolds never appeared in `git diff`), uses an explicit
  merge-base fallback chain, and diffs the working tree instead of `<base>...HEAD`
- `archipy-reviewer` sets `readonly: true` for Cursor alongside Claude Code's `tools:`, restricts Bash to read-only
  and check-only commands (`uv run --no-sync`), and inherits the parent model

## [0.12.0] - 2026-09-23

### Added

- `archipy-reviewer` subagent (`agents/`) that reviews ArchiPy app diffs against layer, import-direction, unit of
  work, adapter placement, error-chaining, config, and security rules; loaded by both Cursor and Claude Code
- `PreToolUse` (Claude Code) / `preToolUse` (Cursor) hook that blocks creating a new domain adapter outside
  `repositories/{domain}/adapters/`; existing top-level `adapters/` files stay editable
- Session start tells the agent which `archipy` version and extras the app pins (from `uv.lock` or `pyproject.toml`)
- `claude plugin eval` suite under `evals/` (four fire cases graded on outcomes, one should-not-fire case)
- Release workflow: pushing a `vX.Y.Z` tag re-runs checks, verifies the manifest version, and publishes the GitHub
  release from this changelog
- Catalog checks for skill `## Do not` / `## Verify` + report sections, resolvable relative paths, `docs-*` invocation
  mode, and agent frontmatter

### Changed

- Skills are the single entry point in both tools: each is also a slash command (`/scaffold-adapter`,
  `/docs-helpers`, …). Claude Code now lists 22 skills (14 model-invocable) instead of 35 entries
- Skill descriptions lead with the phrases users type ("add an endpoint", "new adapter", …) for better auto-selection
- `archipy-docs/reference.md` is now an index plus topic files under `reference/`; `docs-*` and scaffold skills load
  only their topic
- Cursor session start only runs in ArchiPy apps, matching Claude Code

### Removed

- `commands/` directory. Every former command is now a skill with the same name, so `/scaffold-*`, `/redis-search`,
  and `/docs-*` keep working. The `scaffold-archipy-*` skill names are renamed to `scaffold-*`

### Fixed

- `redis-search` was registered twice (command and skill with the same name)

## [0.11.0] - 2026-09-23

### Fixed

- Claude Code hooks now emit `hookSpecificOutput.additionalContext`; the previous top-level `additional_context`
  (Cursor shape) was ignored by Claude Code, so always-on and path-scoped rules never reached the model

### Changed

- Claude Code SessionStart/PostToolUse rule injection only runs in projects that depend on `archipy`
  (`pyproject.toml`, `uv.lock`, or `requirements.txt`)
- PostToolUse injects each path-scoped rule once per session (tracked per subagent) instead of on every edit;
  SessionStart (including after `/compact` or `/clear`) resets the tracking
- Commands set `disable-model-invocation: true` so Claude's model-invocable list shows each workflow once (the
  skill); users still run `/scaffold-*` and `/docs-*`
- Scaffold skills list the plugin rules to read first, matching their commands' mandatory reads
- Template/rule paths use Claude Code-substituted `${CLAUDE_SKILL_DIR}` (skills) and `${CLAUDE_PLUGIN_ROOT}`
  (commands); unbraced `$CLAUDE_PLUGIN_ROOT` was never substituted

## [0.10.1] - 2026-09-14

### Changed

- Observability guidance targets ArchiPy **5.4.0** `METRICS_EXPORTER=pushgateway` (`METRICS_PUSHGATEWAY_*`),
  `OtelUtils.metrics_registry()`, and scrape-bind isolation (pull port conflict no longer kills traces/logs)

## [0.10.0] - 2026-09-12

### Added

- `/scaffold-models` command and `scaffold-archipy-models` skill for domain/repository DTOs, errors, and optional
  entities — `/scaffold-domain` and `/scaffold-logic` compose it instead of inlining model stubs

### Fixed

- Slash commands are now self-contained for Cursor: every `scaffold-*` command and `/redis-search` carries an explicit
  `skills/<skill>/SKILL.md` path (bold skill names alone did not resolve), a mandatory read list, inspect/ask steps,
  inlined key constraints, and a Verify + report section — Cursor no longer skips the skill and hallucinates layouts
- Plugin-relative paths (`../skills/...` in commands, `../...` across skills) now state they resolve from the plugin
  installation (`$CURSOR_PLUGIN_ROOT` / `$CLAUDE_PLUGIN_ROOT`), not the app workspace, so symlinked and marketplace
  installs resolve skill and template files
- Docs commands reference `../skills/archipy-docs/SKILL.md` by explicit path
- BDD mocks-mode verify skips every `@needs-*` tag present, not only `@needs-redis`
- `/scaffold-logic` installs a Postgres SQLAlchemy extra and UoW decorator only when that stack is in play
- Service bootstrap exports `create_<domain>_v{n}_router` instead of a hardcoded `create_user_v1_router`
- Custom `timed()` decorator example rejects coroutine functions to match the sync-wrapper constraint

### Changed

- Catalog guard `check_command_skill_refs` now binds each command to its canonical skill path, requires `archipy-docs`
  for `docs-*`, and matches a `## Do not` heading (not the preamble `Do not rely`)

### Tests

- Added regression coverage for the explicit skill-path requirement, mismatched skill paths, preamble-only `Do not`,
  docs-command path binding, and the passing self-contained command shape

## [0.9.1] - 2026-09-07

### Changed

- Observability guidance targets ArchiPy **5.2.x**: unique `METRICS_EXPORTER` /
  `LOGS_EXPORTER`, pull scrape defaults, console log stream split, and
  `SYSTEM_METRICS_ENABLED`
- Document AppUtils gRPC `rpc.server.duration` metrics interceptors
  (independent of traces) in reference, scaffold skill, utils/interceptor rules,
  and `/docs-observability`

## [0.9.0] - 2026-09-07

### Added

- `/scaffold-observability` command and `scaffold-archipy-observability` skill for ArchiPy 5.x OpenTelemetry setup,
  stack-specific extras, bootstrap ordering, decorators, and test guidance
- Consumer app rules for Python style, strict typing, security, `uv` tooling, contribution workflow, and rule precedence
- Catalog guards for skill quality, command/skill prompt parity, referenced templates, required rules, rule frontmatter,
  and ArchiPy 5.x API drift

### Changed

- Scaffolding skills now inspect existing projects first, ask only unresolved choices, preserve files, and require
  focused verification
- Slash commands now read their complete skills and follow the same inspect-first workflow
- Bundled reference and observability guidance now target ArchiPy 5.1 OpenTelemetry APIs and `otel*` extras
- Layer rules now align DTOs, adapter/repository error boundaries, AppUtils error mapping, config sources, BDD workflow,
  and Claude Code rule injection with current ArchiPy conventions
- Plugin-template paths are resolved from Cursor/Claude plugin roots and copied into consumer apps

### Fixed

- Removed stale ArchiPy 4.x `TracingUtils`, Prometheus, Sentry, Elastic APM, and capture-decorator recommendations
- Removed redundant direct `grpcio-health-checking` installation when `archipy[grpc]` already provides it
- Corrected service helper documentation link and DTO examples to use ArchiPy `BaseDTO`

### Tests

- Added regression coverage for verification loops, inspect-first commands, template references, ArchiPy API drift,
  and injection of all always-on consumer rules

## [0.8.0] - 2026-08-24

### Added

- Claude Code hook schema in `hooks/claude-hooks.json` (`SessionStart` / `PostToolUse`)
- Claude session/post-tool hooks inject `.mdc` rule bodies (Claude Code does not load Cursor rules)
- Explicit `skills` / `commands` / `hooks` paths in both plugin manifests; Cursor also sets `rules`

### Changed

- Plugin description and keywords cover Cursor and Claude Code
- Cursor keeps `hooks/hooks.json`; Claude manifest points at `hooks/claude-hooks.json`

## [0.7.0] - 2026-07-28

### Fixed

- Extras names: `postgres-sqlalchemy(-async)` → published `postgres`, `sqlalchemy`, `sqlalchemy-async`
- Symbol names: `JWTUtils`, `ttl_cache_decorator`, `_decorator` suffixes, `capture_span` / `capture_transaction`,
  `grpc_rate_limit_decorator`
- Utils import guidance: use full submodule paths (package `__init__` does not re-export)
- `@atomic` shorthand clarified — real API is `*_sqlalchemy_atomic_decorator`
- `redis-search` rewritten on `RedisAdapter.search_index()` / search DTOs (no raw `client.ft()` templates); fixed broken
  `ensure_index` and undefined domain error
- gRPC health: `""` / `"readiness"` start `NOT_SERVING` until warm-up

### Changed

- Progressive disclosure: BDD / health-checks / redis-search templates moved under skill `reference/`
- Trimmed always-on `architecture-for-apps.mdc` layer dumps; shortened hook `HARD_RULES`
- Narrowed adapters glob to `**/repositories/**/adapters/**/*.py`; anchored models globs; unquoted rule globs
- Hook warning wording for non-repository `adapters/` paths
- Expanded `archipy-docs/reference.md` to all published extras + SessionManagerRegistry, atomic family, entities,
  pagination DTOs, utils facade, rate-limit/metric interceptors, Observability; health labeled as plugin convention

### Added

- Extended `scripts/check_catalog.py`: rules table, command→skill refs, logo path, manifest parity, CHANGELOG version,
  skill descriptions
- `tests/` for catalog + hygiene scripts
- CI: Python 3.14, unit tests, markdown link check
- Issue/PR templates, Dependabot

## [0.6.0] - 2026-07-28

### Added

- Command: `/redis-search` (was skill-only; now slash entry matches `AGENTS.md`)
- Concrete stubs in `redis-search`, `scaffold-archipy-domain` (DTO/error), and helper skills (utils / decorator /
  interceptor)
- `scripts/check_catalog.py` + GitHub Actions CI for version/catalog sync
- `hooks/hooks.json` + `scripts/scaffold_hygiene.py` (session hard-rules context; warn on top-level `adapters/`)
- `CONTRIBUTING.md` for this plugin (dual IDE version bump + catalog checklist)

### Changed

- README catalog: Skills (12), Commands (19); docs map includes redis-search and health
- Decorator skill/command: `postgres_sqlalchemy_atomic_decorator` (replace legacy `sqlalchemy_atomic` wording)
- `archipy-docs` topic table: Testing, Observability, Redis search
- Health skill + config rule point at `reference.md` for canonical BaseConfig / health probe prose

## [0.5.0] - 2026-07-27

### Added

- Skills: `scaffold-archipy-health-checks` (FastAPI HTTP probes and gRPC `grpc.health.v1` Health servicer)
- Commands: `/scaffold-health-checks`, `/docs-health-checks`
- Docs lookup: bundled `reference.md` health-check guidance (HTTP + gRPC) + `archipy-docs` topic row
- Consumer catalog updates in `AGENTS.md` and `README.md`

## [0.4.0] - 2026-07-25

### Added

- Skill: `redis-search` for RediSearch full-text, vector search, and search-caching adapters
- Consumer pointers for Redis search in `AGENTS.md`

## [0.3.0] - 2026-07-25

### Added

- Claude Code support via `.claude-plugin/` manifest and marketplace catalog
- Cursor `.cursor-plugin/marketplace.json` for multi-plugin discovery

### Changed

- Renamed repository from `archipy-cursor-plugin` to `archipy-plugin`
- README install paths for Cursor local symlink and Claude Code marketplace

## [0.2.0] - 2026-07-21

### Added

- Skills: `scaffold-archipy-logic`, `scaffold-archipy-service`, `scaffold-archipy-domain`, `scaffold-archipy-bdd`
- Commands: `/scaffold-logic`, `/scaffold-service`, `/scaffold-domain`, `/scaffold-bdd`, `/docs-errors`,
  `/docs-testing`, `/docs-observability`
- Rule: `using-archipy-repositories.mdc`
- `AGENTS.md` consumer one-pager
- Extras matrix and scaffold pointers in `skills/archipy-docs/reference.md`
- Rules for models, logics, services, and BDD (`features/`)
- AppUtils FastAPI/gRPC bootstrap guidance and FastAPIConfig / uvicorn binding rules

### Changed

- `scaffold-archipy-app` emits `manage.py` + `AppUtils` / `FASTAPI` when FastAPI is requested
- Services rule globs include `**/manage.py`
- Models rule points at AppUtils FastAPI error → HTTP mapping
- Enriched architecture rule; tightened adapters/decorators/interceptors/config
- README tables for 11 rules, 10 skills, 16 commands
- Use official ArchiPy `logo.jpg` as the plugin logo
- `/scaffold-bdd` embeds consumer templates for `scenario_context`, pool manager, `environment`, optional
  `test_containers` (ArchiPy-pattern, slim — no core gRPC/Temporal bootstrap)

## [0.1.0] - 2026-07-21

### Added

- Initial Cursor plugin for ArchiPy app teams
- Six consumer-facing rules (architecture, adapters, utils, decorators, interceptors, config/DI)
- Six skills: scaffold app/adapter/utils/decorator/interceptor plus docs lookup with bundled reference
- Nine slash commands for scaffolding and docs navigation
- Complete README for local, team marketplace, and Cursor Marketplace install paths
