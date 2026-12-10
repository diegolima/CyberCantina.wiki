# Providers, Models & Embeddings

CyberCantina separates **Providers** (where models live and how to authenticate) from **Model Roles** (which model handles creative prose vs. background state analysis vs. memory vectors).

---

## 1. Managing Providers

Navigate to **Admin Settings → Providers** (in Multi-User Mode with BYOP enabled, regular users can also manage private providers in **Profile → Preferences → Providers**; in Single-User Local Mode, providers and role assignments are managed exclusively in **Admin Settings**).

### Guided Model Setup Wizard ("Help me choose")

If you are unsure which provider or model pairing fits your hardware or cloud budget, click **Help me choose** in **Admin Settings → Providers** or **Profile → Preferences → Providers** (also linked from the zero-provider notice in **Models** and the **`Guided Setup`** split button on the Home Deck WebGPU banner, with **`Manual Setup`** in its dropdown and a **`Configure manually`** link on Step 1):

1. **Hosting Path (`Step 1`):** Choose **"I don't have anything set up"** (runs a live **WebGPU** browser-GPU check with immediate fallback cards for **AI Horde (Free)**, **Cloud AI Service**, or installing **Ollama**), or select **"I have a local AI server"** and/or **"I want to use a cloud AI service"** (check both together to configure a hybrid local + cloud setup in one pass: Local → Cloud).
2. **Connect & Verify (`Step 2`):**
   * **Reuse vs. Create new:** If a matching provider already exists in scope, the wizard selects **Reuse existing** by default. When that provider is healthy, connection fields are hidden so you can click **Continue →** immediately; if unreachable, a warning and **Re-check Connection** button appear (plus an inline **Replace API Key** box on Cloud auth errors). Switch to **Create new** at any time to enter a separate endpoint URL or key—clicking **Continue →** automatically runs **Test Connection** once required fields are filled.
   * **Local servers:** Pick **Ollama**, **LM Studio**, **KoboldCpp**, **`llama.cpp` server**, or **vLLM / TabbyAPI / Custom**. In **Admin Settings**, choose whether the daemon runs on the CyberCantina server/LAN (**Same machine or local network**, auto-checking `localhost` and `host.docker.internal` for Docker setups) or via **Browser Relay** (relays requests through your browser to a server on your device while the tab is open); in **Profile (BYOP)**, local loopback servers always connect through your browser. **Browser Relay currently supports Ollama only** (requires a secure `https://` or `localhost` page origin), and failing CORS/browser probes surface a 3-tab OS guide (**Windows**, **macOS**, **Linux**) for configuring `OLLAMA_ORIGINS`.
   * **Cloud services:** Pick **OpenRouter**, **NanoGPT**, **AI Horde (Free)**, or direct OpenAI-compatible presets (**OpenAI**, **DeepSeek**, **Groq**, **Google Gemini**, **Custom**), optionally keeping personal BYOP keys strictly in your browser according to the instance's credential storage policy, and click **Test Connection** or **Continue →**.
3. **Curated Model Selection (`Step 3`):** Pick **Storyteller (Primary)** and **Assistant (Auxiliary)** models from live-filtered curated recommendations alongside the full searchable model list. When your Storyteller uses an `openrouter` or `openai_compat` provider with a Claude model ID (matching `claude`, case-insensitive), an inline **Prompt Cache (Claude)** selector (`Off` / `5m` / `1h`, defaulting to `Off` on new providers and preserving any existing setting on reuse) appears directly beneath the Storyteller picker. When configuring Ollama with zero chat models installed, copyable VRAM-tiered `ollama pull` commands and **Re-check models** appear inline. If you pick a Cloud service and already have a healthy **Ollama** provider configured in scope, the wizard automatically offers **`Local Ollama (save costs)`** as a hybrid Assistant option; splitting one Ollama server across two distinct local models surfaces an OS-tabbed `OLLAMA_MAX_LOADED_MODELS=2` guide alongside the CPU offload toggle.
4. **Review & Apply (`Step 4`):** Confirm role assignments, turn dispatch mode (automatically `parallel` for pure non-Horde Cloud, `sequential` for local/WebGPU/AI Horde/Hybrid setups), optional recommended memory/output budgets, and an opt-in pause toggle if **Situational Model Routing** is active.

### Manual Provider Management

Click **+ Add provider** in the section header to create a provider manually (categorized into **Server & Cloud** / **Remote & Cloud** and **Browser**), use the quick enable/disable switch directly on any editable provider row, or click **Check all** (or **Check mine** in Profile) below the list to verify connectivity.

### Supported Provider Types

| Category | Provider Type | Intended Backends | Notes |
| :--- | :--- | :--- | :--- |
| **Server & Cloud** *(**Remote & Cloud** in Profile)* | **`ollama`** (`Ollama`) | Host-reachable **Ollama** server | Backend server connects directly. Pre-fills `http://localhost:11434` in Admin for one-click setup (keep blank/remote in Profile BYOP). Probes native `/api/tags` first (supporting `num_ctx`, `keep_alive`, and CPU offload); falls back to `/v1/models` if `/api/tags` returns `404`. |
| **Server & Cloud** *(**Remote & Cloud** in Profile)* | **`openai_compat`** (`OpenAI-Compatible`) | Any **OpenAI-Compatible** API (**OpenAI**, **Groq**, **Together**, **Mistral**, **DeepSeek**, **Fireworks**, **Gemini OpenAI endpoint**, **LiteLLM**, **vLLM**, **LM Studio**, **`llama.cpp` server**, **TabbyAPI**, etc.) | Connects directly to `{base_url}/models`, `/chat/completions`, and `/embeddings` without probing Ollama endpoints. Appends `/v1` automatically when no path is supplied, while preserving custom paths (e.g. `/openai/v1` or `/v1beta/openai`). API key / bearer token is optional (leave blank for unauthenticated local/LAN servers). Exposes **Prompt Cache (Claude)** (`Off` / `5m` / `1h`, default `Off`) for gateways supporting Anthropic `cache_control` blocks (e.g., LiteLLM); custom proxy model aliases must include `claude` (case-insensitive). |
| **Server & Cloud** *(**Remote & Cloud** in Profile)* | **`openrouter`** (`OpenRouter`) | **OpenRouter** (`https://openrouter.ai/api/v1`) | Extends the OpenAI-compatible driver. Requires an OpenRouter API key. Grants instant access to **Anthropic Claude**, **OpenAI**, and **Google Gemini** models. Syncs model catalog metadata, disables reasoning overhead (`reasoning: {"effort": "none"}`), omits incompatible `response_format: json_object` flags on Claude models, and offers opt-in **Prompt Cache (Claude)** (`Off` / `5m` / `1h`, default `Off`) for 4-zone Phase 4 prose breakpoints. See [Connecting Cloud Models via OpenRouter](Connecting-Cloud-Models-via-OpenRouter) for setup and cache pricing trade-offs. |
| **Server & Cloud** *(**Remote & Cloud** in Profile)* | **`nanogpt`** (`NanoGPT`) | **NanoGPT** (`https://nano-gpt.com/api/v1` or `https://api.nano-gpt.com/api/v1`) | Extends the OpenAI-compatible driver. Requires a NanoGPT API key. Provides OpenAI-compatible access to multi-vendor chat models (including routing suffixes like `:fast`, `:cheap`, `:caching`) and dedicated embedding models (`/embedding-models`). Supports disabling reasoning overhead (`reasoning: {"effort": "none"}`). **Note:** **Test / Probe** verifies endpoint reachability and downloads the public model catalog only—it does **not** validate your API key (authentication errors appear on your first turn or embedding call). |
| **Server & Cloud** *(**Remote & Cloud** in Profile)* | **`aihorde`** (`AI Horde`) | **AI Horde** OpenAI gateway (`https://oai.stablehorde.net/v1`) | Extends the OpenAI-compatible driver. Optional API key (defaults to anonymous key `0000000000`, serialized via an internal request semaphore). Probes active workers/queue depth and automatically falls back if a selected worker goes offline. |
| **Browser** | **`webgpu`** (`WebGPU`) | **WebGPU** (`@mlc-ai/web-llm` in a Web Worker) | Zero-install local inference directly on the visitor's GPU. Runs curated 1.7B–8B `q4f16_1-MLC` models (~1.8–5.7 GB browser cache download) with automatic `4k`/`8k` context clamping. |
| **Browser** | **`browser_ollama`** (`Ollama (Browser Relay)`) | **Local Ollama on the user's own PC** (`http://localhost:11434` / `127.0.0.1`) via Browser Relay | The user's browser connects to their local Ollama and streams tokens back to the backend over `/api/local-relay/ws`. Requires `OLLAMA_ORIGINS` and allowing the browser's Local Network Access prompt. |

### Probing, Colours, Quick Toggle & First-Boot Defaults

* New providers default to enabled and automatically suggest the first unused accent colour (`Cyan`, `Purple`, `Indigo`, `Bronze`, falling back to `None` once all four are in use).
* Use the quick enable/disable toggle on each editable provider card header to toggle availability without expanding the editor (disabling a system provider currently assigned to Actor, Clerk, Embedding, or a routing rule is blocked with an inline conflict notice listing the active roles).
* Click **Test connection** inside the editor—or **Check all** / **Check mine** below the provider list—to verify connectivity, protocol (`ollama_native` vs. `openai_compat`), and available chat/embedding models.
* A background task re-probes server-reachable system providers every **5 minutes** (skipping `browser_ollama` and `webgpu`, which are probed directly in each user's browser).
* On **first boot** of a fresh database (when no `ACTOR_BASE_URL` / `CLERK_BASE_URL` env override is set), CyberCantina checks `http://localhost:11434/api/tags`. If no server Ollama is running, it automatically pre-configures **WebGPU** (`Qwen2.5-3B-Instruct-q4f16_1-MLC`, `4k` context, `clerk_mirrors_actor = true`, `allow_user_providers = true`) so CyberCantina works out of the box.
* Whenever BYOP is enabled and **no enabled global/system providers** exist, newly registered accounts automatically receive a personal **WebGPU** provider and mirrored model profile.
* On backend startup, `auto_configure_ollama_models()` checks configured `ollama` endpoints and switches missing default Actor/Clerk model names to an installed chat model if available (without touching per-user overrides).

### Browser-Stored Credentials ("Store in Browser only")

For personal (`user`-scoped) **`openai_compat`**, **`openrouter`**, **`nanogpt`**, **`aihorde`**, and **`ollama`** providers, CyberCantina supports storing your API key or bearer token **exclusively in your browser** (`localStorage`, scoped per user and provider) instead of the server database (subject to the instance's **Provider Credential Store** policy in [Authentication, Multi-User & Security](Authentication-Multi-User-and-Security)):

* **Zero-Server-Knowledge Execution:** When **Store in Browser only** is checked, neither draft connection tests (**Test connection**) nor saved probes nor turn completions send your key to the CyberCantina server. Your browser makes the `fetch()` request directly to your OpenAI-compatible endpoint, OpenRouter, NanoGPT, AI Horde, or Ollama server and streams token deltas back over `/api/local-relay/ws`.
* **NanoGPT Probe Note:** Because NanoGPT's `/api/v1/models` and `/api/v1/embedding-models` endpoints are publicly readable without authentication, **Test / Probe** only validates reachability and catalog loading—an invalid, expired, or unfunded NanoGPT API key will not fail the connection test and will surface as a `401`/`403` error when running an actual turn or embedding request.
* **Device & Browser Locality:** Keys stored in the browser do not sync across devices, browsers, or private/incognito sessions. Opening your account on another browser shows **`Key missing in this browser`** until you re-enter the key on that device.
* **Keep the Tab Open During Turns:** Like `browser_ollama` and `webgpu`, browser-credentialed providers require an open, connected browser tab while a turn (including Phase 5 Clerk state updates) is running.
* **Remote `ollama` CORS & Mixed Content:** When CyberCantina is loaded over `https://`, browsers block direct `http://` requests to non-loopback Ollama hosts as Mixed Content. Use an `https://` reverse proxy with `OLLAMA_ORIGINS` CORS enabled for your CyberCantina origin (or use `browser_ollama` for `http://localhost:11434`).
* **AI Horde Keys:** Browser-stored `aihorde` providers require your personal AI Horde key and fail loudly (`browser_credential_missing`) rather than silently falling back to the anonymous `0000000000` queue.

### Browser-Hosted Inference (`browser_ollama` & `webgpu`)

Both browser providers keep CyberCantina's full 5-phase turn pipeline, KV-cache prompt assembly, Pydantic JSON-schema validation/retries, and SQLite state commits on the backend while delegating only model execution to the user's active browser tab over `/api/local-relay/ws` (tagged per tab via `X-Cantina-Tab-Id`):

* **Using `browser_ollama` (Local GPU via Browser):**
  * Restricted to loopback URLs (`localhost`, `127.0.0.1`, `[::1]`) because public `https://` pages block plain-HTTP LAN IPs as mixed content.
  * Users must start Ollama with CORS allowed for the CyberCantina origin (e.g., `OLLAMA_ORIGINS="https://your-host.example"`) and click **Allow** on Chrome/Firefox's Local Network Access prompt.
  * Supports full 8B–32B+ local models and `12k+` context windows, and can be paired per role with cloud providers (e.g., local Ollama Actor + OpenRouter Clerk).
* **Using `webgpu` (Zero-Install In-Browser GPU):**
  * Lazy-loads `@mlc-ai/web-llm` inside a Web Worker (`webgpu.worker.ts`) only when a `webgpu` provider is active, keeping the main bundle lightweight.
  * Requests `{ powerPreference: "high-performance" }` and requires hardware **`shader-f16`** support plus a real GPU adapter (software fallback adapters are rejected with guidance to switch to **Local Ollama** or **OpenRouter**). Supported out of the box in Chrome (Windows/macOS/Linux) and Firefox on Windows/macOS; Linux Firefox requires enabling `dom.webgpu.enabled` in `about:config`.
  * **Hardware Diagnostics & Fit Badges:** **Provider Editor** shows a live WebGPU diagnostics grid (Adapter vendor/architecture, `shader-f16`, `maxBufferSize` / `maxStorageBufferBindingSize`, free cache quota, and classified capability tier). **Model Picker** annotates WebGPU options with **`Recommended`**, **`Cached`**, **`High VRAM risk`**, **`Tight storage`**, or **`Unsupported`**, and warns if a selected model exceeds your browser's limits.
  * **Automatic Constrained Down-Tier & Opt-In Upgrades:** Desktop browsers start conservatively on `Qwen2.5-3B-Instruct` (`4k` ctx). Memory- or storage-constrained devices (`deviceMemory <= 4 GB`, mobile browsers, tight buffer limits, or `< 3.5 GB` free cache quota) automatically down-tier an untouched, uncached 3B default to `SmolLM2-1.7B-Instruct` (~1.8 GB) once per device, while capable desktops (`>= 1 GiB` storage buffer binding + sufficient free quota) expose one-click **`Try Qwen 3 4B`** or **`Try Qwen 2.5 7B`** (`8k` ctx) upgrades and dismissible decode `tok/s` nudges.
  * **OOM / `GPUDevice.lost` Recovery & VRAM Safety:** Serializes concurrent requests in a queue, clamps `context_size` per model (`4096` for 1.7B–3B, `8192` for 4B–8B), unloads stale VRAM on model switches, and catches `GPUDevice.lost` / OOM or `QuotaExceededError` failures by resetting the Web Worker cleanly and offering a one-click fallback toast (`7B/8B/4B → 3B → 1.7B`).
  * Displays a sidebar status pill with a one-click **Unload** button to free browser VRAM, plus a `beforeunload` warning if closing the tab mid-generation.

---

## 2. Assigning Models: Actor vs. Clerk

Open **Admin Settings → Models** (or **Profile → Preferences → Models** in Multi-User Mode when per-user overrides are permitted; in Single-User Local Mode, **User policies** is disabled and model configuration lives solely in **Admin Settings**). In Admin Settings, sections flow from **Model Cards (Primary · Main Prose / Auxiliary · Cognition & Clerk / Vectors · Semantic Memory & Recall)** → **Situational Model Routing** → **User policies** → a collapsed **Advanced Settings** card (showing a live summary of dispatch mode, offline fallback, and chapter limits, with detailed explanations surfaced via inline info tooltips). When no providers exist yet, a prompt lets you jump straight to the **Providers** tab. Each provider's configured color tag (`None`, `Cyan`, `Purple`, `Indigo`, or `Bronze`) carries through into turn card **Prose Model Pills** so you can tell at a glance which provider generated each response.

CyberCantina divides turn work across two LLM roles:

1. **Primary (`Actor`) — *Main Prose*** *(Feather icon)*
   * Generates in-character narrative prose (Phase 4) and Narrator responses, plus character/world wizards, SillyTavern distillation, and bio/persona trait extraction. *(The Brain icon is reserved across the interface for character Cognition.)*
   * Typically uses a creative 7B–70B+ prose model with moderate-to-high temperature (default `0.8`, `max_tokens: 1024`, Ollama `num_ctx: 12k`).
2. **Auxiliary (`Clerk`) — *Cognition & Clerk*** *(CPU icon)*
   * Handles Phase 1 pre-turn analysis (intent, spatial checks, entity queries, dice triggers, speaker selection), Phase 3 character `<cognition>`, Phase 5 post-turn world clock/state updates, inventory arbitration, episodic summarization, and Magic Wand enrichment.
   * Uses low temperature (default `0.2`, `max_tokens: 768`, Ollama `num_ctx: 8k`) and structured JSON Schema output (`format` on Ollama, `response_format` on OpenAI-compatible endpoints).
   * Can run on a fast small language model (e.g., `qwen2.5:3b` or `llama3.2:3b`), optionally **offloaded entirely to CPU** so your GPU VRAM stays dedicated to the Actor!

### Role Configuration Options

* **Clerk Mirrors Actor (`clerk_mirrors_actor`)**: Links Clerk's provider and model selection to Actor while keeping separate temperature/token/keep-alive sliders and Clerk's own **Reasoning Effort** setting (and automatically shares Actor's `num_ctx`—as does selecting the same Ollama model on the same host—to avoid runner reloads). Ideal when using a cloud API, a single shared GPU model, or **WebGPU** (so only one model loads into browser VRAM). *(Actor Anti-Repetition Presets and Advanced Samplers are never mirrored onto Clerk.)*
* **Reasoning Effort (`reasoning_effort`, under Advanced Parameters / Chapter / Routing Rules & GM Talk)**:
  * Choose **`Auto`** *(default)*, **`Off`**, **`Minimal`**, **`Low`**, **`Medium`**, or **`High`** independently for **Primary Actor**, **Clerk**, dedicated **Chapter Novelization Actor**, **Routing Rule** actors/clerks, and **GM Talk / Workspace Neuromancer** (`Profile → Preferences → Behavior → GM Talk`).
  * **Smart-Fast `Auto` Default:** On cloud/OpenAI-compatible providers under `Auto`, CyberCantina automatically suppresses hidden thinking (`Off`) on fast latency-sensitive passes (**Phase 1 Pre-Turn**, **Phase 4 Prose**, **Chapter Novelizer**, **GM Talk / Workspace Neuromancer**, and tool calls) while leaving provider default reasoning active on **Phase 3 Cognition**, **Phase 5 Clerk / Agents / Compaction / Spatial Improviser**, and **Wizards**. On local **Ollama / Browser Ollama**, `Auto` defaults to **`Off`** (`think: false`) for speed. Selecting any explicit tier (`Off` or `Minimal`–`High`) applies uniformly across every call on that profile (including enabling `"think": "low"|"medium"|"high"` on thinking-capable Ollama models, with automatic 2-stage fallback to boolean `true` or omitting `think` if a model rejects string efforts).
  * Models advertising `reasoning_supported_efforts` automatically disable unsupported tiers in the selector and clamp any mismatch to the nearest supported tier; OpenAI-compatible gateways only receive `"reasoning_effort": "none"` on `Off` when advertised in `supported_parameters`, and HTTP `400/422` rejections step down safely without corrupting higher explicit requests.
* **Anti-Repetition Preset & Advanced Samplers (`samplers`, Actor Prose Only)**:
  * Available on **Primary Actor** (Admin Settings / Profile Model Deck), **Routing Rule Target Actor**, and dedicated **Chapter Novelization Actor** profiles (when Chapter Novelization uses the Primary model, it inherits Primary's sampler preset automatically). **Clerk**, **Classifier**, structured JSON, and tool calls never receive creative or anti-repetition samplers.
  * **Upfront Presets:** Pick **`Default`** (provider/model defaults with zero extra fields sent), **`Balanced`** (subtle Min-P + Frequency/Presence/Repeat penalties + gentle DRY), **`Anti-Cliché`** (stronger DRY + light XTC + penalties for trope-heavy models), **`Grounded`** (tighter Top-P/Min-P + mild penalties), or **`Custom`**.
  * **Collapsed `Advanced Samplers` Drawer:** Expand to fine-tune individual sliders grouped into **Core Sampling & Repetition** (`Top-P`, `Min-P`, `Top-K`, `Frequency Penalty`, `Presence Penalty`, `Repeat Penalty`, `Repeat Window (last N)`) and **Extended Anti-Slop** (`DRY Multiplier`, `DRY Base`, `DRY Allowed Length`, `XTC Probability`, `XTC Threshold`). Editing any slider automatically switches to `Custom` while preserving sibling preset values; clear any field to leave it on `Auto`, or click **Reset to Default**.
  * **Window-Aware Cloud & Long-Form Guard (`v0.120.0+`):** OpenAI-spec `Frequency Penalty` and `Repeat Penalty` (`repetition_penalty`) accumulate across the *entire* output unless bounded by a sliding `Repeat Window (repeat_last_n)`. On unwindowed cloud gateways (`openrouter`, `nanogpt`), WebGPU, and `openai_compat` / `aihorde` endpoints without `repeat_last_n`, named presets (`Balanced`, `Anti-Cliché`, `Grounded`) automatically omit `Frequency Penalty` and `Repeat Penalty` on every turn while keeping `Min-P`, `Top-P`, `Top-K`, and `Presence Penalty` active. Under **`Custom`**, your explicit `Frequency` / `Repeat` penalties stay active on short turns (`<= 1,024` tokens) and are auto-bypassed only on long-form Actor calls (`> 1,024` tokens) or **Chapter Novelization** so long prose cannot decay mid-scene—leaving sliders editable and clearable (`Bypassed` pill + inline notice). Native **Ollama** and endpoints advertising `repeat_last_n` preserve full windowed presets across all turn and chapter lengths.
  * **Provider Filtering, Claude `Top-P` Rule & HTTP 400/422 Fallback:** CyberCantina automatically filters unsupported parameters per provider and model (`ollama` / `browser_ollama` skip DRY/XTC; `webgpu` keeps `Top-P` / penalties within window guard rules; `openrouter` and `aihorde` intersect with model-advertised `supported_parameters`; `claude` models omit `Top-P` whenever `Temperature` is set). If an OpenAI-compatible gateway rejects an extended parameter (`repeat_last_n` / DRY / XTC) with HTTP `400` or `422`, CyberCantina transparently retries by stripping unsupported sampler tiers—and cascades to drop unwindowed cumulative penalties on long-form calls—without failing your turn.
* **Context size (`num_ctx`, Ollama / Ollama (Browser Relay) / WebGPU)**: Configures the context window passed in Ollama `options` (defaults: **`12k`** Actor / **`8k`** Clerk) or WebGPU `context_window_size` (automatically clamped to `4k` or `8k` per model). When Clerk mirrors or shares the same Ollama model as Actor, Clerk inherits Actor's `num_ctx`. Native Ollama, `browser_ollama`, and `webgpu` Actor calls enforce this ceiling by trimming oldest Zone 3 turns before Zone 1 can clip. See [Context Sizing & Performance](Context-Sizing-and-Performance) for detailed VRAM and preset recommendations.
* **Run Clerk on CPU (`run_on_cpu`, Ollama / Ollama (Browser Relay))**: Injects `num_gpu=0` on Ollama calls so a lightweight Clerk model runs on system RAM/CPU instead of evicting your Actor model from GPU VRAM.
* **Keep Alive (`keep_alive_minutes`, Ollama / Ollama (Browser Relay))**: Controls Ollama's model retention (`-1` indefinite, `0` unload immediately, default `30` minutes).
* **Character Agent Dispatch Mode (`agent_dispatch_mode`, under Admin Settings → Models → Advanced Settings)**:
  * **`sequential`** (default): Runs multi-character cognition and post-turn state agents one by one. Best for single-GPU local servers (like Ollama) to avoid queue timeouts.
  * **`parallel`**: Dispatches character agents concurrently via `asyncio.gather`. Best for cloud APIs or multi-slot vLLM/llama.cpp servers.
* **GM Talk Role & Agentic Tools (`Profile → Preferences → Behavior → GM Talk`)**:
  * Point **GM Model Role** at **Clerk** and enable **GM Agentic Tools** to keep a prose-tuned **Primary** model writing narrative turns while a tool-capable **Clerk** (such as `qwen3`, `gemma4`, or an OpenRouter/OpenAI-compatible model) handles live Codex/turn lookups, single-round `lookup_game_rules` queries when `@mechanics` is referenced, and conversational World Codex proposals in **Neuromancer**. Providers without native tool calling (**WebGPU**, **AI Horde**) and non-tool chat templates automatically fall back to standard single-shot GM Talk / Read-Only Advisory mode with an inline notice (including deterministic `@mechanics` rule-snippet matching).
* **Workspace Neuromancer Health Gating, Tool Floor & Config Proposals (`v0.108.0+`–`v0.110.0+`)**:
  * Global **Workspace Neuromancer** reuses your effective GM settings (`gm_model_role`, `gm_temperature`, `gm_max_tokens`, `gm_tools_enabled`) and gates availability on the **effective GM model** (`primary` or `clerk`) via server probes (`ProbeService`) or browser-relay status (`LocalRelay` / `WebGPU`). `Allow heuristic offline simulation fallback` never substitutes canned replies here—when unhealthy or unconfigured, Neuromancer buttons stay visible but disabled with an actionable link to **Providers** / **Guided Setup**.
  * Tool-calling rounds automatically apply a bounded `max_tokens` floor (`2048–4096` tokens, clamped to remaining `context_size`) so multi-field JSON diffs do not truncate under compact `gm_max_tokens` defaults, while plain conversational replies continue to honor `gm_max_tokens`.
  * From the **Profile** or **Admin Panel** modals (or via `@settings:` mentions), **Workspace Neuromancer** can explain settings and stage role-scoped configuration proposals (`propose_config_changes`): non-admin users can adjust their own **Profile Preferences** and **User Model / Memory / Routing Overrides** (honoring `allow_user_model_overrides`, `allow_user_providers` BYOP visibility, and single-user authority), while **Admins** can also propose changes to **Global Models & Chapter Defaults**, **GM Settings**, **Memory & Recall**, **Situational Model Routing** (`rules` + `fallback_rule_id`), and **Chloromancer Housekeeping**. Paired `{provider_id, model}` changes commit as atomic checklist items rather than partial swaps.

### Situational Model Routing (Content-Aware Switching)

Found below the primary role cards in **Admin Settings → Models** (and **Profile → Preferences → Models** when per-user model overrides are allowed), **Situational Model Routing** automatically delegates matching turns and chapters to specialized secondary models without packing static "jailbreak" instructions into Zone 1 on ordinary turns. When disabled, the section collapses cleanly to its header row (showing a compact `N rule(s) saved` badge if rules exist).

* **Ordered Rules, Strict Precedence & Starter Templates:** Add up to `16` rules (or instantiate any of the 4 curated opt-in presets via **Add Starter Template**: *Mature / Intimate*, *Gritty Violence & Horror*, *Dark Themes / Moral Dilemmas*, and *High-Stakes Climax / Strategy*); new rules stay in draft inside the editor until you click **Save Rule**. When multiple rules cross their thresholds on a turn, **Strict** rules always outrank non-strict rules; within each tier, the highest-confidence match wins, and list order (`#1, #2…`) breaks exact ties and fast-trigger ties. The rule editor organizes settings with inline info tooltips (`i`), slider controls for Confidence Threshold and Target Actor sampling (**Temperature**, **Max Tokens**, and provider-aware **Context Size**—shown directly as `Context size (num_ctx)` for Ollama/WebGPU or gated behind **Custom context ceiling** for cloud providers), and a collapsed **Advanced** section for secondary options:
  * **Natural-Language Condition & Confidence Threshold** (`0.10–1.00`, default `0.70`), evaluated semantically against the scene.
  * **Deterministic Fast-Triggers** *(optional, in Advanced)*: Case-insensitive literal word-boundary keywords and/or **Narrator** modes (`describe`, `advance`, `complication`, `custom`) that match immediately without waiting on LLM classification (evaluated Strict rules first).
  * **Routing Scope (`actor_only` vs. `actor_and_clerk`)** *(in Advanced)*: Keep Phase 1/3/5 structured tasks on your Primary **Clerk** (`actor_only`), or also swap Phase 3 cognition and Phase 5 post-turn state updates to either a rule-specific Clerk or the routed Actor model with Clerk sampling (`actor_and_clerk`). If **Clerk Mirrors Actor** is enabled, CyberCantina surfaces a warning outside Advanced on `actor_only` rules so a stricter primary model isn't left digesting secondary prose in Phase 5.
  * **Strict Mode (`strict_no_primary_fallback`)**: Prioritizes the rule above all non-strict rules, protects its active sticky cooldown from being preempted by non-strict matches, and refuses to fail open onto the Primary model if the rule's configured Actor (or rule Clerk under `actor_and_clerk`) is unavailable—returning a clear error instead of leaking a sensitive scene onto a strict model.
  * **Scene Cooldown (`0–12` turns, default `3`; `1` on *High-Stakes Climax / Strategy*)** and optional **Zone 4 Prompt Addendum** *(in Advanced, appended strictly as ephemeral turn guidance without mutating Zone 1)*.
* **Zero-Extra-Call Piggyback vs. Dedicated Classifier:** By default, active rules piggyback on Phase 1 Clerk analysis with **zero extra LLM calls**; **Narrator** turns classify automatically because Phase 1 is skipped. Optionally check **Use dedicated Classifier model** to run a lightweight specialized model pre-Phase-1 instead.
* **Reactive Hard-Block Fallback Rule:** Pick any configured rule as a safety net when a provider rejects a prompt or blocks generation mid-request (`400`/`403` moderation error or zero-token `content_filter` stop)—retrying automatically once onto the fallback model across Phase 1, Phase 3, Phase 4 (before prose begins streaming), or Phase 5 (automatically swapping Clerk onto the fallback model when a Clerk phase is blocked, even for `actor_only` fallback rules), and staying inactive when Situational Model Routing is globally disabled. *(Note: **Allow heuristic offline simulation fallback** never swallows explicit provider safety blocks.)*
* **Test Rules Sandbox:** Open **Test Rules Sandbox** inside settings to run a dry-run check with a sample player message, recent-turn excerpt, and narrative mode against your unsaved draft rules—viewing per-rule confidence bars, winning rule, match source, and latency before saving.
* **User Overrides & Privacy:** When per-user model overrides are allowed, users can customize routing in **Profile → Preferences → Models** (with a one-click **Reset Routing** button in the section header that restores system defaults even while collapsed). Endpoint URLs (`base_url`) are never exposed to non-admin users, and exported `.zcc` archives strip private rule/provider IDs while keeping safe display metadata.

### Crucial Tip for Local Ollama Setups

If you use two distinct Ollama models (for example, an 8B–24B Actor + a 3B Clerk)—or add a secondary routed Ollama Actor—launch Ollama with sufficient loaded model slots (e.g. `OLLAMA_MAX_LOADED_MODELS=2` or `3`):

```bash
OLLAMA_MAX_LOADED_MODELS=2 ollama serve
```

Otherwise Ollama defaults to loading one model at a time on some setups and thrashes VRAM/RAM swapping models twice per turn. (If you enable **Clerk Mirrors Actor** to use one shared model, a single loaded model slot is sufficient.)

### Hybrid Tip: Cloud Actor + Local Ollama Clerk

Even if you connect a cloud provider (such as OpenRouter) for creative **Actor** prose, you can still point the **Clerk** role to a local Ollama instance running a compact `3B–8B` model (for example `qwen2.5:3b`, `qwen2.5:7b`, or `llama3.2:3b`).

Because the Clerk handles all background structured work—intent analysis, character cognition, world clock/state tracking, inventory arbitration, and story summaries—offloading it to a modest local GPU can substantially reduce cloud API token usage while reserving cloud inference for final narrative prose. *(When Actor runs in the cloud and only Clerk runs in Ollama, you only need `1` model loaded locally. See [Connecting Cloud Models via OpenRouter](Connecting-Cloud-Models-via-OpenRouter) for recommended pairings and setup steps.)*

---

## 3. Offline Heuristic Simulation Fallback

Under **Admin Settings → Models → Advanced Settings → LLM Resilience & Fallback**:

* **Allow heuristic offline simulation if a provider is unreachable (`allow_offline_fallback`, default `False`)**:
  * When **Off**, any unreachable or failing provider surfaces an error clearly in the UI.
  * When **On**, CyberCantina executes the entire 5-phase turn pipeline (pre-analysis, d20 rolls, cognition, prose, post-turn clerk updates, and wizards) using deterministic offline heuristics—useful for UI testing, demonstrations, or developing without a GPU.

---

## 4. Semantic Vector Embeddings & Memory Settings

Under the **Semantic Vectors & Memory** card in **Admin Settings → Models**:

### Embedding Modes

| Mode | Dependencies | How It Works |
| :--- | :--- | :--- |
| **`fastembed`** *(default when installed)* | Pre-bundled in Docker; `.[embeddings]` extra on bare metal | Runs asymmetric local ONNX neural embeddings in-process using **`BAAI/bge-small-en-v1.5`** (`384` dims, `query_embed` / `passage_embed`, weights pre-baked into the Docker image). Existing `local_hash` installs automatically migrate in the background on startup with zero RAG downtime; falls back safely to `local_hash` (stamping `local_hash\|384`) if unavailable. |
| **`local_hash`** *(bare-metal fallback)* | Zero external dependencies | Deterministic n-gram + word feature-hashing (`384` dimensions by default). Instant, offline, and requires no ONNX weights. |
| **`openai_compat`** | Configured system provider | Calls Ollama `/api/embed` or `/v1/embeddings` (default model `nomic-embed-text`) in batches for neural embeddings; falls back honestly to `local_hash` if the embedding model is unreachable. |

> **Reindexing, Turn Backfill & Zero-Downtime Upgrades:** Vector entries store an `embedding_fingerprint` (such as `fastembed|BAAI/bge-small-en-v1.5` or `local_hash|384`) identifying the exact embedding space that generated them—never poisoned on runtime fallback. Upgrading from `local_hash` keeps `local_hash` serving live searches while background re-embedding completes, then swaps atomically (and chains a one-shot background backfill of `turn_verbatim` vectors across pre-existing campaign turns). Whenever you manually switch embedding modes or models later, clicking **Reindex** in **Admin Settings → Models** (`POST /api/admin/embeddings/reindex`) updates stale vectors and backfills any missing `turn_verbatim` entries. OpenAI-compatible, OpenRouter, NanoGPT, and AI Horde providers also persist discovered `context_length` metadata per model on probe so overflow protection and automatic recall scaling work cleanly across sessions.

### 3-Tier Memory, LOD & Recall Budget Thresholds

All 6 LOD and recall budget controls below (plus `Max Scene Flags`, `Working Turns`, **GM Talk**, and **Chapter Novelization** settings) can be configured globally by administrators in **Admin Settings → Models → Semantic Vectors & Memory** (and **Advanced Settings → Chapter Novelization Defaults**), and tuned per user (auto-saved on change, with per-field reset icons) across the **Recent Dialogue**, **Story Recaps**, **Long-Term Recall**, **Scene State & Turn Engine**, **GM Talk**, and **Chapter Novelization** cards in **Profile → Preferences → Behavior** when **Allow per-user model overrides** is enabled:

| Setting | Default | Range | Effect |
| :--- | :---: | :---: | :--- |
| **Zone 3 Working Turns (`N`)** | `12` | `4–64` | Number of verbatim recent turns kept in Zone 3 before oldest turns compress into Zone 2 summaries. |
| **Zone 2 Chunk Size (`K`)** | `6` | `2–16` *(backend `32`)* | Slice size compressed into a Zone 2 Episodic Summary once working memory overflows. |
| **Max Scene Flags** | `10` | `1–50` | Maximum active tactical/environmental flags retained in world snapshots via sliding FIFO. |
| **Ephemeral Memory Lifespan** | `40` | `4–200` | Turns before unpromoted Clerk-extracted ephemeral character memories compact into a single permanent memory shard. |
| **Zone 3 Min Protected Turns** | `4` | `1–32` | Minimum verbatim Zone 3 turns protected from overflow trimming before Zone 2 LOD summaries demote or drop. |
| **Zone 2 LOD Summary Chunks** | `6` | `1–32` | Number of newest/salient Zone 2 episodic chunks rendered in full summary form before older episodes degrade to 1-line synopses. |
| **Zone 2 Salience Bonus** | `2` | `0–10` | Effective-age bonus granted to pivotal high-salience episodes (`salience_score >= 8`) so they remain in full summary form longer. |
| **Zone 2 History Budget Share (%)** | `45%` | `10–80%` | Maximum share of remaining history budget allocated to Zone 2 episodic LOD summaries under context pressure. |
| **Zone 4 Prose Recall Budget (tok)** | `450` *(auto `900`/`1200` on `≥32k`/`≥64k`)* | `100–2000` | Token budget for mixed `full`/`short` recalled memories in Zone 4 Actor prompts (Rank 0 capped `≤ 55%` when competing hits exist; auto-scales at `32k`/`64k` when not overridden). |
| **Phase 3 Cognition Recall Budget (tok)** | `450` | `60–1000` | Token budget for short-first mixed `full`/`short` recalled memories in Phase 3 Character Cognition (with up to 2 personal `character_shard` slots reserved). |
| **RAG Top-K** (`memory_config.rag_top_k`) | `4` | `1–15` | Base retrieval count (dynamically adjusted by RRF lexical/embedding consensus) for hybrid vector + BM25/IDF recall. |
| **GM Model Role** (`gm_model_role`) | `primary` | `primary` \| `clerk` | Selects whether **Neuromancer** (GM Talk) runs on your **Primary (Actor)** or **Clerk** profile (preserving `context_size` to avoid Ollama reloads; supports **Browser Ollama** and **WebGPU**). |
| **GM Temperature** (`gm_temperature`) | `0.5` | `0.0–2.0` | Sampling temperature used specifically for out-of-character GM Talk responses. |
| **GM Max Tokens** (`gm_max_tokens`) | `1024` | `128–4096` | Maximum output tokens per GM Talk reply. |
| **Chapter Max Output Tokens** (`chapter_max_tokens`) | `4096` | `512–16384` | Dedicated maximum output tokens per **Prose LLM** novel chapter generation pass (`Story → Chapters`). |
| **Chapter Novelization Model** (`chapter_actor_profile`) | *Inherit Primary Prose Model* (`null`) | System / personal provider + chat model | Optional dedicated model used as the baseline for novelizing closed chapters whenever no **Situational Model Routing** rule matches (or when routing is disabled). Situational content rules still take precedence in `Auto` mode; single-user setups configure this under **Admin Settings → Models → Advanced Settings**. |
| **Chapter Context Window Override** (`chapter_context_size`) | *Inherit Actor / Probed* (`null`) | `4096–131072` | Optional context window override exclusive to chapter novelization. Leaving it blank inherits your active Actor/Chapter model's probed context ceiling (or Actor `context_size` on local Ollama so VRAM is not reloaded); oversized transcripts automatically fall back to sequential multi-chunk drafting & stitching. |
| **Chapter Temperature** (`chapter_temperature`) | `0.7` | `0.0–2.0` | Sampling temperature used exclusively for novel chapter prose streaming. |

For guidance on matching `N`, `K`, prompt presets, and `max_tokens` to your Ollama `num_ctx`, see [Context Sizing & Performance](Context-Sizing-and-Performance).

---

**Next:** [Authentication, Multi-User & Security](Authentication-Multi-User-and-Security)
