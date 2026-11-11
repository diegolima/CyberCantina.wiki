# Providers, Models & Embeddings

CyberCantina separates **Providers** (where models live and how to authenticate) from **Model Roles** (which model handles creative prose vs. background state analysis vs. memory vectors).

---

## 1. Managing Providers

Navigate to **Admin Settings → Providers** (admins manage system-wide providers shared by all users; when BYOP is enabled, regular users can also add private providers in **Profile → Preferences → Providers**).

### Supported Provider Types

| Provider Type | Intended Backends | Notes |
| :--- | :--- | :--- |
| **`ollama`** | Local/remote **Ollama** OR any **OpenAI-compatible server** (`llama.cpp` server, `vLLM`, `LM Studio`, `Aphrodite`, etc.) | Probes native `/api/tags` first. If that returns `404`, automatically probes `/v1/models` and marks the endpoint as `openai_compat`. |
| **`openrouter`** | **OpenRouter** (`https://openrouter.ai/api/v1`) | Requires an OpenRouter API key. Syncs model catalog metadata and supports disabling reasoning overhead (`reasoning: {"effort": "none"}`) on Clerk/prose calls where needed. |
| **`aihorde`** | **AI Horde** OpenAI gateway (`https://oai.stablehorde.net/v1`) | Optional API key (defaults to anonymous key `0000000000`, serialized via an internal request semaphore). Probes active workers/queue depth and automatically falls back if a selected worker goes offline. |

### Probing & Startup Auto-Configuration

* Click **Test / Probe** on any draft or saved provider to verify connectivity, protocol (`ollama_native` vs. `openai_compat`), and available chat/embedding models.
* A background task re-probes system providers every **5 minutes**.
* On backend startup, `auto_configure_ollama_models()` checks configured Ollama endpoints and switches missing default Actor/Clerk model names to an installed chat model if available (without touching per-user overrides).

---

## 2. Assigning Models: Actor vs. Clerk

Open **Admin Settings → Models** (or **Profile → Preferences → Models** when per-user overrides are permitted).

CyberCantina divides turn work across two LLM roles:

1. **Actor**
   * Generates in-character narrative prose (Phase 4) and Narrator responses, plus character/world wizards, SillyTavern distillation, and bio/persona trait extraction.
   * Typically uses a creative 7B–70B+ prose model with moderate-to-high temperature (default `0.8`, `max_tokens: 1024`, Ollama `num_ctx: 12k`).
2. **Clerk**
   * Handles Phase 1 pre-turn analysis (intent, spatial checks, entity queries, dice triggers, speaker selection), Phase 3 character `<cognition>`, Phase 5 post-turn world clock/state updates, inventory arbitration, episodic summarization, and Magic Wand enrichment.
   * Uses low temperature (default `0.2`, `max_tokens: 768`, Ollama `num_ctx: 8k`) and structured JSON Schema output (`format` on Ollama, `response_format` on OpenAI-compatible endpoints).
   * Can run on a fast small language model (e.g., `qwen2.5:3b` or `llama3.2:3b`), optionally **offloaded entirely to CPU** so your GPU VRAM stays dedicated to the Actor!

### Role Configuration Options

* **Clerk Mirrors Actor (`clerk_mirrors_actor`)**: Links Clerk's provider and model selection to Actor while keeping separate temperature/token/keep-alive sampling sliders (and automatically shares Actor's Ollama `num_ctx`—as does selecting the same Ollama model on the same host—to avoid runner reloads). Ideal when using a cloud API or a single shared GPU model.
* **Context size (`num_ctx`, Ollama only)**: Configures the context window passed in Ollama `options` (defaults: **`12k`** Actor / **`8k`** Clerk). When Clerk mirrors or shares the same Ollama model as Actor, Clerk inherits Actor's `num_ctx`. Native Ollama Actor calls also enforce this ceiling by trimming oldest Zone 3 turns before Zone 1 can clip. See [Context Sizing & Performance](Context-Sizing-and-Performance) for detailed VRAM and preset recommendations.
* **Run Clerk on CPU (`run_on_cpu`, Ollama only)**: Injects `num_gpu=0` on Ollama calls so a lightweight Clerk model runs on system RAM/CPU instead of evicting your Actor model from GPU VRAM.
* **Keep Alive (`keep_alive_minutes`)**: Controls Ollama's model retention (`-1` indefinite, `0` unload immediately, default `30` minutes).
* **Character Agent Dispatch Mode (`agent_dispatch_mode`)**:
  * **`sequential`** (default): Runs multi-character cognition and post-turn state agents one by one. Best for single-GPU local servers (like Ollama) to avoid queue timeouts.
  * **`parallel`**: Dispatches character agents concurrently via `asyncio.gather`. Best for cloud APIs or multi-slot vLLM/llama.cpp servers.

### Crucial Tip for Local Ollama Setups

If you use two distinct Ollama models (for example, an 8B–24B Actor + a 3B Clerk), launch Ollama with:

```bash
OLLAMA_MAX_LOADED_MODELS=2 ollama serve
```

Otherwise Ollama defaults to loading one model at a time on some setups and thrashes VRAM/RAM swapping models twice per turn. (If you enable **Clerk Mirrors Actor** to use one shared model, a single loaded model slot is sufficient.)

### Hybrid Tip: Cloud Actor + Local Ollama Clerk

Even if you connect a cloud provider (such as OpenRouter) for creative **Actor** prose, you can still point the **Clerk** role to a local Ollama instance running a compact `3B–8B` model (for example `qwen2.5:3b`, `qwen2.5:7b`, or `llama3.2:3b`).

Because the Clerk handles all background structured work—intent analysis, character cognition, world clock/state tracking, inventory arbitration, and story summaries—offloading it to a modest local GPU can substantially reduce cloud API token usage while reserving cloud inference for final narrative prose. *(When Actor runs in the cloud and only Clerk runs in Ollama, you only need `1` model loaded locally.)*

---

## 3. Offline Heuristic Simulation Fallback

Under **Admin Settings → Models → LLM Resilience & Fallback**:

* **Allow heuristic offline simulation if a provider is unreachable (`allow_offline_fallback`, default `False`)**:
  * When **Off**, any unreachable or failing provider surfaces an error clearly in the UI.
  * When **On**, CyberCantina executes the entire 5-phase turn pipeline (pre-analysis, d20 rolls, cognition, prose, post-turn clerk updates, and wizards) using deterministic offline heuristics—useful for UI testing, demonstrations, or developing without a GPU.

---

## 4. Semantic Vector Embeddings & Memory Settings

Under the **Semantic Vectors & Memory** card in **Admin Settings → Models**:

### Embedding Modes

| Mode | Dependencies | How It Works |
| :--- | :--- | :--- |
| **`local_hash`** (default) | Zero external dependencies | Deterministic n-gram + word feature-hashing (`384` dimensions by default). Instant, offline, and requires no downloaded embedding model. |
| **`openai_compat`** | Configured system provider | Calls Ollama `/api/embed` or `/v1/embeddings` (default model `nomic-embed-text`) for true neural embeddings; falls back to `local_hash` if the embedding model is not pulled yet. |
| **`fastembed`** | Optional `embeddings` extra (`fastembed`) | Runs local ONNX text embeddings in-process inside the backend. |

> **Reindexing:** Vector entries store an `embedding_fingerprint` identifying which embedding space generated them. Whenever you switch embedding modes or models, previously indexed memories are flagged as stale and skipped in vector comparisons until you click **Reindex** in **Admin Settings → Models** (which runs `POST /api/admin/embeddings/reindex`).

### 3-Tier Memory Thresholds

| Setting | Default | Range | Effect |
| :--- | :---: | :---: | :--- |
| **Working Memory Turns** | `12` | `4–64` | Number of verbatim recent turns kept in Zone 3 before oldest turns compress into Zone 2 summaries. |
| **Episodic Chunk Size** | `6` | `2–32` | Slice size compressed into a Zone 2 Episodic Summary once working memory overflows. |
| **Max Scene Flags** | `10` | `1–50` | Maximum active tactical/environmental flags retained in world snapshots via sliding FIFO. |
| **Ephemeral Memory Lifespan** | `40` | `4–200` | Turns before unpromoted Clerk-extracted ephemeral character memories compact into a single permanent memory shard. |
| **RAG Top-K** (`memory_config.rag_top_k`) | `4` | `1–15` | Maximum recalled vector shards/lore entries injected into Zone 4 per character. |

For guidance on matching `N`, `K`, prompt presets, and `max_tokens` to your Ollama `num_ctx`, see [Context Sizing & Performance](Context-Sizing-and-Performance).

---

**Next:** [Authentication, Multi-User & Security](Authentication-Multi-User-and-Security)
