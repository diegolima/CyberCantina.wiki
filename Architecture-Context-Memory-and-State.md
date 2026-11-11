# Architecture: Context, Memory & State

CyberCantina is engineered around three structural guarantees: **KV-cache prefix stability**, **branch-safe state time-travel**, and **strict epistemic isolation**.

---

## 1. The 4-Zone KV-Cache Context Economy

Local inference engines (`Ollama`, `llama.cpp`, `vLLM`) reuse prompt token computations (the KV cache) only across the **unchanged prefix** of a request. Injecting volatile state near the top of a prompt invalidates the entire cache every turn.

`assemble_four_zone_messages` (`phase2_context.py`) partitions every Actor call into four strict zones:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ Zone 1: Static System Prefix                                            │
│   World genre/rules + Character identity, drives, fears, voice anchors  │
│   + Public protagonist summary (sorted by char ID for ensembles)        │
│   -> Strictly static across turns (maximal KV-cache reuse)             │
├─────────────────────────────────────────────────────────────────────────┤
│ Zone 2: Semi-Static Episodic Summaries                                  │
│   Compressed EpisodicChunkRecords from older turns                      │
│   -> Appends monotonically only when working memory rolls over          │
├─────────────────────────────────────────────────────────────────────────┤
│ Zone 3: Working Memory Window                                           │
│   Last N verbatim turns (default 12), spatially & whisper-filtered      │
│   (<cognition> blocks stripped to conserve context)                     │
├─────────────────────────────────────────────────────────────────────────┤
│ Zone 4: Ephemeral Tail Frame                                            │
│   World Clock, active room & 1-hop exits, scene flags, RAG recalls,     │
│   CARE lexical affect & relational stances, d20 outcome, Phase 3        │
│   cognition directives, and the current User Message                    │
│   -> Volatile per-turn payload kept strictly at the tail                │
└─────────────────────────────────────────────────────────────────────────┘
```

Because **Zone 1** and **Zone 2** remain byte-identical across consecutive turns until an episodic summary appends, local engines avoid recomputing early prompt layers.

### Overflow Protection (`resolve_actor_context_ceiling`)
For native **Ollama** endpoints (where `num_ctx` is enforced locally), `assemble_four_zone_messages` prevents Ollama from silently front-truncating **Zone 1** when a prompt + `max_tokens` exceeds the configured `context_size` (plus a framing safety margin). It trims the **oldest Zone 3 turns** first—keeping Zone 1 and Zone 2 prefixes intact—and falls back to dropping oldest Zone 2 chunks (which remain searchable via Zone 4 RAG) only if Zone 1 + Zone 2 + Zone 4 still exceed the budget. Server-managed endpoints (OpenRouter, AI Horde, `openai_compat`) bypass this local ceiling. See [Context Sizing & Performance](Context-Sizing-and-Performance).

---

## 2. 3-Tier Memory & Hybrid Vector Search (`vector_store.py`)

CyberCantina combines three complementary memory layers:

1. **Tier 1 — Working Memory (Zone 3):** Verbatim recent turns (default `12`, configurable `4–64`), filtered per character to turns where that character was physically in the room (`was_character_present_on_turn`) and stripped of private whispers addressed to other characters.
2. **Tier 2 — Episodic Chunks (Zone 2):** When unsummarized turns exceed `working_memory_turns`, the oldest `episodic_chunk_size` turns (`default 6`) are summarized by the Clerk into an `EpisodicChunkRecord` anchored to the leaf turn ID and embedded for vector lookup.
3. **Tier 3 — Long-Term Hybrid Vector Store (`vector_entries`):**
   * Stores embeddings as `float32` blobs alongside `embedding_fingerprint` in SQLite.
   * Supports `local_hash` (deterministic word unigram/bigram + 4-gram Blake2b feature hashing), `openai_compat` (Ollama `/api/embed` or `/v1/embeddings`), and optional `fastembed` ONNX embeddings.
   * Hybrid ranking combines NumPy cosine similarity (`np.dot(query_vec, vec)`), entity-mention boosts (`+0.35` per matched entity tag), and lexical query overlap boosts (`up to +0.25`).
   * **Ephemeral Memory Compaction:** Clerk-extracted character memories (`clerk_ephemeral`) older than `ephemeral_memory_lifespan_turns` (default `40`) are summarized into a permanent `compacted` memory shard while marking old shards superseded on that branch (`superseded_at_turn_id`).

---

## 3. Branch-Safe Turn Tree & Multiverses

Campaign history is stored as an **acyclic tree of `TurnNodeRecord`s** (`turn_nodes.parent_turn_id`), not a linear list.

Every branch-mutable artifact carries turn lineage:
* **`world_state_snapshots` & `character_states` & `persona_turn_states`:** Keyed directly to `turn_id`.
* **`location_nodes` & `location_edges`:** Improvised rooms and newly opened links carry `created_at_turn_id` and `superseded_at_turn_id`.
* **`vector_entries` & `episodic_chunks` & `MemoryShard`s:** Branch-created memories carry `anchor_turn_id` and optional `superseded_at_turn_id`.

When you swipe, edit an earlier message, or check out any turn node (`POST /api/campaigns/{id}/checkout`), `get_branch_turn_chain(turn_id)` walks back to Turn 0 to construct `valid_turn_ids`. Every query filters snapshots, map nodes, episodic chunks, and RAG vectors against `valid_turn_ids`, guaranteeing **zero cross-branch contamination**.

---

## 4. Epistemic Isolation

* **Room Presence Filtering:** Only characters sharing `active_location.id` participate in Phase 3 cognition, witness public actions, or receive Zone 3 records of those turns.
* **Lore Scoping:** World lore (`location_id IS NULL`) is searchable globally; active room lore is injected deterministically in `<active_location>` (and `secret` location lore is excluded from Phase 1 entity hints); remote room lore is surfaced only when brought up in conversation. Campaign-scoped Copy-on-Write lore edits (`campaign_location_lore_overrides`) override base world location lore cleanly per campaign.
* **Whisper & Persona Isolation:** Private `@Character:` sensory lines are invisible to co-present peers during cognition, working memory, and episodic compression; player Persona secrets track explicit per-NPC unlock provenance (`PersonaKnowledgeProvenance`).

---

## 5. SQLite Storage Architecture (`schema.sql`)

CyberCantina uses SQLite in **WAL mode** (`PRAGMA foreign_keys = ON; PRAGMA journal_mode = WAL; PRAGMA busy_timeout = 5000;`) across tables organized around:
* **Identity & Config:** `users`, `user_passkeys`, `user_sessions`, `webauthn_challenges`, `providers`, `user_model_settings`, `prompt_presets`, `user_notes`, `app_meta`.
* **Catalog Entities:** `worlds`, `location_nodes`, `location_edges`, `lore_nodes`, `characters`, `character_versions`, `personas`.
* **Campaign State & Tree:** `campaigns`, `campaign_characters`, `campaign_character_memories`, `campaign_location_lore_overrides`, `turn_nodes`, `world_state_snapshots`, `character_states`, `persona_turn_states`, `episodic_chunks`, `vector_entries`.

---

**Next:** [Architecture: CARE Affective Engine](Architecture-CARE-Affective-Engine)
