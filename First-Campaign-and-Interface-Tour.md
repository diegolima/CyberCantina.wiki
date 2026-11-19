# First Campaign & Interface Tour

On a fresh database, CyberCantina automatically sets up a built-in showcase campaign (**Midnight at the Neon Rust**) so you can test the full simulation pipeline immediately. If no local Ollama server is detected at startup, CyberCantina pre-configures **In-Browser WebGPU** out of the box (no separate install required in WebGPU-capable browsers).

---

## 1. The Home Deck

After completing initial setup, you land on the **Home Deck** (`HomeScreen`):

* **WebGPU Onboarding Notice (when active):** If Browser WebGPU is pre-configured as your Actor provider, a dismissible notice appears at the top of the Home Deck explaining the ~2.5 GB first-turn browser cache download (with a **Preload Browser Model** button) and recommending **Local Ollama** or **OpenRouter** for larger models and longer context—or alerting you immediately if your current browser/GPU lacks WebGPU support.
* **Admin Announcements (Multi-User Mode):** Server administrators can post **Critical**, **Warning**, or **Info** notices above the Sign-In card and/or at the top of the Home Deck (e.g., maintenance windows or server updates). Every banner can be collapsed to a single-line title bar via its header chevron (and expanded again by clicking it); dismissable notices can also be closed with **X** when expanded and stay hidden unless an administrator updates the message.
* **Worlds** — Browse, inspect, edit, or create interconnected worlds and maps (and upload scene images; the card loops through each world's primary image when available).
* **Characters** — Browse, edit, version, or create AI character agents (and upload emotional portraits or galleries).
* **Personas** — Manage your player identities, personal equipment, and secret lore entries.
* **Campaigns** — Resume any active story or launch a new campaign from the wizard.
* **Import / Export Row** — Import SillyTavern cards (`.png` / `.json`) or CyberCantina bundles (`.zcc` / `.zip`), or export your creations. (You can also drag and drop files directly onto the Home window.)

---

## 2. The Built-In Campaign: Midnight at the Neon Rust

Out of the box, CyberCantina creates:

* **World (`Sector 9: The Neon Rust Undercity`):** Five interconnected locations — *The Neon Rust Main Floor* (starting hub), *Backroom Ripperdoc Bay*, *Rain-Slicked Cargo Alley*, *Shadowed VIP Mezzanine*, and a hidden/locked *Sub-Basement Cooling Tunnels* hatch — plus four world lore entries.
* **Character (`Kira Vance`):** Ex-corporate trauma surgeon running The Neon Rust, pre-loaded with voice anchors, `stoic` CARE temperament, memory shards, equipment, and inventory.
* **Campaign (`Midnight at the Neon Rust`):** Starts in The Neon Rust Main Floor at `2094-11-14 23:15` with Kira's opening scene.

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
   * **Codex:** Opens the campaign-scoped World/Character reference sheet.
   * **Party:** Directly below **Codex** (always clickable throughout a campaign, including collapsed icon-rail mode), opens the **Party Management** modal—focused on **Your Party** (invite co-located NPCs, kick, leave, disband, or relocate members) alongside **NPC Parties** (create co-located NPC groups with a randomly elected leader, inspect goals, or disband them out-of-character) and quick solo-character relocation.
2. **Chat Stage (Center):**
   * **Message Stream:** Displays your turns, collapsible **Arrival Visuals** / first-visit description cards (click images to enlarge), optional expandable **Cognition** panels (`<recall>`, `<feeling>`, `<want>`, `<plan>`), **Narrator** cards, **Party Action** badges, **d20 Dice Roll** outcome badges, **Directed Whisper** indicators, and **Agent Changes** summaries.
   * **Action Composer:** Text area with **Magic Wand** draft enhancement, `@Character:` mention picker (plus scoped `@` suggestions for `/party`), **Exits** quick-travel flyout, **Narrator** director menu, **Director Choices** tray, and **Auto / Forced / Disabled** d20 toggle.
   * **Turn Actions:** Edit/re-branch from an earlier user message, swipe/regenerate responses, or delete the last turn.
3. **Live Inspector (Right Sidebar):**
   * Displays the live **World Clock**, **Adjacent Map** (1-hop SVG compass view + **Expand Map** full canvas), **Character Rows** (mood, location, gear, full dossier modal), **Story** episodic summaries, **Timeline Branches**, and **Internals** (active scene flags + RAG recall scores).
4. **Notes Drawer (Global Scratchpad):**
   * Accessible from the header/Home screen (`NotesDrawer`) for quick campaign notes, starred snippets, tag filtering, and one-click clipboard copy without polluting model context.

---

**Next:** [Authoring Worlds, Characters & Personas](Authoring-Worlds-Characters-and-Personas)
