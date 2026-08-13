# endo/desk — Functional, Safety & Release Audit

**Audit date:** 2026-08-13
**Target:** GitHub Pages static/PWA build in `index.html`
**Live URL:** https://successpartner10.github.io/endo/
**Status:** Release candidate; automated checks pass. Human clinical review remains required.

---

## 1. Scope

The audit covered:

- application startup and navigation;
- all reference categories and card rendering;
- source, uncertainty, review-date, and media surfaces;
- search, filters, recents, custom shortcuts, and local suggestions;
- Chairside Mode and guided symptom flow;
- Daily Brief queue, playback controls, transcript, and no-audio fallback;
- browser storage corruption handling;
- user-controlled markup/injection resistance;
- voice-consent and permission-error behavior;
- HTML structure, keyboard semantics, dialog labels, focus visibility, and automated accessibility rules;
- PWA manifest, icons, service-worker scope/update strategy, and local HTTP assets;
- complete agent/citation specification and user documentation;
- offline ZIP contents and checksums.

This audit does **not** replace independent review by a qualified endodontist, pharmacist, privacy officer, security assessor, or accessibility specialist.

---

## 2. High-severity findings fixed

### A. Clinical cards had claims without mandatory evidence surfaces

**Previous risk:** Clinical data contained notes without a visible item-level source, uncertainty statement, or standards-based media pointer.

**Fix:** Every reviewed DB entry is enriched with:

- `source`;
- `uncertainty` with level and reason;
- `media` array;
- `lastReviewed`.

Patient Talk, Marketing, and Source Watch cards receive equivalent metadata. Technique, tip, and tool entries all have visual pointers.

### B. Guided flow could auto-select clindamycin incorrectly

**Previous risk:** The solution assembler tested whether a penicillin-allergy entry existed in the database—not whether the patient had that allergy. Because the entry always existed, infection-related flows could select clindamycin automatically.

**Fix:** Automatic antibiotic selection was removed. Guided output now presents decision-support considerations, emphasizes definitive local care and escalation criteria, and exposes only patient-specific medication verification cards. Clindamycin is not auto-selected.

### C. Unverified fixed drug regimens and outdated allergy language

**Previous risk:** Seed content included fixed antibiotic/analgesic regimens and an automatic clindamycin-alternative framing.

**Fix:** Fixed-dose prescribing language was removed from the app. Medication cards now require verification of indication, exact regimen, contraindications, interactions, organ function, pregnancy, allergy history, local formulary, and current guidance.

### D. Daily Brief did not auto-advance correctly

**Previous risk:** Playback called the next item after speech but did not advance `driveIndex`, allowing the same item to repeat indefinitely.

**Fix:** Playback now increments after a successful utterance and uses a playback token so cancellation, repeat, or next actions cannot trigger stale callbacks and double-advance.

### E. Static source directory could be mistaken for current news

**Previous risk:** Association/journal links were presented inside “Daily Brief” news content without a true live sync.

**Fix:** The section is explicitly labeled **Source Watch** / offline starter content. The app states that it does not claim real-time news and requires a reviewed sync for current items.

---

## 3. Security and privacy findings fixed

### A. Stored user content could enter `innerHTML` without complete escaping

**Affected paths:** custom shortcut labels, suggestion-backed search results, and recents.

**Fixes:**

- HTML escaping applied before rendering user-controlled labels, titles, bodies, search-result text, data attributes, and recents.
- Input lengths limited.
- Suggestion categories allow-listed.
- User external shortcuts open with `noopener,noreferrer`.
- External links use `rel="noopener noreferrer"`.
- Functional tests inject `<img onerror>` and `<svg onload>` strings and confirm no element creation/execution path.

### B. Corrupt local storage could break startup

**Fix:** Added guarded `readStoredJSON()` parsing, type checks, size limits, allow-listing, and safe fallbacks. Tests seed malformed JSON and verify clean startup.

### C. Continuous microphone enabled by default

**Previous risk:** Wake listening was on without an explicit user choice, and documentation overstated on-device/offline speech behavior.

**Fixes:**

- Continuous wake listening is now **off by default**.
- The user must enable it.
- Permission-denied/audio-capture errors disable wake mode instead of restarting indefinitely.
- UI and documentation state that browser speech processing may use vendor services and may require network access.

### D. Resource policy was unrestricted

**Fix:** Added a restrictive Content Security Policy for same-origin app resources, with plugins blocked and no external scripts/styles.

---

## 4. Functional findings fixed

- Added visible **Previous**, **Repeat**, **Next**, and **Stop** Brief controls; voice commands are no longer the only skip mechanism.
- Added a complete cited transcript fallback when text-to-speech is unavailable.
- Card Listen now reads the item’s source and uncertainty, not only the clinical note.
- Chairside and guided outputs surface the same evidence metadata as reference cards.
- Added playback completion handling at the last item.
- Added Escape-key closing for custom overlays.
- Added focus placement for Brief, Chairside, and guided-answer controls.
- Kept the Brief’s clinical section heaviest while reducing it to seven items, matching the generation specification.
- Removed external font dependencies; the core UI uses system fonts.
- Preserved local adaptive shortcuts, search, tag filters, recents, large-display mode, pedal binding, share, suggestion quarantine, and offline operation.

---

## 5. Accessibility findings fixed

- Added a “Skip to main content” link.
- Added a focusable main landmark.
- Converted section titles to semantic `h2` headings.
- Added explicit button `type="button"` attributes.
- Added missing text-input types.
- Associated labels with dialog controls.
- Added dialog names and `aria-modal`/dialog roles to custom overlays.
- Added aria labels to icon/close/FAB controls.
- Added high-visibility `:focus-visible` outlines.
- Replaced low-contrast primary teal/coral tokens with darker variants.
- Improved brand, metadata, count-badge, link, and footer contrast.
- Added keyboard Escape handling for overlays.
- Preserved reduced-motion support.

Automated axe rules supported by JSDOM report no violations. Automated color-contrast analysis was excluded because the audit environment does not provide a layout/canvas engine; contrast-sensitive tokens were reviewed and hardened manually. Manual screen-reader and physical-device testing remain recommended.

---

## 6. PWA/offline findings fixed

### Previous issues

- The service worker cached any GET request and could attempt to cache external resources.
- A generic HTML fallback could be returned for non-navigation requests.
- Cache-first navigation could keep a reviewed update stale.
- Manifest had only an SVG icon and outdated theme colors.

### Fixes

- Service worker handles only same-origin GET requests.
- Navigations are network-first with cached `index.html` fallback.
- Static same-origin assets use cache-first with background refresh.
- Old cache versions are removed on activation.
- External citation links are not cached.
- Added 192×192, 512×512, maskable, and Apple-touch PNG icons plus SVG.
- Updated theme/background colors and PWA metadata.
- Added `.nojekyll` for plain GitHub Pages static serving.

Direct-file mode supports the core app. Service-worker caching and installability require HTTPS or a local HTTP origin.

---

## 7. Evidence/content checks

Automated metadata coverage:

| Category | Entries | Missing source/uncertainty/media key |
|---|---:|---:|
| Dictionary | 15 | 0 |
| Symptoms | 9 | 0 |
| Allergy & medication cautions | 11 | 0 |
| Techniques | 10 | 0 |
| Tips | 8 | 0 |
| Tools | 8 | 0 |
| Media/resources | 8 | 0 |
| **Total** | **69** | **0** |

Additional checks:

- Techniques without visual pointer: **0**.
- Tips without visual pointer: **0**.
- Tools without visual pointer: **0**.
- Source/uncertainty lines shown in static Patient Talk, Marketing, and Source Watch cards.
- Vendor/community media listings replaced with AAE and JOE resources.
- Bench/device claims distinguished from clinical outcomes.
- Regenerative, vital-pulp, guided-access, irrigation, bioceramic, and AI content carries explicit case/protocol uncertainty.
- FDA database is used as the controlling source pointer for general US AI-device regulatory verification.

Many publisher/association sites return HTTP 403 to automated link clients because of bot protection. Source locations were cross-checked separately, but a 403 from an audit client is not treated as proof of a dead user-facing URL. Citation links still require periodic human re-verification.

---

## 8. Automated test results

| Test | Result |
|---|---|
| Inline application JavaScript syntax (`node --check`) | Pass |
| Service-worker JavaScript syntax (`node --check`) | Pass |
| HTML validation (`html-validate`) | Pass, 0 errors |
| Automated DOM startup with malformed local storage | Pass |
| Category navigation and counts | Pass |
| Technique source/uncertainty/media coverage | Pass |
| Card Listen includes evidence | Pass |
| Tag filtering and clear action | Pass |
| Search and recents | Pass |
| Shortcut/suggestion markup-injection tests | Pass |
| Chairside evidence display | Pass |
| Guided decision-support safety checks | Pass |
| Patient/Marketing/Source Watch evidence display | Pass |
| Brief Previous/Repeat/Next/Stop/transcript | Pass |
| Brief no-TTS transcript fallback | Pass |
| Automated accessibility rules supported by JSDOM/axe | Pass, 0 violations |
| Manifest JSON parse | Pass |
| PWA/Apple icon dimensions | Pass |
| Local HTTP app-shell requests | Pass, HTTP 200 |
| Evidence metadata coverage | Pass, 69/69 complete |
| Offline ZIP inventory/checksum | Pass |

The DOM suite runs against a realistic browser-like document using JSDOM and mocked speech APIs. It does not replace testing in actual Chrome, Edge, Safari, iOS, Android, or assistive technology.

---

## 9. Known limitations / follow-up testing

1. **Clinical review:** A qualified clinician must still review every claim and medication/device statement before clinical reliance.
2. **Live updates:** Source Watch is static; there is no current-news ingestion backend.
3. **Speech:** Recognition, privacy, network dependence, and voice quality vary by browser/OS. Test under the organization’s actual browser policy.
4. **Physical devices:** Test iOS Add to Home Screen, Android install, microphone permissions, actual pedal hardware, and background speech behavior.
5. **Assistive technology:** Perform manual VoiceOver, TalkBack, NVDA/JAWS, keyboard-only, zoom, and high-contrast-mode testing.
6. **Offline browser test:** Confirm service-worker install/update/offline behavior in a real browser after each deployment.
7. **Editorial workflow:** User suggestions remain local; there is no authenticated review backend or audit-log server.
8. **Citation access:** Some sources require internet, subscriptions, or anti-bot/browser access.
9. **Jurisdiction:** Medication, privacy, advertising, and device rules vary by location.
10. **No PHI:** The app is not designed to store patient-identifiable information.

---

## 10. Release checklist

- [x] App and documentation updated.
- [x] Complete agent specification updated.
- [x] Automated tests pass.
- [x] Accessibility semantics and focus behavior improved.
- [x] PWA assets and update strategy improved.
- [x] Offline ZIP created and validated.
- [ ] Independent clinician approval for production clinical reliance.
- [ ] Manual real-browser/device/PWA/screen-reader checks by the owner’s deployment team.

---

## 11. Deployment record

The release is intended for the `main` branch of `successpartner10/endo`, served by GitHub Pages at:

https://successpartner10.github.io/endo/

The final commit identifier and live HTTP verification are recorded in the release/push history.
