# endo/desk — Clinical Reference

A fast, **offline-first** clinical reference app for practicing endodontists. One self-contained `index.html` (HTML + CSS + JS, no build step, no dependencies, **zero network calls**) plus a PWA manifest and service worker so it installs and works without a connection.

**Live site:** https://successpartner10.github.io/endo/

---

## What it is

A chairside companion that puts the everyday endodontic reference material — dictionary terms, symptoms, allergies & meds, techniques, tips, tools, books/media, patient-talk scripts, and marketing ideas — one tap or one spoken phrase away. Everything runs in the browser on the device; nothing is uploaded anywhere.

---

## Features

### Core
- **Instant search** across every category at once (dictionary, symptoms, allergies/meds, techniques, tips, tools, media).
- **Ten browsable tabs**, each with optional **tag filters** so you can narrow a list (e.g. only `irrigation` or `shaping` entries).
- **Adaptive shortcut bar** — the chips at the top re-sort themselves toward the buttons *you* tap most. Genuine, honest client-side personalization stored in `localStorage` (per-device only).
- **Custom shortcuts** — tap **+ Add** to save a label that deep-links to a search term or any URL.
- **Chairside Mode** — a full-screen, glove-friendly grid of big buttons, each jumping straight to one pre-picked answer (working length, allergy check, NaOCl safety, swelling/emergency, cold-test reading, sealer/obturation, post-op Rx, post-op patient talk).
- **Suggest an update** — the **+** button (bottom-right) opens a form to submit a new entry. Submissions are saved **locally on the device only**, flagged "pending review." (See *Honesty* below — they are not synced to anyone.)
- **Share** — native share sheet with clipboard-copy fallback.

### New in this build
- **"Hey EndoDesk" wake phrase** *(optional, OFF by default).* A toggle in the header starts a continuous, always-listening mic that waits for the phrase, then opens voice search. **It responds to the phrase, not your specific voice — anyone who says "Hey EndoDesk" triggers it.** Because it uses the microphone continuously, it is off unless you turn it on, and the header glows gold while listening.
- **Foot-pedal key binding.** Tap **🦶 Pedal: none** and press any key (a foot pedal shows up to the app as a keypress). That key then starts voice search hands-free — close Chairside Mode if it's open, otherwise open voice search. The binding persists on the device.
- **Big-display mode.** The **🔍 Big display** toggle enlarges type and spacing for projecting to a chairside monitor. Persists across visits.
- **Recents.** Every entry you actually open — from search results or Chairside Mode — is remembered (last 12). Tap **🕑 Recents** in the shortcut bar to jump back to anything you just looked at.

### Voice search
Tap the 🎙 button (or the pedal, or say the wake phrase) and speak a query — it fills the search box and runs instantly. The mic button hides itself gracefully on browsers without the Web Speech API.

### Offline / PWA
- `manifest.json` + `sw.js` cache the app shell so it opens with **no network** after first load and can be **installed** to the home screen / desktop.
- Note: service workers require a real origin. They register when the site is actually hosted (e.g. GitHub Pages) or opened via a static file server — not inside a sandboxed preview iframe.

---

## Honesty — what's real vs. what's not

This app is deliberately honest about its capabilities:

- ✅ **Real, working now:** instant search, local adaptive sorting, offline installability, voice search, the wake phrase, pedal binding, big-display mode, and recents. All client-side, no server.
- ✅ **Real but local-only:** the "Suggest an update" form stores entries on *this device only*. They are **not** reviewed, not synced, and not visible to anyone else.
- ❌ **Not real yet (intentionally):** "real-time AI updates" and org-wide "self-learning" require a backend. The app makes **zero network calls** anywhere. Per the roadmap in `AGENT.md`, true AI-curated, human-reviewed updates would need a scheduled job + shared database + review step — clinical content should never auto-publish unreviewed.

### Privacy note on the wake phrase
The always-listening wake detector runs **entirely on-device** in your browser. No audio is recorded, stored, or transmitted — the SpeechRecognition engine simply looks for the substring "hey endodesk" in its live transcript and, on a match, opens voice search. It is **speaker-agnostic** by design (anyone saying the phrase triggers it), so leave it off unless you want continuous mic use.

---

## Clinical-content caveat

The database is a **starter seed set written for demonstration**, not a vetted clinical source. Drug dosing, allergy protocols, and technique descriptions should be verified against current guidelines (AAE, Cohen's *Pathways of the Pulp*, *Journal of Endodontics*) before clinical reliance. Treat any new entry the same way — flag uncertainty rather than present invented specifics.

---

## Install & run (no build)

Everything is static. Any of these work:

1. **GitHub Pages (live):** open https://successpartner10.github.io/endo/ — installable to home screen.
2. **Local static server:**
   ```bash
   python3 -m http.server 8000
   # then visit http://localhost:8000
   ```
3. **Direct file:** open `index.html` in a browser (PWA/service-worker features need a server or https, but the app itself runs).

### Offline package
`endodesk-offline.zip` contains `index.html`, `manifest.json`, `sw.js`, and `icon.svg`. Unzip and serve the folder (or open `index.html`) on any machine — no internet required after first load.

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
- `SEARCH_INDEX` — flattened array built from `DB` + local `suggestions`; rebuilt via `buildIndex()` when data changes.
- `localStorage` state: `endodesk_custom_buttons`, `endodesk_suggestions`, `endodesk_usage` (tap counts for adaptive sorting), `endodesk_recents`, `endodesk_pedal_key`, `endodesk_big_display`.
- Rendering: `renderTab(cat)` → `#main`; static tabs (`patients`, `marketing`, `news`) have their own render functions.
- Voice/wake/pedal/big-display/recents logic lives in one `<script>` block; all gated behind feature detection.

## How to add or edit content

1. Open `index.html`, find the `DB` object near the top of `<script>`.
2. Add/edit an item in the relevant category array (keep the same shape).
3. Commit and push (or just re-open the file). For the live site, push to `main` — GitHub Pages redeploys automatically.

To edit the starter dataset shape, keep `name` + `note` and any of `tags`, `severity` (`high`/`medium`/`low`), `warn` (bool → "Safety flag"), `type`, `url`.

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

Reference/educational tool. Not a substitute for clinical judgment or current published guidelines. Verify all drug, allergy, and technique details independently.
