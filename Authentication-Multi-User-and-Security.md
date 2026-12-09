# Authentication, Multi-User & Security

CyberCantina supports both frictionless single-user local play and isolated multi-user hosting, backed by Argon2id password hashing, WebAuthn passkeys, encrypted provider tokens, and SSRF outbound network controls.

---

## 1. Initial Admin Setup & Operating Modes

When you open CyberCantina against an empty database, you are greeted by **Welcome to CyberCantina — Initial Admin Setup**.

1. Enter an **Admin Username** (default `admin`) and **Display Name**.
2. Choose one of two password behaviors:
   * **Single-User Local Mode (Blank Password):** Leave the password blank and confirm the prompt. Multi-user registration stays disabled, no login gate blocks your local sessions, and all entities belong to your local admin profile. **Providers** and **Models** are consolidated exclusively under **Admin Settings** (hidden from **Profile → Preferences**, with any pre-existing server-stored personal providers or personal model/routing overrides automatically promoted into **Admin Settings** on startup while keeping browser-stored keys untouched), **Prompts & Presets** and **Behavior** remain unlocked in **Profile → Preferences**, and **User policies** is disabled in **Admin Settings → Models**. You can set an admin password later in **Profile → Account** to switch to Multi-User Mode at any time.
   * **Multi-User Mode (Password Set):** Requires login for sessions, enables user account management (and account registration), and enforces strict per-user data tenancy across characters, worlds, personas, campaigns, notes, and personal providers.

---

## 2. Passwords, Sessions & WebAuthn Passkeys

* **Account & Password Bounds:** New passwords created during registration, setup, password change, or admin user creation must be **8–128 characters** (blank admin password remains supported exclusively for single-user local mode). Usernames must be **2–32 characters** (`A–Z`, `a–z`, `0–9`, `.`, `_`, `-`, starting with a letter or digit) and display names **1–64 characters** without control characters.
* **Password Hashing:** Passwords are hashed using **Argon2id** (`argon2-cffi`).
* **Sessions:** Successful logins set an `HttpOnly`, `SameSite=Lax` session cookie (`cantina_session`) backed by SHA-256 hashed tokens in SQLite (`user_sessions`) with a **24-hour sliding inactivity timeout**. By default (`CYBERCANTINA_COOKIE_SECURE=auto`), the `Secure` cookie attribute is attached automatically when traffic arrives over HTTPS directly or behind a trusted reverse proxy (`X-Forwarded-Proto: https` or Cloudflare `CF-Visitor`).
* **Passkeys (WebAuthn):**
  * Open **Profile → Account** to register one or more hardware/platform passkeys (Touch ID, Windows Hello, YubiKey, browser password managers) with friendly names, or to renew/delete existing passkeys.
  * Once registered, you can sign in passwordlessly from the login screen using **Sign in with Passkey** (username-targeted passkey sign-in returns uniform generic errors so account existence cannot be enumerated).
  * Note that WebAuthn requires matching `rp_id` / `origin` hostnames (e.g., `localhost` or an HTTPS domain).

---

## 3. Admin User Management & Policies

Administrators have access to **Admin Settings** (via the top-right user menu):

### Users Tab
* Create new users (`user` or `admin` role).
* Search users, rename usernames, reset user passwords (generates a random temporary password), or delete users and all their owned worlds/characters/campaigns. (CyberCantina blocks deleting the sole remaining administrator account.)

### User Model & Provider Policies (**Admin Settings → Models → User policies**)
*Available only in Multi-User Mode (disabled/greyed out in Single-User Local Mode).*
* **Allow per-user model overrides (`allow_user_model_overrides`)**: Lets users pick their own Actor/Clerk models, sampling values, `agent_dispatch_mode`, memory limits, and disclosure preferences in **Profile → Preferences**.
* **Allow users to add their own providers (`allow_user_providers` / BYOP)**: Enables users to register private OpenRouter, AI Horde, external HTTPS endpoints, **Ollama (Browser Relay)**, or **WebGPU** providers in **Profile → Preferences → Providers**. Enabling BYOP automatically locks `allow_user_model_overrides` on, since personal providers require per-user model selection.
* **Provider Credential Store (`provider_credential_store`)**: Controls where personal (`scope = 'user'`) credentials (`ollama` bearer tokens, `openrouter` API keys, `aihorde` API keys) may be stored:
  * **`Server Only`**: Forbids browser-stored credentials (checkbox disabled and off). Any previously configured browser-stored providers are paused (`Browser Storage Disabled`) without deleting keys from users' browsers, so reverting the policy restores them cleanly.
  * **`Prefer Server`** *(default)*: New personal providers default to server storage, while users may opt into **Store in Browser only** per provider.
  * **`Prefer Browser`**: New personal providers default to **Store in Browser only**, while users may still uncheck it to store credentials on the server.
  * **`Browser Only`**: Forbids server-side credential storage for all personal providers and runs client-direct execution only. Switching to **Browser Only** checks for any existing personal (`scope = 'user'`) server secrets, prompts with the exact affected provider/user counts, and permanently purges them from SQLite (followed by WAL truncation and `VACUUM`) upon confirmation.
  * *Exemptions:* Shared system providers (`scope = 'system'`) and local compute providers (`browser_ollama`, `webgpu`) are never affected by `provider_credential_store` or credential purges.

### Prompts Tab (**Admin Settings → Prompts**)
* **Presets & Permissions → Standard User Prompt Editing Policy** *(Multi-User Mode only; hidden in Single-User Local Mode)*: Three per-category toggles govern which preset categories standard (non-admin) users can customize or apply from custom presets (click **Save Policy** to apply):
  * **Storytelling (`allow_user_prompt_storytelling`, default ON):** Actor, Storyteller, Narrator, GM Talk, Chapter Novelizer, Episodic Summary, Bookmark Summary, and World Start Placement templates.
  * **Cognition (`allow_user_prompt_cognition`, default OFF):** Private Phase 3 character cognition template (`character_cognition_system`).
  * **Wizards (`allow_user_prompt_wizards`, default OFF):** World, 3-Pass Character, Map Re-imagine, and SillyTavern Ingestion wizard templates.
  * *Enforcement:* Enforced both at API write-time (`403`, and non-admin preset cloning copies only overrides in currently allowed categories) and at turn execution time (`resolve_effective_prompts()`, where disallowed custom overrides remain visible with an **Inactive by server policy** badge and fall back to Factory Default). Built-in presets and administrator accounts always retain full access.
* **System Prompts (Advanced):** Admin-only server-global overrides (`system_prompt_overrides`) for the 13 schema-coupled simulation, routing, spatial/memory, and legacy fallback prompts (protected by an ephemeral **Unlock Editing** confirmation gate, per-prompt and global Factory Default resets, and structural token warnings). See [Prompt Customization & Presets](Prompt-Customization-and-Presets) for the complete key reference.

### Server Configuration & Media Governance (**Admin Settings → Server Config**)
Conceptual policy explanations across **Server Configuration** are tucked into compact inline info tooltips (`ⓘ`), keeping destructive purge warnings visible inline:
* **Per-User Media Storage Quota (`user_media_quota_mb`)**: Optional cap counting private uploaded/imported images, linked videos, and **UI theme background images** once per shared asset (administrators and built-in starter media are exempt; duplicating a theme shares the underlying asset without double-charging quota). Replacing a larger asset with a smaller unshared one is allowed even at `100%` quota because net usage decreases.
* **Fine-Grained Upload Toggles (`allow_image_uploads`, `allow_video_uploads`)**: Independently disable image or video uploads (and `.zcc` media imports, including theme background images) for standard accounts while keeping administrator accounts unrestricted. Standard accounts importing `.zcc` archives while image uploads are disabled receive a warning and import themes cleanly using their **`fallback_color`** instead.
* **Max Video Upload Size (`max_video_upload_mb`)**: File-size cap per uploaded video (`15 MB` by default; no separate duration limit), enforced mid-stream with automatic cleanup of incomplete uploads. Accepted formats are strictly `MP4` (`h264`, `hevc`, `av1`) and `WebM` (`vp8`, `vp9`, `av1`).
* **Purge Non-Built-In Media**: Dry-run preview (`GET /api/admin/media/purge-preview`) and confirmed purge (`POST /api/admin/media/purge`) of uploaded/imported user media separated by **Images** and **Videos**. Selecting **Images** automatically selects and locks **Videos** (cascade deletion) because linked user videos cannot exist detached, and clears custom UI theme background image links back to each slot's **`fallback_color`**. Built-in starter assets (`is_public = 1`) are never purged.

### Communication Tab (**Admin Settings → Communication**)
*Available only in Multi-User Mode (disabled/greyed out in Single-User Local Mode).*
* **Active Announcements:** Create notices targeted to **Login & Registration** (served unauthenticated above the sign-in card), **User Home**, or **Both**. Each notice has a title, message body (preserving line breaks and `http://`/`https://` links), **Urgency** (`Info`, `Warning`, `Critical`), optional **From** / **Until** effective date-time windows (`Until` must be empty or in the future), and a **Dismissable** toggle (enabled by default; unchecking pins the banner).
* **Urgency Grouping & Ordering:** Notices are grouped and displayed **Critical → Warning → Info**. Within each urgency tier, administrators can drag-and-drop cards (or use the up/down controls) to set display order without triggering re-notifications.
* **Revisions & Re-Notification:** Each message carries a stable ID and a monotonic revision number. Editing a message increments its revision so users who dismissed an earlier version see the updated notice again, while collapsed messages remain collapsed.
* **Archived Tab & Chloromancer Cleanup:** Deleting an active message moves it to **Archived** (soft delete), alongside expired notices (`Until` passed). Administrators can click **Edit & Restore** on any archived entry (expired messages automatically clear their past `Until` date on open) to restore it to **Active** with an incremented revision. **Chloromancer** (`purge_admin_messages`) permanently purges deleted or expired messages older than **7 days**.

---

## 4. Profile & Data Management (**Profile → Preferences / Appearance / Account**)

* **Appearance** *(always unlocked, even when `allow_user_model_overrides` is disabled)*: Switch between built-in **Sci-Fi**, **Fantasy**, and **Anime** presets or customize colors, typography, corner radius, Home hero labels, and optional background image slots (`fallback_color`, dim, blur). Theme background uploads are gated by `allow_image_uploads` and count toward `user_media_quota_mb`.
* **Preferences** *(in Single-User Local Mode, **Providers** and **Models** are hidden with a shortcut to **Admin Settings**, leaving **Prompts & Presets** and **Behavior** unlocked with zero `Locked` badges; in Multi-User Mode all 4 sub-tabs persist automatically on change—no manual Save button required—and display an inline `Saving…` / `Saved` status indicator)*:
  * **Providers** *(Multi-User Mode)*: Register and check personal BYOP endpoints (when permitted by the administrator; opens first when personal providers are enabled).
  * **Models** *(Multi-User Mode)*: Configure personal Actor and Clerk model overrides, sampling sliders, and per-role Ollama `context_size` / `num_ctx` (see [Context Sizing & Performance](Context-Sizing-and-Performance); opens first when personal providers are disabled).
  * **Prompts & Presets:** Select, clone, or customize personal Prompt Presets across the **Storytelling**, **Cognition**, and **Wizards** categories (subject to the administrator's per-category prompt editing policy in Multi-User Mode).
  * **Behavior:** Organized into four zone and engine cards—**Recent Dialogue** (*Working Memory · Zone 3*: `Verbatim Turns (N)`, `Min Protected Turns`), **Story Recaps** (*Episodic Summaries · Zone 2*: `Full Summary Chunks`, `High-Salience Bonus`, `History Budget Share (%)`), **Long-Term Recall** (*Vector Memory & Lore*: `Story Prose Recall Budget`, `Character Cognition Recall Budget`), and **Scene State & Turn Engine** (*Simulation & Pipeline · Zone 4*: `Max Active Scene Flags`, `Character Agent Dispatch Mode`, and `Persona Disclosure Detection Strategy`). *(Private Phase 3 character cognition always runs on the **Auxiliary** / Clerk model.)* Modified fields show a per-field **Reset to system default** icon (with the default shown on hover), alongside a **Reset All** action when overrides exist.
* **Account:** Manage **Account Identity** (display name and role badge), media storage usage, password (or set a password to exit Single-User Local Mode), WebAuthn passkeys, **Starter Assets**, **Reset Data** (`POST /api/profile/reset-data` wipes your personal entities, campaigns, and custom UI themes + theme media and restores the default `builtin_scifi` theme while leaving your account intact), or **Delete Account**.

---

## 5. Credential Encryption & SSRF Protections

### Provider Token Encryption at Rest vs. Browser-Only Storage
* **Server-Stored Credentials (`credential_storage = 'server'`):** Provider API keys and bearer tokens are encrypted with **Fernet** (`cryptography.fernet.Fernet`) before storage in SQLite (`providers.secret_enc`), using a `0600` key file `.cantina_secret.key` beside `cybercantina.db` (or `CYBERCANTINA_SECRET_KEY`). Keys are never serialized back in API responses (`has_bearer_token: bool` only).
* **Browser-Only Credentials (`credential_storage = 'browser'`):** Keys are kept exclusively in the user's browser (`localStorage`, keyed by `user_id` and `provider_id`) and never sent to CyberCantina HTTP endpoints or WebSocket frames—all probes and LLM completions execute directly from the browser. Trade-offs: keys do not sync across devices/browsers, and browser-stored secrets are readable by JavaScript in the same browser profile (so avoid untrusted browser extensions and shared browser profiles).

### Outbound URL Policy (SSRF Defense)
Every provider URL is normalized and DNS-resolved before probing or inference (`app/security/url_policy.py`):
* Only `http://` and `https://` URLs are accepted; embedded URL credentials, query strings, and fragments are rejected.
* Link-local (`169.254.x.x` cloud metadata), unspecified, multicast, and reserved IP ranges are **always blocked** for everyone.
* Loopback (`127.0.0.1`, `::1`), RFC1918 private LAN IPs, and `.localhost` / `.local` / `.internal` / `.lan` / `.home.arpa` hostnames are **allowed for Admins** (for local Ollama/vLLM servers) and **blocked for regular BYOP `ollama` users** (`network_restricted = 1`).

### Workspace Neuromancer Role Isolation & Hard Blocklist
* **Strict Role-Scoped Config Registry:** When reading or proposing configuration changes via **Workspace Neuromancer**, standard accounts only see **Profile Preferences**, **User Model & Memory Settings**, and user-applicable capability flags—admin sections such as **Global Models**, **GM Settings**, **Server Policies**, **Embeddings Summary**, and **Chloromancer Housekeeping Schedule** are hidden on both reads and writes and re-checked server-side on **Apply Selected** (`403` on mid-flight privilege changes or revoked overrides).
* **Hard Explain-Only Blocklist (Admins & Users):** Provider API keys/bearer tokens, provider endpoint `base_url` values, user accounts/passwords/passkeys, **Embedding Profile** swaps & reindexing, manual Chloromancer runs, account/media purges, and `browser_only` credential wipes are strictly explain-only and rejected on both reads and writes. All server-wide admin proposals carry exact `settings_revision` optimistic concurrency guards (`409` on concurrent edits) so dirty open **Admin Panel** or **Profile Preferences** tabs are never silently overwritten.
* **`browser_ollama` & `webgpu` Isolation:** Browser-local providers never trigger outbound HTTP requests from the backend server—requests are dispatched over the authenticated `/api/local-relay/ws` WebSocket (protected by `Origin` allowlist checks and `cantina_session` / `relay.auth` authentication) to the **calling user's** own browser tab (`X-Cantina-Tab-Id`). `browser_ollama` is strictly limited to loopback addresses (`localhost`, `127.0.0.1`, `::1`), and non-admin users cannot persist client probe updates onto shared system providers (`403`).
* Non-admin users receive redacted settings responses with filesystem paths (`db_path`, `media_dir`), system provider endpoint URLs, and the global embedding server URL stripped.

---

## 6. Public Hosting Hardening (Rate Limits, Uploads & API Surface)

* **Auth & Import Rate Limiting:** Enabled by default (`CYBERCANTINA_RATE_LIMIT_ENABLED=true`) with sliding-window limits and HTTP `429` (`Retry-After`) responses across password login (per-IP and per-username failure caps), registration, initial setup, passkey sign-in, sensitive profile actions (password/passkey/reset/delete), and `/api/import/inspect`. Client IPs resolve safely via trusted reverse proxies (`CYBERCANTINA_TRUSTED_PROXY_HOPS`, optional `CYBERCANTINA_TRUST_CF_HEADERS`).
* **Bounded Uploads & Import Staging:** Media image uploads are stream-bounded at `20 MB`, non-ZIP character cards at `20 MB`, and `.zcc` archive uploads at `100 MB` by default (`CYBERCANTINA_MAX_IMPORT_UPLOAD_MB`). In-flight import inspection sessions are bounded to 3 per user (oldest evicted automatically) and strict global disk/RAM caps.
* **API Docs & Security Headers:** Interactive Swagger/OpenAPI endpoints (`/docs`, `/redoc`, `/openapi.json`) are disabled (`404`) by default unless `CYBERCANTINA_ENABLE_API_DOCS=true` is set. Responses include baseline security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy`, `Permissions-Policy`), and `Strict-Transport-Security` is emitted only when `CYBERCANTINA_ENABLE_HSTS=true` over verified HTTPS.

---

**Next:** [First Campaign & Interface Tour](First-Campaign-and-Interface-Tour)
