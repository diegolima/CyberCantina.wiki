# Importing & Exporting

CyberCantina supports two workflows from the **Home Deck** (**Import** / **Export** buttons, or drag-and-drop anywhere onto the Home screen): importing **SillyTavern character cards** and sharing **native `.zcc` bundles**.

---

## 1. Importing SillyTavern Character Cards (`.png` / `.json`)

> **Experimental Feature:** SillyTavern import is experimental and **will not produce an exact 1:1 copy** of the original character. Because SillyTavern cards use flat prompt blocks while CyberCantina models structured CARE psychology, voice anchors, discrete items, and RAG memory shards (and does not run ST-specific scripts or regex extensions), the importer uses AI distillation to reinterpret the card into CyberCantina's structure. We'd love your [feedback and compatibility suggestions](https://github.com/diegolima/CyberCantina/issues) on improving card support!

CyberCantina can ingest **SillyTavern V1 and V2** character specs from either JSON files or PNG images with embedded `chara` / `ccv3` metadata chunks (`sillytavern_parser.py`).

### What Happens on Import
1. **Card Parsing & Macro Normalization:**
   * Extracts `name`, `description`, `personality`, `scenario`, `first_mes`, `mes_example`, `creator`, `creator_notes`, `tags`, `alternate_greetings`, and `character_book` lore entries.
   * Normalizes macros like `{{char}}`, `<CHAR>`, `{{user}}`, and `<USER>`, and cleans hashtags/tags.
   * Preserves embedded PNG artwork automatically as the character's `default` portrait.
2. **Cognitive Distillation (`sillytavern_distiller.py`):**
   * Uses the **Actor** model (`max_tokens=4096`, or deterministic heuristic fallback if offline fallback is enabled) to transform unstructured card blobs into CyberCantina's structured fields: `core_persona`, `physical_appearance`, `voice_anchors`, `baseline_psyche` (including inferred CARE temperament & worldview), `equipped`/`inventory`, and `memory_shards`.
   * *Tip:* Verbose V2/V3 cards with large `character_book` lorebooks can require **`16k–32k`** Actor `context_size` on local Ollama; see [Context Sizing & Performance](Context-Sizing-and-Performance).
3. **Auto-Generated World Synthesis:**
   * Optionally synthesizes a starter World & starting location from the card's `scenario` and `character_book` lorebook entries, then drops you directly into the **Character Wizard Preview** so you can inspect and tweak every field before saving.

---

## 2. CyberCantina Archives (`.zcc` / `.zip`)

Native `.zcc` files are portable ZIP archives containing a manifest, JSON definitions for Worlds, Characters, and Personas, and bundled character, persona, and world media (`import_export_service.py`). Unlike SillyTavern imports, **importing from `.zcc` performs no AI distillation and preserves your exact characters, worlds, personas, CARE settings, memories, and artwork verbatim** (selecting the `copy` conflict strategy assigns fresh IDs to avoid collisions while keeping all content identical). World, Location, and Level 1 Container `history` `lore_nodes` round-trip `event_timestamp` and `is_major_event` (enforcing `is_major_event: false` on Level 1 Containers and non-`history` categories while defaulting legacy archives cleanly). Spatial edges export with `distance_meters`, `speed_modifier`, `travel_mode`, `obstacles`, `is_blocked`, `is_secret`, `distance_mode` (`flexible` / `locked` / `non_euclidean`), and `is_vertical` (plus branch-scoped `revealed_edge_ids` inside `.zcc` v2 campaign snapshots); Level 0 locations also export and remap `is_character_starting_location`, `anchor_location_id` (including branch overrides in `.zcc` v2 campaigns), `location_props` (including per-item `unlocks_links` bindings), and `auto_spawn_props_on_search_crit` on Worlds; world-linked characters preserve and remap `default_starting_location_id`, `default_routine` (stops, pace modifier, and link overrides), and item `unlocks_links` when bundled alongside their linked world (and clear `default_starting_location_id`, `default_routine`, and item `unlocks_links` automatically on standalone character exports without the world, or prune deleted/unmapped stops and edges on import); and `.zcc` v2 campaigns preserve starting NPC parties alongside `revealed_prop_ids`, `claimed_prop_ids`, `spawned_props` (preserving & remapping `unlocks_links`), `location_search_last_turn_depth`, and `auto_spawned_prop_location_ids`. Older `.zcc` archives carrying legacy `travel_minutes` (`1 min = 70 m`), `is_locked_or_hidden` (migrated to `is_blocked: true, is_secret: false`), `is_hub` (converted into standard location nodes), or missing `is_character_starting_location`, prop, anchor, or edge constraint fields convert and default automatically (`is_character_starting_location: false`, `anchor_location_id: null`, `distance_mode: "flexible"`, `is_vertical: false`) on import without triggering unsupported-field warnings.

### Exporting a `.zcc` Bundle
Click **Export** on the Home screen to open the **Export Bundle** modal:
* Search and multi-select any combination of **Worlds**, **Characters**, **Personas**, and custom **UI Themes** (`ExportBundleModal`). In the **Characters** section, you can also filter by associated world (or `Standalone`), search by world name, or click a character's cyan world badge before using **All** / **None** to batch-select or clear matching characters.
* Dependency helpers detect linked worlds or resident characters so you do not accidentally leave required context behind; single-world `.zcc` exports automatically bundle that world's base **`world_bundled` cast** (`bundled_cast_count`, keeping them scoped inside the world's Cast list rather than cluttering your standalone Characters library—while keeping campaign-created `origin_campaign_id` NPCs excluded unless explicitly promoted via **Save World**, and standalone character exports still clear world-specific starting rooms/schedules).
* Toggle **Include world media** (enabled by default when worlds are selected) to bundle or omit world images and cleanly strip location/container image links when omitted, and **Include theme background images** (enabled by default when custom themes carrying backgrounds are selected) to bundle custom theme `.webp` backdrops alongside their fallback colors.
* Toggle **Include videos** (disabled by default) to opt in to packaging image-linked videos across your selected entities. When enabled, all linked videos on selected entities are auto-selected in an **Included Videos** checklist (with sizes and links to their parent photo) so you can uncheck individual videos you want to omit.
* Toggle **Password-protect `.zcc` archive** (optional) to encrypt the entire archive with **Argon2id + chunked AES-256-GCM** so inner filenames, manifests, stories, and media remain confidential at rest and in transit.
* Gives an auto-suggested bundle filename (editable) and downloads the `.zcc` archive (`POST /api/export/bundle`). Single characters and worlds can also be exported directly from their inspector sheets (`/api/export/character/{id}` and `/api/export/world/{id}` with `include_characters`, `include_media`, `include_videos`, and optional `password` via `POST`), and custom UI themes can be exported standalone directly from **Profile → Appearance** (`GET` / `POST /api/export/theme/{id}`).

### Exporting & Importing Running Campaigns (`.zcc` v2)
You can export an in-progress campaign either from the **Export Campaign** button in the active campaign sidebar or from the **Export** icon on any campaign row in the Home **Campaigns** picker (`POST /api/export/campaign/{campaign_id}`):
* **What is preserved:** Base world (including Level 0 `location_props` and `event_timestamp`/`is_major_event` on `lore_nodes`), participating characters (including Copy-on-Write snapshots and campaign-created `origin_campaign_id` NPCs remapped cleanly to the imported campaign without polluting the world's base Cast), persona state, turn trees, sibling swipes, bookmarks, **user-defined campaign chapters** (`campaign_chapters`, including titles, one-line summaries, novel prose, POV/length presets, and manual-edit flags, with `start_turn_id`/`end_turn_id` cleanly remapped onto imported turn IDs), episodic summaries, CARE affective states, memories, spatial/lore/prop overrides (including `edge_block_overrides_json`, `player_bypass_blocked_links_json`, branch-scoped `lore_nodes.event_timestamp` and `is_major_event`, and `spatial_access_changes` post-turn history) & search cooldown snapshots, per-turn **off-screen movement plans & transit telemetry** (`PartyRecord.movement_plan`, `CharacterStateSnapshot.movement_plan`, and `MovementEvent` records—including ID remapping across locations, characters, parties, `meeting_with` attendees, suspended route links, and link overrides), **branch-scoped archived appointment history** (`campaign_appointment_history`, including attendee/no-show outcome keys), and media. Older `.zcc` archives without `campaign_chapters`, `movement_plan`, or `campaign_appointment_history` fields import cleanly with defaults.
* **Timeline Scope:** Choose between **Full timelines** (all alternative branches and unfollowed swipes—ideal for backups and migrations) or **Currently active timeline only** (prunes unfollowed swipes, alternate branches, branch-only chapters/summaries/memories, and characters who only joined on other branches).
* **Story Markdown Export (`.md`):** To export just the written novel without a full archive, open **Story → Chapters** inside any campaign and click **Export Story (.md)** to download all active-branch chapters in sequential Markdown format.
* **Strip player-added bookmark comments** (disabled by default): Clears personal `user_note` bookmark annotations while keeping structural bookmark pins intact.
* **Include GM conversations** (disabled by default): Opt in to bundle branch-anchored out-of-character **Neuromancer (GM Talk)** conversations (including pending, confirmed, or cancelled World Codex, Chapter, Movement Plan, Spatial Access (`spatial_access_proposals_json`), and Campaign NPC (`character_proposals_json`) proposal cards) into the archive and remap them cleanly on import.
* **Password protection** (optional): Encrypts the campaign archive with Argon2id + AES-256-GCM.
* **Importing a campaign:**
  * Campaign imports always use **`copy` semantics** (creating a new campaign instance without overwriting existing campaigns).
  * By default, **"Import base world, characters & persona as standalone library items"** is **unchecked**: the campaign's base world and characters remain private to that campaign (not cluttering your galleries, automatically cleaned up if you later delete the campaign, while still allowing you to re-export the campaign), and the persona runs from its campaign snapshot. Check the box if you also want the base world, characters, and persona added to your standalone libraries.
  * Vector memories automatically reuse embeddings (and preserve `emotional_weight` salience scores on `character_shard` rows) when both servers share the same embedding model, or re-embed transparently when moving between different embedding providers while preserving `emotional_weight`.

### Inspecting, Unlocking & Importing a `.zcc` Bundle
When you upload or drop a `.zcc` archive:
1. **Password Unlock (Encrypted `.zcc` only):**
   * Encrypted archives display a **Password-Protected Archive** prompt before revealing any inner entity names or counts. Enter the password to unlock (`POST /api/import/unlock`); a mistyped password lets you retry without re-uploading the file (subject to rate limiting).
2. **Staged Inspection (`POST /api/import/inspect`):**
   * Validates archive safety (ZIP entry cap of `500`, uncompressed size cap of `1 GB`, default upload cap of `100 MB`, and path traversal protection).
   * Previews all Campaigns, Worlds (including bundled cast count on `world_bundled` worlds without listing locals as clutter in the Characters table), Characters, Personas, and UI Themes (displaying theme color swatches, font/radius summary, and bundled theme image size), plus image/video counts & total sizes and any ID/name conflicts with your existing library (malformed orphan `world_bundled` characters whose parent world is missing, as well as standalone campaign-created NPCs without their matching campaign, are skipped safely on import).
   * Use the **Import media** control with nested **Images** and **Videos** checkboxes to control what media is imported (checking **Videos** automatically checks **Images** because linked videos require their parent photo; unchecking **Images** unchecks **Videos**).
   * If server administrators have disabled image or video uploads for standard users, importing `.zcc` archives surfaces a warning and skips disallowed media binaries while still importing allowed entities cleanly (administrator accounts are exempt). For **UI Themes**, whenever image uploads are disabled or remaining user quota headroom is insufficient, the theme still imports cleanly using each slot's **`fallback_color`** instead of failing the import, and reports a non-fatal warning.
2. **Conflict Resolution (`POST /api/import/commit`):**
   * Choose a default or per-entity strategy for conflicts (including custom UI themes; built-in presets are never overwritten):
     * **`copy`** (default) — Import as a fresh copy with new IDs.
     * **`overwrite`** — Replace the matching existing entity (preserving active status if an overwritten theme is currently active).
     * **`skip`** — Leave your existing entity untouched.
   * Optionally toggle **Activate imported theme** to switch your active UI theme immediately upon commit, and re-embed imported lore and memory shards into your active vector index automatically.

---

**Next:** [Playing, Directing & Mechanics](Playing-Directing-and-Mechanics)
