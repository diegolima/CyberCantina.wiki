# Prompt Customization & Presets

Every LLM step in CyberCantina is driven by an inspectable, editable prompt template bundled into **Prompt Presets** (`defaults.py`, `renderer.py`).

---

## 1. Built-In Prompt Presets

CyberCantina ships with three built-in presets:

| Preset | Focus |
| :--- | :--- |
| **`Default (Balanced)`** (`builtin-default`) | Calibrated for grounded roleplay, CARE psychological masking, physical action hierarchy, and stable Clerk extraction. |
| **`Novelistic & Descriptive`** (`builtin-novelistic`) | Literary actor/summary prompts emphasizing multi-sensory prose and deeper psychological interiority. |
| **`Fast & Concise (Low-Latency)`** (`builtin-fast-concise`) | Token-efficient Actor prefix tuned for smaller models (7B/8B/12B) and faster streaming turns. |

> **Context Impact:** `Default (Balanced)` and `Novelistic & Descriptive` use a ~2.2k–2.6k token Zone 1 static prefix (single-character), whereas `Fast & Concise` trims Zone 1 down to ~0.9k tokens. See [Context Sizing & Performance](Context-Sizing-and-Performance) for pairing presets with Ollama `num_ctx`.

---

## 2. Inheritance & Override Precedence

When any turn runs, `CantinaRepository.resolve_effective_prompts()` resolves prompt keys in strict priority order:

1. **Campaign Override** (`campaigns.prompt_preset_id`, configurable per campaign via `PUT /api/campaigns/{campaign_id}/prompt-preset`)
2. **User Active Preset** (`user_model_settings.active_prompt_preset_id`, configured in **Profile → Preferences → Prompts**)
3. **Fallback Default** (`builtin-default` / `FACTORY_DEFAULT_PROMPTS`)

Administrators manage system-wide presets under **Admin Settings → Prompts & Presets**, and users can select or duplicate custom presets in their Profile. Built-in presets can be reset back to factory defaults via `/api/prompts/presets/{id}/reset`.

---

## 3. The 4 Prompt Role Categories (24 Prompt Keys)

Inside **Prompt Presets Store** (whose header includes a compact `ⓘ` info tooltip), prompts are organized into four roles (`promptRoleDefinitions.ts`). Each collapsed prompt card surfaces its detailed purpose inside a `ⓘ` info tooltip right next to its title in the accordion header:

### Storytelling
* `actor_zone1_system` — Static system prefix for **1st-Person In-Character** narrative generation (Phase 2/4), addressing the player in 2nd person (`"you"`). Requires `<cognition>` / `</cognition>` structural guidance when legacy single-pass format is used.
* `actor_zone1_storyteller_system` — Static 3rd-person **Storyteller** system prefix (`{cast_section}`) used across single- and multi-character rooms when a campaign uses **3rd-Person Storyteller** (with tailored variants across `Default`, `Novelistic & Descriptive`, and `Fast & Concise`), portraying NPCs in 3rd person and addressing the player in 2nd person (`"you"`).
* `narrator_zone1_system` — Static system prefix for objective environmental Narrator turns.
* `gm_talk_system` — System prompt for **Neuromancer**, CyberCantina's out-of-character GM assistant (`GM Talk` / `/gm`); supports `{world_name}` and `{spoiler_policy}`.

### Cognition
* `character_cognition_system` — Phase 3 private 4-step cognitive agent (`<recall>`, `<feeling>`, `<want>`, `<plan>`).
* `character_post_turn_system` — Phase 5 per-character state agent (mood, stances/relational events, inventory changes, independent room transitions, personal memories).

### Auxiliary
* `clerk_pre_turn_system` — Phase 1 pre-turn analyzer (sentiment, subtext, entity mentions, RAG queries, spatial intent distinguishing corridors/routes from distinct unlisted rooms, d20 check detection, speaker ordering).
* `clerk_post_turn_system` — Phase 5 global World Clerk (elapsed minutes, world timestamp, scene flags, prose-entered location naming and spatial classification, prose-grounded secret lore reveal detection, and permanent world/location Major Event logging).
* `clerk_improvise_location_system` — Phase 5 secondary spatial Clerk that authors full 11-field improvised location nodes (`ImprovisedLocationSpec`) and disambiguates aliases vs. distinct unlisted rooms (`LocationDisambiguationResult`) when triggered.
* `clerk_episodic_summary_system` — Zone 2 episodic chunk compressor (`clerk_episodic_summary_system`).
* `clerk_turn_bookmark_summary_system` — Single-turn bookmark note summarizer triggered by the note Magic Wand (`clerk_turn_bookmark_summary_system`, receives the immediate parent turn as read-only context).
* `clerk_arbitration_system` — Two-tier inventory dispute referee when multiple characters claim the same item.
* `clerk_world_start_placement_system` — Generates brief physical staging text when launching a `world`-focused campaign.
* `gm_codex_draft` — Structured extraction prompt used by **GM Talk** when drafting a candidate World Codex entry (`Title`, `Category`, `entity_tags`, and in-universe prose) for deterministic user confirmation; supports `{world_name}` and `{spoiler_policy}`.
* `chapter_novelizer_system` — Instructs the Actor (**Prose**) LLM when transforming a closed campaign chapter's clean transcript into literary Markdown novel prose; supports `{world_name}`, `{pov_directive}`, `{length_directive}`, and `{steering_directive}`.
* `chapter_metadata_system` — Clerk structured extraction prompt (`ChapterMetadataLLMOutput`) that generates a concise evocative chapter title and one-line collapsed-card summary after chapter novel prose finishes.

### Wizard
* `wizard_world_system` — 1.2 World & Spatial Graph Wizard.
* `wizard_character_system` — 1.1 Character Wizard monolithic fallback.
* `wizard_character_pass1_system` — Character Wizard Pass 1 (Identity, Anatomy, Gear).
* `wizard_character_pass2_system` — Character Wizard Pass 2 (Psychology, Voice Anchors, Memory Shards).
* `wizard_character_pass3_system` — Character Wizard Pass 3 (Turn 0 Scene & Greeting).
* `wizard_map_reimagine_system` — Spatial Map Re-imagining Wizard.
* `wizard_character_sillytavern_system` — SillyTavern Card Ingestion & Distillation Wizard.

---

## 4. Template Syntax & Validation

* **Variables:** Templates support both `{variable_name}` and `{{ variable_name }}` placeholders (`render_template`). Unknown braces (such as JSON examples or regex patterns) are preserved safely without raising errors.
* **Key Variables (Actor / Storyteller / Cognition):** `{character_name}`, `{cast_section}` (Storyteller), `{world_name}`, `{genre}`, `{tone}`, `{setting_overview}`, `{tech_or_magic_rules}`, `{tagline}`, `{appearance_section}`, `{physical_appearance}`, `{core_persona}`, `{core_drive}`, `{core_fear}`, `{voice_lines}`.
* **Structural Token Warnings:** `validate_prompt_template()` warns in the UI if recommended tokens (like `<cognition>` or schema tag names) are deleted from a custom template.

---

**Next:** [Architecture: 5-Phase Turn Pipeline](Architecture-Turn-Pipeline)
