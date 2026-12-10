# Connecting Cloud Models via OpenRouter (Claude, OpenAI & Gemini)

CyberCantina is designed local-first, but it can also harness the world's most powerful frontier models—including **Anthropic Claude**, **OpenAI GPT-4o**, and **Google Gemini**—using **OpenRouter**.

This guide explains why OpenRouter is the optimal cost/benefit architecture for CyberCantina, how to set it up step-by-step, updated model recommendations, and how to relax memory and context constraints for frontier models.

---

## 1. Why OpenRouter is the Best Cost/Benefit Choice

If you want to run frontier commercial models in CyberCantina, OpenRouter is substantially more cost-effective and simpler to maintain than opening individual developer accounts with Anthropic, OpenAI, and Google:

1. **Unified Wallet & Single API Key**
   * Instead of managing three separate credit card authorizations, minimum balance prepayments, and developer dashboards across Anthropic Console, OpenAI Platform, and Google Cloud Console, a single OpenRouter key grants instant access to all three model families (plus DeepSeek, Meta Llama, Mistral, and more).
   * Pay-as-you-go with credit card or crypto; fund as little as $5 with no recurring monthly subscriptions.
2. **First-Class CyberCantina Integration**
   * CyberCantina has a native `openrouter` driver built into both its backend engine and frontend settings.
   * Automatic catalog caching syncs model IDs, context windows, and pricing directly into the Model Picker.
   * Full SSE token streaming, automated retries, and reasoning-effort suppression (`reasoning: {"effort": "none"}`) are handled automatically so structured background tasks don't waste tokens on unwanted chain-of-thought blocks.
3. **Opt-In Claude Prompt Caching (Massive Cost Reductions)**
   * CyberCantina's **4-Zone KV-Cache architecture** keeps static world definitions, character sheets, and lorebook entries in Zone 1, sealed episodic history in Zone 2, and verbatim recent dialogue in Zone 3, while isolating per-turn RAG recall and CARE state at ephemeral Zone 4.
   * Because Anthropic Claude does not apply explicit prefix breakpoints on OpenAI-compatible gateways automatically, CyberCantina lets you opt into **Prompt Cache (Claude)** (`Off` / `5m` / `1h`) on your OpenRouter provider—defaulting to **`Off`** so slow-paced RP sessions never pay unexpected cache-write surcharges—and places up to 3 explicit `cache_control` breakpoints at Zone 1, Zone 2, and the Zone 3 tail (never ephemeral Zone 4) on Phase 4 Storyteller prose turns (`~90%` off cached input reads!).
   * **Picking a TTL:** Use **`Off`** (default) if you play casually with frequent pauses, **`5m TTL`** (`1.25×` write surcharge, refreshes free on hit within 5 minutes) for steady turn-by-turn sessions, or **`1h TTL`** (`2.0×` write surcharge) if you read slowly or pause >5 minutes between turns.
   * **Where to enable & inspect it:** Toggle **Prompt Cache (Claude)** directly beneath your Claude Storyteller picker in the **Guided Model Setup Wizard**, or anytime inside **Provider Editor** (`Off` by default). After a turn, click the turn's **Prose Model Pill** (for a compact `% hit · read · written` summary) or the top-bar **Context Health** pill to verify cache hits and writes per call.
   * Automatic server-side prompt caching (e.g., OpenAI, DeepSeek, Gemini) is also captured passively in the same **Prompt Cache** telemetry row even when set to `Off`.
4. **Zero Protocol Drift & Structured Fallback**
   * Direct Anthropic APIs require non-standard `/v1/messages` payloads, custom headers (`x-api-key`), and distinct streaming events. OpenRouter normalizes everything into standard OpenAI-compatible endpoints, while CyberCantina automatically omits incompatible `response_format: json_object` flags on Claude structured Clerk calls (and retries cleanly if any gateway rejects `cache_control` blocks).

---

## 2. Step-by-Step Setup Guide

### Step 1: Obtain an OpenRouter API Key

1. Sign up or log in at [openrouter.ai](https://openrouter.ai/).
2. Navigate to **[openrouter.ai/settings/keys](https://openrouter.ai/settings/keys)**.
3. Click **Create Key**, give it a name (e.g., `CyberCantina`), and copy the key (starts with `sk-or-v1-...`).
4. Deposit credits in **[openrouter.ai/credits](https://openrouter.ai/credits)** (starting with $5–$10 is plenty for hundreds of turns).

> [!TIP]
> **Data Privacy Tip:** In your [OpenRouter Privacy Settings](https://openrouter.ai/settings/preferences), you can toggle model providers that do not train on your inputs, or disable prompt logging entirely.

---

### Step 2: Add the OpenRouter Provider in CyberCantina

1. Open CyberCantina in your browser.
2. Go to **Admin Settings → Providers** (or **Profile → Preferences → Providers** if Bring-Your-Own-Provider / BYOP is enabled for regular users).
3. Click **+ Add Provider**.
4. In the provider creation modal:
   * **Provider Type:** Select **OpenRouter (Cloud API)**.
   * **Name:** Leave as `OpenRouter` (or give it a custom label like `OpenRouter Cloud`).
   * **Server URL:** Pre-fills automatically to `https://openrouter.ai/api/v1`.
   * **OpenRouter API Key:** Paste your `sk-or-v1-...` key.
   * **Prompt Cache (Claude):** Defaults to **`Off`** (no write surcharges). Optionally switch to **`5m TTL`** (steady-pace RP) or **`1h TTL`** (long reading pauses) if using a Claude model for primary prose.
   * **Store in Browser only** *(personal providers)*: When available, keeps your API key strictly in this browser's `localStorage` and sends OpenRouter requests directly from your browser instead of storing or proxying the key on the CyberCantina server. (This checkbox may be pre-checked, optional, or locked depending on the administrator's **Provider Credential Store** policy.)
5. Click **Test connection**:
   * CyberCantina verifies your key with OpenRouter, discovers available models, and returns a green checkmark indicating successful connection (running directly in your browser when **Store in Browser only** is checked).
6. Click **Add provider** (or **Save**).

---

### Step 3: Assigning Model Roles (Actor & Clerk)

Open **Admin Settings → Models** (or **Profile → Preferences → Models**).

CyberCantina splits turn execution into two distinct roles:
* **Actor:** Generates the narrative prose, dialogue, character voice, and creative reactions.
* **Clerk:** Handles hidden game mechanics—Phase 1 intent analysis, spatial awareness, dice rolls, multi-character private `<cognition>`, world clock/state updates, inventory management, and episodic summaries.

To configure OpenRouter for these roles:

1. **Actor Role:**
   * **Provider:** Select your saved `OpenRouter` provider.
   * **Model:** Choose your desired creative frontier model (e.g., `anthropic/claude-3.7-sonnet`, `anthropic/claude-3.5-sonnet`, `openai/gpt-4o`, or `google/gemini-2.5-pro`).
   * **Temperature:** `0.7` – `0.85` (recommended for vivid prose).
   * **Max Tokens:** `1024` – `2048`.
2. **Clerk Role:**
   * To maximize cost efficiency, do **not** use an expensive flagship model for the Clerk!
   * Use an ultra-fast, low-cost structured JSON model (such as `google/gemini-2.5-flash`, `google/gemini-3.8-flash`, or `openai/gpt-4o-mini`).
   * **Temperature:** `0.1` – `0.3` (low temperature ensures strict JSON schema obedience).
   * **Max Tokens:** `768` – `1024`.
   * **Reasoning Effort:** Leave on **`Auto`** (suppresses reasoning on Phase 1 Pre-Turn while letting Phase 3 Cognition & Phase 5 Clerk use model defaults) or set explicitly (**`Off`**, **`Minimal`**, **`Low`**, **`Medium`**, **`High`**). Unsupported tiers for models reporting `reasoning_supported_efforts` are disabled automatically in the UI and clamped to the nearest supported tier on the wire.
3. Click **Save Changes**.

---

## 3. Curated Model Pairings & Recommendations

The table below reflects current frontier models available on OpenRouter:

### Tier 1: Maximum Narrative Fidelity ("The Master Storyteller")
*Best for: Unmatched character psychology, natural dialogue cadence, and emotional subtext.*

| Role | Model | OpenRouter Model ID | Estimated Cost per Turn |
| :--- | :--- | :--- | :---: |
| **Actor** | **Claude 3.7 Sonnet** or **Claude 3.5 Sonnet** | `anthropic/claude-3.7-sonnet`<br>`anthropic/claude-3.5-sonnet` | ~$0.015 – $0.03 |
| **Clerk** | **Gemini 2.5 Flash** or **Gemini 3.8 Flash** | `google/gemini-2.5-flash`<br>`google/gemini-3.8-flash` | ~$0.0003 |

* **Why it shines:** Claude 3.5 and 3.7 Sonnet remain the gold standard for creative roleplay, adhering strictly to moral codes, quirks, and nuanced character tone without melodrama or clichés. Pairing it with Gemini 2.5/3.8 Flash for background cognition keeps turn latency under 3 seconds and Clerk costs near zero.

---

### Tier 2: The Ultra-Budget Powerhouse ("High Speed, Sub-Cent")
*Best for: Extensive campaigns on a tight budget with lightning-fast streaming.*

| Role | Model | OpenRouter Model ID | Estimated Cost per Turn |
| :--- | :--- | :--- | :---: |
| **Actor** | **Gemini 2.5 Flash** / **Gemini 3.8 Flash** or **Llama 3.3 70B** | `google/gemini-2.5-flash`<br>`google/gemini-3.8-flash`<br>`meta-llama/llama-3.3-70b-instruct` | ~$0.001 – $0.003 |
| **Clerk** | **Gemini 2.5 Flash** or **Gemini 3.8 Flash** | `google/gemini-2.5-flash`<br>`google/gemini-3.8-flash` | ~$0.0003 |

* **Why it shines:** Modern Gemini Flash models provide massive context capacity (1M+ tokens), extraordinary speed, and rock-bottom pricing. Entire 100-turn campaigns can run for under $0.25 total!

---

### Tier 3: Pure OpenAI Ecosystem
*Best for: Users who prefer OpenAI's direct style, concise prose, and reliable JSON adherence.*

| Role | Model | OpenRouter Model ID | Estimated Cost per Turn |
| :--- | :--- | :--- | :---: |
| **Actor** | **GPT-4o** or **GPT-4o-mini** | `openai/gpt-4o`<br>`openai/gpt-4o-mini` | ~$0.005 – $0.02 |
| **Clerk** | **GPT-4o-mini** | `openai/gpt-4o-mini` | ~$0.0005 |

* **Why it shines:** GPT-4o delivers robust instruction following and sharp action pacing. For casual or low-latency roleplay, running `openai/gpt-4o-mini` across both Actor and Clerk is exceptionally economical.

---

### Tier 4: The Hybrid Cloud/Local Setup (The Savvy Architect)
*Best for: Users with a local GPU running Ollama who want frontier narrative prose while saving cloud token costs on background turns.*

> [!TIP]
> **Guided Setup Available:** Click **Help me choose** in **Admin Settings → Providers** or **Profile → Preferences → Providers** and select **both** *I have a local AI server* and *I want to use a cloud AI service* (or configure Cloud when a healthy Ollama provider already exists) to wire this Hybrid pairing automatically with sequential local-GPU dispatch.

| Role | Provider | Model | Cloud Token Usage |
| :--- | :--- | :--- | :---: |
| **Actor** | **OpenRouter** | `anthropic/claude-3.7-sonnet`, `openai/gpt-4o`, or `google/gemini-2.5-pro` | Prose turns only |
| **Clerk** | **Ollama** or **Ollama (Browser Relay)** | `qwen3:8b`, `qwen2.5:3b`, or `llama3.2:3b` | Local (no cloud cost) |

* **Why it shines:** The Clerk executes multiple background calls per turn (intent analysis, multiple character private thoughts in Phase 3, post-turn inventory checks, and periodic summary updates). Offloading those structured background chores to a dedicated **Local Ollama** instance saves cloud token spend while keeping high-parameter local models responsive—and keeps your **Turn Dispatch Mode** on `sequential` so your local GPU never hits concurrent slot contention. *(Note: **WebGPU** is intended as a standalone zero-install option rather than a Cloud Clerk pairing, since its `4k`/`8k` single-slot browser execution can bottleneck longer Cloud Actor contexts.)*

---

## 4. Context Sizing & Relaxing Memory Constraints for Frontier Models

When running on local hardware (Ollama / WebGPU), CyberCantina strictly enforces small context bounds—defaulting to **`12k` (`12,288`)** for Actor and **`8k` (`8,192`)** for Clerk—to avoid exceeding GPU VRAM or thrashing CPU RAM (as detailed in [Context Sizing & Performance](Context-Sizing-and-Performance)).

### Why Frontier Models Allow Much More Relaxed Settings

Cloud frontier models (Claude 3.7/3.5, GPT-4o, Gemini 2.5/3.8) have native context windows of **128k to 1,000,000+ tokens**. You do **not** need to artificially choke memory turns or summary sizes to fit inside a tight 8k/12k VRAM budget:

1. **The Context Slider is Automatically Hidden:**
   * OpenRouter manages context limits server-side; CyberCantina does not clamp requests with `options.num_ctx` on OpenRouter calls.
2. **Larger Working Memory Windows:**
   * You can dramatically expand the number of recent verbatim turns (`working_memory_turns` / `N`) without risking prompt clipping or memory exhaustion.
3. **Prompt Caching Economics:**
   * With **Prompt Cache (Claude)** set to `5m` or `1h` (and automatically on Gemini/OpenAI/DeepSeek), Zone 1 static context, Zone 2 episodic summaries, and prior Zone 3 dialogue are read back turn-over-turn at up to a **75–90% discount** (`0.1×` rate for Claude reads). Keep ephemeral Zone 4 edits isolated from the prefix, and check **Prose Model Pill** / **Context Health** to confirm high cache read rates before expanding `working_memory_turns` (`N`).

### Recommended Setting Adjustments: Local vs. Relaxed Frontier

You can tune these settings globally in **Admin Settings → Models → Semantic Vectors & Memory** or personally in **Profile → Preferences → Behavior**:

| Setting & Parameter | Local Ollama / WebGPU (8k/12k) | Relaxed Frontier / OpenRouter | What It Unlocks |
| :--- | :---: | :---: | :--- |
| **Working Memory Turns (`N`)**<br>`working_memory_turns` | `12` turns | **`24` – `36` turns** | Characters maintain perfect verbatim recall of the last 25–35 dialogue exchanges—remembering exact quotes, scene banter, and physical positions without relying on summarized Zone 2 loss. |
| **Episodic Chunk Size (`K`)**<br>`episodic_chunk_size` | `6` turns *(max `8` on CPU)* | **`10` – `14` turns** | Summaries compress larger narrative arcs into richer, more cohesive "chapter" chronicles rather than fragmented 6-turn snippets. |
| **Actor Max Tokens**<br>`actor_profile.max_tokens` | `1024` tokens | **`2048` – `3072` tokens** | Allows long-form, descriptive prose, multi-character dialogue exchanges, and atmospheric room transitions without cutting off mid-sentence. |
| **Prose Recall Budget**<br>`recall_budget_prose_tokens` | `450` tokens | **`800` – `1,200` tokens** | Injects complete, detailed lorebook entries and multiple character memory shards simultaneously into Zone 4 without degrading them into 1-line synopses. |
| **Cognition Recall Budget**<br>`recall_budget_cognition_tokens` | `450` tokens | **`600` – `900` tokens** | NPCs can evaluate full-text personal memory shards and episode hits simultaneously during private Phase 3 thoughts, creating deeper psychological continuity. |
| **Prompt Preset**<br>*Admin Settings → Prompts* | `Balanced` / `Concise` | **`Novelistic & Descriptive`** | Activates CyberCantina's richest narrative prompt template, expanding evocative sensory descriptions and interior NPC monologue. |

> [!TIP]
> **Sweet Spot for Cost & Coherence:** Setting `N=24` working memory turns with `K=10` chunk size provides roughly **double the working memory** of default local setups while keeping your per-turn token spend under 2 cents on Claude 3.7 Sonnet (and under a tenth of a cent on Gemini Flash).

---

## 5. Best Practices & Optimization Tips

1. **Control Reasoning Overhead per Role & Phase:**
   * With **Reasoning Effort** set to **`Auto`** (the default), CyberCantina suppresses reasoning (`reasoning: {"effort": "none", "exclude": true}` stepping down across supported modes on HTTP 400) on fast/prose phases (**Phase 1 Pre-Turn**, **Phase 4 Prose**, **Chapters**, **GM Talk**, tool calls) while allowing provider-default thinking on **Phase 3 Cognition**, **Phase 5 Clerk**, and **Wizards**. When setting an explicit tier (`Minimal`–`High`) on models with narrow `reasoning_supported_efforts`, CyberCantina clamps to the nearest supported tier and strips unsupported `exclude` flags cleanly on HTTP 400.
2. **Context Window Sizing (`max_tokens` vs. `context_size`):**
   * Cloud models via OpenRouter handle huge context windows (often 128k–1M tokens). You do **not** need to manually configure Ollama `num_ctx` when using OpenRouter; context bounds are managed by CyberCantina's turn settings.
3. **Prompt Presets for Cloud Models:**
   * In **Admin Settings → Prompts**, choose presets tailored for smart models:
     * For Claude: The default **CyberCantina Balanced** or **Novelistic & Descriptive** presets produce exceptional prose without hand-holding.
     * Keep system context concise: Claude and GPT-4o don't need repetitive reminders about format; CyberCantina's 4-Zone prompt layout handles tone enforcement deterministically.
4. **Vector Embeddings with Cloud Models:**
   * In **Admin Settings → Models → Semantic Vectors & Memory**, you can leave the embedding mode on **`local_hash`** (instant, 0 external dependencies, completely free).
   * If you prefer neural embeddings, you can set the mode to **`openai_compat`** and use a local Ollama model (`nomic-embed-text`) or an OpenAI embedding model.

---

## 6. Troubleshooting

| Problem | Cause | Solution |
| :--- | :--- | :--- |
| **Probe fails with `HTTP 401 Unauthorized`** | Expired, invalid, or truncated OpenRouter API key. | Re-generate an API key at [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys) and ensure the entire string is pasted with no leading/trailing whitespace. |
| **Error: `Insufficient credits` (HTTP 402)** | Your OpenRouter account balance is empty. | Check [openrouter.ai/credits](https://openrouter.ai/credits) and top up your account balance. |
| **Desired model not appearing in the dropdown** | Model catalog cache hasn't refreshed or model is newly released. | Type or paste the full OpenRouter model string (e.g. `anthropic/claude-3.7-sonnet` or `google/gemini-2.5-flash`) directly into the model field; CyberCantina will accept and persist any valid OpenRouter model identifier. |
| **Slow responses on turn generation** | High network latency or busy upstream provider queue. | Switch the Clerk to a fast model (`google/gemini-2.5-flash` or local Ollama), or enable sequential character agent dispatch in **Admin Settings → Models**. |
| **`Key missing in this browser` / `browser_credential_missing`** | The provider uses browser-only credential storage, and no key is saved on this device/browser (e.g., new device, cleared site data, or admin switched to **Browser Only** and purged server keys). | Expand the provider in **Profile → Preferences → Providers**, re-enter your `sk-or-v1-...` key, and click **Save**. |
| **`Browser Storage Disabled`** | The administrator set **Provider Credential Store** to **Server Only**. | Your browser-saved key is preserved locally in case browser storage is re-enabled later. To use the provider immediately, expand it, enter your API key to store it on the server, and click **Save**. |
| **Relay offline / disconnected mid-turn** | For browser-stored credentials, inference runs directly from your active browser tab; closing or sleeping the tab disconnects `/api/local-relay/ws`. | Keep the CyberCantina tab open until both Actor streaming and Phase 5 Clerk updates finish. |

---

**Next:** [Providers, Models & Embeddings](Providers-Models-and-Embeddings) | [Context Sizing & Performance](Context-Sizing-and-Performance)
