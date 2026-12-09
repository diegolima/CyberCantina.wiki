# Developer Guide & Roadmap

Resources for contributors modifying CyberCantina's backend, frontend, prompts, or schemas.

---

## 1. Repository Layout

```text
cybercantina/
├── AGENTS.md                   # Top-level architecture & LLM sanitization guardrails
├── VISION.md                   # Core design philosophy & tenets
├── TODO.md                     # Active engineering backlog
├── docker-compose.yml          # Pre-built alpha images deployment
├── docker-compose.dev.yml      # Local source build compose
├── backend/
│   ├── AGENTS.md               # CARE, Zone 4, Phase 3 & serialization invariants
│   ├── pyproject.toml          # Python >= 3.14 dependencies & extras
│   ├── app/
│   │   ├── main.py             # FastAPI app, AppDomainError handler, startup seeding
│   │   ├── config.py           # AppSettings, ModelProfile, EmbeddingProfile, MemoryTierConfig
│   │   ├── errors.py           # Shared leaf AppDomainError HTTP exception hierarchy
│   │   ├── auth.py             # Argon2id, sessions, WebAuthn
│   │   ├── dependencies.py     # Effective user settings, curated media helpers, pruning
│   │   ├── db/                 # schema.sql, connection.py, repository.py, subrepos/, repos/, vector_store.py, provider_store.py, seed.py
│   │   ├── engine/             # phases 1-5, affective_engine.py, choices.py, mentions.py, world_clock.py, llm_client.py
│   │   ├── prompts/            # defaults.py, renderer.py
│   │   ├── providers/          # probe.py, resolver.py, seeder.py, settings_service.py, openrouter_catalog.py, local_relay.py, webgpu_catalog.py
│   │   ├── routers/            # Modular FastAPI endpoints, error_boundary.py, campaign_routes/guards.py
│   │   ├── schemas/            # Pydantic v2 models & validators
│   │   ├── security/           # secret_box.py, url_policy.py
│   │   ├── services/           # import_export_service.py (.zcc)
│   │   └── wizards/            # character_wizard, world_wizard, character_extractor, sillytavern_*
│   └── tests/                  # Pytest suite covering engine, CARE math, auth, security, wizards
└── frontend/
    ├── AGENTS.md               # Card deck, popover, and profile/admin parity UI rules
    ├── package.json            # React 18, TypeScript, Vite, Vitest, lucide-react
    └── src/
        ├── App.tsx             # Application root & state orchestration
        ├── api.ts              # Typed REST & SSE client
        ├── types.ts            # Frontend TypeScript contracts
        ├── components/         # HomeScreen, ChatStage, LiveInspector, SpatialTopologyView, Modals
        ├── hooks/              # useMagicWand.ts
        ├── local/              # ollamaDriver, webgpuDriver, webgpu.worker, webgpuCatalog, webgpuCapabilities
        ├── providers/          # LocalRelayContext (WebSocket browser inference relay)
        └── utils/              # choiceCommand, entityImages, mentions, noteSearch, unit tests
```

---

## 2. Running Tests & Verification

All required test suites should pass before opening a PR:

### Backend Tests & CI Checks
Always run via the backend virtualenv (`asyncio_mode = "auto"` in `pyproject.toml`), including expanded `ruff` (`B`, `UP`, `SIM`, `ASYNC`, `RUF`, selective `S`), staged `pyright` (`--pythonpath .venv/bin/python` for unactivated shells), `tach` layer checks, code-budget clean caps, and architecture doc verification:

```bash
cd backend && .venv/bin/ruff check app tests ../scripts/generate_arch_docs.py ../scripts/check_code_budgets.py && .venv/bin/pyright --pythonpath .venv/bin/python && .venv/bin/tach check
backend/.venv/bin/python scripts/check_code_budgets.py --check-clean-caps
backend/.venv/bin/python scripts/generate_arch_docs.py --check
backend/.venv/bin/pytest backend/tests
```

### Frontend Build & Unit Tests

Includes correctness-only ESLint v9 checks (`frontend/eslint.config.mjs`, enforcing `react-hooks/rules-of-hooks` and `react-hooks/exhaustive-deps` across `frontend/src` with `--max-warnings=0`), clean-room TypeScript, dependency boundary checks, mechanics catalog sync, CSS audit, production build, and Vitest unit tests:

```bash
npm --prefix frontend run lint && (cd frontend && npx tsc --typeRoots ./node_modules/@types --noEmit) && npm --prefix frontend run mechanics:check && npm --prefix frontend run arch:check && npm --prefix frontend run css:audit && npm --prefix frontend run build && npm --prefix frontend test
```

### Contributor Guidelines
* Read [AGENTS.md](https://github.com/diegolima/CyberCantina/blob/main/AGENTS.md), [backend/AGENTS.md](https://github.com/diegolima/CyberCantina/blob/main/backend/AGENTS.md), and [frontend/AGENTS.md](https://github.com/diegolima/CyberCantina/blob/main/frontend/AGENTS.md) before altering schemas, wizards, prompts, or CARE invariants.
* Mock external LLM calls (`llm_client.complete_structured`, `llm_client.stream_chat`) in automated tests rather than depending on live inference servers.
* Interactive API schemas are served at `http://localhost:8000/docs` when running the backend locally.

---

## 3. Roadmap & Open Frontiers

Planned work consolidated from [TODO.md](https://github.com/diegolima/CyberCantina/blob/main/TODO.md) and [VISION.md](https://github.com/diegolima/CyberCantina/blob/main/VISION.md):

### Security & Data Sovereignty
* **Database-Level Encryption at Rest:** Explore SQLCipher / SQLite encryption extensions with per-user/tenant key derivation from credentials or WebAuthn secrets.
* **Zero-Knowledge Client-Side Encrypted Backups:** Export/import `.cantina.enc` archives encrypted with Web Crypto API (AES-256-GCM) strictly in the browser.

### Simulation Integrity & Affordances
* **Structured Affordance Verification & Plan Linter (Phase 3 → Phase 4 Gate):** Deterministic validation scanning `<plan>` bullets for mechanical asset references absent from `equipped`, `inventory`, or active room `environmental_tags` to prevent phantom items from reaching narrative canon.

### Context Budget & Inference Telemetry
* **Exact Model-Native Token Calibration (`prompt_eval_count` & Usage Telemetry):** Capture ground-truth token counts from Ollama (`prompt_eval_count` / `eval_count`) and OpenAI-compatible `usage` payloads in `LLMClient`, calibrate `assemble_four_zone_messages` trimming ratios per model/language without external tokenizers, and expose prompt-utilization diagnostics.

### Autonomous World & Memory Evolution
* **Off-Screen NPC Routines & Rumor Propagation:** Background character movement schedules and rumor spreading across spatial graph edges while the player is away.
* **Graph-RAG & Reflection Cycles:** Graph linking between character relations, lore, and episodic clusters, plus sleep/reflection consolidation and memory decay.
* **Extensible Mechanics Modules:** Configurable dice systems (d100, dice pools, narrative tokens), condition tracking, and inventory attribute systems.
* **Native Inference Engine KV-Cache Integration:** Direct slot/branch KV-cache snapshotting with runtimes like `llama.cpp`.
* **Rich UI Extensions:** Inventory drag-and-drop and expanded branching inspectors.
