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

Native `.zcc` files are portable ZIP archives containing a manifest, JSON definitions for Worlds, Characters, and Personas, and bundled character, persona, and world media (`import_export_service.py`). Unlike SillyTavern imports, **importing from `.zcc` performs no AI distillation and preserves your exact characters, worlds, personas, CARE settings, memories, and artwork verbatim** (selecting the `copy` conflict strategy assigns fresh IDs to avoid collisions while keeping all content identical).

### Exporting a `.zcc` Bundle
Click **Export** on the Home screen to open the **Export Bundle** modal:
* Search and multi-select any combination of **Worlds**, **Characters**, and **Personas**.
* Dependency helpers detect linked worlds or resident characters so you do not accidentally leave required context behind.
* Toggle **Include world media** (enabled by default when worlds are selected) to bundle or omit world images and cleanly strip location/container image links when omitted.
* Toggle **Include videos** (disabled by default) to opt in to packaging image-linked videos across your selected entities. When enabled, all linked videos on selected entities are auto-selected in an **Included Videos** checklist (with sizes and links to their parent photo) so you can uncheck individual videos you want to omit.
* Gives an auto-suggested bundle filename (editable) and downloads the `.zcc` archive (`POST /api/export/bundle`). Single characters and worlds can also be exported directly from their inspector sheets (`/api/export/character/{id}` and `/api/export/world/{id}` with `include_characters`, `include_media`, and `include_videos` options).

### Inspecting & Importing a `.zcc` Bundle
When you upload or drop a `.zcc` archive:
1. **Staged Inspection (`POST /api/import/inspect`):**
   * Validates archive safety (ZIP entry cap of `250`, uncompressed size cap of `100 MB`—`500 MB` when streaming archives containing videos—and path traversal protection).
   * Previews all Worlds, Characters, Personas, image/video counts & total sizes, and any ID/name conflicts with your existing library.
   * Use the **Import media** control with nested **Images** and **Videos** checkboxes to control what media is imported (checking **Videos** automatically checks **Images** because linked videos require their parent photo; unchecking **Images** unchecks **Videos**).
   * If server administrators have disabled image or video uploads for standard users, importing `.zcc` archives surfaces a warning and skips disallowed media binaries while still importing allowed entities cleanly (administrator accounts are exempt).
2. **Conflict Resolution (`POST /api/import/commit`):**
   * Choose a default or per-entity strategy for conflicts:
     * **`copy`** (default) — Import as a fresh copy with new IDs.
     * **`overwrite`** — Replace the matching existing entity.
     * **`skip`** — Leave your existing entity untouched.
   * Re-embeds imported lore and memory shards into your active vector index automatically.

---

**Next:** [Playing, Directing & Mechanics](Playing-Directing-and-Mechanics)
