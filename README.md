# endo/desk — Evidence-Forward Endodontic Reference

A static, offline-first, audio-capable clinical reference and cited Daily Brief for practicing endodontists.

**Live app:** https://successpartner10.github.io/endo/
**Repository:** https://github.com/successpartner10/endo
**Current audited build:** 2026-08-13

> **Decision-support only.** This is a reference and educational tool—not a diagnosis, prescription, or substitute for clinical judgment. Verify medication, allergy, imaging, and technique details against current guidance, the primary literature, local requirements, and the patient’s history and examination.

---

## Evidence contract

Every published clinical/reference card displays:

1. **Source** — an AAE, JOE, IEJ, Cohen’s, ESE, systematic-review/RCT, FDA, or other directly applicable citation.
2. **Uncertainty** — low, moderate, or high, with a plain-language reason.
3. **Visual** — a standards-based illustration, diagram, or video pointer when procedural or anatomical detail benefits from one.
4. **Last-reviewed date** — so stale content is not silently presented as current.

Source-selection order:

**AAE → JOE → IEJ → Cohen’s Pathways of the Pulp → ESE → systematic reviews/RCTs → FDA**

For United States clearance, recall, or intended-use claims, the exact FDA record is controlling. Vendor pages are not accepted as primary clinical evidence.

The canonical generation and publication rules are in [`ENDODESK-AGENT.md`](./ENDODESK-AGENT.md).

---

## Features

### Reference and navigation

- Ten-category, color-coded home grid.
- 69 citation-enriched starter reference/resource entries across dictionary, symptoms, allergy/medication cautions, techniques, tips, tools, and media.
- Instant cross-category search.
- Tag filtering inside reference categories.
- Source, uncertainty, review date, and media pointers on every published clinical card.
- Adaptive shortcuts and Chairside ordering based on local tap counts.
- User-defined shortcuts.
- Recent-entry history.
- Large-display mode, enabled by default.
- Keyboard/foot-pedal key binding.
- Native share with clipboard fallback.

### Chairside and guided support

- Glove-friendly Chairside Mode with large targets.
- Guided symptom questions that produce **decision-support considerations**, not a diagnosis.
- Red-flag swelling guidance prioritizes airway/systemic assessment and escalation.
- Medication cards require patient-specific verification.
- No automatic antibiotic or clindamycin selection.
- User suggestions remain local, unpublished drafts and are visibly marked for citation review.

### Daily Brief

- Fixed order: Intro → Source Watch → Marketing → Clinical → Patient Talk → Outro.
- Clinical section receives the greatest weight.
- Audio-first browser text-to-speech when supported.
- Previous, Repeat, Next, Stop, and transcript controls.
- Transcript-only fallback when text-to-speech is unavailable.
- Source and uncertainty shown in the transcript and on the playback screen.
- Technique-heavy items include a visual quick-reference pointer.
- The bundled brief is explicitly an **offline evidence-tagged starter**, not a real-time news feed.

### Voice

- One-shot voice search where the Web Speech API is available.
- Optional “Hey EndoDesk” continuous wake phrase, **off by default** and enabled only by the user.
- Fatal microphone permission errors disable wake listening instead of retrying indefinitely.
- Voice commands may work between spoken Brief items; visible playback buttons remain the reliable controls.

Browser speech recognition can be processed by the browser/operating-system vendor and may require a network connection. Text-to-speech voice availability and offline behavior also vary by platform. The app itself does not upload or store recordings.

### Offline/PWA

- No build step, framework, external stylesheet, external script, or required content API.
- Local PWA manifest, SVG/PNG icons, and service worker.
- Network-first page navigation so reviewed releases update promptly.
- Cached same-origin app shell for offline use.
- External citation pages are never service-worker cached.
- Direct-file mode works for the core app; installability and service-worker caching require HTTPS or a local server.

---

## Install and use

### GitHub Pages

Open:

https://successpartner10.github.io/endo/

Use the browser’s **Install app** or **Add to Home Screen** action when available.

### Offline ZIP

Download `endodesk-offline.zip` from the repository or a release artifact, unzip it, and either:

1. open `index.html` directly for the core app; or
2. run a local static server for the full PWA/service-worker behavior:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

### Clone

```bash
git clone https://github.com/successpartner10/endo.git
cd endo
python3 -m http.server 8000
```

There is no production dependency installation or build command.

---

## Repository files

| File | Purpose |
|---|---|
| `index.html` | Complete application: markup, styling, reviewed starter data, rendering, storage, search, audio, voice, Brief, and guided flows. |
| `manifest.json` | Installable PWA metadata. |
| `sw.js` | Same-origin offline cache and update strategy. |
| `icon.svg` | Scalable favicon/app icon. |
| `icon-192.png` / `icon-512.png` | PWA icons. |
| `apple-touch-icon.png` | iOS home-screen icon. |
| `ENDODESK-AGENT.md` | Complete system prompt, source hierarchy, generation prompts, schemas, citation rules, publication gates, app expectations, and disclaimer. |
| `AGENT.md` | Short compatibility pointer to the canonical agent document. |
| `AUDIT.md` | Functional, safety, security, accessibility, PWA, and content-metadata audit record. |
| `endodesk-offline.zip` | Portable offline package containing the app and documentation. |
| `endodesk-offline.zip.sha256` | SHA-256 checksum for the ZIP archive. |
| `SHA256SUMS.txt` | Checksums for the files contained in the offline package. |
| `.nojekyll` | Serves the repository as plain static files on GitHub Pages. |

---

## Data architecture

`DB` contains these arrays:

- `dictionary`
- `symptoms`
- `allergies`
- `techniques`
- `tips`
- `tools`
- `media`

At startup, every published starter entry is enriched with:

```js
{
  source: { label, url },
  uncertainty: { level, note },
  media: [{ type, title, source, url, note }],
  lastReviewed
}
```

Static Patient Talk, Marketing, and Source Watch cards receive equivalent metadata. Technique, tip, and tool entries all have at least one visual pointer.

User suggestions are a separate local-only collection. They are escaped before rendering and cannot become reviewed content automatically.

### Local storage

The app uses guarded JSON parsing and a memory fallback for:

- `endodesk_custom_buttons`
- `endodesk_suggestions`
- `endodesk_usage`
- `endodesk_recents`
- `endodesk_pedal_key`
- `endodesk_big_display`
- `endodesk_wake`

Corrupt or unexpected stored JSON falls back safely instead of preventing startup.

---

## Security and privacy

- User-entered shortcut and suggestion text is length-limited and escaped before insertion into HTML.
- User-supplied external shortcuts open with `noopener,noreferrer`.
- External app links use `rel="noopener noreferrer"`.
- A restrictive Content Security Policy blocks plugins and unapproved resource origins.
- No analytics, account, remote database, advertising SDK, or required content API is present.
- Continuous microphone listening is opt-in and off by default.
- Browser speech services may involve third-party processing; review browser/organization privacy policy before enabling voice.

---

## Quality assurance

The current build is checked with:

- JavaScript syntax validation for `index.html` and `sw.js`.
- HTML validation.
- Automated DOM functional tests for navigation, cards, source/uncertainty/media surfaces, search, filters, recents, local suggestions, injection resistance, Chairside Mode, guided support, Brief controls, transcript, and no-TTS fallback.
- Automated accessibility checks, excluding canvas-dependent automated color analysis; contrast-sensitive tokens were manually hardened.
- PWA manifest parsing and icon-dimension checks.
- Evidence metadata coverage checks across all DB categories.
- Offline-package inventory and checksum validation.

See [`AUDIT.md`](./AUDIT.md) for the full matrix and known limitations.

---

## Updating content

1. Follow `ENDODESK-AGENT.md`.
2. Verify the exact source and claim-to-source match.
3. Add a nonempty uncertainty statement.
4. Add a media pointer when the topic is technique/anatomy/imaging/device heavy.
5. Keep `reviewStatus` as draft until human clinical review.
6. Update the review date and audit record.
7. Run the test matrix.
8. Rebuild `endodesk-offline.zip`.
9. Commit and push to `main`; GitHub Pages deploys from the configured Pages source.

Do not place credentials or personal health information in the repository.

---

## Known limitations

- The bundled Source Watch is not a live news feed.
- Voice recognition support, privacy behavior, and network dependence vary by browser/platform.
- Browser text-to-speech voices vary and are not guaranteed to be installed offline.
- Citation links require internet access unless separately saved by the user.
- The app is static and single-device; there is no authenticated editorial backend or multi-user sync.
- Human clinical review remains required before newly generated content is published.

---

## License and clinical disclaimer

No explicit open-source license is included; repository rights remain with the owner unless a license is added.

**Decision-support only.** Reference and educational tool—not a diagnosis, prescription, or substitute for clinical judgment. Verify medication, allergy, imaging, and technique details against current guidance, the primary literature, local requirements, and the patient’s history and examination.
