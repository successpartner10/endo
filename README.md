# endo/desk — Clinical Reference

A fast, **offline-first, audio-first** clinical reference app for practicing endodontists. One self-contained `index.html` (HTML + CSS + JS, no build step, no dependencies, **zero network calls**) plus a PWA manifest and service worker so it installs and works without a connection.

**Live site:** https://successpartner10.github.io/endo/

---

## What it is

A chairside companion that puts everyday endodontic reference material — dictionary terms, symptoms, allergies & meds, techniques, tips, tools, books/media, patient-talk scripts, and marketing ideas — one tap, one spoken phrase, or one listen away. Everything runs in the browser on the device; nothing is uploaded anywhere.

This build is designed to be **used hands-free**: you can name a problem out loud and get the solution spoken back, or listen to research and marketing briefings while driving.

---

## Features

### Core navigation (simplified)
- **Color-coded category grid** — ten large rectangular buttons, each with a 4px accent in its category color and a live entry count. Tap one to open that list; a **← All categories** button returns home. Replaces the old cramped tab strip.
- **Instant search** across every category at once.
- **Adaptive shortcut bar** — chips re-sort toward the buttons *you* tap most (stored in `localStorage`, per-device only).
- **Custom shortcuts** — tap **+ Add** to save a label that deep-links to a search term or any URL.
- **Chairside Mode** — full-screen, glove-friendly grid of big buttons, each jumping straight to one pre-picked answer.
- **Suggest an update** — the **+** button (bottom-right) opens a form to submit a new entry. Submissions are saved **locally on the device only**, flagged "pending review."

### Voice & audio (the centerpiece)
- **"Hey EndoDesk" wake phrase — ON by default.** A continuous, always-listening mic waits for the phrase and then opens voice search / the guided interview. It is **speaker-agnostic** (anyone saying the phrase triggers it) and runs fully on-device. The header glows gold while listening. The preference is persisted, so you never re-enable it each visit. (Browsers require one tap/key first before audio can start — the app restarts listening on that first interaction.)
- **🔊 Listen on every entry.** Every card and chairside answer has a Listen button that reads the text aloud via the device's text-to-speech (works offline).
- **🎧 Listen / Driving mode.** A hands-free audio session that reads the "learn in the car" content aloud — News/associations, AI-in-dentistry tracking, marketing tips, patient-talk scripts, and technique tips — one item after another. While it plays you can say **Next**, **Repeat**, or **Stop**, or jump to a topic (**research / marketing / news / tips / patients**). Great with earbuds.
- **Voice routing.** Say *"Hey EndoDesk, [problem]"* → the app names the solution. Say *"chairside"* → Chairside Mode. Say *"drive" / "listen"* → Driving mode.

### "Name the problem → I ask, then give you the solution"
- Tap **🧭 Guide me** on any symptom, or just say the problem out loud. The app matches it in the database and, for symptoms, asks **1–2 clarifying Yes/No questions** (by voice or by tapping big buttons), then presents the **solution**: the likely diagnosis, a recommended treatment approach, relevant **medicines** (with penicillin-allergy-aware antibiotic selection), and **allergy / safety flags** to check — all pulled from the existing data.
- For a named treatment, medicine, or allergy (not a symptom), it jumps straight to that entry and reads it aloud.

### Other
- **Foot-pedal key binding.** Tap **🦶 Pedal** and press any key (a foot pedal appears as a keypress) to start voice search hands-free.
- **🔍 Large text — ON by default**, for chairside projection; toggle any time (persisted).
- **Recents** — last entries you opened (search, guide, chairside), re-openable from the **🕑 Recents** button.
- **Share** — native share sheet with clipboard-copy fallback.
- **Offline / PWA** — `manifest.json` + `sw.js` cache the app shell so it opens with no network after first load and can be installed to a home screen / desktop.

---

## Honesty — what's real vs. what's not

This app is deliberately honest about its capabilities:

- ✅ **Real, working now:** instant search, local adaptive sorting, offline installability, voice search, the always-on wake phrase, pedal binding, large-display mode, recents, per-entry audio, the hands-free Driving mode, and the guided "name the problem → solution" interview. All client-side, no server.
- ✅ **Real but local-only:** the "Suggest an update" form and the adaptive shortcuts are saved on *this device only* — not synced, not visible to anyone else.
- ✅ **Audio is offline:** text-to-speech uses the device's own voices; no audio is streamed or stored.
- ❌ **Not real yet (intentionally):** "real-time AI updates" and org-wide "self-learning" require a backend. The app makes **zero network calls** anywhere.
- ⚠️ **Clinical caveat:** the database is a **starter seed set written for demonstration**, not a vetted clinical source. The guided interview is **decision-support, not a diagnosis** — verify drug, allergy, and technique details against current guidelines (AAE, Cohen's *Pathways of the Pulp*, *Journal of Endodontics*) before clinical reliance.

### Privacy note on the wake phrase
The always-listening detector runs **entirely on-device** in your browser. No audio is recorded, stored, or transmitted — the recognizer simply looks for the substring "hey endodesk" in its live transcript and, on a match, opens voice search / the interview. It is **speaker-agnostic** by design, so leave it off if you don't want continuous mic use (toggle the 🔊 button).

---

## Install & run (no build)

Everything is static. Any of these work:

1. **GitHub Pages (live):** open https://successpartner10.github.io/endo/ — installable to home screen.
2. **Local static server:**
   ```bash
   python3 -m http.server 8000
   # then visit http://localhost:8000
   ```
3. **Direct file:** open `index.html` (PWA/service-worker features need a server or https, but the app itself runs).

> Microphone + speech features need a Chromium-based browser (Chrome/Edge) or Safari. Text-to-speech (Listen / Driving) needs a browser with speech synthesis (Chrome, Edge, Safari). Both work offline.

### Offline package
`endodesk-offline.zip` contains `index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`, and `AGENT.md`. Unzip and serve (or open `index.html`) on any machine — no internet required after first load.

---

## Files

| File | Purpose |
|------|---------|
| `index.html` | The entire app: HTML + inline `<style>` + inline `<script>`, including the `DB` dataset and all logic. |
| `manifest.json` | PWA manifest (name, icons, theme, `start_url`). |
| `sw.js` | Minimal service worker caching the app shell for offline use. |
| `icon.svg` | App icon (inline SVG, no external assets). |
| `README.md` | This file. |
| `AGENT.md` | Handoff / architecture notes for anyone extending the app. |

There is **no build tool, no bundler, no `package.json`.** Edit `index.html` directly.

---

## Architecture (quick map)

- `DB` — plain JS object, one array per category. Each item: `{name, note, …optional tags/severity/warn/type/url}`.
- `SEARCH_INDEX` — flattened array built from `DB` + local `suggestions`; rebuilt via `buildIndex()` when data changes. Used by search and by `findEntry()` (the "name the problem" matcher).
- `localStorage` state: `endodesk_custom_buttons`, `endodesk_suggestions`, `endodesk_usage` (tap counts), `endodesk_recents`, `endodesk_pedal_key`, `endodesk_big_display` (default **on**), `endodesk_wake` (default **on**).
- **Navigation:** `showCategories()` renders the color-coded grid into `#main`; `switchTab(cat)` renders a list inside `#listRoot` with a back button.
- **Guided interview:** `startSymptomInterview()` → `buildSymptomSteps()` (rule-based Yes/No questions from the symptom's note/severity) → `assembleSolution()` (treatment from related techniques + medicines with penicillin-allergy awareness + safety flags) → `renderSolution()` (spoken aloud).
- **Audio:** `speak()`/`stopSpeak()` wrap `speechSynthesis`; `startDriving()` plays a queue (`buildDriveQueue`) of news/marketing/tips/patient content, controllable by voice (`handleDriveCommand`).
- **Voice:** one-shot `voiceRec` for dictated queries, and a continuous `wakeRec` that routes "hey endodesk" → problem, and feeds the interview/driving command handlers while those are active.
- Design tokens are CSS variables at the top of `<style>` (teal/bone/gold palette, serif display). Category accents use the `CAT_COLORS` map.

## How to add or edit content

1. Open `index.html`, find the `DB` object near the top of `<script>`.
2. Add/edit an item in the relevant category array (keep the same shape).
3. Commit and push (or just re-open the file). For the live site, push to `main` — GitHub Pages redeploys automatically.

---

## Roadmap (needs a backend — not yet built)

1. **Database** — Postgres/Supabase mirroring `DB` categories, with a `status` column (`published` / `pending_review` / `rejected`).
2. **API layer** — replace the static `DB` with fetch-on-load + IndexedDB cache (keep offline-first).
3. **AI curation job** — scheduled Claude API job scanning AAE/ESE/JOE/IEJ for new guidance, drafting entries as `pending_review` (never auto-publish clinical content).
4. **Review step** — minimal authenticated admin view to approve/edit/reject.
5. **Real-time sync** — aggregate anonymized usage for default shortcut ordering (requires a privacy/consent decision first).
6. **Auth** — only once there's shared/multi-user data.

---

## License & disclaimer

Reference/educational tool. Not a substitute for clinical judgment or current published guidelines. Verify all drug, allergy, and technique details independently. The guided interview is decision-support, not a diagnosis.
