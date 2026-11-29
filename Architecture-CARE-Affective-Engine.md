# Architecture: CARE Affective Engine

The **CyberCantina Affective & Relational Engine (CARE)** (`app/engine/affective_engine.py`, `app/schemas/affective.py`) replaces ad-hoc LLM emotion guessing with a deterministic 4-layer psychological and relational state solver.

---

## Core Design Invariant: Zero Raw Floats in Prompts

LLMs are noisy at interpreting or updating arbitrary decimal coordinates like `valence: -0.37, trust: 0.42`. CARE strictly enforces **Symmetric Semantic Quantization**:
* **Inputs from LLMs** use compact categorical vocabularies (Phase 3 `<feeling>` attributes and Phase 5 5-point `OrdinalImpact` / `GrievanceShift` enums).
* **Internal math** maintains calibrated continuous state vectors in Python (`AffectiveCareState`).
* **Outputs back to LLMs** are projected deterministically into qualitative prose directives and discrete labels (`render_zone4_affective_block`, `describe_edge_stance`, `describe_trust_tier`).

---

## The 4 Psychological Layers

### Layer 1: Worldview & Temperament Config
Each character starts with an existential worldview and calibrated temperament constants:
* **Worldview (`WorldviewProfile`):** `benevolence` (predatory vs. fair world), `belonging` (outsider vs. rooted protector), and `agency` (fatalistic vs. self-determined), each in `[-1.0, +1.0]`. Transformative extracted memories shift active worldview slowly—scaled by `1 - relational_inertia`, damped near `±1.0` bounds via Weber-Fechner compression, tethered within `±0.65` of `initial_worldview`, and requiring corroboration (roll/restitution/high-cost act) for `bonding` shifts.
* **Temperament Presets (`TemperamentArchetype`):** `balanced`, `stoic`, `volatile`, `confidant`, `paranoiac`, `proud_rival`. Each preset configures:
  * `relational_inertia` (`0.40–0.96`)
  * `negativity_ratio` (`1.0–10.0` — asymmetric Gottman penalty weight on negative vs. positive acts)
  * `theta_pos_base` / `theta_neg_base` (Weber-Fechner saturation steps)
  * `composure_resilience` (`0.30–2.50`)

### Layer 2: Discretized Ornstein-Uhlenbeck + Composure-Gated Kalman Mood Filter
CARE tracks 4D affective coordinates `(Valence, Arousal, Dominance, Composure)` with explicit mood variance:
* **Continuous-Time Half-Life Decay:** Across elapsed in-world minutes $\Delta t$, mood axes relax toward resting baselines using calibrated half-lives:
  * **Valence:** `360` minutes (6 hours)
  * **Arousal:** `45` minutes
  * **Dominance:** `180` minutes (3 hours)
  * **Composure (safe rest):** `240` minutes (4 hours)
  * **Acute Appraisal Threat:** `30` minutes
* **Composure-Gated Kalman Gain & Equilibrium Steadying:** Phase 3 emits categorical attributes (`tone`, `intensity`, `agency`, `threat`, `coping`). High composure (`composure > 0.70`, controlled by `COMPOSURE_DAMPER_BETA`) resists wild turn-to-turn emotional swings, while severe shocks (`SHOCK_BYPASS_PSI`) drain composure (`COMPOSURE_STRAIN_ETA`) and allow involuntary somatic leakage (`composure < 0.35`). Routine strain settles smoothly toward a threat- and coping-scaled equilibrium floor rather than flatlining permanently at `0%`; coping-assisted active steadying (`LAMBDA_COMPOSURE_STEADY`, 45-minute half-life) lets characters catch their breath during lulls and short `/wait` pauses under non-critical threat, while safe rest recovers fully toward `100%` (4-hour half-life).
* **Emotion Classification:** Resolves a discrete `ValidEmotion` (`default`, `happy`, `sad`, `afraid`, `angry`, `disgusted`, `surprised`, `contempt`) that drives UI portrait swapping alongside readable `short_mood_label` and `outward_demeanor` strings.

### Layer 3: Situational Appraisal
Tracks immediate tactical scene perception (`SituationalAppraisal`):
* `threat` (`0.0–1.0`)
* `coping` (`-1.0` to `+1.0`)
* `goal_congruence` (`-1.0` to `+1.0`)
* `ambiguity` (`0.0–1.0`)

### Layer 4: Two-Timescale Relational Matrix & Witness Coupling
For every known actor (`"user"` or another `character_id`), CARE maintains a directed `RelationalEdge`:
* **Fast / Dynamic Signals:** `warmth`, `respect`, `trust`, `power`, `grievance` (`0.0–1.0`), `obligation` (`-1.0` to `+1.0`).
* **Slow Consolidation (`LAMBDA_BOND_CONSOLIDATION`, 14-day half-life):** `consolidated_warmth` and `consolidated_trust` anchor long-term bonds so trusted allies don't reset after one tense scene. Continuous exponential bond relaxation runs smoothly across all elapsed minutes ($\Delta t > 0$, no 24-hour step cliff) for exact semigroup time-invariance; pivotal `bonding`/`betrayal`/`vow` memories consolidate only for the referenced target (60% blend, preventing cross-NPC bleed), while steady relational turns apply a gentle 10% per-turn consolidation so earned friendships survive multi-day skips.
* **Gottman Negativity Override & Stranger Thaw:** Un-aggrieved strangers and neutral contacts (including `paranoiac` characters with `grievance < 0.15` and `-0.35 < rapport < 0.15`) thaw slowly under bounded sub-threshold positive actions (`0 < u <= theta_pos`, without inflating above-threshold positive shifts), while negative events carry amplified impact scaled by `negativity_ratio`. Once genuine grievance (`>= 0.15`) or deep hostility (`rapport <= -0.35`) sets in, Negative Sentiment Override hard-blocks mild positive gestures until costly proof (`strong_pos`) or reconciliation (`reconciled`).
* **Symmetric Severity Corroboration (`_corroborate_relational_event_severity`):** Softens uncorroborated `strong_neg` / `grave_wrong` classifications during calm banter, and symmetrically softens unearned `reconciled` (`-> eased`) or `strong_pos` (`-> mild_pos` when `grievance >= 0.25` or `trust <= -0.20`) unless corroborated by a `bonding`/`vow` memory, item restitution (`items_obtained` / `obligation_shift == "strong_pos"`), `Clean`/`Critical Success` roll, or explicit sacrifice/restitution notes.
* **Co-Present Witness Coupling (`apply_co_present_witness_coupling`):** Public relational actions observed in the same room propagate secondary trust/warmth adjustments to bystanders based on their alliances and visibility ceilings (`public_room` vs. `local_whisper` vs. `remote_comm`).

---

**Next:** [Developer Guide & Roadmap](Developer-Guide-and-Roadmap)
