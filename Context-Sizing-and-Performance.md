# Context Sizing & Performance

CyberCantina sends **`num_ctx`** (`Context size (num_ctx)`) directly on native **Ollama** (`ollama` and `browser_ollama`) `/api/chat` requests, applies per-model `context_window_size` ceilings on **WebGPU** (`webgpu`), and reads probed/catalog `context_length` metadata (OpenRouter catalog → live probe → persisted provider cache, falling back to a **`65,536`-token safety ceiling** when unprobed) on **OpenAI-compatible / cloud providers** for both overflow protection and automatic Zone 4 recall scaling.

> **Provider Scope:** `context_size` applies to native **Ollama** (`ollama`, `browser_ollama`) and **WebGPU** (`webgpu`) endpoints. Cloud APIs and OpenAI-compatible servers (**OpenRouter**, **AI Horde**, `vLLM`, `LM Studio`, `llama.cpp` server) manage context limits server-side, so the Context size slider is hidden for those providers.
>
> **WebGPU Context Clamping, Capability Tiers & Telemetry:** WebGPU browser tabs have tighter VRAM limits than native Ollama. Curated WebGPU models automatically clamp `context_size` to **`4k` (`4096`)** for 1.7B–3B models or **`8k` (`8192`)** for 4B–8B models, notifying the user in the UI while trimming prompts to match. CyberCantina keeps `Qwen2.5-3B-Instruct` (`4k`) as the safe desktop default, down-tiers untouched uncached 3B defaults to `SmolLM2-1.7B` on constrained/mobile devices, and surfaces opt-in **`8k`** upgrade CTAs for `Qwen3-4B` or `Qwen2.5-7B-Instruct` only when the adapter exposes `shader-f16`, `>= 1 GiB` `maxStorageBufferBindingSize`, and `>= 5–8 GB` free browser cache quota. Decode-only `tok/s` telemetry (excluding cold model downloads and prompt prefill) powers turn metrics and optional upgrade/downgrade speed tips.
>
> **Automatic Overflow Protection (Actor Phase 4):** When running native Ollama, `browser_ollama`, or `webgpu`, `assemble_four_zone_messages` enforces the effective `context_size` (reserving `max_tokens` plus a framing margin). Zone 2 is capped at `zone2_budget_share_pct` (`45%` default) of the remaining history budget via LOD degradation (`summary` → 1-line `synopsis` → `dropped`), and at least `min_working_memory_turns` (`4` default) recent Zone 3 turns are protected before Zone 2 LOD chunks are demoted or dropped—so the runner never silently truncates Zone 1 character identity from the front of the prompt.

---

## 1. Defaults & Recommended Deployment Profiles

CyberCantina defaults to **`12k` (`12,288` tokens)** for the **Primary Actor** and **`8k` (`8,192` tokens)** for the **Auxiliary Clerk**. These defaults are calibrated for two common local hardware layouts:

| Deployment Profile | Main (Actor) | Clerk | Why It Works |
| :--- | :---: | :---: | :--- |
| **GPU Main + 3B CPU Clerk** *(Default local split)* | **`12k`** (`12,288`) | **`8k`** (`8,192`) | Keeps an 8B–12B Q4 Actor + KV cache comfortably inside 8–12 GB GPU VRAM while capping the CPU-offloaded Clerk at 8k to keep RAM usage and prompt-processing latency fast. |
| **Single Shared GPU Model** *(Clerk Mirrors Actor or same model)* | **`12k`** (`12,288`) | *Inherits Actor (`12k`)* | When Clerk mirrors Actor (or picks the exact same Ollama model on the same host), Clerk automatically uses Actor's `num_ctx` so Ollama never restarts the runner or wipes KV cache between phases. |
| **High-VRAM / Long-Memory Local** *(16–24+ GB VRAM)* | **`16k`–`32k`** | **`16k`** | Ideal for `Novelistic` prose (`max_tokens=2048`), `N=24–32` working memory, large SillyTavern card imports, or 200+ turn campaigns. |
| **Cloud / API** *(OpenRouter, etc.)* | *Provider max (128k–1M+)* | *Provider max* | Cloud APIs enforce context server-side (slider is hidden). You can safely relax `N=24–36`, `K=10–14`, and `max_tokens=2048+` without VRAM limits. See [Connecting Cloud Models via OpenRouter](Connecting-Cloud-Models-via-OpenRouter#4-context-sizing--relaxing-memory-constraints-for-frontier-models) for recommended relaxed settings. |

> **CPU Clerk Model Size Tip:** While `1.5B` models fit in minimal RAM, **`3B` models** (`qwen2.5:3b`, `llama3.2:3b`) are strongly recommended over `1.5B` for the Clerk role. Phase 3 cognition and Phase 5 Character State Agents send ~3,000–4,500 token prompts with nested JSON schemas—`3B` models avoid frequent schema retries that double CPU latency.
>
> **Remember `OLLAMA_MAX_LOADED_MODELS=2`:** Even when Clerk has **Run on CPU (`num_gpu=0`)** enabled, Ollama still treats it as a second loaded model slot. Launch Ollama with `OLLAMA_MAX_LOADED_MODELS=2 ollama serve` when using separate Actor and Clerk models.

---

## 2. How Each Setting Affects Context Usage

### A. Single-Character vs. Multi-Character Ensembles

* **Main (Actor):**
  * **Single character:** Zone 1 uses the single-character template (~2,200–2,600 tokens with `Balanced`/`Novelistic`, or ~900 tokens with `Fast & Concise`), and Zone 4 omits co-present NPC listings (~1,000–1,200 tokens). With standard 1-on-1 turns (~200–350 tokens/turn) and default `N=12`, total Actor usage is typically **~6,000–8,000 tokens**.
  * **Multi-character ensembles (2–4+ NPCs):** Zone 1 switches to the compact ensemble cast sheet (~1,800–2,800 tokens for 3–4 characters), while Zone 4 grows with per-character cognition blocks, co-present room summaries, and richer multi-speaker prose. Default `N=12` fits cleanly in **`12k`**, while verbose ensembles or 4+ NPCs benefit from **`16k`–`32k`**.
* **Clerk:**
  * Running with 1 character reduces the *number* of Clerk calls per turn (and disables Inventory Arbitration completely), **but per-call Clerk context size barely shrinks** (~100–350 tokens less than multi-character).
  * Phase 3 Cognition (~3,000–4,000 tokens typical) and Phase 5 Character State Agent (~3,500–5,000 tokens typical) remain nearly the same size—which is why **`8k`** is recommended for the Clerk even in 1-on-1 play.

---

### B. Prompt Presets (`Zone 1` Overhead)

| Prompt Preset | Typical Zone 1 Size | Best Context Fit |
| :--- | :---: | :--- |
| **Fast & Concise (Low-Latency)** | **~800–1,100 tokens** | Ideal if you must run a tight **`8k`** (or even **`4k`–`8k`** on short 1-on-1 scenes) Actor context. |
| **Default (Balanced)** | **~2,200–2,600 tokens** | Designed for **`12k`** default Actor context (`16k` for long campaigns). |
| **Novelistic & Descriptive** | **~2,200–2,600 tokens** + longer Zone 3 turns | Usually needs **`16k`–`32k`** once paired with `max_tokens=2048`. |

---

### C. `max_tokens` & Hidden Pipeline Output Floors

`context_size` (`num_ctx`) must hold **both the input prompt AND the generated response** (`input_tokens + output_tokens <= num_ctx`). Keep at least **2,048–3,072 tokens** of headroom above `max_tokens`:

* **Actor `max_tokens` (`1024` default):** Raising this to `2048` (`Novelistic`) or `4096` (`Extended`) increases both the space reserved for output and the length of every historical turn stored in Zone 3—which also feeds longer prose into Phase 5 Clerk agents! Note: If you enable an explicit **Reasoning Effort** tier (`Minimal`–`High`) on **Primary Actor** or **Chapter Novelization** while `max_tokens < 1536`, internal thinking shares that budget and CyberCantina warns you to raise `max_tokens` (`1536+`) so thinking does not clip narrative prose.
* **Chapter Novelization (`Story → Chapters`):** Uses dedicated output, context, and temperature limits (**Chapter Max Output Tokens**, default `4096`, `512–16384`; optional **Chapter Novelization Model** override defaulting to Primary Prose when no situational routing rule matches; **Chapter Context Window**, blank by default to use the active model's probed context ceiling or Actor `context_size`, optional `4096–131072` override; **Chapter Temperature**, default `0.7`) so regular RP turns stay compact while chapters can produce full scenes. Leaving **Chapter Context Window** blank is recommended on local Ollama so generating a chapter never forces an unexpected `num_ctx` VRAM unload/reload between RP turns, while letting large cloud chapter models use their full probed context automatically. When a chapter's turn transcript exceeds the effective chapter input budget (`context_size - chapter_max_tokens - prompt_overhead`), CyberCantina automatically switches to sequential **multi-chunk drafting & stitching** rather than failing or overflowing VRAM.
* **Wizards & SillyTavern Card Imports run on the Actor with `max_tokens=4096`:**
  * World & 3-pass Character Wizards typically need **~5k–8.6k tokens**.
  * **SillyTavern card distillation** sends the full raw card (`description`, `personality`, `scenario`, `first_mes`, `mes_example`) plus up to `~3.8k` of system/retry schema and `4,096` output—verbose V2/V3 cards can require **`16k`–`32k`**.
* **Adaptive structured JSON floors (`2048` vs. `4096` / `6144` on retry):**
  * Even though the Clerk slider defaults to `768`, structured schema calls (`PreTurnLLMOutput`, `CognitionBlock`, `WorldPostTurnDelta`, `CharacterAgentDelta`) adapt their minimum output ceiling based on reasoning policy: **`2,048`** (`4,096` retry) when reasoning is effectively **`Off`** (e.g., Phase 1 Pre-Turn or Ollama `Auto`), and **`4,096`** (`6,144` retry) whenever reasoning is active or left at provider default (such as cloud Phase 3 Cognition and Phase 5 Clerk).
  * If native JSON grammar fails and retries in fallback mode, CyberCantina appends the JSON schema (`+2,169` tokens for `CharacterAgentDelta`) and uses that expanded retry ceiling—which is why **`4k` Clerk context is unsafe** and **`8k`** is the minimum recommended Clerk default.

---

### D. 3-Tier Memory, LOD & Recall Budget Settings (`N`, `K`, LOD, Recall Caps) & Campaign Length

* **Working Memory Turns (`N`, default `12`, max `64`) → scales Actor Zone 3:**
  * `N=12` (default): ~2.5k–6k tokens (12k Actor fits comfortably).
  * `N=24–32`: ~6k–15k tokens → raise Actor to **`16k`–`32k`**.
  * `N=48–64`: ~15k–45k+ tokens → raise Actor to **`32k`–`64k+`**.
  * **Min Protected Turns (`min_working_memory_turns`, default `4`):** Guarantees at least the newest 4 turns stay verbatim in Zone 3 before Zone 2 episodic chunks take up excess history budget.
* **Episodic Chunk Size (`K`, default `6`, max `16` in UI / `32` backend) → scales Clerk Summarization:**
  * `summarize_turn_chunk_structured` feeds `K` full turns into the **Clerk**.
  * `K=6`: ~1.5k–4.6k tokens (fits **`8k`** Clerk).
  * `K=12–16`: ~4k–12k tokens → raise Clerk to **`16k`–`32k`** (or keep `K <= 8` on an 8k CPU Clerk).
* **Zone 2 Episodic History & LOD Cascade (long campaigns):**
  * Instead of keeping every historical episode at full paragraph length, Zone 2 keeps the newest `lod_summary_chunks` (`6` default, plus `+2` `lod_importance_bonus` for pivotal `salience_score >= 8` episodes) at full summary detail (~60–120 tokens each) and compresses older episodes into 1-line synopses (~20–30 tokens each).
  * Over **200–500 turns**, Zone 2 stays compact (~1,200–2,500 tokens typical) and is additionally bounded by `zone2_budget_share_pct` (`45%` default) when running near an Ollama `num_ctx` ceiling—allowing **`12k`–`16k`** Actor contexts to sustain long multi-hundred-turn campaigns cleanly.
* **Two-Form Recall Token Budgets (Auto-Scaled Zone 4 / `450` Phase 3 Cognition):**
  * When you leave **Zone 4 Prose Recall Budget (`recall_budget_prose_tokens`)** at its default without a personal override, CyberCantina automatically scales Zone 4 recall headroom from your Actor model's context ceiling (**`450`** tok below `32k` or unknown → **`900`** tok at `32k–63k` → **`1,200`** tok at `>=64k`), unlocking larger dynamic verbatim turn excerpts (`300` user / `800` prose chars instead of `160` / `340`) while capping Rank 0 at **`<= 55%`** of the budget (`120`-tok floor) so Rank 1+ lore and shards always keep room.
  * Phase 3 Cognition (`recall_budget_cognition_tokens`, default `450`) clamps elevated verbatim turn excerpts to `<= 300` chars and packs **short-first** alongside up to 2 personal shard slots, a witnessed Zone 2 1-line synopsis strip (`~350` tok max), and up to 3 witnessed recent unsummarized turns (`~300` tok max, whisper-filtered).
* **CPU ONNX Embeddings & Incremental Shard Writes:**
  * Default `fastembed` (`BAAI/bge-small-en-v1.5`) runs in-process on CPU off the async event loop, batching Phase 2 queries (`1–4` short strings) in a single pass and incrementally diffing character memory shards so only new, edited, or stale-fingerprint shards are embedded on write.

### E. Situational Model Routing Context Ceilings, Zone 4 & Ollama VRAM

* **Per-Rule Phase 2 Context Adaptation:** When a turn routes to a secondary Actor profile with a smaller or larger `context_size` than your Primary Actor, Phase 2 automatically adapts the prompt ceiling and trims oldest Zone 3 working-memory turns before sending messages—preventing context overflows even when switching from a `32k` cloud Primary model down to an `8k` local secondary model (and re-computing Zone 2–4 cleanly if a reactive hard-block fallback fires before streaming).
* **Zone 1 KV-Cache Preservation:** Each rule's optional **Prompt Addendum** is injected strictly into **Zone 4** (ephemeral turn instructions), leaving the Zone 1 static system prefix intact so local KV caches remain warm whenever turns return to your Primary model.
* **Cooldown & Ollama VRAM Tuning:** Prefer **Phase 1 Clerk piggyback** when your Clerk runs cleanly, keeping routing overhead at zero extra calls; tune rule **Cooldown** (`1–3` turns) so short follow-up beats stay on the routed model rather than ping-ponging Ollama weights back and forth between turns, and set `OLLAMA_MAX_LOADED_MODELS` high enough for your Primary + active secondary Ollama models.

---

## 3. Quick Sizing Cheat Sheet

* **1-on-1 or 2–3 NPCs, Balanced preset, `N=12`, `K=6`, `max_tokens=1024`:**
  * Actor **`12k`** (`12,288`) · Clerk **`8k`** (`8,192`) *(or `12k` shared if mirroring)*
* **Novelistic prose (`max_tokens=2048`), big SillyTavern imports, or 200+ turn campaigns:**
  * Actor **`16k`–`32k`** · Clerk **`8k`–`16k`**
* **Large working window (`N=32–64`) or large ensemble casts:**
  * Actor **`32k`–`64k`** · Clerk **`16k`**
* **Tight VRAM (4–6 GB) with `Fast & Concise` preset & short turns:**
  * Actor **`8k`** · Clerk **`8k`** (or mirror Actor at `8k`)
* **Cloud Frontier Models (Claude 3.7/3.5, GPT-4o, Gemini 2.5/3.8 via OpenRouter):**
  * Local sliders hidden; relax `N=24–36`, `K=10–14`, `recall_budget=800–1200`, and Actor `max_tokens=2048+` for deep continuity backed by prompt caching. See [Connecting Cloud Models via OpenRouter](Connecting-Cloud-Models-via-OpenRouter#4-context-sizing--relaxing-memory-constraints-for-frontier-models).

---

## 4. Monitoring Context Health & Per-Phase Token Usage

During any campaign, the **Context Health** pill appears in the top bar right next to the campaign name, paired with a compact 4-bar vertical micro-meter (one bar for each LLM phase: **P1 Pre-Turn**, **P3 Cognition**, **P4 Prose**, and **P5 Clerk**):

* **Healthy (Green):** All active phases fit cleanly within their context window with no working-memory turns or episodic chunks dropped.
* **Warning (Amber):** Context trimming occurred to stay within budget (oldest Zone 3 working-memory turns were dropped while preserving `min_working_memory_turns`, Zone 2 episodic chunks were downgraded/dropped, or a phase reached ≥90% utilization).
* **Critical (Red):** Hard cropping or truncation occurred — Zone 3 was trimmed below `min_working_memory_turns`, Zone 1 + Zone 4 alone exceeded the Actor input budget, provider-reported prompt tokens reached/exceeded the context limit, or a response was cut off at `max_tokens`.
* **Idle (Muted):** Shown on Turn 0 (before any player turn is sent) or on older turns recorded before telemetry was enabled.

Click the **Context Health** pill to open the diagnostics modal (4 core tabs plus a conditional 5th **Routing** tab when Situational Model Routing is enabled or a turn has routing diagnostics; click any historical turn's **Prose Model Pill** → **Inspect all 4 phases** or **View Routing** to jump directly to that turn; click the **`?`** icon in the modal header to open **Codex → Game Mechanics → Context Health & 4-Zone Economy**):
* **Telemetry Tab:** View **4 phase bar graphs** showing peak single-call `%` of context used (or absolute token counts when a cloud/custom endpoint does not report `context_length`), exact provider-reported vs. estimated counts, turn-level, phase-level, and per-call **Thinking** token annotations (`(N thinking)` alongside output tokens and phase `N thinking` pills whenever reported by cloud providers or estimated from Ollama `message.thinking`), turn-level and phase-level **Prompt Cache** read/write totals (whenever reported), explicit **Context Trimmed** callouts (and pill tooltip summaries) showing both dropped and kept counts when working-memory turns or episodic chunks are trimmed (e.g., `2 working-memory turns dropped (6 kept)`), the **Phase 4 Zone 1–4 breakdown** (Static, Episodic with kept/available chunk counts, Working Memory with kept/available turn counts, Ephemeral/RAG, and Output), a compact **Situational Route** summary bar with a **View Routing →** link whenever the turn recorded routing diagnostics, and expandable per-call tables (including `"Routing Classifier"` calls under Phase 1 when a dedicated Classifier profile runs, alongside model, prompt/output tokens, **Cache** read/written counts, **Time**, stop reason, and usage source). When in **Warning** or **Critical**, follow the tailored diagnostic tip or click **Open Model Settings** to adjust `context_size`, `max_tokens`, Working Memory Turns, or your prompt preset.
* **Scene & Recall Tab:** Inspect branch turn/chunk/index totals, active **Scene Flags** for the inspected turn, and expandable **Recalled** RAG items with hybrid retrieval scores (even at Turn 0 before telemetry exists).
* **Episodic Memory Tab:** Inspect chronological Zone 2 rolling summaries generated once the branch exceeds `working_memory_turns`, including each chunk's turn span, optional title, **Salience** score, witness characters, and keywords—scoped automatically to chunks active as of the inspected historical turn (also reachable via the 1-click **AI episodic memory** link inside **Story → Chapters**).
* **Lore Index Tab:** Search and filter indexed character **Shards** alongside branch-scoped **World**, **Containers**, and **Locations** lore inside the same modal—enforcing Codex spoiler rules so unrevealed `secret` lore stays hidden unless discovered in play or **Unlock Lore & Secrets (GM Mode)** is enabled.
* **Routing Tab *(when routing enabled or turn has diagnostics)*:** Inspect the turn's winning or Primary route decision, classifier mode/model/latency, per-rule confidence progress bars (`%` vs. `min Threshold %`) across every active scorable rule, and any Strict sticky-cooldown preemption or safety fallback notes.
* Click any turn's **Prose Model Pill** (next to its in-game timestamp) for an instant generation breakdown: full model ID, provider badge, total generation time, **Time to First Token (TTFT)**, decode throughput (`tok/s` using native `eval_duration` or post-TTFT streaming window when available, or exact end-to-end throughput), token counts, a compact **Prompt cache** row (`% hit · read · written`) whenever provider cache reads or writes occur, passively captured provider-reported USD **Cost** (such as OpenRouter `usage.cost`, omitted when not reported), a **View Routing** shortcut (when routing is enabled or the turn has diagnostics), and an **Inspect all 4 phases** button.
* **4-Zone Claude Breakpoint Alignment:** On `openrouter` or opted-in `openai_compat` providers with **Prompt Cache (Claude)** set to `5m` or `1h`, Phase 4 prose calls (`stream_phase4_prose`) automatically tag **Zone 1**, **Zone 2**, and the **Zone 3** tail with explicit `cache_control` blocks while leaving volatile **Zone 4** (and one-shot Clerk/Wizard calls) uncached. Both server-stored and browser-vault keys report exact cache tokens and automatically strip unsupported `cache_control` blocks on HTTP 400.

---

## 5. Long Campaigns & Mobile Memory (`v0.125.0+`)

To keep long multi-chapter campaigns responsive—and prevent mobile browsers on Android/iOS from evicting backgrounded tabs due to JavaScript heap growth—CyberCantina automatically hydrates only the active surface you are reading:

* **Windowed Unchaptered Turns:** Opening a campaign loads the newest **15** unchaptered turns on mobile viewports (`<= 820px`) or **25** on desktop, keeping full snapshots (`character_states` and recalled memory items) ready on the newest 2 turns. Whenever older unchaptered turns exist, a **`Load earlier turns (N hidden)`** button appears above the window to prepend earlier slices in batches without losing scroll position.
* **On-Demand Closed Chapters (Evict on Collapse):** Collapsed **Chapter Cards** render zero turn cards and load neither their turn payloads nor their full literary `novel_prose` during initial campaign load. Clicking **Expand** fetches that chapter's turns on demand, and clicking **Collapse** releases those turns immediately from memory.
* **On-Demand Inspection & Bond History:** Historical turns keep compact display metadata (`speaker_display`, precomputed `total_cost_usd`, recalled shard count) inline; expanding **Recalled Memories**, opening **Agent Changes** diffs, opening **Context Health** for a slim historical turn, or opening **Dyadic Relational Bonds** graphs inside the Codex fetches full turn snapshots or bond time series only for the inspected item.
* **On-Demand Chapter Prose & Export:** Opening **Story → Chapters** fetches `novel_prose` when you select a chapter (gating **Edit** briefly while loading), while **Export Story (.md)** streams all branch chapters cleanly from the dedicated export endpoint.

---

**See also:** [Providers, Models & Embeddings](Providers-Models-and-Embeddings) · [Architecture: Context, Memory & State](Architecture-Context-Memory-and-State)
