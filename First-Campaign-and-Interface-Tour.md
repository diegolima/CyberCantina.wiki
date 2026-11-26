# First Campaign & Interface Tour

Every new CyberCantina account starts with built-in starter showcase assets (**The Green Lie** world and **Yulia Halim** character) pre-loaded so you can launch a campaign and test the full simulation pipeline immediately. If no local Ollama server is detected at startup, CyberCantina pre-configures **In-Browser WebGPU** out of the box (no separate install required in WebGPU-capable browsers).

---

## 1. The Home Deck

After completing initial setup, you land on the **Home Deck** (`HomeScreen`):

* **WebGPU Onboarding Notice (when active):** If Browser WebGPU is pre-configured as your Actor provider, a dismissible notice appears at the top of the Home Deck explaining the ~2.5 GB first-turn browser cache download (with a **Preload Browser Model** button) and recommending **Local Ollama** or **OpenRouter** for larger models and longer context—or alerting you immediately if your current browser/GPU lacks WebGPU support.
* **Admin Announcements (Multi-User Mode):** Server administrators can post **Critical**, **Warning**, or **Info** notices above the Sign-In card and/or at the top of the Home Deck (e.g., maintenance windows or server updates). Every banner can be collapsed to a single-line title bar via its header chevron (and expanded again by clicking it); dismissable notices can also be closed with **X** when expanded and stay hidden unless an administrator updates the message.
* **Worlds** — Browse, inspect, edit, or create interconnected worlds and maps (and upload scene images; the card loops through each world's primary image when available).
* **Characters** — Browse, edit, version, or create AI character agents (and upload emotional portraits or galleries).
* **Personas** — Manage your player identities, quick-reference taglines, portraits/photo albums, personal equipment, and secret lore entries (the card cycles through persona portraits when available).
* **Campaigns** — Resume any active story or launch a new campaign from the wizard. Launching or opening a campaign updates the browser URL to `/campaigns/<campaign-id>`, so you can bookmark campaigns, refresh directly into a campaign, or run different campaigns in separate tabs without overwriting one another. Opening `/` always lands on the Home Deck.
* **Browser Back / Forward & Mobile Gestures** — Browser Back (including mobile swipe-back gestures) dismisses open modals, pickers, confirmation dialogs, and mobile overlay drawers one layer at a time before returning from `/campaigns/<campaign-id>` to `/` (Home). Closing modals or switching tabs never resurrects closed dialogs when pressing Forward. If an editor/wizard has unsaved edits—or if you press Back from a campaign while a turn is actively streaming—CyberCantina prompts you to stay or discard/leave before navigating.
* **Import / Export Row** — Import SillyTavern cards (`.png` / `.json`) or CyberCantina bundles (`.zcc` / `.zip`), or export your creations. (You can also drag and drop files directly onto the Home window.)

---

## 2. The Starter Showcase Assets: The Green Lie & Yulia Halim

Out of the box, each new user account receives private copies of:

* **World (`The Green Lie`):** Set in the tiered coastal arcology *Neo-Veridia*, featuring 35 interconnected locations across nested containers (including *The Neon Rust* starting hub *Main Floor*), 14 global lore entries, 5 location/container-scoped lore entries (with `secret` gating), and 3 scene images—including a built-in linked showcase video on *Neo-Veridia* (`Turn 1` arrival & lightbox playback).
* **Character (`Yulia Halim`):** Ex-corporate cybernetic surgeon hiding in Sector 9, pre-loaded with voice anchors, `paranoiac` CARE temperament, 8 memory shards, `permanent`/`artifact` equipment and inventory, and portrait/gallery art.
* **Zero Pre-Started Campaigns:** Accounts start with no pre-created campaigns so you can choose **World Focus** or **Character Focus** when creating your first run. If you delete either starter asset, you can restore missing defaults non-destructively from **Profile → Account → Starter Assets** (**Restore Default World & Character**).

---

## 3. Starting a New Campaign

Clicking **New Campaign** opens the 3-step **New Campaign Wizard** (`NewCampaignModal`):

1. **Step 1 — World, Persona & Name:** Select a World, pick an optional Player Persona, and customize the auto-generated campaign title.
2. **Step 2 — Cast & Initial Placement:** Pick one or more participant characters for the campaign (multi-character ensembles or characters stationed at specific starting locations). Any selected character card exposes an optional **Start in Party** checkbox (unticked by default) if you want them to begin Turn 0 already allied in your party at the starting location.
3. **Step 3 — Opening Focus:**
   * **Character Focus:** Opens with the focused character's greeting (`initial_message`).
   * **World Focus:** Opens with the starting location's scene intro (`starting_message`), automatically staging co-present characters (and distinguishing party companions) via the Clerk (`__narrator__` Turn 0).

---

## 4. The Campaign Workspace Layout

Inside a campaign, the interface splits into three panels plus floating tools:

1. **Left Sidebar (Campaign Tools & Navigation):**
   * **Codex:** Opens the unified campaign-scoped World & Character Codex—including **Major Characters**, which presents both your active persona (**Bio** with live campaign **Current Physical State (Live)** card, **Appearance**, **Gear**, **Lore & Secrets**, **Media**) and campaign NPCs across **Profile** (**Bio**, **Appearance**, **Personality**, **Voice**, **Media**) and **Live** (**Current** with live mood/physical stance controls, **Inventory**, **Memories**) rows with expandable turn-by-turn relational bond charts, inventory/memory controls, Artifact lore jumps, emotional portraits, and Photo Albums with lightbox video playback. Beneath the 6 world/campaign category cards sits a dedicated **Game Mechanics (`Reference`)** shelf (also reachable in the World Editor/Wizard and grouped separately at the bottom of Codex Global Search) with a 2-level collapsible guide covering **CARE (Emotions & Bonds)**, **Dice & Action Resolution**, **Directing & Privacy**, **Parties, Map & Travel**, **Memory, Lore & Context**, **Timelines & Chronicles**, and **GM Tools & Overrides**. On screens `<= 820px`, the 2-pane Codex switches into a focused **single-pane reader** (`List` → `Detail`) with a sticky **`← Back`** header bar, a searchable **Game Mechanics Topics** bottom sheet when browsing guides, and bottom **`← Previous`** / **`Next →`** guide navigation.
   * **Story:** Positioned between **Codex** and **Party** (in both expanded and collapsed icon-rail modes), opens the **Story** modal with four tabs: **Summary** (active-branch episodic story summaries), **Major Events**, **Timelines** (an interactive mouse/touch pan and pinch-zoom **Branch Graph** for navigating and switching alternate timelines), and **Bookmarks** (a searchable index of your bookmarked turns and personal notes across all branches). On `<= 820px`, **Story**, **Context Health**, and **Party** open full-screen edge-to-edge.
   * **Party:** Below **Story** (always clickable throughout a campaign, including collapsed icon-rail mode), opens the **Party Management** modal—focused on **Your Party** (invite co-located NPCs, kick, leave, disband, or relocate members) alongside **NPC Parties** (create co-located NPC groups with a randomly elected leader, inspect goals, or disband them out-of-character) and quick solo-character relocation.
   * *(Mobile Drawers: On `<= 820px`, you can swipe the left Sidebar overlay leftward—or the right Live Inspector overlay rightward—to dismiss it smoothly.)*
2. **Chat Stage (Center):**
   * **Top Header Bar:** Displays the campaign title alongside the **Context Health** pill (a live Green/Amber/Red indicator with a 4-bar micro-meter for Phases 1, 3, 4, and 5; click it to open the 3-tab diagnostics modal covering **Telemetry**, **Scene & Recall**, and a spoiler-gated **Lore Index**—see [Context Sizing & Performance](Context-Sizing-and-Performance#4-monitoring-context-health--per-phase-token-usage)), plus a unified dark-bezel **World Clock | Turn #N** cluster (amber monospace timestamp whose `HH:MM` colon blinks subtly while a turn streams and flashes briefly when time advances, paired with a clickable `Turn #N` shortcut to **Story & Timelines**, trimming the date prefix on phones `<= 620px` so `[HH:MM | #N]` stays readable). When the right inspector is docked open, the header stays a single row; whenever the right inspector is collapsed (including on mobile/tablet), a compact clickable `Location · N here` (or `Location · Alone`) subline appears beneath the title to open the right inspector.
   * **Message Stream:** Displays your turns (with your persona's primary portrait shown beside non-cue prompts when configured), collapsible **Arrival Visuals** / first-visit description cards (click images to enlarge and play linked videos once in muted lightbox mode with bottom **Replay** / **Sound** controls), optional expandable **Cognition** panels (`<recall>`, `<feeling>`, `<want>`, `<plan>`—collapsed by default on the latest turn on mobile `<= 820px`), **Narrator** cards, **Party Action** badges, **d20 Dice Roll** outcome badges, **Directed Whisper** indicators, and **Agent Changes** summaries (including Clerk physical stance transitions and staleness reset badges). Scrolling up reveals a floating **`Latest` (`↓`)** jump button near the bottom corner. Every LLM-generated turn footer also renders a compact **Prose Model Pill** (a feather icon plus truncated model name, shaded with that provider's color; collapsing to the feather icon alone on narrow phones `<= 620px`) right beside the in-game timestamp—click it to open an anchored popover with the full model ID, generation duration, time to first token (TTFT), `tok/s` (when available), token counts, provider-reported USD cost (when returned), and an **Inspect all 4 phases** shortcut for that turn.
   * **Action Composer:** Text area with **Magic Wand** draft enhancement, `/` slash command autocomplete (with highlighted inline command pills, Stage-2 `/party` subcommands, `/gm` out-of-character shortcut, syntax hints, and an above-composer `/help` reference tray), `@Character:` mention picker (plus scoped `@` suggestions for `/party`), **GM Talk** (opens the ~50% **Neuromancer** out-of-character slide-out above the composer, switching the prompt bar into GM Mode with `@` live mention search, click-outside minimize, optional **GM Agentic Tools** read lookups, and **Draft Codex** confirmation cards for saving campaign World Codex entries), **Exits** quick-travel flyout, **Narrator** director menu, **Director Choices** tray, and **Auto / Forced / Disabled** d20 toggle. On compact phones (`<= 620px`), secondary buttons (**GM Talk**, **Narrator**, **Exits**, **Choices**) sit on a single icon-only row alongside compact **Dice** and **Send**, **Cancel** collapses to a compact `×` icon, `?` shortcuts hide inside the cramped composer bar while remaining reachable inside modals and the **Live Inspector** drawer, and on touchscreens (`pointer: coarse`), pressing `Enter` inserts a newline rather than submitting mid-thought.
   * **Turn Actions:** Compact **`‹ v#/N ›`** swipe stepper & comparison popover when sibling swipes exist, **Branch** from any earlier turn (including Turn #0 once on Turn #1) without deleting the current timeline, **Edit** the last message, **Swipe** to regenerate a response, or **Delete** a leaf turn safely with an inline **two-tap confirmation** (**`Delete`** → **`Confirm?`**, icon-only trash button at rest on `<= 620px`) without affecting sibling branches.
3. **Live Inspector (Right Sidebar):**
   * Focused strictly on `[Where is here]` + `[Who is here]`: a streamlined **Map** card at the top (1-hop SVG compass view, **World** shortcut to World Sheet & World Settings, expand-map count button, and inspector collapse/close button), the **`Here`** section (your portrait-matched **Persona** card with `You` pill, Codex click-through, and inline physical stance editing alongside co-present **Character Cards** showing portrait, party badge, non-`Unspecified` stance pill, mood, Valence/Arousal, and Composure bar), and a collapsed-by-default **`Elsewhere (N)`** drawer whenever off-scene campaign characters exist.
4. **Notes Drawer (Global Scratchpad):**
   * Accessible from the header/Home screen (`NotesDrawer`) for quick campaign notes, starred snippets, tag filtering, and one-click clipboard copy without polluting model context.

---

**Next:** [Authoring Worlds, Characters & Personas](Authoring-Worlds-Characters-and-Personas)
