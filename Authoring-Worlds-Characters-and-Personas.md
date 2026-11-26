# Authoring Worlds, Characters & Personas

CyberCantina separates **Worlds** (places, maps, rules, lore), **Characters** (NPC agents with interior psychology, voice, gear, and memories), and **Personas** (player identities and secrets).

---

## 1. Character Creation & Editing

### 1.1 Character Creation Wizard (`Seed → Expand → Shard into RAG`)
You can launch the AI Character Wizard from a short seed (target world optional, name, archetype/high concept, and key relationships/notes) or build manually.

Under the hood, the wizard uses a **multi-pass pipeline** (`wizard_character_pass1_system`, `pass2`, `pass3`) to avoid generic filler and synchronize all fields:
1. **Pass 1 — Identity & Anatomy:** Species, demographics, metric height (`build_and_height`), concise `distinctive_features`, posture, visual aesthetic, and discrete single-item `equipped` & `inventory` entries (`ItemInstance`).
2. **Pass 2 — Psychology & Voice:** `core_persona`, `moral_code`, `quirks_flaws`, `communication_style`, grounded `voice_anchors`, `core_drive`, `core_fear`, initial CARE `WorldviewProfile` & `TemperamentConfig`, and atomic `memory_shards` (indexed into `VectorStore` on commit).
3. **Pass 3 — Opening Scene:** Generates an in-character Turn 0 `initial_message` anchored to the target world's starting location.

### Character Editor Tabs
Existing characters open in a 7-tab editor (with version snapshots stored on edits):

* **Base:** Name, world binding, tagline, demographics (species, age, sex, pronouns), bio, tags, creator metadata. (Includes a **2-pass Bio Extractor** that pulls physical traits cleanly out of long bio prose into `distinctive_features`.)
* **Appearance:** Height/build, distinctive features chips, posture, behavioral mannerisms, modifications, visual aesthetic.
* **Personality:** `core_persona`, `moral_code`, `quirks_flaws`, `core_drive`, `core_fear`, default mood preset, and **CARE Temperament Archetype** (`balanced`, `stoic`, `volatile`, `confidant`, `paranoiac`, `proud_rival`) + Layer 1 **Worldview** sliders (`benevolence`, `belonging`, `agency`). (Includes a **2-pass Persona Extractor** separating moral rules & quirks from prose.)
* **Voice & Dialogue:** `communication_style` tags, situational `voice_anchors`, and `initial_message`.
* **Memories:** Author and weight backstory `MemoryShard` entries (`keywords`, `emotional_weight`) used by semantic RAG.
* **Inventory:** Separate `equipped` and carried `inventory` `ItemInstance` lists, supporting player notes, linked World Artifact lore IDs, and **`permanent`** / **`artifact`** flags.
* **Media (Emotional Portraits & Photo Album Videos):**
  * Upload portraits for **8 CARE emotions**: `default`, `happy`, `sad`, `afraid`, `angry`, `disgusted`, `surprised`, `contempt` (portraits remain image-only). During play, the UI swaps the active character portrait dynamically based on their computed live emotion (`getCharacterEmotionPortrait`).
  * Use the unified **Upload Media** button in the **Photo Album** to upload images (`WebP`, up to `1920px`) or **image-linked videos** (`MP4` H.264/HEVC/AV1 or `WebM` VP8/VP9/AV1 up to the configured MB limit—automatically extracting the first frame as a new album photo). On any non-built-in photo card, click the bottom **Upload Video** (or **Replace Video**) icon to link or swap a video directly onto that still image, click **Remove Video** (between Replace and Delete) to remove only the video while keeping the photo, or click **Delete** to permanently delete the photo and any linked video. Private assets are stored once (never duplicated on Copy-on-Write) and deleted immediately to free quota.

---

## 2. World & Spatial Graph Creation

### 1.2 World & Spatial Topology Wizard
Give the wizard a world name, genre/tone, core premise, starting hub concept, and location count. It generates:
* **Global Rules:** Genre, tone, `setting_overview`, `tech_or_magic_rules`, and `starting_timestamp`.
* **Location Graph (`LocationNode` & `LocationEdge`):** Interconnected rooms with compass directions (`N`, `NE`, `E`, `SE`, `S`, `SW`, `W`, `NW`), uncapped physical distances in meters (`m`/`km`, defaulting to `20m` indoors and `100m` outdoors), **speed modifiers** (`0.05×`–`100×` relative to `70 m/min` = `4.2 km/h`) with genre-neutral terrain/vehicle presets and optional **Travel Mode** labels, **Obstacles** keywords (`max 6`), **Blocked** / **Secret** flags, sensory `environmental_tags`, and a starting hub `starting_message`.
* **Lore Nodes (`LoreNode`):** Categorized world lore (`history`, `culture`, `faction`, `rumor`, `artifact`) with search `entity_tags`.

### World Editor Tabs (`Base`, `Media`, `Map`, `Lore`, `World Settings`)
* **Media Tab (Save-First Scene Images & Linked Videos):** Once a world has been saved, use the unified **Upload Media** button to upload scene artwork (`WebP`, aspect ratio preserved up to `1920px`) or **image-linked videos** (`MP4` / `WebM` up to the displayed MB limit, automatically extracting the first frame as a new scene image). Rename labels, click any thumbnail to enlarge in a lightbox (`autoPlay` off in the editor; use **Play** / **Replay** and **Muted/Sound** controls at the bottom), mark an image as **Primary**, or use the bottom card icons to **Upload/Replace Video** onto that still image, **Remove Video** (keeping the still image), or **Delete** the image permanently (cascade-deleting any linked video). Built-in showcase media stays exempt from user quotas and cannot have private videos attached.
  * **CoW Topology & Unified Media Deletion:** Editing location/container image links or renaming labels on a world with active campaigns versions the world via Copy-on-Write without duplicating private image/video files against your quota. Conversely, permanently deleting or swapping a private image/video immediately deletes the old file from disk to free quota (even if referenced by a running campaign, after an impact warning).
* **Map Tab & First-Class Link Inspector:** Inspect and edit nodes, room descriptions, environmental tags, starting messages, **Tracked Location Props** (on Level 0 Locations only—manage portable key items with `name`, `note`, **Hidden** flag, `artifact`/`permanent` flags, and optional links to World `artifact` Codex entries; kept separate from Lore and excluded from World Codex counts & RAG retrieval), **location-scoped lore** (including **`secret`** entries hidden until discovered), **scene images** (link at most 1 uploaded image per Location and per nested Container), `[Entry/Exit Portal]` flags & cross-boundary portal promotion prompts, zoomable container breadcrumbs, **quick map search** (in the top toolbar, with an expandable search icon on mobile, filtering all locations and containers across depths to jump directly to a location or drill inside a container on click/`Enter`), **scoped Auto-Layout** (top toolbar **Auto-Layout** button arranges only the current view by exit compass directions and log-compressed metric distances inside a non-destructive **Preview** mode with canvas pan/zoom inspection, **Apply** / **Reset** or `Escape`, automatic external ghost stub realignment, preserved positions on all upper/lower container levels, and single-step **Undo**), a floating bottom-right **Center** crosshair icon, **per-view ghost stub positioning** (dragging external destination stubs inside a container saves their view-local coordinates via **Save Map** / **Save Changes** without altering the target location's home coordinates, with **Reset Stub** in the drawer to restore overlap-free auto-placement), full **Undo** (`Undo` button or `Ctrl+Z`/`Cmd+Z`, including node/container/ghost moves, icon picks, coordinate resets, and applied auto-layouts), and **First-Class Links**:
  * **Link Pair & Bundle Inspector:** Single-click any connection line or badge (or click an occupied compass port, or click a collapsed multi-link supernode bundle to browse its constituent passages and drill in) to inspect the bidirectional **Link Pair** in the right-hand Details Drawer—editing metric distance (`km` shorthand + inline `▲`/`▼` steppers with adaptive `±5`/`±25`/`±100`/`±500` increments, hold `Shift` for `±1m`), **Speed Modifier** (`0.05×`–`100×` with 11 categorized presets grouped into *Terrain & Slow*, *On Foot & Mounts*, and *Vehicles & Transit* from `Crawl / Tight 0.25×` up to `High-Speed / Air 60×`, plus live travel time / `km/h` readout), optional **Mode Label**, **Compass Ports** (independent 8-direction slot pickers for both ends, with slots occupied by other links disabled), independent **From → To** / **To → From** **Passage Labels**, **Obstacles** keyword chips (up to 6, injected into visible AI exits), **Blocked** toggle, and **Secret** toggle (or delete the link pair with `Delete`). Hovering an occupied compass port on a location highlights its connecting edge, opposite destination node (or supernode/ghost stub), and reciprocal port dot; drag an occupied port to any empty port on the same location to reassign that exit locally with single-step **Undo** (on touch devices, tap an occupied port on a selected location to preview the opposite end and pulse free slots, then tap an empty slot to move or tap the same port again to inspect). Hold `Shift` and click a badge for an instant speed-adjusted time preview, or double-click a single link badge for inline distance editing. Or invoke **Reimagine Map** (`POST /api/wizards/world/reimagine-map`) to regenerate Level 0 topology around existing world rules and containers. Organize locations under nested `LocationContainer` layers (**Levels 1–4**: Level 1 Buildings/Landmarks, Level 2 Districts/Zones, Level 3 Cities/Settlements, Level 4 Regions/Planets/Realms) or use **Convert to Container** to wrap an existing Level 0 room into a hierarchical container while preserving connectivity via an entrance portal node. On mobile/touch devices (`<= 820px`), the map adapts to full-screen with 1:1 finger panning, pinch & double-tap zoom, tap-to-select-first node/link/port interactions, two-tap compass port reassignment, a bottom-left **`?`** legend and **`+`** creation button, floating **Undo** / validation pills, and full **Location / Container / Link Actions** inside the details sheet.
* **Lore Tab:** Manage world-level lore entries (`history`, `culture`, `faction`, `rumor`, `artifact`). Location-level and Level 1 container `secret` lore stays gated until explored or recalled in-scene.
* **World Settings Tab:** Toggle default **Describe on First Visit** behavior and **Auto-spawn situational props on `/search` Critical Success** (off by default—when enabled, an unpinned Critical Success from `/search` in an empty room generates 1 bounded utility prop such as a clue, mundane tool, minor consumable, or improvised aid once per room) inherited by newly launched campaigns. In an active campaign, **World Settings** also includes **Unlock Lore & Secrets (GM Mode)** (off by default on new campaigns, and greyed out in World Edit mode because all world lore and secrets are always editable in the editor):
  * **UI-Only Secret Visibility & Discovery:** When GM Mode is off, `secret` lore entries on Locations and Level 1 Containers remain hidden across the World Codex, Codex Search, and Map Details Drawer until genuinely disclosed in turn prose—at which point they stay visible on that timeline branch even when GM Mode is off. Toggling GM Mode on reveals all secrets (`Discovered` vs. `Hidden (GM)`) in the UI without bypassing AI in-game discovery gates, and adds a **Mark Revealed / Mark Hidden** button on each secret. Turning GM Mode off hides unrevealed secrets again.
  * **Branch-Safe Campaign Authoring:** When GM Mode is on, you can add new lore and edit or delete existing base-world or campaign lore across the **World Codex**, **Locations**, **Level 1 Containers**, visited location details on the map, and **Story → Major Events**. Every edit is isolated to your campaign via Copy-on-Write (never modifying the base world) and anchored to the current turn—if you branch or rewind to an earlier turn (e.g., branching from Turn 4 after editing at Turn 8), later lore edits will not appear on that branch.

---

## 3. Player Personas & Secret Disclosure

Personas let you play as specific protagonists across campaigns without rewriting prompts manually.

In `PersonaEditorModal` (**Base**, **Appearance**, **Media**, **Lore / Secrets**, **Inventory** tabs):
* **Base:** Name, **Tagline** (a one-line quick reference shown on the Home picker, campaign setup, and World Codex without spending extra LLM prompt tokens), demographics (`species`, `age` with secret toggle, `sex`, `pronouns`), `persona_bio`, and `tags`.
* **Appearance:** Metric **Height** (with `cm` quick-select chips) and **Distinctive Features** chips (for body build, eyes, hair, scars, tattoos, and cyberware).
* **Media (Save-First Portrait, Photo Album & Linked Videos):** Once a persona has been saved (excluding the read-only system default `"User"` persona), upload a single square-cropped **Primary Portrait** (`512px` WebP, displayed on the Home card, picker, World Codex, and to the right of your prompts in chat) plus a **Photo Album** with the unified **Upload Media** button (`1920px` WebP stills or `MP4` / `WebM` videos with automatic first-frame extraction) and per-card **Upload/Replace Video**, **Remove Video**, and **Delete** icons. Deleting a persona media item or swapping a linked video deletes the old asset immediately to free storage quota (existing campaigns reflect swaps cleanly and omit deleted assets after warning).
* **Public vs. Secret Identity:** Mark your **Age** (`age_is_secret`), specific **Equipped / Carried Items** (`is_secret`), or **Persona Lore Entries** (`is_secret`) as hidden, with optional `trigger_keywords`.
* **How Secrets Work In-Play:** NPCs only learn secret persona details when:
  1. You explicitly reveal them in a turn (`detect_persona_disclosures`, while **present in the same room** — solitary actions do not leak secrets to off-screen NPCs), OR
  2. Another character witnesses a revelation and spreads it via **Prose-Verified Gossip** during Phase 5.
* **Provenance Tracking:** Each NPC tracks *when* and *from whom* they learned a piece of persona knowledge (`PersonaKnowledgeProvenance`).

---

## 4. Magic Wand AI Enrichment (`Sparkles`)

Throughout wizards, entity editors, and the chat composer, **Magic Wand** buttons (`POST /api/enrich`) send your partial draft plus surrounding world/character/campaign context to the Clerk model to expand, polish, or brainstorm text in place—preserving existing comments/tone without overwriting unrelated fields.

---

**Next:** [Importing & Exporting](Importing-and-Exporting)
