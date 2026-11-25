# Live Inspector, Map & Timeline

The right-hand **Live Inspector** (`LiveInspector.tsx`) exposes the underlying state graph driving your campaign so you never have to guess what the simulation knows—and lets you intervene directly when needed.

---

## 1. World Clock
Displays the active branch's current in-world timestamp (`world_timestamp`) and Turn depth (`Turn #N`). Every turn advances time deterministically via Phase 5 Clerk estimates or explicit Narrator `/wait` durations.

---

## 2. Adjacent Map & Full Spatial Topology

### 1-Hop Mini-Map
Centered on your active location, the SVG mini-map renders immediate exits across 8 compass slots (`N`, `NE`, `E`, `SE`, `S`, `SW`, `W`, `NW`), marking locked/hidden passages with dashed lines and hubs cleanly. Clicking any adjacent node previews its description, passage label, and metric distance alongside an estimated walking duration (for example, `350m (~5 min)`).

### Full Interactive Spatial Map (**Expand Map**)
Click **Expand Map** to open the zoomable, pannable `SpatialTopologyView` canvas across all locations and nested containers (`Levels 1–4`) currently discovered on your active branch:

* **Hierarchical Drill-Down & Breadcrumbs:** Traverse **World Root → Level 4–1 Containers** via top clickable breadcrumbs (horizontally scrollable on mobile), double-click collapsed **Container Supernodes** to drill inward (or tap **Enter** in the mobile peek bar / details sheet), or single-click a supernode to inspect its atmospheric metadata and active party indicators.
* **Quick Map Search:** Use the **Search locations & areas…** field in the top toolbar (or tap the compact magnifying-glass toggle on mobile) to filter discovered locations and containers by partial name (with kind/depth badges and ancestor breadcrumbs). Click a result or press `Enter` (`↑`/`↓` to navigate, `Esc` to clear) to jump directly to and center on a location, or drill *inside* a container to view its interior.
* **Navigation, Zoom & Centering:** A floating **Center** crosshair icon sits in the bottom-right corner of the canvas across desktop and mobile—tapping it recenters on the selected node or your active location (jumping back to your active container if needed and resetting extreme zoom). Desktop displays the `[ − | 100% | + ]` zoom pill directly below the Center icon.
* **Mobile Full-Screen & Touch Ergonomics:** On screens `<= 820px`, **Expand Map** opens edge-to-edge full-screen with a top-right **Close (`×`)** button, hides desktop clutter (zoom readout, palette bar, and full legend), and provides:
  * **1:1 Finger Panning & Zoom:** Drag anywhere with one finger to pan, pinch with two fingers to zoom around the pinch midpoint, or **double-tap empty canvas** to zoom in / reset one-handed.
  * **Tap-to-Select-First & Peek Bar:** Tapping a node selects it (exposing larger compass ports and a compact bottom **Peek Bar** with 1-tap **Move Here**, **Enter**, or **Jump** plus a **Details** button that expands the scrollable bottom sheet). Swiping over unselected or locked nodes pans the map without accidental drags.
  * **Compact Corner Controls:** Tap **`?`** (bottom-left) to toggle the touch legend, **`+`** (when editing is unlocked) to add standalone nodes, and top-left **Undo** / **Unlinked** pills when applicable.
* **Entry/Exit Portals & External Ghost Stubs:** Interior Level 0 threshold rooms linked outside their Level 1 building render `[Entry/Exit Portal]` badges and external destination pills; linking non-portal interior rooms across boundaries prompts to promote them as portals. Inside a container, external destination stubs can be dragged to save custom view-local positions via **Save Map** (without altering the target location's home coordinates, or cleared via **Reset Stub**), and all node, container, ghost stub, and coordinate-reset moves are undoable via **Undo** or `Ctrl+Z` / `Cmd+Z`.
* **Create & Link Rooms:** Manually add new connected locations (with Clerk `is_exterior` container-climbing when exiting via an active portal) or link existing rooms/supernodes with custom directions and uncapped metric distances (`m`/`km`, defaulting to `20m` indoors and `100m` outdoors).
* **Inspect & Edit Links (`MapLinkInspectorSection`):** Single-click any connection line or badge (or click an occupied compass port, or click a collapsed supernode bundle to open the **Boundary Passages** list and drill into a passage) to open the **Link Pair** inspector in the right-hand Details Drawer:
  * **Port Preview & Reassignment:** Hovering an occupied compass port on a location highlights its connecting edge, the opposite destination (including its reciprocal port dot, or the target supernode/ghost card for cross-boundary portals). When editing is unlocked, click-hold and drag an occupied port to any empty compass port on the same location (e.g., `E` → `NE`) to reassign that exit locally with single-step **Undo** (dropping outside cancels cleanly). On touch devices, tap an occupied port on a selected location to highlight the opposite end and pulse free slots—then tap an empty slot to move the exit, or tap the same port again to open the Link Inspector.
  * **Speed-Adjusted Previews & Quick Edits:** `Shift+Click` any map distance badge to toggle an instant speed-adjusted duration preview (`350m` ↔ `~5 min`, `17.5km` via `25× Rail` ↔ `~10 min`, or bundle min–max ranges), or double-click a single link badge when editing is unlocked to edit its metric distance inline (`km` shorthand and adaptive `±5`/`±25`/`±100`/`±500` steppers; hold `Shift` for `±1m`). Inside the drawer you can tune **Distance** (inline `m`/`km` field with `▲`/`▼` steppers and `ⓘ` format hint), **Speed Modifier** (`0.05×`–`100×` paired with a categorized preset dropdown across *Terrain & Slow*, *On Foot & Mounts*, and *Vehicles & Transit* from `Crawl / Tight 0.25×` up to `High-Speed / Air 60×`—plus a contextual **`?`** button opening **Codex → Game Mechanics → Links, Travel Time & Secret Passages**), optional **Travel Mode** label, independent **Compass Ports** slot pickers for each endpoint (disabling slots occupied by other links), directional **Passage Labels**, **Obstacles** chips, and **Blocked** toggles—all saved branch-safely via Copy-on-Write.
  * **Secret Links & GM Mode Ghost View:** Secret links stay completely invisible on the map, exits, and context prompts during normal **Player Mode** (even editing & saving unrelated nodes preserves hidden secret links untouched). Toggling **Unlock Lore & Secrets (GM Mode)** renders undiscovered secret links as dashed violet ghost lines with an `EyeOff` badge icon and adds a **Secret** toggle plus branch-scoped **Reveal to Players** / **Re-hide Secret Link** controls inside the Link Inspector.
  * **Scoped Auto-Layout (GM Mode Only):** When **Unlock Lore & Secrets (GM Mode)** is enabled (and no turn is streaming), the **Auto-Layout** button appears in the map toolbar (available in both **Expand Map** and the **World** modal's map view; hidden in regular Player Mode so unrevealed secret topology cannot be inferred). Clicking **Auto-Layout** auto-fits and opens a read-only **Preview** of the **current view only** arranged by exit compass direction and compressed metric distance—leaving upper/lower container levels untouched—with **Apply** (committing a single Undo-able change persisted branch-safely via **Save Map** and realigning external ghost stubs when inside a container) or **Reset** (`Escape` or navigating containers also cancels cleanly).
* **Campaign-Scoped Lore Overrides (CoW):** Edit a location's lore (`campaign_location_lore_overrides`) or a Level 1 container's lore (`campaign_container_lore_overrides`) *inside this campaign* using Copy-on-Write without altering the reusable base World template.
* **Visited-Only Visuals & Play-Once Videos (Read-Only):** Clicking any **visited** location or container displays its linked scene image (thumbnails with an attached video show a **Video** badge). Clicking to open the full-screen lightbox holds the still image for at least `1` second while buffering any linked video, cross-fades cleanly into the video and plays it **once** (no looping, muted by default with an **Unmute / Sound** toggle), cross-fades back to the still image when done, and reveals a bottom-bar **Replay** button. Switching slides immediately stops and resets video playback. Unvisited nodes and external portal ghost stubs hide images to avoid spoilers, and world media cannot be modified during a running campaign.
* **Override Location:** If the Clerk ever moves you to the wrong room—or if you want to reposition the scene before swiping/continuing—select a node in either the 1-hop mini-map or full map drawer to re-anchor the active leaf turn (`POST /api/campaigns/{id}/location-override`). When traveling solo, click **Move Scene Here (Override)** to move yourself without pulling non-party NPCs. When co-located player-party members are present, a split button lets you choose **Move Party Here** (default), **Move Alone**, or **Move Selected...** via an inline companion checklist—preserving any 2+ left-behind NPCs as an NPC-only party.

### First-Visit Arrival Visuals & Descriptions
* Entering unvisited containers or locations (on Turn 0 when starting images exist, via Phase 5 Clerk movement, or via manual map overrides) emits cosmetic first-visit cards directly in the chat stream—without injecting extra text into LLM prompts.
* Any triggered container/location images (including locations with no authored description) appear together inside one collapsible **Arrival Visuals** carousel card (click to expand—cards linked to a video show a **Video** badge and play once in the lightbox; auto-collapses on the next turn). If a world image or linked video is deleted or swapped outside the campaign, active campaigns reflect video swaps dynamically and omit deleted assets cleanly without broken placeholders.

---

## 3. Characters & Unified Codex Dossiers

Each campaign participant appears in the Live Inspector as a compact clickable card displaying their emotional expression portrait, name, party pill (`In Party`, `NPC Party`, or `NPC Party · Leader`), presence (`Present` or `Elsewhere · <Location>`), current mood label, mood-shift indicator, Valence/Arousal mini-bars, and **Composure %** bar. Clicking any character card opens the unified **Codex → Major Characters** dossier directly on their **Current (Live)** tab (whereas opening **Codex** from the left sidebar and browsing **Major Characters** lands on **Bio**):

* **Persistent Identity Header & Two-Row Tabbed NPC Dossier:** Displays portrait, name, tagline, tags, role/presence/party/temperament pills, and demographic badges above two clearly separated subtab rows:
  * **Profile Row:**
    * **Bio:** Public biography plus inline toggle drawers for **Creator Notes** and **Opening Scene** (shown when populated).
    * **Appearance:** Height, resting posture, visual aesthetic, distinctive features, and bulleted mannerisms & behavioral tells.
    * **Personality:** Core demeanor, personality traits, side-by-side moral code & boundaries and quirks & flaws, and baseline psyche defaults (`Temperament`, `Baseline Mood`, `Core Drive`, `Core Fear`), with a contextual **`?`** link to **Worldview & Temperament**.
    * **Voice:** Communication style keywords and dialogue voice anchors.
    * **Media:** Emotional expression portraits (8 slots) and Photo Album with lightbox video playback.
  * **Live Row:**
    * **Current (Live):** Live mood label, CARE temperament & situational summary, party membership badge, an inline **Relocate Character (Override)** room selector + **Move** button (relocates that NPC cleanly without moving you or triggering player arrival cards; moving away from a party updates membership under Model 1 co-location), PAD/Composure meters, Layer 3 appraisal & Layer 1 active worldview, active `<want>` and `<plan>`, clickable **Dyadic Relational Bonds** cards (click any bond to expand its turn-by-turn line graph tracking **Warmth**, **Trust**, **Respect**, **Power**, plus opt-in **Grievance** and **Obligation**, with an **All / Last 25** window toggle on longer branches and hover/click turn inspection showing exact values and episodic notes), and **Knowledge of You** (showing which persona secrets the character knows and whether they learned them `Direct` or via `Gossip`). Every CARE/Knowledge panel header includes a subtle **`?`** trigger that jumps straight to the matching **Codex → Game Mechanics** guide (with a **`← Return to ...`** button to jump back to that character tab) and an optional **Under the Hood** technical drawer.
    * **Inventory:** Inspect, equip, unequip, add, edit mini-lore notes, toggle `permanent`/`artifact` locks, link or jump directly to World Artifact Codex entries, or remove `ItemInstance` items on the active leaf turn (applies cleanly to future turns and swipes).
    * **Memories:** View or edit campaign-scoped `MemoryShard` entries for that character without overwriting other timelines or the base character card.
* **Player Persona Dossier:** Selecting your active persona inside **Codex → Major Characters** uses the matching identity header with five tailored subtabs (**Bio**, **Appearance**, **Gear**, **Lore & Secrets**, and **Media**).

---

## 4. Story Modal (`Summary`, `Major Events`, `Timelines` & `Bookmarks`)
Open **Story** from the left sidebar (between **Codex** and **Party**, in both expanded and collapsed icon-rail modes)—or click **Open Branch Graph** from the in-stage rewind banner—to access your campaign's narrative overview, chronological major events, timeline tree, and bookmarked moments in a dedicated modal with four tabs (use the **`?`** button in the modal header to open the **Game Mechanics** guide for the currently active tab):

### Summary Tab (Zone 2 Episodic Summaries)
Displays compressed multi-turn narrative chunks for the **currently active timeline branch** once active history exceeds your `working_memory_turns` threshold (`12` turns by default, compressing slices of `episodic_chunk_size`, `6` turns by default). Summaries are branch-scoped—rewinding or switching timelines updates them automatically.

### Major Events Tab
Lists permanent **world-changing** and **location-changing** milestones automatically recorded by the Phase 5 World Clerk along your **currently active timeline branch**, in strict chronological order:

* **Expandable Chronicle Cards:** Click any entry (`YYYY-MM-DD - Evocative title`) to expand its full summary, involved characters/personas, location or world scope badge, keyword tags, and—for location-changing events—a preview of the applied location description and environmental tag updates. Click **Jump to Turn #N** to scroll the chat stream directly to the originating turn.
* **World vs. Location Scope:** World-changing events (e.g., assassinating a ruler, faction collapse, cataclysm) are stored as branch-safe **World Codex (`history`)** entries with a reference to the location where they occurred. Permanent location-changing events (e.g., draining a swamp into a dry forest, raising a plaza monument) revise the location's branch-scoped description and environmental tags directly so future turns stay consistent without contradicting authored room descriptions.
* **GM Mode Correction (`Unlock Lore & Secrets (GM Mode)`):** When **Unlock Lore & Secrets (GM Mode)** is enabled in **World Settings**, expanded Major Events expose inline **Edit** and **Delete** (or **Delete & Revert** for location changes) controls so you can fix or undo any Clerk hallucination cleanly.

### Timelines Tab (**Branch Graph**)
Displays your campaign's timelines as an interactive **pan/zoom SVG directed tree** (**Branch Graph**) with toolbar controls for **Expand/Collapse episodes**, **Show swipes** (when unfollowed swipes exist), **Zoom In/Out**, **Fit**, and **Active** (center on the active turn):

* **Collapsible Summarized Episode Nodes:** Once any timeline condenses past turns into an episodic summary, those summarized turns (along with any interior map-move waypoints) group into a single stacked **Summary Pseudo-Node** to keep long campaigns readable, while Turn #0 and unsummarized recent turns remain individual cards:
  * **Expand & Collapse Pills:** Single-click a summary node to select it and read its full summary in the bottom detail bar; click its **`+N turns`** pill (or double-click the card / click **Expand N turns** in the detail bar) to unpack all constituent turns in place, and click the dashed episode frame's **Collapse** pill (or **Collapse Episode** / toolbar **Collapse episodes**) to fold it back.
  * **Auto-Expand Around Active Tip:** Whenever your active timeline's current tip sits inside a summarized episode (for example, after rewinding into an earlier chapter via **Branch**), that episode opens **expanded** automatically.
  * **Spoiler-Safe `"Episode in Progress"` & Alternate Summary Switcher:** Summary nodes display the **active timeline's** summary by default. If another timeline already summarized that span while your active timeline hasn't reached that summary yet, the card reads **"Episode in Progress"** and offers **`‹ ›`** chevron controls (**View alternate timeline summary**) on the node and in the detail bar to cycle through available alternate-timeline summaries without leaving your current branch.
  * **Branching Inside Summarized Episodes:** If one or more timelines branched from turns inside a collapsed episode, all branching timelines remain visible originating from the summary node with **`from #N`** edge origin badges; expanding the episode re-anchors each branch directly to its exact originating turn.
* **Clean Unfollowed Swipe Filtering:** Swipes generated with the same prompt that were never followed up on (for example, `#2a–#2c` after continuing from `#2d`) are visually hidden by default to keep the graph uncluttered. They remain saved in the campaign—click the `+N swipes` badge on a node (or **Show N unfollowed swipes** in the detail bar) to expand them inline, or switch to a swipe on its turn card and branch from it to promote it onto the graph. Clicking **Show swipes** in the toolbar automatically expands any collapsed episode containing hidden swipes. **Bookmarked** swipes and distinct-prompt alternate branches always stay visible on the graph.
* **Turn Descriptions, Bookmarks & Waypoints:** Node descriptions follow the priority **personal bookmark note** (purple text, when bookmarked) → **`★` notable event summary** (amber) → turn prompt or `[Opening Scene]`. Bookmarked turn nodes display a purple **Bookmark** icon in their top-left header, and collapsed episode summary nodes containing bookmarked turns display a purple bookmark count pill in their top row. Standalone map moves (`__arrival__`) appear as compact location waypoint pills preserving lineage continuity (Turn #0 and map-move turns cannot be bookmarked).
* **Path Highlighting & Node Detail Bar:** Click any node to highlight the directed lineage path from **Turn #0** to that node and inspect its notable summary, personal bookmark note, prompt, timestamp, location, and prose preview in the bottom detail bar:
  * **Zoom to moment** *(active timeline only)*: Closes the modal and smoothly scrolls the chat stream directly to that turn card with a brief highlight pulse. (Hidden for nodes on alternate timelines.)
  * **Switch to this timeline** *(alternate branch tips & single-tip alternate interiors)*: Checks out that alternate timeline's latest turn (`POST /api/campaigns/{id}/checkout`), closes the modal, and scrolls to the latest turn so you can continue playing from there. (Double-clicking an alternate branch tip also switches immediately.)
  * **Branch from here** *(any interior turn)*: Rewinds to that turn without deleting existing continuations, closes the modal, and focuses the composer so your next prompt starts a new branch.
* World Clock, room positions, improvised rooms, inventories, CARE emotional states, parties, episodic summaries, and vector memories all switch atomically when changing timelines.

### Bookmarks Tab
Lists all bookmarked turns across every timeline and swipe in the campaign, ordered by **Turn #** (`depth_index`) with sibling swipe/creation order as a tie-breaker:

* **Live Note Keyword Filter:** Type space-separated keywords into the search bar to live-filter bookmarks by words inside their personal notes (`user_note`). Clear the filter to view all bookmarked turns again.
* **Jump or Focus on Click:**
  * Clicking a bookmark on your **active timeline** closes the Story modal and smoothly scrolls the chat feed directly to that turn card.
  * Clicking a bookmark on an **alternate branch or swipe** switches to the **Timelines** tab, automatically expands any collapsed episode containing that turn, selects the node, and centers the Branch Graph on it so you can inspect it or click **Switch to this timeline**.

---

## 5. Internals (Scene Flags, RAG Recall & Lore Index)
For tuning and debugging campaigns (click the **`?`** button in the **Internals** header row to open **Codex → Game Mechanics → Lore Recall, Secrets & Scene Flags**):

* **Scene Flags:** Displays active tactical/environmental scene flags (e.g., `"alarm tripped"`, `"vault door ajar"`), capped by `max_scene_flags` via sliding FIFO.
* **Recalled Last Turn:** Lists every lore node, location lore entry, Level 1 container lore entry, character memory shard, episodic chunk, and item lore record injected on the previous turn along with its hybrid retrieval score (click any item to expand full content).
* **Browse Shards & Lore Index:** Opens `LoreIndexModal` to audit all indexed world, container (`container_lore`), and location lore alongside character memory shards across the active campaign.

---

**Next:** [Prompt Customization & Presets](Prompt-Customization-and-Presets)
