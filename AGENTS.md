# Repository Guidelines

Companion to [CLAUDE.md](./CLAUDE.md), which carries the long procedures: the migration template,
the config-flag checklist, harness attribution, and the generated coding-agents and Hermes docs.
This file covers the architecture, the code rules, and the traps.

## Project Overview

Hindsight is a long-term memory server for AI agents. Clients **retain** content, which is
extracted into facts, entities, and links. They **recall** it with multi-strategy search, and
**reflect** over it with an agent loop that reasons from memories, mental models, and directives.
Each memory **bank** is an isolated store. A separate kind, **knowledge banks**, ingests documents
and media and has its own routes.

The monorepo ships:

- a Python FastAPI server and worker (`hindsight-api-slim`)
- a Next.js admin UI (`hindsight-control-plane`)
- a Rust CLI (`hindsight-cli`)
- generated SDKs (`hindsight-clients/{python,typescript,rust,go}`)
- about 45 framework integrations, a Docusaurus site, Docker images, and a Helm chart (`helm/`)

## Architecture & Data Flow

```mermaid
flowchart LR
  HTTP[api/http.py routers] --> ENG[MemoryEngine<br/>engine/memory_engine.py]
  MCP[api/mcp.py + mcp_tools.py] --> ENG
  ENG --> RET[engine/retain/orchestrator.py]
  ENG --> REC[engine/search/retrieval.py]
  ENG --> REF[engine/reflect/agent.py]
  ENG --> TB[engine/task_backend.py]
  TB -->|async_operations row| WK[worker/poller.py]
  WK --> ENG
  RET --> STORE[engine/memories/postgres.py + pg/*]
  REC --> STORE
  STORE --> DB[(PostgreSQL+pgvector / Oracle 23ai<br/>engine/db/)]
```

**Retain** runs `retain_batch_async` → `retain/orchestrator.retain_batch`:

1. Chunk the content and extract facts with the LLM (`fact_extraction.py`).
2. Process entities (`entity_processing.py`, `pg/entity_resolver.py`).
3. Embed (`embedding_processing.py`) and create links (`link_creation.py`).
4. Write through the memories store.

Variants: streaming retain and delta retain at document level (`_try_delta_retain`).

**Recall** runs `recall_async` → `search/retrieval.retrieve_all_fact_types_parallel` → the store's
`recall_unified`:

- Semantic and BM25 run as one UNION query (`pg/recall.py`). Temporal and graph retrieval
  (`pg/link_expansion.py`) run alongside through `asyncio.gather`.
- `search/fusion.py` merges the results with RRF, then `search/reranking.py` reranks them with the
  cross-encoder.

**Reflect** is a tool-calling agent loop (`engine/reflect/agent.py`, `tools.py`). Dispositions
affect reflect only.

**Background work** covers consolidation (`engine/consolidation/`), mental-model and page refresh
(`mental_model_refresh.py`), imports, and webhooks. These are tasks submitted through `TaskBackend`:

| Backend             | Used by            | Behaviour                        |
| ------------------- | ------------------ | -------------------------------- |
| `BrokerTaskBackend` | API                | writes an `async_operations` row |
| `WorkerTaskBackend` | `hindsight-worker` | claims the row and runs it       |
| `SyncTaskBackend`   | tests, embedded    | runs inline                      |

**Memories-store boundary.** `engine/memories/base.py` (`MemoriesExtension`) is the interface.
`engine/memories/postgres.py` and `engine/memories/pg/` are the **only** code allowed to name these
tables: `memory_units`, `memory_links`, `unit_entities`, `documents`, `chunks`, `entities`,
`entity_cooccurrences`, `invalidated_memory_units`.

- Code inside `pg/` uses `fq_store_table` from `engine/schema.py`. Elsewhere, `fq_table` refuses
  those tables.
- `tests/test_store_table_boundary.py` enforces the boundary.
- You can swap the store with `HINDSIGHT_API_MEMORIES_EXTENSION=pkg.mod:Class`.

**Extensions** (`hindsight_api/extensions/`, slots in `EXTENSION_KINDS` in `loader.py`):

- Slots: `TENANT`, `MEMORIES`, `OPERATION_VALIDATOR`, `MEMORY_DEFENSE`, `LLM_REQUEST`,
  `MODEL_CALL`, `HTTP`, `MCP`.
- Load one with `HINDSIGHT_API_<SLOT>_EXTENSION=module:Class`. Other env vars with the same prefix
  become its config.
- `TenantExtension.authenticate` returns the schema. `MemoryEngine._authenticate_tenant` runs it
  before any query.
- Shipped examples live in `hindsight-extensions/<name>/hindsight_ext_<name>/extension.py`. They
  ship as Docker images, not PyPI packages.

**Control plane.** Each `src/app/api/**/route.ts` is a thin proxy:

- It destructures `body` and calls the generated SDK, e.g.
  `sdk.recallMemories({ client: lowLevelClient, path, body })`, through
  `src/lib/hindsight-client.ts`.
- It returns `NextResponse.json(response.data)`.
- On error it returns `localizeApiErrorPayload(...)` with a 500.
- The UI calls `ControlPlaneClient` in `src/lib/api.ts`.

## Key Directories

| Path                                                                              | Purpose                                                                                                               |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `hindsight-api-slim/hindsight_api/`                                               | Real server code: `api/`, `engine/`, `worker/`, `knowledge/`, `webhooks/`, `extensions/`, `admin/`, `alembic/`        |
| `…/engine/providers/`                                                             | ~25 LLM provider modules; `mock_llm.py` is the test LLM                                                               |
| `…/engine/db/`, `engine/sql/`                                                     | `DatabaseBackend` abstraction and per-dialect SQL (PostgreSQL, Oracle)                                                |
| `…/engine/transfer/`, `engine/storage/`, `engine/parsers/`                        | Bank export/import/clone, file storage (PG/GCS), file conversion                                                      |
| `hindsight-api/`                                                                  | Meta-package only (`packages = []`): `hindsight-api-slim[all]` plus the console scripts                               |
| `hindsight-all/`, `hindsight-all-slim/`, `hindsight-embed/`, `hindsight-all-npm/` | Distribution bundles and local daemon managers                                                                        |
| `hindsight-control-plane/`                                                        | Next.js 16 / React 19 / Tailwind 4 / shadcn admin UI; tests in `tests/`, not `src/`                                   |
| `hindsight-cli/`                                                                  | Rust CLI; `src/commands/<group>.rs`, FUSE mount in `src/commands/fs/`, tests in `tests/` and inline `#[cfg(test)]`    |
| `hindsight-clients/`                                                              | Generated SDKs; hand-written wrappers are `python/hindsight_client/hindsight_client.py` and `typescript/src/index.ts` |
| `hindsight-dev/`                                                                  | Dev console scripts (`generate-openapi`, `generate-changelog`, `perf-test`, `*-bench`, coverage checks)               |
| `hindsight-system-tests/`                                                         | Blackbox stories through the published client against a stub LLM                                                      |
| `hindsight-integration-tests/`, `hindsight-system-evals/`                         | Live-server E2E tests; real-LLM judged evals and AMB benchmarks                                                       |
| `hindsight-integrations/<name>/`                                                  | Framework integrations, each with its own manifest and lockfile                                                       |
| `hindsight-docs/`                                                                 | Docusaurus: `docs/` (next), `versioned_docs/version-X.Y/` (live), `examples/api/`, `docs-integrations/`               |
| `docker/standalone/Dockerfile`, `docker/docker-compose/<variant>/`                | Images (`--target api-only\|cp-only\|standalone`) and compose variants                                                |
| `skills/hindsight-docs/`                                                          | Generated from the docs by a pre-commit hook. Do not edit.                                                            |

## Development Commands

```bash
./scripts/dev/setup.sh                      # one-shot bootstrap (uv/Node/Rust, .env, deps, models, builds)
./scripts/dev/start.sh                      # API (8888) + control plane (9999); --random-port available
./scripts/dev/start-api.sh                  # API only; needs root .env
./scripts/dev/start-worker.sh               # standalone worker

cd hindsight-api-slim && uv run pytest tests/test_retain.py::test_retain_with_chunks -v
cd hindsight-api-slim && uv run ty check hindsight_api/
./scripts/hooks/lint.sh                     # ruff --fix/format, eslint, prettier; rewrites files
LINT_ALL=1 ./scripts/hooks/lint.sh          # everything, as CI does
./scripts/hooks/check-unused.sh             # vulture + knip (advisory; always exits 0)

cd hindsight-control-plane && npm run dev | npm test | npm run lint
cd hindsight-cli && cargo build --release && cargo test

# After any endpoint change, in this order:
./scripts/generate-openapi.sh               # -> hindsight-docs/static/openapi.json
./scripts/generate-clients.sh               # Python/TS/Go (needs Docker); Rust regenerates via build.rs
# ...then update hindsight-control-plane/src/app/api/** routes and src/lib/api.ts types.

uv run hindsight-admin run-db-migration [--schema tenant_x]
cd hindsight-dev && uv run <script>         # e.g. generate-changelog, perf-test, client-coverage-check
```

## Code Conventions & Common Patterns

The full standard is in `.claude/skills/code-review/SKILL.md`. Read it before writing code and run
`/code-review` before pushing.

**Python baseline**

- Target 3.11; CI also builds 3.12–3.14. Avoid syntax or dependencies that drop an interpreter.
- Type hints everywhere. Ruff line length is 120.
- `ty` (pinned `0.0.84`) enforces `invalid-argument-type`.
- `logger = logging.getLogger(__name__)` at module level.

**Data shapes**

- **No raw `dict` for structured data**, including internal helpers. Use a Pydantic `BaseModel`
  (API) or a `@dataclass`. Raw dicts are allowed only for truly dynamic keys.
- **No multi-item tuple returns.** Return a named type.

**Async and I/O**

- Async throughout. Outbound HTTP is **aiohttp only**, through `engine/aiohttp_session.py`
  (`LoopLocalSession`, `per_phase_timeout`, `raise_for_status`).
- Ruff `TID251` bans `httpx`, `requests`, `urllib*`, `http.client`, and `time.time`. Use
  `time.perf_counter()` for durations.
- Concurrency:
  - Never create `asyncio` primitives at import time.
  - Use `threading.Lock` for process-global state, around await-free sections only.
  - Key coalescing futures by `(loop, key)`.

**API layer**

- Handlers in `api/http.py` never touch the DB: no `acquire_with_retry`, `conn.*`, raw SQL, or
  `fq_table`. They call a `MemoryEngine` method that returns typed models, and pass
  `request_context` through. A `None` result becomes a 404.
- Error mapping goes through `_internal_error(exc, where)`:

  | Error                      | Status              |
  | -------------------------- | ------------------- |
  | `OperationValidationError` | its own status      |
  | store unavailable          | 503 + `Retry-After` |
  | unstorable text            | 400                 |
  | LLM refusal                | 422                 |
  | anything else              | 500, logged         |

  Domain exceptions such as `InvalidRetainRequestError` and `BankDeletedError` live beside the
  engine code.

- List endpoints paginate:
  `limit: Annotated[int, Query(ge=0), TRIM_TO_PAGE] = 100, offset: int = Query(default=0, ge=0)`
  (see `pagination.py` and `list_documents`). The bound must reach the SQL, and consumers (control
  plane, CLI, MCP) must page too.
- No `BaseHTTPMiddleware` and no `@app.middleware("http")`. Write pure ASGI (`api/observability.py`,
  `api/disconnect.py`), or an `APIRoute` subclass (`api/unknown_params.py`).
- Memory-bank routes are `/v1/default/banks/{id}`. Knowledge-bank routes are
  `/v1/default/knowledge-banks/{id}` and use the `kb` naming (`HINDSIGHT_API_KB_*`, `kb_*`).
  `refuse_knowledge_bank` enforces the split.

**SQL**

- Every statement on a multi-bank table needs a `bank_id` predicate, including composite-PK ids like
  `document_id` and `mental_models.id`.
- No Postgres advisory locks; only `migrations.py` is grandfathered.
- No SQL `LEFT`, `SUBSTRING`, or `length` on user text (SQL_ASCII counts bytes). Slice in Python.

**Config**

- Only `config.py` may read `HINDSIGHT_API_*` (`tests/test_config_is_the_only_env_reader.py`).
- Bank-overridable fields go in `HindsightConfig._CONFIGURABLE_FIELDS`. Read them through
  `ConfigResolver` (`hindsight_api/config_resolver.py`: `get_bank_config` and
  `resolve_full_config`).
- `get_config()` raises `ConfigFieldAccessError` if you read a configurable field from it.
- New flags must also go in `.env.example`, then copy that file byte-identical to
  `hindsight-embed/hindsight_embed/env.example`.

**Registration checklists**

- New MCP tools: `_ALL_TOOLS` and `tools_to_register` in `mcp_tools.py`, `_SINGLE_BANK_TOOLS` in
  `api/mcp.py`, and `getMcpToolGroups` in the control plane's `bank-config-view.tsx`. Update the
  tool-count asserts.
- New PG tables go in `BACKUP_TABLES` in `admin/cli.py`, parents first.
- Migrations need both the PG and Oracle halves via `run_for_dialect`
  (`tests/test_migration_shape.py`).

**Sibling parity.** When one member of a family changes, check the others:

- the PG and Oracle halves of a migration
- the Python and TS client wrappers
- the coding-agent harnesses
- the LLM providers
- the dataplane and the control plane

**Comments and scope**

- Comment the _why_ of non-trivial decisions, and note the prior approach when you change it.
- No speculative error handling, one-off helpers, or compatibility shims.

**TypeScript / control plane**

- Prettier: double quotes, semicolons, width 100, `trailingComma: es5`. ESLint flat config.
- knip blocks orphaned files and unused deps.
- Mobile-safe at 390px:
  - tables via `components/ui/table.tsx`
  - sub-tabs via `components/ui/underline-tabs.tsx`
  - `min-w-0` on grid sections
  - `h-dvh`, not `h-screen`
- Read `hindsight-control-plane/AGENTS.md` first: this Next.js has breaking changes, and its docs are
  in `node_modules/next/dist/docs/`.

## Important Files

| File                                                   | Role                                                                                 |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `hindsight-api-slim/hindsight_api/main.py`             | `hindsight-api` entry (`_parse_cli_args`, `main`)                                    |
| `…/worker/main.py`, `…/admin/cli.py`                   | `hindsight-worker` and `hindsight-admin` entries                                     |
| `…/engine/memory_engine.py`                            | Orchestrator (~25k lines): public `*_async` ops and `execute_task` handlers          |
| `…/api/http.py`, `…/api/mcp.py`, `…/mcp_tools.py`      | REST routers, MCP server, MCP tool registry                                          |
| `…/config.py`, `…/config_resolver.py`                  | `HindsightConfig` and the global → tenant → bank resolver                            |
| `…/engine/memories/base.py`                            | Store interface and typed records                                                    |
| `…/alembic/versions/`                                  | Migrations (PG and Oracle via `hindsight_api/alembic/_dialect.py`)                   |
| `hindsight-api-slim/pyproject.toml`                    | Extras (`local-ml`, `embedded-db`, `oracle`, `all`), ruff, ty, pytest config         |
| `pyproject.toml`, `package.json` (root)                | uv workspace and npm workspaces                                                      |
| `ruff.toml` (root)                                     | Lenient ruff for integrations (F401/F841 ignored, `tests/**` not linted)             |
| `.env.example`                                         | Single env template (~1000 lines); `setup.sh` copies it to `.env`                    |
| `hindsight-docs/docs/developer/configuration.mdx`      | User-facing config reference; document new flags here                                |
| `scripts/release.sh`, `scripts/release-integration.sh` | Core release; integration release (`VALID_INTEGRATIONS`)                             |
| `.github/workflows/test.yml`                           | All CI: `detect-changes` path filters, `verify-generated-files`, `check-unused-code` |

## Runtime/Tooling Preferences

- **Package managers:**
  - Python: **uv** (`uv sync --frozen`). The root workspace covers `hindsight-all`, `hindsight-api`,
    `hindsight-api-slim`, `hindsight-all-slim`, `hindsight-dev`, `hindsight-clients/python`, and
    `hindsight-embed`.
  - Node: **npm** workspaces, not pnpm or bun. Members: `hindsight-control-plane`,
    `hindsight-clients/typescript`, `hindsight-docs`, `hindsight-all-npm`.
- **Outside the workspaces:** integrations, system tests, integration tests, and evals each have
  their own `pyproject.toml` and `uv.lock`, so run `uv` inside them.
- **Runtimes:**
  - Python 3.11 (`.python-version`).
  - Node 20–22 in CI; `hindsight-all-npm` needs Node 22 or later.
  - Rust stable, edition 2021.
  - Go 1.18 for the Go client.
- **Embedded DB:** the embedded Postgres (pg0) needs `uv sync --extra embedded-db`. Local
  embeddings and reranking need `local-ml`.
- **Git hooks:** `npm install` runs `scripts/setup-hooks.sh`, which sets
  `core.hooksPath=.githooks`. The pre-commit hook runs every `scripts/hooks/*.sh`: lint, the unused
  check, and docs-skill drift.
  - Don't bypass it. If it fails on drift, `git add skills/hindsight-docs/`.
- **Generated files, never hand-edit:**
  - `hindsight-docs/static/openapi.json`
  - the SDKs in `hindsight-clients/*`, except the wrappers
  - `skills/hindsight-docs/`
  - `hindsight-docs/docs-integrations/hermes.md`
  - the coding-agents skills and docs page
- **What CI checks on generated files:** `verify-generated-files` regenerates all of the above, runs
  `lint.sh`, and fails on any diff. So run `lint.sh` before regenerating the README-derived docs.
- **Docs and changelogs:**
  - API examples in the docs must use `<CodeSnippet>` backed by tested files under
    `hindsight-docs/examples/api/` (`# [docs:section]` markers).
  - Docs fixes that must go live now also need copying into the latest `versioned_docs/version-X.Y/`.
  - Never add "Unreleased" changelog entries.
- **GitHub labels:** only labels that already exist (`gh label list`).
- **Stale `CONTRIBUTING.md`:** it still says `hindsight-api/` for setup and tests. Use
  `hindsight-api-slim/`.

## Testing & QA

**api-slim** (`hindsight-api-slim/tests/`): pytest + pytest-asyncio (`asyncio_mode = "auto"`) +
xdist.

- Defaults: `--timeout 300 -n 8 --dist loadgroup`.
- Name files `tests/test_<topic>.py` and functions `async def test_<behavior>(memory,
request_context)`.
- Fixtures (`tests/conftest.py`):
  - `memory` is a `MemoryEngine` with `MockLLM` and `SyncTaskBackend`.
  - One shared pg0 is started under a filelock across workers. Set `HINDSIGHT_API_DATABASE_URL`
    to use an external PG instead.
  - Isolate tests by unique `bank_id`.
- Assert through the engine's read API (`list_memory_units`, `list_entities`, `recall_async`), not
  raw SQL on memory tables.
- Stub HTTP upstreams with `tests/aiohttp_stub.py::stub_server`.

**Markers**

| Marker                        | Meaning                   |
| ----------------------------- | ------------------------- |
| `hs_llm_core`                 | real LLM, single provider |
| `hs_llm_mat`                  | provider matrix           |
| `oracle`                      | needs `ORACLE_TEST_DSN`   |
| `memory_backend_incompatible` | asserts raw store rows    |
| `integration`, `slow`         | —                         |

CI shards the default run with pytest-split and `-m "not hs_llm_mat and not hs_llm_core"`.

**LLM behaviour.** Use a real LLM plus `tests/llm_judge.py::assert_meets_criteria`. The judge
defaults to Gemini, independent of the provider under test. Never hard-assert `fact_type` or
attribution. Cover the deterministic mechanics separately with fast mock tests.

**System tests** (`hindsight-system-tests/`): blackbox stories `tests/test_NN_<story>.py`.

- They run serially against `pg0://hindsight-systest:15499` and a stub LLM; any undeclared LLM call
  fails the test.
- Wait for background work with `settled()`. Every story must pass when run alone.
- Required for any new user-facing capability, or when two capabilities meet for the first time.

**Other suites**

| Suite             | Framework                              | Location                                                  |
| ----------------- | -------------------------------------- | --------------------------------------------------------- |
| Control plane     | vitest                                 | `hindsight-control-plane/tests/**/*.test.ts(x)`           |
| Coding-agents     | vitest                                 | colocated `src/*.test.ts`; `*.e2e.test.ts` opt-in         |
| CLI               | `cargo test`                           | `hindsight-cli`                                           |
| Integrations      | `uv run pytest tests -v` or `npm test` | each package                                              |
| Integration tests | pytest                                 | `hindsight-integration-tests/`; needs a running server    |
| Evals             | pytest                                 | `hindsight-system-evals/`; real providers, not run on PRs |

**Guard tests that fail on convention drift**

- `test_migration_shape.py`
- `test_store_table_boundary.py`
- `test_config_is_the_only_env_reader.py`
- `test_backup_tables_covers_entire_schema`
- the `*_parity.py` tests (providers, MCP tools, hooks)
- `hindsight-embed/tests/test_env_template.py`
- `coding-agents/src/docs-freshness.test.ts`
- `hindsight-control-plane/tests/lib/harness-logo.test.ts`

**Coverage.** No coverage threshold. Expectations:

- New endpoints get integration tests.
- New integrations get a CI job `test-<name>-integration` plus `detect-changes` outputs, an entry
  in `VALID_INTEGRATIONS`, and an entry in the `INTEGRATIONS` dict in
  `hindsight-dev/hindsight_dev/generate_changelog.py`.
