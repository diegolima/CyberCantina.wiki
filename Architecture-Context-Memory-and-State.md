# Architecture: Context, Memory & State

CyberCantina is engineered around three structural guarantees: **KV-cache prefix stability**, **branch-safe state time-travel**, and **strict epistemic isolation**.

---

## 1. The 4-Zone KV-Cache Context Economy

Local inference engines (`Ollama`, `llama.cpp`, `vLLM`) reuse prompt token computations (the KV cache) only across the **unchanged prefix** of a request. Injecting volatile state near the top of a prompt invalidates the entire cache every turn.

`assemble_four_zone_messages` (`phase2_context.py`) partitions every Actor call into four strict zones:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ Zone 1: Static System Prefix                                            │
│   World genre/rules + Character identity, Habitual Bearing, drives,     │
│   fears, voice anchors + Public protagonist summary (sorted by char ID) │
│   -> Strictly static across turns (maximal KV-cache reuse)             │
├─────────────────────────────────────────────────────────────────────────┤
│ Zone 2: Semi-Static Episodic Summaries (Sealed-Episode LOD Cascade)     │
│   Shared campaign EpisodicChunkRecords: newest/salient chunks in full   │
│   summary tier, older chunks compacted to 1-line synopses               │
│   -> Shared across characters & stable across turns for KV-cache reuse  │
├─────────────────────────────────────────────────────────────────────────┤
│ Zone 3: Working Memory Window                                           │
│   Last N verbatim turns (default 12; min_working_memory_turns = 4       │
│   protected), spatially & whisper-filtered (<cognition> stripped)       │
├─────────────────────────────────────────────────────────────────────────┤
│ Zone 4: Ephemeral Tail Frame                                            │
│   World Clock, active room & 1-hop exits, hierarchical container        │
│   breadcrumbs (<spatial_hierarchy>), L1 ambiance & LCA transition cues, │
│   scene flags, visible room props (<location_props>), budget-packed      │
│   elevated episode turns, CARE lexical affect & relational stances,     │
│   Starting Physical State (speaker, co-present NPCs, & Player           │
│   <player_physical_state> when non-unspecified), d20 outcome, Phase 3   │
│   cognition directives, scoped <character_schedule_context> (redacted), │
│   optional ephemeral <prose_guidance> (@narrator),                      │
│   and the current User Message                                          │
│   -> Volatile per-turn payload kept strictly at the tail                │
└─────────────────────────────────────────────────────────────────────────┘
```

Because **Zone 1** and **Zone 2** remain byte-identical across consecutive turns until an episodic summary appends (and Zone 2 remains a shared campaign storyline recap across characters), local engines avoid recomputing early prompt layers. On cloud Claude models configured with opt-in `prompt_cache_ttl` (`5m` or `1h` on `openrouter` or `openai_compat`, defaulting to `off`), Phase 4 prose streaming (`stream_phase4_prose` + `compute_four_zone_cache_breakpoints`) places up to three explicit `cache_control` breakpoints at **Zone 1** (`messages[0]`), **Zone 2** (`messages[1]` when `system`), and the last non-empty **Zone 3** turn (`<= len(messages) - 2`), leaving volatile **Zone 4** (`messages[-1]`) and one-shot Clerk calls uncached.

### Dual Narrative Voice Routing (`narrative_voice`)
Each campaign locks `world_settings.narrative_voice` (`"first_person"` or `"storyteller"`) at launch (with legacy campaigns inferring `"storyteller"` when `len(participants) > 1` or Turn 0 `actor_id == "__narrator__"`):
* **`storyteller`:** Routes both 1-NPC and multi-NPC rooms through `build_zone1_storyteller_system_prompt` (`actor_zone1_storyteller_system`), sorting `present_characters` canonically by `id` for KV-cache stability.
* **`first_person`:** Anchors Zone 1 and Zone 3 POV on the focus character (`campaign.character_id`) whenever present—even in multi-NPC rooms where `turn.actor_id` records another active speaker—framing co-present NPCs as observable external behavior only; if the focus character is absent from the active room, that turn temporarily falls back to `storyteller` so `"I"` stays reserved for the original character.

### Overflow Protection & Budget Allocation (`resolve_actor_context_ceiling`)
For native **Ollama** endpoints (where `num_ctx` is enforced locally), **WebGPU** models, and **OpenAI-compatible / cloud providers** whose model metadata reports `context_length` (resolved in order from the OpenRouter catalog, live probe cache, or persisted `ProviderRecord.cached_models`), `assemble_four_zone_messages` prevents prompt + `max_tokens` from overflowing or silently truncating **Zone 1**:
1. **Zone 2 Share Cap & LOD Cascade:** Zone 2 is capped at `zone2_budget_share_pct` (default **`45%`**) of the remaining history budget so historical summaries never starve recent conversation. When needed, `render_zone2_lod_episodic_summary` cascades oldest `"summary"` chunks down to 1-line `"synopsis"` entries, and only drops oldest synopses if still over cap.
2. **Zone 3 Floor Protection:** Trims **oldest Zone 3 turns** only down to `min_working_memory_turns` (default **`4`** turns) before cascading/dropping remaining Zone 2 chunks. Zone 3 trims below that floor only as a last resort when Zone 2 is already empty.
3. OpenAI-compatible endpoints without a reported `context_length` fall back to a **`65,536`-token safety ceiling** (`DEFAULT_OPENAI_COMPAT_SAFETY_CEILING`, never clamping to Ollama's legacy `12288` default) so Zone 2 share-capping and Zone 3 overflow protection remain active on long campaigns alongside Zone 2 LOD tiering and Zone 4 recall budget packing. See [Context Sizing & Performance](Context-Sizing-and-Performance).

---

## 2. 3-Tier Memory, LOD Cascade & Hybrid RRF/MMR Search (`vector_store.py`)

CyberCantina combines three complementary memory layers:

1. **Tier 1 — Working Memory (Zone 3):** Verbatim recent turns (default `12`, configurable `4–64`, with `min_working_memory_turns` = `4` protected during overflow), filtered per character to turns where that character was physically in the room (`was_character_present_on_turn`) and stripped of private whispers addressed to other characters.
2. **Tier 2 — Sealed-Episode LOD Cascade (Zone 2):**
   * When unsummarized turns exceed `working_memory_turns`, the Clerk compresses the oldest `episodic_chunk_size` turns (`default 6`) via `summarize_turn_chunk_structured` into an `EpisodicChunkRecord` carrying `title`, 1-line `synopsis_text`, full `summary_text`, `keywords`, `witness_character_ids`, and a deterministic `salience_score` (`1–10`, boosted by critical d20 rolls, shattered composure / transformative character memories, room transitions, and secret disclosures).
   * `render_zone2_lod_episodic_summary` renders the newest `lod_summary_chunks` (default `6`) in full `[Episode Turns X–Y]: ...` form while compressing older episodes into `[Episode Turns X–Y (Synopsis)]: ...` 1-liners (covering from Turn 0 onward). Pivotal high-salience episodes (`salience_score >= 8`) receive `lod_importance_bonus` (default `+2` effective-age positions) and tight Zone 2 budgets evict lowest-salience old chunks first while protecting `salience_score >= 8` and the newest 2 chunks until last.
3. **Tier 3 — Long-Term Hybrid RRF/MMR Vector Store (`vector_entries`):**
   * Stores embeddings as `float32` blobs alongside `embedding_fingerprint` and optional `emotional_weight` salience in SQLite (`vector_entries`, indexed on `(campaign_id, source_type)` via `idx_vector_entries_campaign_source` and `(source_type, character_id)` via `idx_vector_entries_source_char` for `MULTI-INDEX OR` execution across all branches of `search_memories_for_characters` alongside world/location/container scope indexes; always stamped with the actual space produced, even on runtime fallback).
   * Defaults to **`fastembed`** (`BAAI/bge-small-en-v1.5`, 384-dim asymmetric `query_embed`/`passage_embed` ONNX embeddings pre-baked in Docker, with automatic zero-downtime startup migration from `local_hash`), alongside `openai_compat` (batched Ollama `/api/embed` or `/v1/embeddings`) and `local_hash` (deterministic word unigram/bigram + 4-gram Blake2b feature hashing).
   * **Batched Multi-Query Max-Cosine + Hybrid RRF/BM25/MMR Ranking:** Phase 2 embeds deduplicated Phase 1 `memory_search_queries` + `user_message` in one batch (`is_query=True`) rather than averaging orthogonal topics into a single vector, scores each candidate by `max_q dot(q_vec, doc_vec)` (with up to `+0.06` `emotional_weight` tie-break salience for `character_shard` rows), seeds MMR from top-2 hits per sub-query, and fuses two complementary rankers via **Reciprocal Rank Fusion (`fuse_rrf`, $k=60$)** with consensus-driven `compute_dynamic_max`:
     * **Lexical BM25/IDF Ranker:** Scores keyword/title/content matches using corpus IDF (`compute_corpus_idf`) and recency-graded context activations (`extract_context_activations`: `1.5` mentioned entities, `1.0` explicit search queries, `0.65` last 2 turns, `0.25` older working window turns). Pair this with Phase 1's **query-first 4-tier entity ranking** (query-matched → recent 2–3 turns → active room/items/visible props/Major Events → world/shard/episodic pool, up to `60` non-secret entities) so cold long-term entities stay visible to query generation.
     * **Semantic Embedding + MMR Ranker:** Computes NumPy max-cosine similarity, applies a mode-aware cosine floor (`0.70` for dense neural models, `0.35` for `local_hash`) on zero-overlap remote location/container lore, and runs greedy **Maximal Marginal Relevance (`mmr_select`, $\lambda = 0.7$)** so redundant near-duplicate hits do not crowd out distinct lore or past events.
   * **Verbatim Turn Indexing & Isolation (`turn_verbatim`):** Every committed non-`__arrival__` turn is embedded as a branch-scoped `turn_verbatim` vector entry (`turn_{turn_id}` with private whisper sensory cues stripped for public/mixed turns, or strictly per-recipient `turn_priv_{turn_id}` / `turn_priv_{turn_id}::{character_id}` rows for 100% private whisper-only turns). Active Zone 3 working-window turns (`exclude_turn_ids` / `exclude_turn_ids_by_char`) are filtered out from `turn_verbatim` search results, overlapping `turn_verbatim` / `event_{turn_id}` / `episodic_chunk` hits deduplicate cleanly by `turn_id` and chunk depth span, and non-episodic candidates reserve at least 1 slot (`max(2, eff_limit - 1)`) whenever eligible lore or shard matches exist. On `.zcc` export, transient `turn_verbatim` vectors are omitted and cleanly rebuilt in batches upon `.zcc` import.
   * **Dynamic Turn Elevation (`elevate_compacted_episode_turns`):** When a recalled `turn_verbatim`, `event_{turn_id}`, or compacted `episodic_chunk` is retrieved, Phase 2 re-hydrates the matching verbatim exchange directly from `branch_turns`—strictly gated by `was_character_present_on_turn` and full-roster `@Character:` whisper filtering—replacing verbose chunk summaries rather than appending (`160` user / `340` prose chars by default, expanding to `300` / `800` chars on `>= 32k` contexts with scaled Zone 4 recall budgets, and clamped `<= 300` chars for Phase 3 Cognition) without mutating Zone 2's cache prefix.
   * **Two-Form Token Budget Packing, Short-First Cognition & Shard Quota:** `pack_recalled_items_to_budget` auto-scales Zone 4 prose recall budgets across context sizes (`450` on `<32k`/unknown, `900` at `32k–63k`, `1200` at `>=64k` unless explicitly overridden by a user), uses `merge_zone4_recalled_items` so higher-scoring personal `character_shard` memories reach Rank 0 ahead of lower-scoring shared lore while protecting shard quota, enforces a `<= 55%` Rank-0 share cap (with a `120`-token floor) when multiple items compete, and uses **short-first** packing (`prefer_short_first=True`) for Phase 3 Cognition (`recall_budget_cognition_tokens`, default `450`) alongside up to **2 reserved personal `character_shard` slots**, an epistemically filtered Zone 2 synopsis strip (`~350` tok), and a whisper-safe Zone 3 tail (`~300` tok).
   * **Incremental Branch-Safe Shards & Batched Ephemeral Compaction:** Campaign character shards index under stable `shard_{campaign}_{char}_{shard.id}` keys and diff unchanged content/fingerprints so only new, edited, or stale shards are re-embedded ($O(\Delta)$). Clerk-extracted ephemeral memories (`clerk_ephemeral`, including `commitment` shards) older than `ephemeral_memory_lifespan_turns` (default `40`) batch-compact once `>= 3` aged shards accumulate (or age reaches `lifespan + 20`) into permanent `compacted` shards (capped at `20` active compacted shards via automatic re-consolidation), appending branch-safe turn IDs to `superseded_at_turn_ids` / `superseded_at_turn_ids_json` so sibling branches cannot undo each other's supersessions.

---

## 3. Branch-Safe Turn Tree & Multiverses

Campaign history is stored as an **acyclic tree of `TurnNodeRecord`s** (`turn_nodes.parent_turn_id`), not a linear list.

Every branch-mutable artifact carries turn lineage:
* **`world_state_snapshots`, `character_states`, & `persona_turn_states`:** Keyed directly to `turn_id`. `world_state_snapshots` also persist branch-scoped tracked-prop and `/search` metadata (`revealed_prop_ids`, `claimed_prop_ids`, `spawned_props`, `location_search_last_turn_depth`, `auto_spawned_prop_location_ids`). `persona_turn_states` applies bidirectional live-merge (`post_clerk.py`: removing non-permanent `removed_player_item_ids` before deduplicating/appending `claimed_player_items`, idempotent on `/retry-phase5` while preserving manual edits). `character_states` persist branch-isolated multi-scene **Arc Objectives** (`arc_objective_json`, seeded at Turn 0 from optional `BaselinePsyche.default_objective` and preserved across narrator/arrival rewinds), **`join_meta_json`** (`CharacterJoinMetadata` recording `joined_at_turn_id`, `joined_at_depth`, `entry_mode` as `"arrived"` | `"already_here"` | `"offscreen"`, and optional `continuous_stay_start_turn_id` / `depth` while excluding synthetic `__arrival__` turns), **`movement_plan_json`** (three-layer `MovementPlan` with one-shot `depart_next_turn` invariants—coerced to `False` whenever `not route_stops`, `in_transit`, `status != "paused_on_scene"`, `dwell_remaining_minutes > 1e-9`, paused in a party, relocated, stepped, suppressed, or following the player), and per-turn `physical_stance` (`unspecified` + 9 active postures) and `physical_context` (`<= 120` chars) with smart staleness resets on relocation or `>= 30`-minute time skips (`location_changed` / `time_skip`, preserving `restrained` / `incapacitated`). Active branch cast is derived from the active turn's `character_states` (preventing cross-branch cast leakage on timeline checkout). Note that Player physical state works uniformly even when `campaign.persona_id` is unset.
* **`location_nodes` & `location_edges`:** Improvised rooms and newly opened links carry `created_at_turn_id` and `superseded_at_turn_id`.
* **`vector_entries` & `episodic_chunks` & `MemoryShard`s:** Branch-created memories carry `anchor_turn_id` and branch-safe `superseded_at_turn_ids` / `superseded_at_turn_ids_json` (plus backward-compatible `superseded_at_turn_id`).

When you swipe, edit an earlier message, or check out any turn node (`POST /api/campaigns/{id}/checkout`), `get_branch_turn_chain(turn_id)` walks back to Turn 0 to construct `valid_turn_ids`. Every query filters snapshots, map nodes, episodic chunks, and RAG vectors against `valid_turn_ids`, guaranteeing **zero cross-branch contamination**.

---

## 4. Epistemic Isolation

* **Room Presence & Mid-Campaign Join Scoping:** Only characters sharing `active_location.id` participate in Phase 3 cognition, witness public actions, or receive Zone 3 records of those turns. Characters introduced mid-campaign additionally enforce read-time witness scoping (`did_character_witness_turn` / `did_character_witness_chunk` + straddling-chunk exclusion when `entry_mode == "arrived"` and `chunk_start_depth <= joined_at_depth`) anchored to either their join depth (`"arrived"` / `"offscreen"`) or continuous-stay floor (`"already_here"`), filter Zone 2 episodic/shared memory and Phase 3 Cognition (`restrict_shared_to_lore=True` when any newcomer lacks shared prior turns), and emit Zone 4 `<epistemic_boundaries>` in mixed-tenure rooms.
* **Lore Scoping & Props Isolation:** World lore (`location_id IS NULL`) is searchable globally; active room lore is injected deterministically in `<active_location>` (and `secret` location lore is excluded from Phase 1 entity hints); remote room lore is surfaced only when brought up in conversation. Campaign-scoped Copy-on-Write lore edits (`campaign_location_lore_overrides`) override base world location lore cleanly per campaign. Tracked Level 0 `location_props` stay excluded from World Codex and RAG `vector_entries`, and unrevealed `is_hidden` props stay redacted from non-GM state bundles, prompts, and GM Talk until discovered in play.
* **Whisper & Persona Isolation:** Private `@Character:` sensory lines are invisible to co-present peers during cognition, working memory, and episodic compression; player Persona secrets track explicit per-NPC unlock provenance (`PersonaKnowledgeProvenance`).
* **Remote Comms Isolation (`v0.124.0+`):** Off-site `@Character:` targets (capped at 3 per turn, recorded in `PreTurnAnalysis.remote_comms_character_ids`) get a Zone 4-only `<remote_comms_participants>` card (location or `En route from X to Y`, comms medium, voice, projected CARE, established cognition) so Zones 1–3 stay byte-identical for KV-cache reuse, plus an isolated per-target vector recall whose queries come only from that target's own `@Name:` lines. `did_character_witness_turn` counts remote participation, but every shared-scene surface stays physical-only (`did_character_witness_turn_physically`, `compute_episodic_chunk_witnesses`, shared `turn_{id}` vector rows), and future Zone 3 / cognition tails / turn elevation render a remote target's view through `format_turn_exchange_for_character`: a lone remote target on a solo turn keeps the raw comms prose, while any turn with a physical cast or several remote targets becomes `@Name:` lines + `[Remote Comms Recap] …` (from `post_turn.remote_comms_recaps`, falling back to that target's Phase 3 plan). `turn_verbatim` mirrors this with `turn_priv_{turn_id}::{cid}` (solo) or `turn_remote_{turn_id}::{cid}` (recap) rows, and physically present bystanders keep only the quoted speech they overheard (`[Player on comms to Name]: "…"`). Remote d20 rolls never feed room discovery gating (`PreTurnAnalysis.room_mechanics_rolls()`).
* **Ephemeral Prose Guidance Isolation (`@narrator:`):** Line-starting `@narrator:` guidance is stripped before Phase 1, DB persistence (`turn_nodes.user_message`), Phase 2 RAG, Phase 3 cognition, Phase 5 clerk/CARE/episodic summaries, and `turn_verbatim` vector indexing (saved only in non-context `PreTurnAnalysis.prose_guidance` metadata for Edit/Swipe UI rehydration) and injected solely into Zone 4's `<prose_guidance>` tail block for Phase 4 without invalidating Zones 1–3 prompt caches.

---

## 5. SQLite Storage Architecture (`schema.sql`)

CyberCantina uses SQLite in **WAL mode** (`PRAGMA foreign_keys = ON; PRAGMA journal_mode = WAL; PRAGMA busy_timeout = 5000;`) across tables organized around:
* **Identity & Config:** `users`, `user_passkeys`, `user_sessions`, `webauthn_challenges`, `providers`, `user_model_settings`, `prompt_presets`, `user_notes`, `app_meta`.
* **Catalog Entities:** `worlds`, `location_containers`, `location_nodes`, `location_props`, `location_edges`, `lore_nodes`, `characters`, `character_versions`, `personas`.
* **Campaign State & Tree:** `campaigns`, `campaign_characters`, `campaign_character_memories`, `campaign_location_lore_overrides`, `campaign_container_lore_overrides`, `turn_nodes`, `world_state_snapshots`, `character_states`, `persona_turn_states`, `episodic_chunks`, `vector_entries`.

---

**Next:** [Architecture: CARE Affective Engine](Architecture-CARE-Affective-Engine)
