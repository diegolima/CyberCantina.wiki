# Playing, Directing & Mechanics

CyberCantina combines conversational roleplay with active scene-directing tools, character-by-character privacy (room separation and private whispers), and deterministic d20 resolution.

> **In-App Game Mechanics Reference:** Open **Codex → Game Mechanics** at any time (or click any subtle **`?`** icon next to CARE meters, **Physical Stance**, **Dice Mode**, **Director Choices**, **Party Management**, **Context Health**, **Story**, **Scene & Recall**, **Map Link Inspector**, **World Settings (GM Mode)**, or **GM Talk**) to read concise, structured explanations and optional **Under the Hood** technical thresholds without leaving your campaign.

---

## 1. Standard Turns & Targeted `@Character:` Whispers

In single-character rooms, typing normally addresses that character. In **multi-character scenes** (or when messaging an off-site ally), you can use `@Character Name:` syntax, assisted by the autocomplete picker when typing `@`.

### Syntax & Visibility Rules
* **Shared Public Action:** Any lines outside `@Name:` blocks are observed by everyone physically in the active room.
* **Local Whisper (`@Name: ...` for someone in the room):**
  * Text inside `"double quotes"` is treated as **spoken dialogue** directed specifically to that character.
  * Text outside quotes is treated as **private perception / sensory cues / GM notes** known *only* to that character — other characters in the room never see it in their internal thoughts or shared conversation history, and private whispers are scrubbed before long-term story summaries are generated.
* **Remote Comms (`@Name: ...` for an off-site character):**
  * Addresses a campaign participant located elsewhere (e.g., over radio/comms) without breaking room isolation; updates that character's stance and mood toward you after the turn.

**Example:**
```text
I lean against the bar and glance toward the rear door.
@Yulia Halim: "Check the back latch." Notice the red laser dot trembling on her collar.
```

### Ephemeral Prose Guidance (`@narrator: <guidance>`)
Want to steer the prose writer for **a single turn**—for example, to stop a repetitive verbal tick, adjust pacing, or fix a scene detail—without polluting future conversation memory or switching out of character turns? Add one or more line-starting `@narrator:` lines anywhere in your message (or pick **`@narrator`** from the top of the `@` autocomplete menu, including in empty solo rooms or on subsequent lines after a `/command`):

* **Phase 4 Only & Context-Ephemeral:** `@narrator:` lines are stripped from your saved turn message before Phase 1, Phase 2 RAG recall, Phase 3 character cognition, Phase 5 CARE/episodic summaries, and `turn_verbatim` vector indexing—so future turns never accumulate OOC clutter.
* **Combinable with Action, Whispers & Commands:** Pair `@narrator:` with normal dialogue/action, `@Character:` whispers, staged `/choice` options, or slash commands (`/search`, `/party`, `/wait`, `/event`, `/narrate`).
* **Requires Turn Content:** Submitting `@narrator:` by itself with no action, dialogue, whisper, command, or staged choice is blocked—use `/narrate <directive>` when you want a pure Narrator-only turn.
* **UI-Remembered for Edit & Swipe:** Committed turns show a collapsed **`@narrator guidance`** pill beneath your message bubble (click to expand). **Swipe** and **Retry with…** automatically preserve the turn's guidance, and clicking **Edit** rehydrates `@narrator: ...` lines back into the composer so you can tweak or remove them.

**Example:**
```text
I inspect the rusted breaker panel.
@narrator: Keep the reply brief and tense; avoid repeating neon metaphors.
```

### Empty / Solo Rooms & Narrative Voice Modes
* **Action Composer & Magic Wand:** Click the composer's **Magic Wand** button to draft a short grounded turn or refine your draft in `*action*` / `"dialogue"` format—automatically scoping to the NPCs actually present in the active or overridden room (or solo observations when alone) without altering your intent or inventing NPC replies.
* **Empty / Solo Rooms:** When you enter a location with no co-present characters, the stage header displays **Alone in &lt;Location&gt;**, the **Choices** button disables (since no NPC is present to guide), and your turns run as **Solo Scene** turns:
  * World/location lore recall, secret room discovery rolls, d20 checks (`auto` / `forced`), World Clock advances, and **Exits** travel all work normally without pulling or inventing absent characters.
  * Off-site characters remain in their respective rooms and can still be reached via remote `@Name:` comms whispers.
* **1st-Person In-Character vs. 3rd-Person Storyteller:** Chosen at campaign launch and locked for the run (distinct from the neutral **Unblinking Lens** Narrator commands below and out-of-character **Neuromancer** `/gm`):
  * **1st-Person In-Character:** Keeps turns anchored in the campaign's original focus character's `"I"` perspective while addressing you as `"you"`. If additional characters are added mid-campaign or share the room with the focus character, co-present NPCs' speech and visible actions are rendered externally without telepathy; if you travel to another room where the focus character is absent and speak with another NPC—including a character added mid-campaign—scenes meeting that character alone temporarily render in **3rd-Person Storyteller** so `"I"` stays reserved exclusively for your original character.
  * **3rd-Person Storyteller:** Narrates both single-NPC and multi-NPC rooms consistently in 3rd person (addressing you as `"you"`), applying your active preset's Storyteller template and all core affective/combat directives across any cast size.
* **Mid-Campaign Character Arrivals & Epistemic Scoping:** Pre-existing characters introduced mid-campaign never inherit knowledge from turns before they joined:
  * **Just arrived (same room):** Sees zero prior turns and enters via a branch-scoped narrator arrival cue.
  * **Already present in this scene (same room):** Sees only turns from your most recent continuous stay in that location (any turns before you left and later returned remain invisible to them), while mixed rooms include per-character `<epistemic_boundaries>` so newcomers cannot leak off-limits lore or prior history.
  * **Placed elsewhere:** Always starts with zero prior campaign memory and stays isolated until they travel to meet you (including via an optional off-screen movement plan).

---

## 2. Slash Commands, Autocomplete & Narrator Meta-Actor

Type `/` at the start of the composer to open the **Slash Command Autocomplete** menu (ordered alphabetically by canonical command, with prefix and alias search—for example, typing `/desc` highlights `/look`).

### Autocomplete, Command Pills & `/help`
* **Navigation & Completion:** Use `↑`/`↓` to step through enabled commands, `Tab` or `Enter` (or click) to select, and `Escape` to dismiss. (On an exact zero-argument command like `/look` or `/help`, `Enter` runs immediately.)
* **Inline Command Pills & Atomic Delete:** Selecting a command—or typing a space after a command/alias—converts the leading `/command` into a highlighted **command pill** with an icon replacing `/`. Pressing `Backspace` at the start of the input removes the active subcommand badge first (if present) or clears the entire command pill in one keystroke while keeping any typed arguments.
* **Parameter Hints & Stage-2 `/party` Completion:** While entering arguments, a compact syntax hint bar stays visible above the composer footer. Committing `/party` also opens Stage-2 subcommand suggestions (`disband`, `invite`, `kick`, `leave`) and hands off cleanly to `@Character` autocomplete when you type `@`.
* **`/help` Reference Tray:** Type `/help` and press `Enter` to open an ephemeral above-composer shortcut drawer listing every command, alias, `/party` subcommand, `@Name:` whisper syntax, and `/choice` gate tag—click any available entry to insert its command pill directly without spending a turn.
* **Typo Protection (Hard Block):** Unrecognized `/commands` (e.g., `/halp`) or commands unavailable in the current scene (such as `/choice` in an empty room) show an alert banner and block submission so typos are never sent as in-character dialogue.

### Narrator Commands
When you want pure environmental narration, time passage, or external events without forcing a character to act (or rolling dice), invoke the **Narrator Meta-Actor** via the **Narrator** menu in the composer or slash shortcuts:

| Slash Command | Narrative Mode | Effect |
| :--- | :--- | :--- |
| `/look`, `/scene`, `/describe` | `describe` | Describes the current room, exits, sensory markers, visible tracked props, and ambient state neutrally (dice-free). |
| `/wait 30m`, `/pass 2h` | `advance` | Advances the World Clock by the requested duration (supports `m`/`min`/`minutes`, `h`/`hr`/`hours`, or a free-form pause) and decays character CARE states over elapsed time. |
| `/event <detail>`, `/complication <detail>` | `complication` | Introduces an external hazard or unexpected inciting event into the scene. |
| `/narrate <directive>`, `/direct`, `/custom` | `custom` | Issues a custom directorial instruction to the Narrator (or opens the custom directive input if no argument is supplied). |

> Narrator turns never trigger d20 dice rolls and run with a neutral narrator system prefix (`narrator_zone1_system`). Use `/search` below when you want an active inspection roll.

* **`/gm [question]` (`gm`, alias `/neuromancer`):** Opens **GM Talk (Neuromancer)** out of character—or, when followed by text (e.g., `/gm What happened in @Turn 2?`), sends the question immediately without spending a turn.

### Searching Rooms & Tracked Location Props (`/search`)
Tracked **Location Props** are portable key items placed in Level 0 rooms (separate from World Codex lore). While neutral `/look` only hints at visible props without rolling dice, **`/search [focus]`** (or clicking the **Search** button beside **Narrator**) performs an active character inspection:
* **Zero-Leak Fixed DC 12 Check:** `/search` always rolls a `DC 12` Perception/Investigation check even in empty rooms (promoting `Disabled` dice mode to `Forced` automatically) so whether hidden items exist cannot be inferred. Freeform search actions in normal prose also unlock hidden props on Clean or Critical Success.
* **5-Turn Per-Room Cooldown:** Searching a room starts a **5-turn branch-scoped cooldown** (`5` turns on that room; does not reset when leaving/re-entering, resets cleanly if you branch prior to the search, and is bypassed completely in **GM Mode**). When on cooldown, both the **Search** button and `/search` command disable with the remaining turns tooltip.
* **Optional Crit Auto-Spawn:** If **Auto-spawn situational props on `/search` Critical Success** is enabled in World Settings, an unpinned Critical Success (`d20 = 20` or `margin >= +5`) from `/search` in a room with `0` uncollected props materializes **1 bounded utility prop** (clue, mundane tool, minor consumable, or improvised aid—never weapons, currencies, or master keys) once per room.
* **Inventory Transfer:** `/search` reveals items in the room rather than auto-looting; when the Player or a co-present NPC picks up a visible prop in play, it transfers into their inventory and leaves the room on that timeline branch.

---

## 3. Director Choices (`/choice`)

Want to guide what a character chooses to do next—or bind choices to dice check outcomes—without writing their dialogue yourself? Use **Director Choices** (`choices.py`):

* Open the **Choices** tray in the composer, or type a slash command:
  ```text
  /choice Yulia (DC 14): Bluff the patrol @success | Panic and bolt @fail | Pull hidden med-blade @crit
  ```
* **Available Gate Tags:** `@any` (default), `@success` / `@pass`, `@crit` / `@critical`, `@fail` / `@failure`, `@critfail` / `@botch`.
* **Live Odds Preview:** When gated choices are staged, CyberCantina automatically promotes `Disabled` dice mode to `Auto` and displays exact backend probability odds per tier (`POST /api/mechanics/choice-preview`).
* **Blank Message Allowed:** If you stage Director Choices and submit with an empty message box, CyberCantina prompts the scene to continue directly from your staged choices.
* **Compliance Badges:** Character cognition cards display whether the character `complied` naturally or was `coerced` into an allowed option.

*(Note: Director Choices cannot be combined with Narrator modes.)*

---

## 4. d20 RNG Mechanics

CyberCantina detects uncertain or risky actions (intrusion/hacking, lockpicking, stealth, persuasion/bluffing, combat reflexes, contested reactions, scene hazards) during Phase 1 and resolves real `1d20 + modifier` checks against a target Difficulty Class (`DC`).

### Dice Mode Toggle (Composer Footer)
Click the dice pill to cycle modes:
* **`auto`** *(default)* — Phase 1 Clerk decides if the action requires a check, sets the skill/approach, DC (`5–25`), and modifier (`-5` to `+8`). Also supports **per-character checks** (`active_attempt`, `contested_reaction`—automatically inferred on fallback persuasion/bluff/intimidation prompts outside `/party` invitations so player-vs-NPC social roll polarity stays unambiguous—`scene_hazard`, `co_present_bystander`).
* **`forced`** — Guarantees a roll on this turn. Leave the number box blank for a random `1–20`, or enter a fixed value (`1–20`) to test/force a specific natural roll.
* **`disabled`** — Suppresses all dice checks for pure dialogue/slice-of-life turns (locked out when gated Director Choices are staged).

### The 5 Canonical Outcome Tiers
Natural `1` and natural `20` always take strict precedence over `margin = total - DC`:

| Tier | Condition | Narrative Enforcement |
| :--- | :--- | :--- |
| **Critical Failure** | `d20 == 1` or `margin <= -6` | Attempt catastrophically backfires with severe fallout. Phase 4 forbids narrating success. |
| **Failure with Consequences** | `-5 <= margin <= -3` | Attempt fails with noticeable resistance or secondary complications. |
| **Simple Failure** | `-2 <= margin <= -1` | Clean failure without piling on extra disasters. |
| **Clean Success** | `0 <= margin <= 4` | Attempt succeeds smoothly as intended. |
| **Critical Success** | `d20 == 20` or `margin >= 5` | Attempt succeeds with outstanding flair and extra advantage. |

---

## 5. Parties & Group Travel

CyberCantina supports both **player-led parties** (you + 1 or more companions) and **NPC-only parties** (2 or more NPCs with an elected NPC leader) under **strict room co-location**: every party member must remain in the same location, and each character (including you) can belong to at most one party at a time.

### Forming & Managing Parties (`/party`)
* **`/party`** or **`/party invite`** — Invites all eligible co-located NPCs in the current room. Add an optional message after the command (e.g., `/party Let's stick together through the catwalk`) to include it in the turn.
* **`/party @Character`** or **`/party invite @Character1 @Character2 <message>`** — Invites specific co-located NPCs. Typing `@` opens context-scoped autocomplete showing eligible characters in the room and inserting `@Name ` cleanly.
* **`/party leave [message]`** — Leaves your current party via an in-character farewell turn. If 2 or more NPCs remain together, they stay united as an NPC-only party with a randomly elected leader.
* **`/party kick @Character [message]`** — Removes one or more companions from your party via an in-character turn (with `@` autocomplete scoped to your current party).
* **`/party disband [message]`** — Dissolves your current party completely via an in-character turn.

> **Strict Command Validation:** Misspelled, unknown, off-site, already-joined, or non-member `@Name` targets display an inline blocking warning instead of silently falling back to inviting everyone in the room.
>
> **Autonomous Invitation Decisions & Rolls:** Invited NPCs evaluate invitations inside Phase 3 Cognition using trust/warmth/grievance, active goals, full moral boundaries, traits, flaws, temperament, existing NPC-party loyalties, and optional **Social / Persuasion** d20 checks (`auto` / `forced` dice modes). Phase 1 surfaces each present NPC's categorical Trust and Grievance tiers so social/persuasion DCs scale up against distrustful or aggrieved NPCs. Persuasion checks measure **how persuasively your recruitment pitch lands**—a Clean or Critical Success exerts a strong pull toward accepting even from neutral or guarded NPCs, while a Failure or Critical Failure undermines your pitch and pulls toward refusal (deep hostility or core personal boundaries can still resist).

### Movement, Off-Screen Routes & Strict Co-Location Rules
* **Campaign Setup (4-Step Wizard):** During **New Campaign → Step 3 (Locations & Parties)**, station solo characters or pre-formed **NPC Parties** (2+ characters, designated **Leader**, optional **Name** & **Shared Goal**) either with you at the starting hub or off-screen at any world-authored **Character Starting Location**. **Character Greeting** openings require at least one selected character to start in your room.
* **Your Party Members:** Move automatically with you across room exits (including **Exits (N)** clicks, prose travel, and **Narrator** travel turns) unless a member explicitly chooses to stay behind during cognition.
* **Non-Party & NPC-Party Characters:** Passive non-party bystanders remain behind in their current room when you leave (`travel_intent='default'`). However, non-party NPCs who actively **lead, guide, escort, or walk alongside you** in the scene (`v0.89.0+`, including on `/narrate` turns and into freshly improvised rooms) automatically travel with you without requiring formal `/party` membership—re-anchoring any active off-screen schedule to pause cleanly in the new room (`stay_behind`, `restrained`, and `incapacitated` remain pinned in place). When an engaged **NPC-only party leader** leads or walks with you, co-located eligible followers accompany their leader, while an individual follower breaking off to escort you splits cleanly into their own unit. If your party splits across rooms, any `2+` cluster staying together remains an NPC-only party while isolated singletons dissolve.
* **Party Management & Layered Off-Screen Schedules (`v0.66.0+`–`v0.88.0+`):** Open **Codex → Major Characters → Schedule** for any individual NPC's personal schedule—or open **Party** in the left sidebar at any time to review **Your Party** (invite/kick/leave/disband with an optional note, relocate the entire party via **`Move Party`**, or relocate individual members via 1-step **`Move…`** on the **Map Location Picker** with automatic party-leave warning), manage **NPC Parties** (create co-located NPC groups with visual map-picked routine stops, relocate an entire NPC group atomically via **`Move Party`**, relocate individual members via **`Move…`**, edit shared group **Schedules**, or disband them), or jump from compact **Solo Characters** rows via **`Move…`** or **`Manage Schedule →`**. Both solo characters and NPC parties support a unified **two-layer `MovementPlan`** (`v0.86.0+`):
  * **Baseline Daily & Weekday Routines (Mode 2, `v0.67.0+`–`v0.86.0+`):** Configure recurring `HH:MM` target arrivals across **`Every Day`**, **`Weekdays`** (`Mon`–`Fri`), **`Weekends`** (`Sat`–`Sun`), single weekdays, or custom `M T W T F S S` masks—validated inline so distinct days can share the same time while colliding `(time, day)` slots are blocked. On Gregorian (`YYYY-MM-DD HH:MM`) clocks, the engine works backward using Dijkstra shortest-path `travel_minutes` (factoring `unit_speed_modifier` and link bypass rules) across multi-day and multi-week intervals (`O(1)` 7-day alignment), warning non-blockingly when consecutive stops overlap faster than shortest-path travel allows. Custom-calendar worlds with unparseable timestamps keep clock routines locked cleanly and use ordered **Routes** instead.
  * **Ordered Route Overrides, Per-Stop Linger & Smart Catch-Up Handoff (`v0.86.0+`):** Queue ordered waypoint stops onto an active **Route**—each with its own destination, optional activity label, and human-readable **Linger** (`Pass through`, `10m`, `30m`, `1h`, `2h`, `24h`, etc.)—plus optional **Loop Patrol** (`>= 2` distinct stops), **`Clear Route`**, and collapsible **Travel & Passage Settings** (`0.25×`–`10×` unit speed and Player/GM passage overrides). Whenever a Route is active, it temporarily overrides the unit's underlying **Routine** without deleting `routine_entries`; once a non-looping Route completes its final stop and linger duration, it automatically clears and hands back into the underlying **Routine** via mid-turn **smart catch-up**. Choose destinations directly on the interactive **Map Location Picker** (`New Route on Map` multi-stop `1 → 2 → 3` chaining with cumulative ETA, or single-stop destination picking with ranked cross-depth live search, container drill-down, and Player-Mode secret filtering).
  * **Edge-by-Edge Stepping, Interception & Arrival Cues:** Every turn advances off-screen units deterministically along weighted shortest paths as World Clock time elapses (`+15%` routing avoidance weight per link obstacle), placing travelers **`in_transit`** between hops (excluded from active room presence until reaching the next room). When a moving unit arrives at or steps into your active room, it pauses automatically (**Paused (on scene)**), surfaces a Turn N inline arrival pill, and injects a Turn N+1 arrival cue so co-present characters react naturally—then resumes automatically once you leave the room. Multi-day Mode 2 skips (`>= 2880` min) fast-forward cleanly across whole weeks when no leg or stop intersects your current location.
  * **Schedule Pressure & Routine-Only Excused Departures (`v0.68.0+`):** Already-at-target Mode 2 units remain quiet until their next distinct stop approaches within `<= 30` minutes of departure (`Due HH:MM`). If staying in a scene with you pushes them past departure, they hold in **`Paused (on scene)`** with escalating **`late_by_minutes`** cues. Once overdue by **`15+` minutes** on a non-narrator stay turn (and not restrained, incapacitated, or currently targeted by `/choice` or `/party invite`), co-located solo NPCs and NPC-party leaders following an active **Routine** (never while following an active **Route**, which pauses strictly on scene) unlock `travel_intent='excuse_self'` in Phase 3 to excuse themselves aloud and step off-scene immediately in Phase 5; **Your Party** companions remain paused with you rather than slipping away on personal schedules.
  * **AI Suggest & Opt-In Clerk Extraction (`v0.68.0+`):** Inside **New Campaign → Step 3**, **Codex → Character → Schedule**, **+ Add Character**, and **Party → NPC Parties**, click **`AI Suggest`** to ask your **Clerk** model for either a weekday-aware **Routine** or a multi-stop **Route** within spoiler-safe reachable destinations (shown inline before saving). Separately, enabling **World → World Settings → Auto-extract implied routines when NPC parties form** runs bounded Clerk extraction whenever a campaign turn newly forms or converts an NPC-only party without a movement plan (`auto_extracted_routine` telemetry event).
  * **Player-Mode Secret Redaction & GM Inspection:** Secret stops and labels in both `route_stops` and `routine_entries` stay masked (`"__secret__"` / `Hidden`) in Player Mode, surfacing only genericized timing cues until unlocked or GM Mode is enabled. Replacing masked stops in Player Mode shows an explicit notice that hidden destinations will be overwritten. Across **`Elsewhere`**, Codex location pills, the Map Location Picker, and map overlays, stationary occupants in secret-only rooms and units crossing unrevealed secret transit legs stay hidden in Player Mode, while visible units show emerald presence/transit indicators.
  * **Non-Destructive Party Pause/Resume Lifecycle (`v0.86.0+`):** Joining **Your Party** or forming/joining an **NPC Party** preserves each member's personal schedule in a non-destructive paused state (`paused_in_player_party` / `paused_in_npc_party`) instead of wiping it—keeping it editable in **Codex → Major Characters → Schedule** (with an in-party warning banner and party quick-link) and resuming it automatically if they leave, split out of a 2-person party, or the NPC party disbands (`disband_party` or OOC relocate). When a dissolving 2→1 NPC party leaves a solo NPC who had no prior personal schedule, that surviving NPC still inherits the group's plan.

---

## 6. Quick Travel, Editing & Branching

* **Exits Flyout (`Exits (N)`):** Displays each connected exit's metric distance, mode-aware travel estimate (e.g., `350m · ~5 min walk` or `17.5km · ~10 min via Rail`), **Blocked** status pills, and visible **Obstacles** chips; click any destination to step directly along that edge (exits marked **Blocked** or carrying **Obstacles** automatically use `auto` dice mode unless forced). Link travel duration derived from `distance_meters / (70 * speed_modifier)` acts as a deterministic floor on the Phase 5 World Clerk's in-world elapsed clock when traversing that link. Exit messages adapt automatically based on whether co-located party companions are traveling with you (`"Let's head..."` when in a co-located party, `"I head..."` when alone).
* **Runtime Location & Link Improvisation (`v0.52.0+`):**
  * **Pace-Aligned New Locations:** When you explore off-map into an improvised room, the Phase 5 World Clerk derives its metric distance from your stated walking duration or distance at the `70 m/min` default walking pace (adjusting for sprinting, mounts, or vehicles) and enforces that distance as an elapsed-clock floor. Vertical climbs/descents (`Vertical`) and physics-bending shortcuts (`Non-Euclidean` portals/rifts) are flagged automatically so they keep their intended distance without distorting surrounding 2D map geometry.
  * **Returning & Connecting to Known Rooms:** Both Phase 1 and the World Clerk see a spoiler-safe list of **Other Known Locations** (previously visited locations, the starting room, and visible places within 3 hops—never rooms hidden exclusively behind unrevealed secret links). Retracing an existing route (e.g., walking back through the Bar to the Plaza) follows the shortest multi-hop path along existing links without adding redundant shortcuts or duplicate rooms, while carving a new direct shortcut between existing non-adjacent rooms creates a persistent bidirectional link whose metric distance is automatically **clamped to 2D Euclidean map geometry** unless marked `Vertical` or `Non-Euclidean`.
* **Branch from Previous Turns (`Branch`):** Every earlier turn card on your active timeline—including **Turn #0 (Opening Scene)** once you reach Turn #1—includes a **Branch** button (standalone map-move arrival cards do not show a card-level Branch button). Clicking **Branch** rewinds the active timeline to that turn without deleting your existing continuation, displays an inline rewind banner (with an **Open Branch Graph** shortcut), and focuses the composer so your next prompt starts a new timeline branch.
* **Edit / Swipe / Swipe Switcher / 2-Tap Delete:** Use **Edit** on the latest turn to revise your prompt into a new sibling turn, **Swipe** on any non-root turn to regenerate a response from its parent state, or use the compact **`‹ v#/N ›`** swipe switcher whenever siblings exist: tap the arrows to step straight between versions, or tap the center **`v#/N`** pill to open the **Swipe Versions** popover comparing every sibling (`Active`, `Edited` prompt badge, bookmark icon, `+N` descendant branch count, and a 1-line prompt/prose preview). **Delete** removes a true leaf turn (and unfollowed unbookmarked swipes) without touching sibling or descendant branches via an inline **two-tap confirmation** (**`Delete`** → **`Confirm?`**, auto-resetting after 4 seconds—and showing only a compact trash icon at rest on phones `<= 620px`, revealing **`Confirm?`** once armed). Deletion stays disabled on interior turns that have descendant timelines, active parties rewind atomically per turn, and each LLM-generated footer shows its provider-colored **Prose Model Pill** (with popover metrics for duration, speed, tokens, cost, and situational routing details when routed).
* **Situational Routing, Sticky Cooldowns & Retry Controls:** When [Situational Model Routing](Providers-Models-and-Embeddings#situational-model-routing-content-aware-switching) is enabled:
  * **Automatic Scene Carryover & Return to Primary:** Matched rules stay active for their configured **Scene Cooldown** (`N` turns left) across follow-up turns in the same location, displaying a dismissible **`Routed: <Rule> · N turns left`** banner above the composer with a one-click **Return to Primary** button (clears automatically if you move to a new location; active **Strict** rule cooldowns resist preemption by non-strict matches and only yield to another **Strict** match, location change, **Return to Primary**, or cooldown expiry).
  * **Composer Route Selector (`Auto` / `Off` / `Pin: <Rule>`):** Use the **Route** menu in the composer footer to toggle automatic routing for the campaign (`Auto` vs. `Off`), persistently `Pin` a specific rule for the active campaign, or set a one-shot **Next turn** override (`Primary Model` or any enabled rule).
  * **Turn Card Retry with… & Reactive Safety Fallback:** Non-root turn footers offer **Retry with…** next to **Swipe** so you can re-roll any turn cleanly on the **Primary Model** or a specific enabled routing rule without changing campaign defaults. If a model returns an explicit safety/content-filter rejection before prose begins streaming and a **Reactive Hard-Block Fallback Rule** is configured, CyberCantina automatically retries once on the fallback model without re-running Phase 3 cognition.
* **Mobile Stage, Feed & Touch Composer Ergonomics:** On mobile widths (`<= 820px`), the latest turn's **Cognition** panel starts collapsed by default to keep prose readable (tap to expand), while narrow phones (`<= 620px`) show a compact **`HH:MM | #N`** clock bezel, display a floating **`Latest` (`↓`)** button whenever you scroll away from the bottom of the feed, and collapse the composer's secondary actions (**GM Talk**, **Narrator**, **Exits**, **Choices**) into a single-row icon toolbar. On touchscreens (`pointer: coarse`), pressing **`Enter`** in either the Story or GM Talk box inserts a newline instead of submitting accidentally (submit with **Send** / **Ask GM**, or `Ctrl`/`Cmd+Enter` when using an external keyboard—`Enter` still selects highlighted items whenever `/` slash or `@` mention menus are open).
* **Stopping Streams & Error Recovery:** While a campaign turn is actively streaming through Phases 1–4 (before the turn is saved), the **Send** button switches to **Stop** so you can cancel generation cleanly (restoring your draft to the composer if empty). Once the turn is saved and Phase 5 post-turn clerks finalize world/character updates, the button switches to a disabled **Finalizing…** state so database commits finish safely. If a turn fails before saving, CyberCantina restores your draft (when the composer is empty) and displays a **Turn Error** card with **Retry**, **Model Settings**, and **Dismiss** controls. If Phase 5 post-turn finalization fails after the prose is saved, CyberCantina preserves the saved turn, automatically reverts any provisional mood preview back to canonical non-provisional character state (keeping existing Arc Objectives intact), blocks further advancing/branching (`409`) until synced, and displays a persistent, non-dismissible **Turn Finalization Error** card with a **Retry State Sync** button (which also reappears after reloading the campaign) so you can re-run Phase 5 safely on the active leaf turn without creating duplicate turns; other campaign action errors display a dismissible error notice.
* **Bookmarking Turns & Out-of-Context Notes:** Every narrative turn card after **Turn #0** (excluding standalone map-move arrival cards) has a **Bookmark** button in its top-left corner:
  * **Toggle & Retention:** Click the bookmark icon to toggle bookmark status. Un-bookmarking hides your note from the turn card and Timeline while retaining it in storage—if you bookmark that turn again later, your saved note reappears intact.
  * **Personal Notes (Never Sent to the AI):** Bookmarked turns show a purple bookmark note bar in the card footer (displayed below any amber `★` notable event summary). Click **+ Add bookmark note** or **Edit** to write an out-of-character label or reminder; personal notes are strictly excluded from LLM prompts and vector memory.
  * **Clerk Magic Wand Summary:** Inside the note editor, click the **Magic Wand** button to ask your **Clerk** model for an objective 1-sentence summary of that turn (passing the immediate previous turn as read-only context to resolve names and pronouns), with **Undo** support before saving.
* **Secret Discovery & Major Events:**
  * Location and Level 1 Container `secret` entries stay hidden across the Codex and Map Inspector until the Phase 5 Clerk detects that their substance was actually revealed in public turn prose (branch-safe—rewinding before the reveal hides them again).
  * **Secret Map Links:** Passages toggled **Secret** stay excluded from the map, **Exits (N)**, Phase 1, Zone 4 prompts, and **Neuromancer** until players uncover them in play (via a Clean/Critical Success discovery or keyword roll—or via search/keyword intent when dice are `disabled`), which reveals the link pair on that exact turn and saves it pairwise onto the active timeline branch (rewinding before discovery hides it again).
  * When a permanent world-changing event occurs, the Phase 5 Clerk records a dated `history` entry in your campaign's World Codex (`YYYY-MM-DD - Evocative title`); when a permanent physical/regime change alters a location, the Clerk updates that location's branch-scoped description and environmental tags. Both appear chronologically under **Story → Major Events**.
  * Need to add mid-campaign lore, inspect hidden secrets, edit visited location descriptions, or fix a Clerk hallucination? Enable **Unlock Lore & Secrets (GM Mode)** under **World Settings** (campaign-only, branch-safe, never modifies the base world).

---

## 7. GM Talk ("Neuromancer") — Out-of-Character Assistant

Need to recap earlier events, ask about world lore, check your party's equipment, or brainstorm without advancing the story clock or triggering character reactions? Click **GM Talk** (immediately to the left of **Narrator** in the composer footer) or type `/gm` (or `/gm <question>` to send immediately).

* **~50% Slide-Out & Unified Prompt Area:** Opening **GM Talk** raises a bottom-up slide-out drawer covering roughly 50% of the main chat window (leaving your recent story turns visible above, with an expand toggle if you want more room) and switches the main prompt bar into **GM Mode**—replacing story buttons with **Browse @**, **Minimize**, and **Ask GM** / **Stop** while preserving any unfinished in-character draft until you return. Click outside the slide-out/prompt bar, click **Minimize**, or press `Escape` to collapse it with a smooth minimize animation (in-flight replies continue streaming in the background).
* **Live Markdown Replies (Safe by Default):** Neuromancer replies render live as formatted Markdown (headings, bold/italic, nested lists, blockquotes, inline code, fenced code blocks, and horizontal-scrolling tables) while **Copy** preserves the raw Markdown text; raw HTML, images, and clickable links are neutralized for safety, and your own out-of-character prompts stay literal plain text.
* **Zero-Mutation & Branch-Safe:** Conversations with **Neuromancer** never write campaign turns, advance the clock, or alter character/world state. History is saved per timeline branch (`Clear Chat` resets only the active branch back to Neuromancer's initial greeting).
* **Grounded Default Context + Hybrid Lore & Verbatim Turn Retrieval:** Neuromancer automatically sees your active branch's last `N` verbatim turns, current location/container, player persona, and active party, supplemented by automatic hybrid retrieval across World/Location lore, Episodic Recaps, and indexed `[Turn Recap]` verbatim past turns (strictly whisper-isolated and automatically deduplicated against `@Turn` pins).
* **`@` Mention Live Search:** Type `@` (or click **Browse @**) while in GM Mode to open the **Browse** popover (`Characters`, `Lore`, `Locations`, `Containers`, `Turns`, `Mechanics`):
  * Select a category (or press `Enter`/`Tab`) to filter within that category (`@characters:`, `@lore:`, `@locations:`, `@containers:`, `@turns:`, `@mechanics:`), or keep typing right after `@` to live-search campaign entities (`@mech` also offers the umbrella `@Mechanics` rule-lookup trigger without cluttering ordinary entity searches).
  * For **Turns**, Neuromancer lists active-branch turns reverse-chronologically with previews so you can jump straight to `@Turn 2` by number or keyword.
  * **Game Mechanics Opt-In (`@mechanics` / `@mechanics:<topic>`):** Normal campaign questions keep CyberCantina system rules out of Neuromancer's prompt so world canon stays uncluttered. When you mention `@mechanics` (or `@mechanic`, including via `/gm @mechanics ...`) or pin a specific topic from `@mechanics:`, Neuromancer receives grounded rule summaries and **Under the Hood** constants—either via the single-round `lookup_game_rules` tool when **GM Agentic Tools** are enabled, or via deterministic top-match rule injection when tools are disabled/unsupported. Follow-up questions keep mechanics access active for **1 turn** whenever the preceding reply cited a `mechanic` source, expiring automatically once you return to campaign questions; clicking any `mechanic:` chip under **Sources used** jumps straight to that article in **Codex → Game Mechanics**.
  * Keyboard shortcuts: `↑`/`↓` to navigate, `Enter`/`Tab` to select, `Backspace` on an empty `@category:` prefix to pop back to **Browse**, and `Escape` to close the popover first (or minimize the slide-out when no popover is open).
* **Unified Spoiler Safety (`Unlock Lore & Secrets`):**
  * **Spoiler-Safe (default):** When **World Settings → Unlock Lore & Secrets (GM Mode)** is **Off**, unrevealed `secret` lore, unvisited locations/containers, and private character `<cognition>` / internal motivations are hidden from Neuromancer's context, retrieval, and `@` search (already-discovered secrets remain visible).
  * **GM Mode Unlocked:** When **Unlock Lore & Secrets (GM Mode)** is **On**, Neuromancer displays a **GM Mode · Secrets Unlocked** pill and can openly discuss hidden secrets, unvisited locations, and NPC inner thoughts.
* **Drafting World Codex Entries from GM Talk (Human-Confirmed):**
  * Want to record a newly encountered threat, artifact, faction, or figure discussed with Neuromancer? Click **`Draft Codex`** on any Neuromancer reply (or ask explicitly in chat, e.g., *"Add that to the codex"*). Exploratory questions like *"What would be a reasonable entry to add to the codex?"* stay pure Q&A without generating unwanted proposals.
  * Neuromancer drafts a structured World Codex entry (`Title`, `Category` across `History`, `Culture`, `Faction`, `Figure`, `Rumor`, `Threat`, `Artifact`, keyword tags, and clean in-universe prose stripped of OOC turn numbers) inside an inline confirmation card.
  * Review and edit any field deterministically—no extra LLM calls—and check duplicate warnings before clicking **`Confirm & Add to Codex`** (or **`Cancel`**).
  * **Permissions & Branch Safety:** Campaign owners can add new campaign-scoped World Codex entries (and update campaign-authored entries) even while **Unlock Lore & Secrets (GM Mode)** is **Off**; overwriting pre-existing base-world Codex entries still requires **GM Mode** enabled. Confirmed entries save strictly to the active timeline branch and are indexed immediately for future RAG recall.
* **GM Agentic Tools (Optional Native Tool Calling):**
  * **Opt-In Capability Toggle:** Open **Profile → Preferences → Behavior → GM Talk** and enable **GM Agentic Tools** (disabled by default for maximum compatibility with prose-only models).
  * **Keep Prose on Primary + Tools on Clerk:** Set **GM Model Role** to **Clerk** in the same card to keep a pure creative-writing model on **Primary** while letting a tool-capable **Clerk** model power Neuromancer—no third model configuration slot needed.
  * **Read-Only Campaign & Rules Lookups:** When enabled on a supported model/provider, Neuromancer can autonomously search/read active-branch **World Codex** entries, search or retrieve earlier **turn ranges**, and inspect permitted **characters**, **persona**, visited **locations/containers**, and active **NPC/party movement schedules (`get_movement_plans`)**—strictly obeying your **Unlock Lore & Secrets (GM Mode)** spoiler boundaries and showing live status indicators (*Searching World Codex…*, *Checking Turns…*, *Checking movement schedules…*) while working. Whenever `@mechanics` is active, Neuromancer also unlocks `lookup_game_rules` (*Checking CyberCantina game rules…*) to fetch matched rule summaries and **Under the Hood** constants in a single round.
  * **Conversational Codex & Movement Plan Proposals (`v0.68.0+`–`v0.86.0+`) & Safe Fallback:** Neuromancer can conversationally propose up to **3** editable confirmation cards per turn—**World Codex** drafts (`propose_world_lore_entry`) and **Movement Plan** drafts (`propose_movement_plan`, staging weekday-aware **Routine** checkpoints, ordered **Route** stops with per-stop linger, personal-schedule drafts for in-party characters with a paused warning, or targeted `clear_route` / `clear_routine` / full `clear` actions onto an inline editable card with overlap checks, Player-Mode hidden-stop redaction, and an **Open Party Modal** shortcut)—without ever modifying campaign state until you click **`Confirm & Apply`**. The model pill displays **`· Tools`** when active; if a model or provider rejects native tool calls (including **WebGPU** and **AI Horde**), CyberCantina displays an inline notice and automatically falls back to standard GM Talk mode.

---

## 8. Physical Stance & Motion Continuity

To prevent characters (or your protagonist) from teleporting between poses across turns—such as abruptly kneeling after lying flat on their stomach or ignoring handcuffs—CyberCantina automatically tracks turn-to-turn physical blocking for both **present NPCs** and **You (the Player)** with **zero extra LLM calls** (open **Codex → Game Mechanics → Physical Stance** or click any **`?`** button next to a stance control for a quick in-app cheat sheet).

* **2-Field Continuity Model:**
  * **Canonical Stances (10 values):** `Unspecified` (silent at rest—omitted from prompts), `Standing`, `Sitting`, `Leaning`, `Crouching`, `Kneeling`, `Lying Down`, `Moving`, `Restrained`, and `Incapacitated`.
  * **Position Context (`<= 120` chars):** Optional concise micro-position anchor specifying body orientation (`prone on stomach`, `supine on back`), room cover (`behind overturned metal table`), props held, or physical contact.
* **Starting-State Prompting (Never Static Locks):** Established positions (`physical_stance != "unspecified"` or non-empty context) are injected into both **Phase 3 Cognition** and **Phase 4 Prose** (`<player_physical_state>` plus co-present NPC stances) framed explicitly as the turn's **Starting Physical State** with a blocking continuity rule—characters can freely stand up, duck behind cover, or lunge forward during the turn, provided the prose transitions physically from where they started. A character's permanent template posture is kept separate under `Habitual Bearing:` in static Zone 1 prompts so lifelong mannerisms never clash with live scene blocking.
* **Automatic Post-Turn Carry-Forward & Smart Staleness Resets:**
  * The **Phase 5 World Clerk** updates your live Player position alongside scene clock/location changes, while **Character State Agents** update each present NPC's position—carrying prior stance and context forward verbatim across pure dialogue turns.
  * **Smart Staleness Resets (`Travel` / `>= 30 min`):** When you or an NPC relocate to another room—or when `>= 30` in-world minutes pass (via narrative skip or `/wait`)—any untouched stance/context is automatically refreshed so stale room poses (like sitting at the old bar booth) do not bleed into the next scene (relocating resets an untouched pose to `Standing`; a `>= 30`-minute time skip resets it to `Unspecified`). Returning off-screen NPCs accumulate their full elapsed idle time since their last active snapshot (`char_idle_elapsed`), clearing stale prone or kneeling poses after prolonged absence. **`Restrained` and `Incapacitated` never auto-clear** on travel or time skips (on relocation, only room-bound location context clears unless explicitly freed in play).
  * Static **`[Describe ...]`** turns leave physical state untouched.
* **Always-Available Manual Overrides:** You do not need GM Mode to fix or stage a pose. Edit your own live stance anytime in the right-hand **Live Inspector `Here` persona card** (available even in Solo rooms or persona-less campaigns) or inside **Codex → Player Persona → Bio → Current Physical State (Live)**, and adjust any NPC in **Codex → Major Characters → Current → Physical Stance & Position** (disabled only while a turn is actively streaming). Click any **Agent Changes** badge on a turn card to inspect exact before → after stance transitions alongside amber **`Reset on travel`** / **`Reset on time skip`** tags.

---

## 9. Multi-Scene Arc Objectives & Deal Continuity

While **`Core Drive`** captures a character's lifelong motivation and **`Active Scene Want / Plan`** tracks moment-to-moment scene tactics, **Arc Objectives** bridge the multi-scene gap in between (hours or days—such as escaping through the Sluice before patrol lockdowns):

* **Quiet Always-On Compass:** Active Arc Objectives (plus any **Deadline Cue** and current in-world time) appear as a concise background line inside **Phase 3 Character Cognition** and **Phase 4 Zone 4**, framed so characters keep agreements and deadlines in view without obsessively derailing unrelated beats.
* **Automatic Lifecycle & Anti-Churn Guardrails:** The Phase 5 Clerk maintains each NPC's Arc Objective via structured actions (`keep`, `set`, `refine`, `complete`, `abandon`). Deterministic anti-churn rules prevent routine conversation from overwriting or abandoning an undisturbed goal—pivoting (`set`) requires either an empty objective or an acute **Disruption** (`Major Event`, `trauma`/`betrayal` memory, `grave_wrong`, or severe threat + negative goal shock, which also wakes up co-present bystanders in both sequential and parallel modes), un-disrupted refinements (`refine`) must preserve lexical continuity with the current goal, and premature `abandon` calls are coerced back to `keep` unless disrupted, held `>= 3` turns, or accompanied by explicit negative failure signals.
* **Secondary Commitments (`commitment` Memories):** Agreements, debts, payments, and rendezvous promises alongside or outside the primary Arc Objective are indexed as high-salience **`commitment`** memory shards so characters recall deals reliably across long campaigns.
* **GM Mode Manual Control:** When **Unlock Lore & Secrets (GM Mode)** is enabled, use **Set / Edit / Clear** on the **Arc Objective** card inside **Codex → Major Characters → Current (Live)** to adjust or clear an NPC's active objective directly on the current timeline branch.

---

**Next:** [Live Inspector, Map & Timeline](Live-Inspector-Map-and-Timeline)
