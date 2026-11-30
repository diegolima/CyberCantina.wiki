# Welcome to the CyberCantina Wiki

**CyberCantina** is a local-first, agentic AI roleplay engine built around persistent world state, character psychology, spatial topology, tabletop mechanics, and branch-safe timelines.

> **Alpha Note:** CyberCantina is currently in active public alpha development. APIs, database schemas, and UI panels continue to evolve rapidly.

---

## Choose Your Starting Point

| What you want to do | Recommended Page |
| :--- | :--- |
| **Deploy with Docker or run from source** | [Installation & Setup](Installation-and-Setup) |
| **Connect Ollama, OpenAI-Compatible APIs, Browser Ollama, WebGPU, OpenRouter, NanoGPT, or AI Horde** | [Providers, Models & Embeddings](Providers-Models-and-Embeddings) |
| **Use Claude, OpenAI, or Gemini via OpenRouter (Cloud Setup)** | [Connecting Cloud Models via OpenRouter](Connecting-Cloud-Models-via-OpenRouter) |
| **Tune Ollama context windows (`12k`/`8k`), VRAM, and memory limits** | [Context Sizing & Performance](Context-Sizing-and-Performance) |
| **Configure passkeys, user accounts, and BYOP permissions** | [Authentication, Multi-User & Security](Authentication-Multi-User-and-Security) |
| **Launch the built-in campaign and learn the UI** | [First Campaign & Interface Tour](First-Campaign-and-Interface-Tour) |
| **Build characters, worlds, and player personas** | [Authoring Worlds, Characters & Personas](Authoring-Worlds-Characters-and-Personas) |
| **Import SillyTavern cards or share `.zcc` archives (worlds, characters, campaigns, UI themes)** | [Importing & Exporting](Importing-and-Exporting) |
| **Use `@mentions`, whispers, Narrator commands, Director Choices, and d20 rolls** | [Playing, Directing & Mechanics](Playing-Directing-and-Mechanics) |
| **Navigate the map, inspect character moods, and branch timelines** | [Live Inspector, Map & Timeline](Live-Inspector-Map-and-Timeline) |
| **Customize system prompts and preset suites** | [Prompt Customization & Presets](Prompt-Customization-and-Presets) |

---

## Technical Architecture & Contributing

For systems engineers, prompt writers, and contributors looking under the hood:

* **[Architecture: 5-Phase Turn Pipeline](Architecture-Turn-Pipeline)** — Pre-turn mechanics, scoped context resolution, multi-character cognition swarm, SSE streaming, and async post-turn clerks & inventory arbitration.
* **[Architecture: Context, Memory & State](Architecture-Context-Memory-and-State)** — 4-Zone KV-cache prompt layout, 3-tier memory & hybrid vector retrieval, epistemic isolation, and the branch-safe Turn Tree.
* **[Architecture: CARE Affective Engine](Architecture-CARE-Affective-Engine)** — How the CyberCantina Affective & Relational Engine (**CARE**) models character mood, composure, situational appraisal, and dyadic trust/grievance without leaking raw floats into prompts.
* **[Developer Guide & Roadmap](Developer-Guide-and-Roadmap)** — Repository layout, running backend/frontend tests, engineering invariants, and planned milestones.
