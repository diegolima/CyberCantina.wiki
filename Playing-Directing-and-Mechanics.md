# Playing, Directing & Mechanics

CyberCantina combines conversational roleplay with active scene-directing tools, character-by-character privacy (room separation and private whispers), and deterministic d20 resolution.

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

### Empty / Solo Rooms
* When you enter a location with no co-present characters, the stage header displays **Alone in &lt;Location&gt;**, the **Choices** button disables (since no NPC is present to guide), and your turns run as **Solo Scene** turns:
  * World/location lore recall, secret room discovery rolls, d20 checks (`auto` / `forced`), World Clock advances, and **Exits** travel all work normally without pulling or inventing absent characters.
  * Off-site characters remain in their respective rooms and can still be reached via remote `@Name:` comms whispers.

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
| `/look`, `/scene`, `/describe` | `describe` | Describes the current room, exits, sensory markers, and ambient state neutrally. |
| `/wait 30m`, `/pass 2h` | `advance` | Advances the World Clock by the requested duration (supports `m`/`min`/`minutes`, `h`/`hr`/`hours`, or a free-form pause) and decays character CARE states over elapsed time. |
| `/event <detail>`, `/complication <detail>` | `complication` | Introduces an external hazard or unexpected inciting event into the scene. |
| `/narrate <directive>`, `/direct`, `/custom` | `custom` | Issues a custom directorial instruction to the Narrator (or opens the custom directive input if no argument is supplied). |

> Narrator turns never trigger d20 dice rolls and run with a neutral narrator system prefix (`narrator_zone1_system`).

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
* **`auto`** *(default)* — Phase 1 Clerk decides if the action requires a check, sets the skill/approach, DC (`5–25`), and modifier (`-5` to `+8`). Also supports **per-character checks** (`active_attempt`, `contested_reaction`, `scene_hazard`, `co_present_bystander`).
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
> **Autonomous Invitation Decisions & Rolls:** Invited NPCs evaluate invitations inside Phase 3 Cognition using trust/warmth/grievance, active goals, existing NPC-party loyalties, and optional **Social / Persuasion** d20 checks (`auto` / `forced` dice modes). Persuasion checks measure **how persuasively your recruitment pitch lands**—a Clean or Critical Success exerts a strong pull toward accepting even from neutral or guarded NPCs, while a Failure or Critical Failure undermines your pitch and pulls toward refusal (deep hostility or core personal boundaries can still resist).

### Movement & Strict Co-Location Rules
* **Your Party Members:** Move automatically with you across room exits (including **Exits (N)** clicks, prose travel, and **Narrator** travel turns) unless a member explicitly chooses to stay behind during cognition.
* **Non-Party & NPC-Party Characters:** Characters not in your party stay in their room when you leave unless they explicitly decide to follow you (and Phase 4 prose is instructed not to place them in the new room). If your party splits across rooms, any `2+` cluster staying together remains an NPC-only party while isolated singletons dissolve.
* **Party Management Modal:** Open **Party** in the left sidebar at any time during a campaign to review your party, invite/kick/leave/disband with an optional note, relocate individual NPCs, or build/disband NPC-only parties out-of-character.

---

## 6. Quick Travel, Editing & Branching

* **Exits Flyout (`Exits (N)`):** Click any connected destination to step directly along that edge (locked/hidden exits automatically use `auto` dice mode unless forced). Exit messages adapt automatically based on whether co-located party companions are traveling with you (`"Let's head..."` when in a co-located party, `"I head..."` when alone).
* **Branch from Previous Turns (`Branch`):** Every earlier turn card on your active timeline—including **Turn #0 (Opening Scene)** once you reach Turn #1—includes a **Branch** button (standalone map-move arrival cards do not show a card-level Branch button). Clicking **Branch** rewinds the active timeline to that turn without deleting your existing continuation, displays an inline rewind banner (with an **Open Branch Graph** shortcut), and focuses the composer so your next prompt starts a new timeline branch.
* **Edit / Swipe / Branch-Safe Delete:** Use **Edit** on the latest turn to revise your prompt into a new sibling turn, **Swipe** on any non-root turn to regenerate a response from its parent state, or **Delete** on a true leaf turn to undo it and any childless same-prompt swipes without touching sibling or descendant branches (deletion is automatically disabled on interior turns that have descendant timelines, and unfollowed **bookmarked** sibling swipes are preserved). Active parties are snapshotted per turn, so swiping, branching, or deleting rewinds party membership cleanly.
* **Bookmarking Turns & Out-of-Context Notes:** Every narrative turn card after **Turn #0** (excluding standalone map-move arrival cards) has a **Bookmark** button in its top-left corner:
  * **Toggle & Retention:** Click the bookmark icon to toggle bookmark status. Un-bookmarking hides your note from the turn card and Timeline while retaining it in storage—if you bookmark that turn again later, your saved note reappears intact.
  * **Personal Notes (Never Sent to the AI):** Bookmarked turns show a purple bookmark note bar in the card footer (displayed below any amber `★` notable event summary). Click **+ Add bookmark note** or **Edit** to write an out-of-character label or reminder; personal notes are strictly excluded from LLM prompts and vector memory.
  * **Clerk Magic Wand Summary:** Inside the note editor, click the **Magic Wand** button to ask your **Clerk** model for an objective 1-sentence summary of that turn (passing the immediate previous turn as read-only context to resolve names and pronouns), with **Undo** support before saving.
* **Secret Discovery & Major Events:**
  * Location and Level 1 Container `secret` entries stay hidden across the Codex and Map Inspector until the Phase 5 Clerk detects that their substance was actually revealed in public turn prose (branch-safe—rewinding before the reveal hides them again).
  * When a permanent world-changing event occurs, the Phase 5 Clerk records a dated `history` entry in your campaign's World Codex (`YYYY-MM-DD - Evocative title`); when a permanent physical/regime change alters a location, the Clerk updates that location's branch-scoped description and environmental tags. Both appear chronologically under **Story → Major Events**.
  * Need to add mid-campaign lore, inspect hidden secrets, edit visited location descriptions, or fix a Clerk hallucination? Enable **Unlock Lore & Secrets (GM Mode)** under **World Settings** (campaign-only, branch-safe, never modifies the base world).

---

**Next:** [Live Inspector, Map & Timeline](Live-Inspector-Map-and-Timeline)
