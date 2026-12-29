---
name: archipy-docs
description: >-
  Answer how-to questions about ArchiPy 5.x and MCP on 6.5+ in an app (config, DI, adapters, helpers,
  errors, layout, observability) from the bundled reference and live docs. Use for "how
  do I … with archipy", "which extra/adapter/decorator", or API questions.
---

# ArchiPy Docs Lookup

## Procedure

1. Determine the app's installed ArchiPy major version from `pyproject.toml` or `uv.lock` when available.
2. For version-sensitive topics (extras, observability, decorators, interceptors), consult the matching live doc first.
3. Read `reference.md` in this skill directory (version, install, layout, and a topic index), then only the matching
   `reference/<topic>.md`; the baseline is ArchiPy 5.x. For MCP on 6.5+, read `reference/services.md`. For older apps, explain migration differences
   instead of recommending removed APIs.
4. Answer concisely and link the matching live doc:

| Topic             | URL                                                                                                   |
|-------------------|-------------------------------------------------------------------------------------------------------|
| MCP tools (6.5+), resources, prompts and context (6.6.0+, beta) | https://syntaxarc.github.io/ArchiPy/tutorials/mcp/ |
| Docs home         | https://syntaxarc.github.io/ArchiPy/                                                                  |
| Quickstart        | https://syntaxarc.github.io/ArchiPy/getting-started/quickstart/                                       |
| Project structure | https://syntaxarc.github.io/ArchiPy/getting-started/project_structure/                                |
| Adapters          | https://syntaxarc.github.io/ArchiPy/tutorials/adapters/                                               |
| Helpers           | https://syntaxarc.github.io/ArchiPy/tutorials/helpers/                                                |
| Config            | https://syntaxarc.github.io/ArchiPy/tutorials/config_management/                                      |
| DI                | https://syntaxarc.github.io/ArchiPy/tutorials/dependency_injection/                                   |
| Health checks     | Bundled `reference/health-checks.md` (HTTP + gRPC) + `/scaffold-health-checks`                                      |
| Models / DTOs     | Bundled `reference.md` § DTO naming + `/scaffold-models`                                              |
| Errors            | https://syntaxarc.github.io/ArchiPy/tutorials/error_handling/ + `/scaffold-models`                     |
| Testing           | https://syntaxarc.github.io/ArchiPy/tutorials/testing_strategy/ + `/scaffold-bdd`                     |
| Observability     | Bundled `reference/observability.md` + https://syntaxarc.github.io/ArchiPy/tutorials/observability/ |
| Redis search      | Bundled `reference/adapters.md` + `/redis-search`                                                              |
| API reference     | https://syntaxarc.github.io/ArchiPy/api_reference/                                                    |

5. Prefer PyPI `archipy` APIs — do not assume the ArchiPy monorepo is on disk.

## Output

- Short, actionable answer with a code sketch when useful
- Link to live docs for deep dives
- Suggest the matching `/scaffold-*` or `/docs-*` command when scaffolding is the next step
