# Connecting Cloud Models via OpenRouter (Claude, OpenAI & Gemini)

CyberCantina is designed local-first, but it can also harness the world's most powerful frontier models—including **Anthropic Claude**, **OpenAI GPT-4o**, and **Google Gemini**—using **OpenRouter**.

This guide explains why OpenRouter is the optimal cost/benefit architecture for CyberCantina, how to set it up step-by-step, and our curated model pairings for maximum narrative immersion at minimal cost.

---

## Why OpenRouter is the Best Cost/Benefit Choice

If you want to run frontier commercial models in CyberCantina, OpenRouter is substantially more cost-effective and simpler to maintain than opening individual developer accounts with Anthropic, OpenAI, and Google:

1. **Unified Wallet & Single API Key**
   * Instead of managing three separate credit card authorizations, minimum balance prepayments, and developer dashboards across Anthropic Console, OpenAI Platform, and Google Cloud Console, a single OpenRouter key grants instant access to all three model families (plus DeepSeek, Meta Llama, Mistral, and more).
   * Pay-as-you-go with credit card or crypto; fund as little as $5 with no recurring monthly subscriptions.
2. **First-Class CyberCantina Integration**
   * CyberCantina has a native `openrouter` driver built into both its backend engine and frontend settings.
   * Automatic catalog caching syncs model IDs, context windows, and pricing directly into the Model Picker.
   * Full SSE token streaming, automated retries, and reasoning-effort suppression (`reasoning: {"effort": "none"}`) are handled automatically so structured background tasks don't waste tokens on unwanted chain-of-thought blocks.
3. **Prompt Caching Support (Massive Cost Reductions)**
   * CyberCantina's **4-Zone KV-Cache architecture** keeps static world definitions, character sheets, and lorebook entries in Zone 1.
   * OpenRouter supports automatic prompt caching for Anthropic Claude and compatible models, yielding **up to 75–90% discounts** on input context tokens after turn 1 in active campaigns!
4. **Zero Protocol Drift**
   * Direct Anthropic APIs require non-standard `/v1/messages` payloads, custom headers (`x-api-key`), and distinct streaming events. OpenRouter normalizes everything into standard OpenAI-compatible endpoints, ensuring 100% compatibility with CyberCantina's turn pipeline.

---

## Step-by-Step Setup Guide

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
   * **Bearer Token / API Key:** Paste your `sk-or-v1-...` key.
5. Click **Test / Probe**:
   * CyberCantina verifies your key with OpenRouter, discovers available models, and returns a green checkmark indicating successful connection.
6. Click **Save Provider**.

---

### Step 3: Assigning Model Roles (Actor & Clerk)

Open **Admin Settings → Models** (or **Profile → Preferences → Models**).

CyberCantina splits turn execution into two distinct roles:
* **Actor:** Generates the narrative prose, dialogue, character voice, and creative reactions.
* **Clerk:** Handles hidden game mechanics—Phase 1 intent analysis, spatial awareness, dice rolls, multi-character private `<cognition>`, world clock/state updates, inventory management, and episodic summaries.

To configure OpenRouter for these roles:

1. **Actor Role:**
   * **Provider:** Select your saved `OpenRouter` provider.
   * **Model:** Choose your desired creative frontier model (e.g., `anthropic/claude-3.7-sonnet`, `anthropic/claude-3.5-sonnet`, or `openai/gpt-4o`).
   * **Temperature:** `0.7` – `0.85` (recommended for vivid prose).
   * **Max Tokens:** `1024` – `1536`.
2. **Clerk Role:**
   * To maximize cost efficiency, do **not** use an expensive frontier model for the Clerk!
   * Use an ultra-fast, low-cost structured JSON model (such as `google/gemini-2.0-flash-001` or `openai/gpt-4o-mini`).
   * **Temperature:** `0.1` – `0.3` (low temperature ensures strict JSON schema obedience).
   * **Max Tokens:** `768` – `1024`.
3. Click **Save Changes**.

---

## Curated Model Pairings & Recommendations

### Tier 1: Maximum Narrative Fidelity ("The Master Storyteller")
*Best for: Unmatched character psychology, natural dialogue cadence, and emotional subtext.*

| Role | Model | OpenRouter Model ID | Estimated Cost per Turn |
| :--- | :--- | :--- | :---: |
| **Actor** | **Claude 3.7 Sonnet** or **Claude 3.5 Sonnet** | `anthropic/claude-3.7-sonnet`<br>`anthropic/claude-3.5-sonnet` | ~$0.015 – $0.03 |
| **Clerk** | **Gemini 2.0 Flash** | `google/gemini-2.0-flash-001` | ~$0.0003 |

* **Why it shines:** Claude 3.5/3.7 Sonnet is widely considered the gold standard for creative roleplay, adhering strictly to moral codes, quirks, and nuanced character tone without melodrama or clichés. Pairing it with Gemini 2.0 Flash for background cognition keeps turn latency under 3 seconds and Clerk costs near zero.

---

### Tier 2: The Ultra-Budget Powerhouse ("High Speed, Sub-Cent")
*Best for: Extensive campaigns on a tight budget with lightning-fast streaming.*

| Role | Model | OpenRouter Model ID | Estimated Cost per Turn |
| :--- | :--- | :--- | :---: |
| **Actor** | **Gemini 2.0 Flash** or **Llama 3.3 70B** | `google/gemini-2.0-flash-001`<br>`meta-llama/llama-3.3-70b-instruct` | ~$0.001 – $0.003 |
| **Clerk** | **Gemini 2.0 Flash** | `google/gemini-2.0-flash-001` | ~$0.0003 |

* **Why it shines:** Google's Gemini 2.0 Flash offers massive context capacity and near-instant time-to-first-token at a fraction of the cost of other frontier models. Entire 100-turn campaigns can cost under $0.25 total!

---

### Tier 3: Pure OpenAI Ecosystem
*Best for: Users who prefer OpenAI's direct style, concise prose, and reliable JSON adherence.*

| Role | Model | OpenRouter Model ID | Estimated Cost per Turn |
| :--- | :--- | :--- | :---: |
| **Actor** | **GPT-4o** or **GPT-4o-mini** | `openai/gpt-4o`<br>`openai/gpt-4o-mini` | ~$0.005 – $0.02 |
| **Clerk** | **GPT-4o-mini** | `openai/gpt-4o-mini` | ~$0.0005 |

* **Why it shines:** GPT-4o delivers robust instruction following and sharp action pacing. For low-latency casual roleplay, running `openai/gpt-4o-mini` across both Actor and Clerk is exceptionally economical.

---

### Tier 4: The Hybrid Cloud/Local Setup (The Savvy Architect)
*Best for: Users with a modest local GPU who want frontier narrative prose without paying for background tokens.*

| Role | Provider | Model | Cost per Turn |
| :--- | :--- | :--- | :---: |
| **Actor** | **OpenRouter** | `anthropic/claude-3.7-sonnet` or `openai/gpt-4o` | Pay-per-turn prose only (~$0.015) |
| **Clerk** | **Local Ollama** or **Browser WebGPU** | `qwen2.5:3b` / `llama3.2:3b` | **$0.00 (Completely Free)** |

* **Why it shines:** The Clerk executes multiple background calls per turn (intent analysis, multiple character private thoughts in Phase 3, post-turn inventory checks, and periodic summary updates). Offloading all background chores to your local machine leaves 100% of your OpenRouter budget dedicated to character prose.

---

## Best Practices & Optimization Tips

1. **Disable Reasoning Overhead on Clerk Calls:**
   * CyberCantina automatically passes `reasoning: {"effort": "none"}` for OpenRouter Clerk requests when using reasoning-capable models. This prevents models from spending hundreds of invisible thinking tokens on straightforward JSON schema extractions.
2. **Context Window Sizing (`max_tokens` vs. `context_size`):**
   * Cloud models via OpenRouter handle huge context windows (often 128k–1M tokens). However, to keep billing efficient, CyberCantina's dynamic LOD system (Zone 2 episodic summaries + Zone 4 RAG retrieval) automatically bounds working prompts.
   * You do **not** need to manually configure Ollama `num_ctx` when using OpenRouter; context bounds are managed by CyberCantina's turn settings.
3. **Prompt Presets for Cloud Models:**
   * In **Admin Settings → Prompts**, choose presets tailored for smart models:
     * For Claude: The default **CyberCantina Balanced** or **Rich Prose & Subtext** presets produce exceptional prose without hand-holding.
     * Keep system context concise: Claude and GPT-4o don't need repetitive reminders about format; CyberCantina's 4-Zone prompt layout handles tone enforcement deterministically.
4. **Vector Embeddings with Cloud Models:**
   * In **Admin Settings → Models → Semantic Vectors & Memory**, you can leave the embedding mode on **`local_hash`** (instant, 0 external dependencies, completely free).
   * If you prefer neural embeddings, you can set the mode to **`openai_compat`** and use a local Ollama model (`nomic-embed-text`) or an OpenAI embedding model.

---

## Troubleshooting

| Problem | Cause | Solution |
| :--- | :--- | :--- |
| **Probe fails with `HTTP 401 Unauthorized`** | Expired, invalid, or truncated OpenRouter API key. | Re-generate an API key at [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys) and ensure the entire string is pasted with no leading/trailing whitespace. |
| **Error: `Insufficient credits` (HTTP 402)** | Your OpenRouter account balance is empty. | Check [openrouter.ai/credits](https://openrouter.ai/credits) and top up your account balance. |
| **Desired model not appearing in the dropdown** | Model catalog cache hasn't refreshed or model is newly released. | Type or paste the full OpenRouter model string (e.g. `anthropic/claude-3.7-sonnet`) directly into the model field; CyberCantina will accept and persist any valid OpenRouter model identifier. |
| **Slow responses on turn generation** | High network latency or busy upstream provider queue. | Switch the Clerk to a fast model (`google/gemini-2.0-flash-001` or local Ollama), or enable sequential character agent dispatch in **Admin Settings → Models**. |

---

**Next:** [Providers, Models & Embeddings](Providers-Models-and-Embeddings) | [Context Sizing & Performance](Context-Sizing-and-Performance)
