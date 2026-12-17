# Prompt Customization & Presets

Every LLM step in CyberCantina is driven by an inspectable prompt template (`defaults.py`, `system_defaults.py`, `metadata.py`, `renderer.py`), split cleanly into two tiers:

1. **Prompt Presets (15 creative, cognition, and wizard templates):** User- and campaign-selectable bundles (`Default`, `Novelistic & Descriptive`, `Fast & Concise`, plus custom user clones) governed by per-category editing policies in Multi-User Mode.
2. **System Prompts (15 server-global simulation, spatial/memory, and fallback templates):** Schema-coupled engine prompts managed exclusively by administrators under **Admin Settings → Prompts → System Prompts (Advanced)**.

---

## 1. Built-In Prompt Presets

CyberCantina ships with three immutable built-in presets:

| Preset | Focus |
| :--- | :--- |
| **`Default (Balanced)`** (`builtin-default`) | Calibrated for grounded roleplay, CARE psychological masking, Turn-1 prose variety & open-ended beats, physical action hierarchy, and stable Clerk extraction. |
| **`Novelistic & Descriptive`** (`builtin-novelistic`) | Literary actor/summary prompts emphasizing multi-sensory prose, Turn-1 prose craft, and deeper psychological interiority. |
| **`Fast & Concise (Low-Latency)`** (`builtin-fast-concise`) | Token-efficient Actor prefix tuned for smaller models (7B/8B/12B) and faster streaming turns (omits the extra prose-craft section to stay lean). |

> **Sparse Overrides & Immutability:** Custom presets store only modified prompt keys (`prompts_json`), so untouched templates automatically track Factory Defaults as CyberCantina evolves (and saving an unchanged template prunes its override). Built-in presets cannot be edited or reset directly (`400` on `/api/prompts/presets/{id}/reset`) — clone a preset to create a custom bundle.

> **Context Impact:** `Default (Balanced)` and `Novelistic & Descriptive` use a ~2.2k–2.6k token Zone 1 static prefix (single-character), whereas `Fast & Concise` trims Zone 1 down to ~0.9k tokens. See [Context Sizing & Performance](Context-Sizing-and-Performance) for pairing presets with Ollama `num_ctx`.

---

## 2. Inheritance, Policy Filtering & Override Precedence

When any turn, wizard, or background task runs, `CantinaRepository.resolve_effective_prompts()` resolves all **30 prompt keys** in strict order:

1. **Factory Defaults** (`FACTORY_DEFAULT_PROMPTS`) serve as the baseline for all 30 keys.
2. **Preset Resolution (15 Preset Keys):** Picks **Campaign Override** (`campaigns.prompt_preset_id`, configurable per campaign via `PUT /api/campaigns/{campaign_id}/prompt-preset`), else **User Active Preset** (`user_model_settings.active_prompt_preset_id` in **Profile → Preferences → Prompts & Presets**), else `builtin-default`.
   * **Policy Filtering in Multi-User Mode:** Built-in presets and administrator accounts always apply all 15 preset keys in full. For standard (non-admin) users on custom presets, overrides in categories disabled by **Admin Settings → Prompts → Standard User Prompt Editing Policy** are suppressed at runtime in favor of Factory Defaults without deleting the saved draft.
3. **Server-Global System Prompts (15 System Keys):** Any saved overrides in `system_prompt_overrides` (**Admin Settings → Prompts → System Prompts (Advanced)**) apply globally on top of Factory Defaults for all users on the server.

---

## 3. Tier 1 — Prompt Presets (3 Categories, 15 Keys)

Inside **Prompt Presets Store**, prompts are organized into three categories (`Storytelling`, `Cognition`, `Wizards`). Each collapsed card displays its description inside a `ⓘ` tooltip next to the title, along with status pills (`Modified`, `Locked`, `Inactive by server policy`, or `Unsaved edits`) and per-prompt **Save changes** / **Discard** actions:

### Storytelling (8 Keys — enabled for standard users by default)
* `actor_zone1_system` — Static system prefix for **1st-Person In-Character** narrative generation (Phase 2/4), addressing the player in 2nd person (`"you"`). Includes `=== PROSE CRAFT & VARIETY ===` and non-cliché composure guidance in `Default` and `Novelistic & Descriptive` (omitted in `Fast & Concise`), and requires `<cognition>` / `</cognition>` structural guidance.
* `actor_zone1_storyteller_system` — Static 3rd-person **Storyteller** system prefix (`{cast_section}`) used across single- and multi-character rooms in **3rd-Person Storyteller** mode (with tailored variants across `Default`, `Novelistic & Descriptive`, and `Fast & Concise`, sharing the positive prose-craft & softened composure directives in `Default` and `Novelistic`).
* `narrator_zone1_system` — Static system prefix for objective environmental Narrator turns.
* `gm_talk_system` — System prompt for **Neuromancer**, CyberCantina's out-of-character GM assistant (`GM Talk` / `/gm`); supports `{world_name}` and `{spoiler_policy}`.
* `chapter_novelizer_system` — Instructs the Actor (**Prose**) LLM when transforming a closed campaign chapter's clean transcript into literary Markdown novel prose; supports `{world_name}`, `{pov_directive}`, `{length_directive}`, and `{steering_directive}`.
* `clerk_episodic_summary_system` — Zone 2 episodic chunk compressor (`clerk_episodic_summary_system`).
* `clerk_turn_bookmark_summary_system` — Single-turn bookmark note summarizer triggered by the note Magic Wand (receives the immediate parent turn as read-only context).
* `clerk_world_start_placement_system` — Generates brief physical staging text when launching a `world`-focused campaign.

### Cognition (1 Key — admin-only by default)
* `character_cognition_system` — Phase 3 private 4-step cognitive agent (`<recall>`, `<feeling>`, `<want>`, `<plan>`).

### Wizards (6 Keys — admin-only by default)
* `wizard_world_system` — 1.2 World & Spatial Graph Wizard.
* `wizard_character_pass1_system` — Character Wizard Pass 1 (Identity, Anatomy, Gear).
* `wizard_character_pass2_system` — Character Wizard Pass 2 (Psychology, Voice Anchors, Memory Shards).
* `wizard_character_pass3_system` — Character Wizard Pass 3 (Turn 0 Scene & Greeting).
* `wizard_map_reimagine_system` — Spatial Map Re-imagining Wizard.
* `wizard_character_sillytavern_system` — SillyTavern Card Ingestion & Distillation Wizard.

### Policy Enforcement, Cloning & Inactive Badges
* When a category toggle is disabled for standard users (`Cognition` and `Wizards` are disabled by default), standard accounts see a `Locked` badge and read-only templates in **Profile → Preferences → Prompts & Presets**, and API writes to disallowed categories fail with `403`.
* Cloning any preset (built-in or custom) as a standard user copies only overrides in currently allowed categories.
* If an administrator disables a category after a user had already customized a prompt in that category, the override is preserved in the preset (`Inactive by server policy (using Default at runtime)`), with a toggle inside the card to inspect either the **Active at runtime (Default)** text or the **Stored in preset (Inactive)** draft. Standard users can still switch built-in presets, delete, or **Reset** their own custom presets even if all three editing toggles are turned off.

---

## 4. Tier 2 — Admin System Prompts (Advanced) (15 Server-Global Keys)

Under **Admin Settings → Prompts → System Prompts (Advanced)**, administrators can inspect and fine-tune the 15 schema-coupled engine prompts that govern server-wide state extraction, routing, memory housekeeping, and legacy fallbacks:

* **Read-Only by Default & Ephemeral Unlock:** Templates open read-only with a `Read-Only` indicator. Click **Unlock Editing** and confirm the warning modal to make edits. Unlock state is strictly ephemeral in memory — switching back to `Presets & Permissions`, switching Admin tabs, or closing **Admin Settings** automatically re-locks the panel (with an unsaved-drafts confirmation prompt if edits haven't been saved).
* **Modified Tracking & Factory Reset:** Modified prompts show a **`Modified`** badge and contribute to the top-bar `N Modified` counter. Expanded cards provide a **View Factory Default** toggle and per-prompt **Reset to Default**, alongside a top-level **Reset All to Defaults** confirmation action.
* **Non-Blocking Structural Token Warning:** If you save a System Prompt override after removing an expected schema tag or placeholder (e.g., `WorldPostTurnDelta`, `{mode_instruction}`), CyberCantina asks for confirmation (**Save Override Anyway** or **Back to Editor**) before persisting.

### Simulation & Routing (7 Keys)
* `clerk_pre_turn_system` — Phase 1 pre-turn analyzer (sentiment, subtext, entity mentions, RAG queries, spatial intent, d20 check detection, speaker ordering; expects `PreTurnAnalysis`).
* `clerk_post_turn_system` — Phase 5 global World Clerk (elapsed minutes, timestamp, scene flags, location transitions, secret lore reveal detection, Major Event logging, and `items_changed` Step-2 gating; expects `WorldPostTurnDelta`).
* `clerk_inventory_system` — Phase 5 conditional Step-2 Inventory Clerk (executes unified, dynamically enum-constrained custody ops across Persona, NPCs, and room props via `InventoryClerkDelta`).
* `character_post_turn_system` — Phase 5 per-character state agent (mood, stances/relational events, room transitions, personal memories; expects `CharacterAgentDelta` without per-character inventory arrays on unified turns).
* `clerk_arbitration_system` — Legacy/historical Tier-2 inventory dispute referee (`InventoryArbitrationResult`; retained for offline/legacy compatibility when unified Step-2 `InventoryClerkDelta` is bypassed).
* `routing_classifier_system` — Standalone situational model routing classifier (`scores`).
* `gm_codex_draft` — Structured extraction prompt used by **GM Talk** when drafting a candidate World Codex entry (`Title`, `Category`, `entity_tags`, and prose) for user confirmation; supports `{world_name}` and `{spoiler_policy}`.

### Spatial & Memory (6 Keys)
* `clerk_improvise_location_system` — Phase 5 secondary spatial Clerk that authors full 11-field improvised location nodes (`ImprovisedLocationSpec`) and disambiguates aliases vs. distinct unlisted rooms (`LocationDisambiguationResult`).
* `clerk_memory_compaction_system` — Consolidates aged unpromoted ephemeral character memory shards into concise permanent memories (`{character_name}`).
* `prop_spawn_system` — Critical Search Prop Quartermaster that generates one grounded portable room prop on Critical Success room search.
* `movement_plan_suggest_system` — Drafts a grounded Mode 1 patrol route or Mode 2 daily schedule (`{mode_instruction}`).
* `routine_extractor_system` — Post-turn Party Routine Extractor inspecting newly formed/split NPC groups (`{mode_instruction}`, `has_routine`).
* `appointment_extractor_system` — Extracts scheduled off-scene NPC appointments (`AppointmentExtractionLLMResult`) from scene commitments and dialogue.

### Metadata & Legacy Fallback (2 Keys)
* `chapter_metadata_system` — Generates concise chapter titles and collapsed-card summaries after chapter novel prose finishes (`ChapterMetadataLLMOutput`).
* `wizard_character_system` — Legacy monolithic single-pass character generator (`CharacterWizardDraft`). Leaving this at Factory Default keeps the modern **3-pass Character Wizard** (`wizard_character_pass1_system`–`pass3_system`) active; explicitly overriding `wizard_character_system` routes Character Wizard drafts through the legacy single-pass template instead.

---

## 5. Template Syntax & Validation

* **Variables:** Templates support both `{variable_name}` and `{{ variable_name }}` placeholders (`render_template`). Unknown braces (such as JSON examples or regex patterns) are preserved safely without raising errors.
* **Key Variables (Actor / Storyteller / Cognition / Spatial):** `{character_name}`, `{cast_section}` (Storyteller), `{world_name}`, `{genre}`, `{tone}`, `{setting_overview}`, `{tech_or_magic_rules}`, `{tagline}`, `{appearance_section}`, `{physical_appearance}`, `{core_persona}`, `{core_drive}`, `{core_fear}`, `{voice_lines}`, `{mode_instruction}` (`movement_plan_suggest_system` / `routine_extractor_system`).
* **Structural Token Warnings:** `findMissingStructuralTokens()` (and backend `validate_prompt_template()`) checks each edited template against the Factory Default's actually used placeholders and recommended XML/schema tags (`required_tags`), surfacing inline warnings if key markers are missing.

---

**Next:** [Architecture: 5-Phase Turn Pipeline](Architecture-Turn-Pipeline)
