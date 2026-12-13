# Architecture: 5-Phase Turn Pipeline

Every user action in CyberCantina flows through a serialized, branch-aware **5-Phase Turn Execution Pipeline** orchestrated by `stream_campaign_turn` / `_execute_turn_stream_events` (`app/routers/campaigns.py`).

Per-campaign concurrency is protected by `CampaignTurnGate` (`asyncio.Lock` per `campaign_id`), preventing interleaved turn writes, swipes, or deletions.

```mermaid
flowchart TD
    User(["User Action / @Whispers / Director Choices / Narrator Command"]) --> P1["Phase 1: Pre-Processor & RNG Engine (phase1_pre.py)"]
    P1 -->|"Speaker order, RAG queries, d20 rolls, disclosed persona keys"| P2["Phase 2: 4-Zone Context Assembler (phase2_context.py)"]
    P2 -->|"Epistemically isolated prompts + CARE projections"| P3["Phase 3: Multi-Cognition Swarm (phase3_cognition.py)"]
    P3 -->|"Structured CognitionBlock per present character"| P4["Phase 4: Prose Generation & SSE Stream (phase4_prose.py)"]
    P4 -->|"Save Turn Node -> turn_saved SSE"| P5["Phase 5: Post-Turn Clerk & Character Agents (phase5_clerk.py)"]
    P5 -->|"World Clock, Map Graph, Inventory Arbitration, CARE Update, Vectors"| DB[("Branch-Safe SQLite + VectorStore")]
```

---

## Phase 1: Auxiliary Pre-Processor & Mechanics (`phase1_pre.py`)

Before calling the narrative Actor:
1. **Message Decomposition & Bundled-Cast Wake-Up Gate (`mentions.py`, `bundled_activation.py`):** Splits raw input into `public_text`, local character whispers (`speech_parts` vs. private `sensory_parts`), and `remote_whispers` for off-site participants (filtering unpromoted, unmet `world_bundled` locals out of Player-Mode remote comms unless `unlock_lore` is enabled). For co-present characters carrying `character_scope="world_bundled"` (not yet promoted via party membership or an active player/NPC/party appointment), `resolve_awake_bundled_ids` applies a zero-LLM deterministic gate checking `@Name:` whispers, normalized exact/fuzzy name & `address_aliases` matches, `/choice` target selection, and 1-turn response continuity (`parent_turn.telemetry.phase3_characters`). Only woken bundled locals (plus all `library` and promoted characters) enter Phase 3 cognitions; remaining dormant locals are injected as compact `<local_background>` room-presence cues in Phase 4 prose (`context/prompt_blocks.py`) and skip Phase 5 LLM agents unless promoted/woken. When the campaign's `remote_comms_enabled` setting is off, off-site `@Name:` lines are routed into `public_text` instead (`allow_remote_mentions=False`). Otherwise the first 3 unique off-site targets form the turn's **`remote_comms` tier** (`v0.124.0+`; extras are recorded in `remote_comms_overflow_names`), and Phase 1 may resolve verbal/social d20 checks against them (physical checks are stripped; remote targets never enter `active_speaker_id`, `speaker_order`, `/choice`, or `resolved_roll`).
2. **Pre-Turn LLM Analysis (`PreTurnLLMOutput`):** Clerk analyzes sentiment, subtext, mentioned entities, RAG search queries, spatial movement intent (`stay`, `move_known`, `explore_new`, `connect_existing`—treating exit `via ...` labels as passages rather than catch-all buckets for distinct unlisted rooms), active speaker & speaker order, whether the message asks about or negotiates schedules/plans/availability (`touches_schedule`), and whether uncertain/risky actions need a d20 check (`MechanicsTrigger`, `CharacterCheckSpec`).
3. **Persona Disclosure Detection:** Detects revealed secret player persona keys (`age`, secret items, secret lore) using word-boundary token matching and/or LLM intent—enforcing the **Solitary Action Guard** (no disclosures recorded when no NPCs are in the room).
4. **Director Choice Resolution, `/search` & d20 RNG:** Resolves `1d20 + modifier` rolls per character check (subject to `auto` / `forced` / `disabled` modes), classifies each roll into one of the **5 canonical tiers**, and locks `ChoiceResolution` gates deterministically before Phase 3. Dedicated `/search [focus]` turns enforce a 5-turn per-room branch cooldown (`409` unless GM Mode `unlock_lore` is enabled), promote `dice_mode="disabled"` to `"forced"`, always roll against fixed `DEFAULT_GATE_DC` (`12`) regardless of room contents, and record `roll_was_pinned`.
5. **Narrator Short-Circuit:** If the turn uses a Narrator Meta-Actor mode (`describe`, `advance`, `complication`, `custom`), Phase 1 bypasses LLM pre-analysis, forbids dice rolls, and routes directly to `__narrator__`.

*Emitted SSE event:* `phase1_complete`.

---

## Phase 2: Scoped RAG & 4-Zone Context Assembly (`phase2_context.py`)

* Resolves the active branch chain from `parent_turn_id` (`get_branch_turn_chain`) and computes `valid_turn_ids`.
* Unlocks `is_hidden` Level 0 `LocationProp` items alongside `secret` lore/edges when `/search` or freeform discovery checks hit Clean or Critical Success, and runs pre-Phase-4 Clerk generation (`prop_spawn.py`) on eligible `/search` Critical Successes (`auto_spawn_props_on_search_crit`, non-pinned unless GM Mode, `0` uncollected props, once per room) with strict weapon/master-key/currency rejection and genre-adaptive offline fallbacks, injecting `<location_props>` into Zone 4.
* Filters campaign participants to characters physically stationed at `active_location.id`.
* Runs branch-isolated, room-scoped hybrid RRF + BM25/IDF + MMR retrieval (`VectorStore.search_memories_for_characters`) producing shared scene lore/episodes plus private per-character memory shards, followed by epistemically gated **Dynamic Turn Elevation** (`elevate_compacted_episode_turns`) to surface verbatim quotes from compacted episodes only for characters present on those turns.
* Merges shared scene items with per-character recalled items via `merge_zone4_recalled_items` sorted descending by relevance score with personal `character_shard` quota protection, then feeds Zone 4 budget packing so high-impact personal shards claim Rank 0 full-form space cleanly.
* Projects each character's CARE state forward to the current turn's `campaign_elapsed_minutes` and renders deterministic categorical/lexical summaries (never raw floats) into Zone 4.

---

## Phase 3: Per-Character Multi-Cognition Swarm (`phase3_cognition.py`)

* Orders present characters (`cognition_dispatch_order`), putting the active speaker and choice-targeted characters cleanly in order.
* Runs `run_character_cognition_agent` sequentially (default for single-GPU local servers) or concurrently via `asyncio.gather` (`agent_dispatch_mode="parallel"`, bounded by `asyncio.Semaphore(4)`).
* Reserves up to 2 personal `character_shard` slots and packs recalled memories **short-first** within `recall_budget_cognition_tokens` (`450` default) via `select_cognition_recalled_items` so top episode hits and personal shards stay co-resident.
* Bridges private Phase 3 awareness cleanly via a witnessed **Zone 2 1-line synopsis strip** (`~350` tok cap) and a compact **whisper-filtered Zone 3 recent turns tail** (up to `3` witnessed unsummarized turns, `~300` tok cap), paired with current in-world time, an always-on quiet 1-line **Arc Objective** compass (+ CARE temperament hint), two-tier **`<schedule_awareness>`** (`Tier 1` passive 1–2 line horizon whenever a `MovementPlan` exists; `Tier 2` bounded 3-layer snapshot when `touches_schedule=True` or invited to a party, with secret destinations redacted to `private/undisclosed business`), and—when a co-located unsuppressed unit has `depart_next_turn=True`—`<route_departure_directive>` (checking NPC-party leader suppression via `all_character_states` and redacting secret hops).
* Feeds established **Starting Physical State** (`physical_stance` + `physical_context`, omitted when `unspecified` + empty) for self, co-present NPCs, and Player (`<player_physical_state>`) alongside outward manner cues so plans respect physical blocking.
* Calls the Clerk model with explicit JSON Schema constraints (`build_directed_cognition_schema` / `build_undirected_cognition_schema`) to emit a structured `CognitionBlock`:
  * `recall` (capped bullets)
  * `feeling` + categorical CARE attributes (`tone`, `intensity`, `agency`, `threat`, `coping`)
  * `want`
  * `plan` (respecting the Physical Action & Object Interaction Hierarchy)
  * `travel_intent` (when player movement is detected, framing `'follow_player'` to cover leading, guiding, escorting, or moving together with the player rather than trailing passively behind bystanders' `'default'`)
  * optional `selected_choice` + `choice_compliance` verification (`coerce_choice_compliance`).
* Sanitizes prompt leakage and caches outputs before prose generation starts.
* **Remote comms targets (`role="remote_comms"`, `v0.124.0+`):** Ordered after local speakers and dispatched even in empty solo rooms. Their prompt is grounded only in their own location (or travel leg), their own `@Name:` lines, their own social roll, and their own memories—never the room's public text, props, bystanders, or other remote calls. Local bystanders instead receive only the quoted words the player spoke aloud on the call.

*Emitted SSE events:* `phase3_start`, `phase3_agent_start`, `phase3_agent_complete`, `phase3_complete`.

---

## Phase 4: Narrative Prose Generation & Streaming (`phase4_prose.py`)

* Builds the complete 4-Zone messages array (`assemble_four_zone_messages`) incorporating Zone 2 sealed-episode LOD tiers (`summary` vs. 1-line `synopsis` with `lod_importance_bonus`), Zone 4 mixed `full`/`short` recall packing (`recall_budget_prose_tokens`, `450` default), established Phase 3 cognitions, `<excused_departure>` (character stay turns) and `<route_departure>` (co-located armed Routes on both character and `/narrate` turns, guarded against empty-room fallback characters and redacted in Player Mode), scoped **`<character_schedule_context>`** (strictly limited to invited targets, addressed/active speakers when `touches_schedule=True`, or characters whose Cognition bridged to their schedule via `cognition_references_schedule`, excluding departing units unless `touches_schedule=True`, with shared NPC-party deduplication and Cognition-first privacy/deception precedence), ensemble cast sheets (sorted by character ID for prefix stability), and any resolved dice/choice directives.
* For native **Ollama** (`ollama`, `browser_ollama`) and **WebGPU** (`webgpu`) Actor endpoints, applies `resolve_actor_context_ceiling` to enforce Zone 2's `zone2_budget_share_pct` (`45%`) share cap and protect `min_working_memory_turns` (`4`) in Zone 3 before cascading/dropping Zone 2 LOD chunks, protecting Zone 1 from silent front-truncation.
* Streams tokens from the **Actor** model (`options.num_ctx` injected on native Ollama; clamped `4k`/`8k` context on WebGPU; relayed via `/api/local-relay/ws` for browser providers) while applying a leading-tag guard to strip accidental `<cognition>` or `<think>` tags before emitting prose deltas.
* Persists the initial `TurnNodeRecord` with provisional CARE preview states and yields `turn_saved`.

*Emitted SSE events:* `cognition_complete` (and `cognition_delta` in legacy single-pass mode), `prose_delta`, `actor_finished`, `turn_saved`.

---

## Phase 5: Post-Turn Clerk, State Agents & Arbitration (`phase5_clerk.py`, `character_agent.py`)

Runs inside an `asyncio.shield`-protected worker so client disconnects never corrupt SQLite mid-commit:

1. **World Clerk (`WorldPostTurnDelta`):** Estimates elapsed in-world minutes (`world_clock.py`), updates `scene_flags` via sliding FIFO, tracks `player_physical_stance` & `player_physical_context` (with automatic smart staleness resets on room travel or `>= 30`-minute skips unless `restrained`/`incapacitated`), classifies room transitions via a lightweight two-step flow—first recording `entered_location_name`, `transition_type`, and `accompanying_character_ids` (`WorldPostTurnDelta` with `improvised_location` omitted from the primary JSON schema, receiving Phase 1's spatial intent as a non-binding hint and stripping leaked `(id='...')` annotations before truncation), then conditionally running `spatial_improviser.py` (`clerk_improvise_location_system`) to hydrate `ImprovisedLocationSpec` on `improvise_new` or disambiguate distinctive-token/room-code mismatches (`LocationDisambiguationResult`) before `stage1_spatial.py` commits branch-safe `LocationNode`/`LocationEdge` mutations bound to `created_at_turn_id`—and validates `claimed_props` (`PropClaim`) against visible unclaimed room props for single-owner transfer into Player (`PersonaItemInstance`) or co-present NPC (`ItemInstance`) inventories while stripping overlapping `items_obtained`/`items_equipped` strings (backed by heuristic pickup fallback).
2. **Per-Character State Agents (`CharacterAgentDelta`), Armed Route Departures & Phase 5 Escort Reconciliation:** Updates moods, relational events (`OrdinalImpact` & `GrievanceShift`), `physical_stance` & `physical_context` (carrying forward unchanged poses and using per-character `char_idle_elapsed` so returning off-screen NPCs expire stale poses cleanly), **Arc Objective** transitions (`objective_action: keep | set | refine | complete | abandon` enforced via deterministic anti-churn guardrails in `resolve_post_turn_arc_objective`, allowing mid-arc `set` pivots only when empty or disrupted, gating un-disrupted `refine` on shared content tokens, and requiring disruption, `>= 3`-turn age, or failure for `abandon`), inventory gains/drops/equips, independent room movement (`stay_here`, `follow_player`, `move_to_neighbor`), and new ephemeral `MemoryShard`s (including the `commitment` category for concrete deals and deadlines). Co-present dormant `world_bundled` locals (unless woken/promoted or engaged in the prose) and unengaged bystanders take deterministic fast-paths without spawning full Clerk LLM agents (`should_fast_path_passive_bystander` / dormant skip), and both turn completion and manual player/character room overrides merge newly co-located `world_bundled` IDs into branch-scoped `WorldStateSnapshot.met_character_ids`. In parallel dispatch any `world_delta.major_event` wakes both fast-pathed characters and full-path scene NPCs carrying an active `arc_objective` with an `OBJECTIVE DISRUPTION SIGNAL`. During party/spatial reconciliation (`resolve_phase5_spatial_and_parties` & `route_departure.py`), normalized `WorldPostTurnDelta.accompanying_character_ids` unions with `CharacterAgentDelta.location_transition == 'follow_player'`—strictly gated by word-bounded `prose_engaged_char_ids` and `stay_behind`/`restrained`/`incapacitated` vetoes—so leading or guiding non-party NPCs (and leader-anchored NPC-only parties, including `/narrate` turns) relocate and re-anchor active `movement_plan` schedules without regressing unmentioned bystander trailing. After `follow_player` precedence (which disarms `depart_next_turn`), armed Mode 1 Routes on stay/Narrator/stay-behind turns execute `execute_route_departure_step` via `max(turn_elapsed, 0.01m)`, disarming suppressed units, splitting suppressed NPC-party followers cleanly, populating Stage 4B skip sets (`excused_departed_*`) so departed units never double-tick, and unpausing unarmed Mode 1 Routes immediately upon player exit while preserving remaining linger time.
3. **Two-Tier Inventory Arbitration:** Enforces `permanent` and `artifact` item locks (`enforce_permanent_item_locks`), resolves contested pickups or un-relinquished transfers via deterministic rules and LLM Clerk arbitration (`arbitrate_inventory_disputes_detailed`), and preserves provenance on `ItemInstance`.
4. **CARE State Commit & Witness Coupling:** Computes deterministic CARE state updates and propagates public witness effects across co-present characters. Remote comms targets (`v0.124.0+`) run a dedicated `run_remote_character_post_turn_agent` (`build_remote_character_agent_json_schema`, requiring `remote_comms_recap`) that updates CARE toward the player under a `remote_comm` visibility ceiling, memories, want/plan, arc objective, and appointments, while hard-locking location, inventory, physical stance, persona-secret disclosures, and witness coupling; on mixed turns the room prose is withheld from that prompt.
5. **Prose-Verified Gossip & Persona State:** Verifies if any character revealed unlocked player secrets aloud in speaker-attributed quoted dialogue—ignoring explicit player/unlisted-speaker attribution tags, transitive speech recipients (`"he told Alice"`), unattributed Narrator prose without a speaker, and non-age numeric quantities/units while still requiring explicit age context for numeric age secrets—and propagates provenanced knowledge to listeners (`verify_prose_gossip_exchanges`).
6. **Episodic Compression & Memory Compaction:**
   * When unsummarized turns exceed `working_memory_turns` (`max_summarized_depth` defaulting to `-1` so Turn 0 enters the opening chunk), `summarize_turn_chunk_structured` compresses the oldest `episodic_chunk_size` turns into a Zone 2 `EpisodicChunkRecord` with `title`, 1-line `synopsis_text`, `summary_text`, `keywords`, `witness_character_ids`, and deterministic `salience_score` (`1–10`) (with private whispers scrubbed across the full campaign participant roster first).
   * Batch-compacts aged `clerk_ephemeral` memories once `>= 3` aged shards accumulate (or age reaches `lifespan + 20`) into permanent `compacted` shards, re-consolidating the oldest entries if active `compacted` shards exceed `20`.
   * Sequentially indexes new event vectors and chunks into `VectorStore`.

*Error Recovery:* If a non-cancellation Phase 5 failure occurs after `turn_saved`, `restore_turn_canonical_states` reverts provisional CARE previews back to canonical non-provisional states (preserving `arc_objective` and marking `telemetry.phase5_pending=True`). Advancing or branching from a turn with `phase5_pending=True` returns HTTP `409`, `POST /api/campaigns/{campaign_id}/turns/{turn_id}/retry-phase5` is restricted to the active leaf turn (`409` on non-leaf turns) and merges retried Phase 5 Clerk metrics into the original Phase 1–4 telemetry snapshot (`merge_retry_into`), and the UI automatically surfaces a non-dismissible **Retry State Sync** banner from persisted `telemetry.phase5_pending` state across page reloads.

*Emitted SSE events:* `phase4_start` / `phase4_agent_start` / `phase4_agent_complete` / `phase4_agent_error` / `phase4_arbitration_start` (progress events handled without double-firing on legacy listeners) and a single `phase5_complete` event carrying `{"turn": ..., "state_delta": CampaignTurnDelta}`—omitting duplicate `phase4_complete` full bundles and quadratic $O(N)$ turn arrays while patching `CampaignStateBundle` incrementally in the client (the synchronous `POST /api/campaigns/{id}/turns` endpoint still returns a full `CampaignStateBundle`).

---

**Next:** [Architecture: Context, Memory & State](Architecture-Context-Memory-and-State)
