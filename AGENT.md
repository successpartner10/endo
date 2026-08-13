# endo/desk — Agent Handoff

## What this is
A single-page PWA clinical reference app for practicing endodontists. Currently a **fully static, offline-first, client-only** build — no backend, no network calls, no build step. Everything lives in three files.

## Files
- `index.html` — the entire app: HTML + inline `<style>` + inline `<script>`. All data, rendering, search, and interaction logic live here.
- `manifest.json` — PWA manifest (name, icons, theme colors, start_url). Present and linked from `index.html`.
- `sw.js` — minimal service worker, caches the app shell (`.`, `index.html`, `manifest.json`, `icon.svg`) for offline use. Present and registered on load.
- `icon.svg` — inline-SVG app icon (no external assets), referenced by the manifest and `<link rel="icon">`.

There is no build tool, no bundler, no package.json. Edit `index.html` directly.

## Architecture (current, static version)
- `DB` object (top of `<script>`): plain JS object, one array per category — `dictionary`, `symptoms`, `allergies`, `techniques`, `tips`, `tools`, `media`. Each item is `{name, note, ...optional tags/severity/warn/type/url}`.
- `SEARCH_INDEX`: flattened array built from `DB` + user `suggestions`, used for the global search bar. Rebuilt via `buildIndex()` whenever data changes.
- `customButtons`, `suggestions`, `usage`: three localStorage-backed arrays/objects — user-added shortcuts, user-submitted "suggest an update" entries, and click-frequency counters used for local adaptive sorting (`sortByUsage()`).
- Tabs are rendered by `renderTab(cat)` into `#main`; static tabs (`patients`, `marketing`, `news`) have their own render functions with hardcoded content blocks.
- **Chairside Mode** (`openChairside()`): full-screen overlay, big tap targets, each maps to one pre-picked DB entry via `CHAIRSIDE_ITEMS` (icon/label/cat/find-string). Also sorted by usage.
- **Voice search**: Web Speech API (`webkitSpeechRecognition`), fills the search box and runs `runSearch()`. Gracefully hides the mic button if unsupported.
- **Share button**: `navigator.share()` with clipboard-copy fallback.
- **Wake phrase ("Hey EndoDesk")**: optional, OFF by default. A `wakeRec` SpeechRecognition instance runs `continuous` + `interimResults` and watches the live transcript for the substring `"hey endodesk"`; on a match it beeps and opens the one-shot voice search. It is **speaker-agnostic** (anyone saying the phrase triggers it) and uses the mic continuously, so the header checkbox defaults unchecked and the header glows gold (`body.wake-on`) while active. Uses a `wakeSuspended` flag so the wake listener doesn't fight the voice-search listener for the mic. Hidden if `SpeechRecognition` is unsupported.
- **Foot-pedal key binding**: `#pedalSetup` arms a one-press capture stored in `localStorage` as `endodesk_pedal_key`; that key (a foot pedal appears as a keypress) later starts voice search, or closes Chairside Mode if open.
- **Big-display mode**: `#bigDisplayBtn` toggles `body.big-display` (enlarged type/spacing for projection); **defaults ON** (persisted as `endodesk_big_display`, `null` → true).
- **Simplified navigation**: `showCategories()` renders a color-coded category grid (`#catGrid`, accents from `CAT_COLORS`, counts from `DB`) into `#main`; `switchTab(cat)` then renders the list inside `#listRoot` with a "← All categories" back button. The old `<nav class="tabs">` strip was removed.
- **Text-to-speech (audio)**: `speak()`/`stopSpeak()` wrap `window.speechSynthesis`; a `micPaused` flag pauses the mic while TTS plays (and resumes after). Every card and chairside answer has a `🔊 Listen` button (handled by a delegated `#main`/document click listener).
- **"Name the problem → solution" interview**: `findEntry()` matches a spoken/typed problem; for symptoms, `startSymptomInterview()` → `buildSymptomSteps()` (rule-based Yes/No questions derived from the symptom's note/severity) → `assembleSolution()` (treatment from related techniques + penicillin-allergy-aware medicines + safety flags) → `renderSolution()` (also spoken). Symptom cards expose a `🧭 Guide me` button.
- **Hands-free "Listen / Driving" mode**: `#driveBtn` → `startDriving()` plays a queue (`buildDriveQueue`: news/marketing/tips/patient scripts) via TTS inside `#driveOverlay`; while active, the continuous recognizer routes utterances through `handleDriveCommand()` (next/repeat/stop/topic).
- **Always-on wake phrase**: `wakeEnabled` **defaults ON** (persisted as `endodesk_wake`, `null` → true). `setupVoice()` auto-starts `wakeRec` and adds a one-time gesture listener (browsers require a gesture before mic/audio). `#wakeBtn` toggles it; `setWakeUI()` reflects state. The continuous `wakeRec.onresult` routes "hey endodesk <problem>" → `handleNamedProblem()`, and feeds `handleInterviewVoice()` / `handleDriveCommand()` while those modes are active.
- **Voice routing**: `voiceRec.onresult` also interprets dictation — "chairside" → `openChairside()`, "drive/listen/play/car" → `startDriving()`, otherwise `handleNamedProblem(said)`.
- **Recents**: `recordRecent(cat, name)` keeps the last 12 opened entries (search results + Chairside answers) in `localStorage` as `endodesk_recents`; `navigateToEntry(cat, name)` both records and jumps to an entry, and the **🕑 Recents** shortcut chip opens `#recentsDialog`.
- Design tokens are CSS variables at the top of `<style>`: `--teal`, `--teal-dark`, `--bone`, `--ink`, `--sage`, `--coral`, `--gold`. Display font is serif (`Source Serif 4`/Georgia fallback), body is system sans.

## What's real vs. what's simulated (be honest with the user about this)
**Real, working now:**
- Instant client-side search across all categories.
- Local "self-learning": usage counts persist in localStorage and reorder the shortcut bar + chairside grid toward the user's actual habits. Genuine, but per-device only — nothing is shared or aggregated.
- Offline installability via manifest + service worker (note: service workers require a real origin — they will not register inside a sandboxed iframe/preview, only once actually hosted or opened via a local/static file server).
- "Suggest update" form — stores submissions to localStorage only, tagged as pending. Not reviewed, not synced, not visible to anyone else.
- **Wake phrase ("Hey EndoDesk")** — continuous, always-listening trigger for voice search / the guided interview. Speaker-agnostic (phrase, not voice), **ON by default** (persisted), and runs fully on-device with no audio stored or sent.
- **Audio playback (TTS)** — a `🔊 Listen` button on every entry, plus a hands-free **🎧 Listen / Driving** mode that reads news/research/marketing/patient content aloud and accepts voice commands (next/repeat/stop/topic).
- **"Name the problem → solution" guided interview** — name a symptom (voice or the `🧭 Guide me` button) and the app asks 1–2 clarifying Yes/No questions, then presents the treatment, medicines (penicillin-allergy-aware), and allergy safety flags from the database. Rule-based and offline.
- **Foot-pedal key binding**, **Big-display mode (ON by default)**, and a **Recents** list — all client-side, persisted in localStorage.

**Not real yet — explicitly flagged to the user in the News tab, don't silently imply otherwise:**
- "Real-time AI updates" / org-wide "self-learning" — requires a backend (see roadmap below). Currently zero network calls happen anywhere in the app.
- Any multi-user sync, accounts, or shared data.

## Data quality caveat
The DB content (drug dosing, allergy protocols, technique descriptions, etc.) is a **starter seed set written for demonstration**, not a vetted clinical source. If a user asks to expand it, treat every new medical/clinical entry with the same care as existing ones (cite mainstream sources like AAE guidelines, Cohen's Pathways of the Pulp, Journal of Endodontics) and do not present it as authoritative without that grounding. This is patient-safety-adjacent content (allergy/drug interactions) — err toward flagging uncertainty rather than inventing specifics.

## If asked to build the real backend (roadmap, not yet started)
1. **Database**: Postgres (e.g. Supabase) with tables mirroring the `DB` categories, plus a `status` column (`published` / `pending_review` / `rejected`) for anything AI- or user-submitted.
2. **API layer**: thin REST or Supabase client calls from `index.html` (or a small frontend framework if it outgrows a single file) replacing the static `DB` object with a fetch-on-load + cache-in-IndexedDB pattern, so offline-first behavior is preserved.
3. **AI curation job**: scheduled server-side job using the Claude API (web search / fetch tool) to scan sources like AAE, ESE, Journal of Endodontics, IEJ for new guidance, draft candidate entries in the same shape as `DB` items, and insert them as `pending_review` — never auto-publish clinical content.
4. **Review step**: minimal admin view (even a simple authenticated page) where a human approves/edits/rejects pending entries before they go live.
5. **Real-time sync**: once there's a backend, "self-learning" can legitimately expand to aggregate anonymized usage across users to inform default shortcut ordering — requires a privacy/consent decision before implementing, not just a technical one.
6. **Auth**: only needed once there's shared/multi-user data — not required for the current single-device version.

## Style/scope guardrails for future work on this file
- Keep it a single HTML file unless the user explicitly asks to split into a real project (multiple files, framework, backend) — that's a deliberate scope change, confirm before doing it.
- Any new clinical content (drugs, allergies, dosing, techniques) should be treated as user-safety-relevant: don't fabricate specifics, prefer noting "verify against current guidelines" over inventing precision.
- Preserve the existing design tokens/wordmark (`endo/desk`, teal/bone/gold palette, serif display type) unless asked to redesign.
- The app must keep working fully offline with zero network calls until a backend is explicitly requested and built — don't quietly add fetches to external APIs.
