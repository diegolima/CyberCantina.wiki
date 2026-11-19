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
@Kira Vance: "Check the back latch." Notice the red laser dot trembling on her collar.
```

### Empty / Solo Rooms
* When you enter a location with no co-present characters, the stage header displays **Alone in &lt;Location&gt;**, the **Choices** button disables (since no NPC is present to guide), and your turns run as **Solo Scene** turns:
  * World/location lore recall, secret room discovery rolls, d20 checks (`auto` / `forced`), World Clock advances, and **Exits** travel all work normally without pulling or inventing absent characters.
  * Off-site characters remain in their respective rooms and can still be reached via remote `@Name:` comms whispers.

---

## 2. Narrator Meta-Actor & Slash Commands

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
  /choice Kira (DC 14): Bluff the patrol @success | Panic and bolt @fail | Pull hidden med-blade @crit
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

## 5. Quick Travel, Editing & Branching

* **Exits Flyout (`Exits (N)`):** Click any connected destination to step directly along that edge (locked/hidden exits automatically use `auto` dice mode unless forced).
* **Edit / Swipe / Delete:** Hover over turns to edit your prompt & re-branch (non-destructively creating a sibling branch on the Turn Tree), regenerate an AI response, or delete the last user turn and its swipes.

---

**Next:** [Live Inspector, Map & Timeline](Live-Inspector-Map-and-Timeline)
