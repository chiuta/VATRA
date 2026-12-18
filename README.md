# VATRA — The Survival Encyclopedia

**English** · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Version:** 2.3.5 · **Last updated:** 2026-11-30

**Status:** stable · **Offline:** complete

Interface languages: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

**Live / demo:** https://chiuta.github.io/VATRA/

![VATRA — screenshot](screenshot.en.png)

A survival guide in a single HTML file (`index.html`), in 8 languages: ~21 sections (water, fire, shelter, food, knots, first aid, signalling, navigation without GPS, weather, environments, disasters, dangerous fauna, resources for Romania), an interactive emergency kit, calculators (water, calories, hypothermia/hyperthermia, azimuth), a compass, a glossary and a knowledge quiz.

**Languages:** all the guide sections, the glossary and the knowledge quiz are available in the 8 languages; official proper names (Salvamont, RO-ALERT, etc.), Morse symbols, numbers/codes and Latin scientific names remain as they are. The translations are automatic and not verified by native speakers; **the first-aid content (CPR, bleeding/tourniquet, hypothermia, hyperthermia, burns, snake/tick bites, shock), the water purification doses (iodine, chlorine, SODIS), the edible plants/mushrooms and the edibility test, and the Romanian legal rules and emergency numbers (112, SMS 113, Salvamont, RO-ALERT) need specialist review**; they are faithful translations with no advice added. The current quiz question is refreshed only at the next question after a language change.

**General educational content; it does not replace a certified first-aid or survival course, the local rescue team or specialist medical assessment.** In an emergency, in Romania, call 112. The information in the guide (including figures, contact numbers, data on fauna or legislation) may become outdated; check the official sources. The calculators are indicative.

## Usage
Search the whole guide from the field in the sidebar (shortcut `/`).
Open `index.html` in a browser (or the version published through GitHub Pages); it works offline. "Night"/"Day" theme in the sidebar (the choice is remembered). The kit checkmarks, your own notes, the quiz progress and the theme are saved automatically, locally in the browser (`localStorage`, key `vatra:v1`); you can delete them from the sidebar ("Delete data saved in the browser") or export/import them as a file.

## New features (v1.1.0, 14 October 2026)

No new learning features in this version: **spaced repetition already exists** (§19 Knowledge quiz, "Mode: Spaced repetition", with progress export/import) and was not duplicated. The only addition is the kit below.

### Transparency and backup (fff-kit)

A click (or Enter) on the displayed version (`v 1.1.0 · 2026-10-14`) opens the "Transparency" window: the declared network hosts (0 external requests), the local storage keys with sizes, the APIs used, the size and SHA-256 of the file (with a checker for a downloaded file) and the **backup** of the app's data to a `.fff.json` file (optionally encrypted with a password, AES-GCM 256 / PBKDF2; the password cannot be recovered), import with confirmation and deletion of the app's data. The kit (`fff-kit`, modules: core, label, bundle) is pasted into `index.html`, makes no network requests and does not change existing data; without it the app works the same. The kit's backup covers the app's optional storage key (if you enabled keeping data on the device), not the quiz progress, which is exported through "Export progress". The kit's texts are in 8 languages (ro, en, fr, it, es, pt, hu, de); **the fr/it/es/pt/hu/de translations are automatic and not verified by native speakers**. The app's own interface and content are also available in the 8 languages (see the language note near the top); the content translations are automatic and not verified by native speakers.

## New features (v2.0.0, 26 October 2026)

- **§21 Personal plan**: choose the environment (the 7 from §13), the season and the gear you carry; the guide orders priorities by the Rule of 3 (§3), shows what you have and what is missing, and points to the right pages (§4–§11). Base texts come from the guide's existing paragraphs; no new medical data or figures were added. Educational material only - it does not replace training, and the "call 112" warning stays visible.
- **Printable emergency note** (contacts, medical info, route and return time): stays in the browser only, is part of the full backup and prints together with the plan. **Quick test** of 5 questions from the existing quiz.
- No new network access; storage keys unchanged (plan and note live in `vatra:v1`).

## Data and privacy
Verified by audit: the page makes no network requests (0 requests on load, no `fetch`/CDN/external fonts) and sends nothing anywhere; the only storage is local `localStorage` (key `vatra:v1`, with the kit checkmarks, notes, quiz progress and theme), as private as the file itself. Geolocation (the button in the azimuth calculator) is used only on request, locally. External links (Salvamont, RO-ALERT, the Red Cross, etc.) open only on click. It has a strict CSP policy (meta): no network connections (`connect-src 'none'`), script allowed only by SHA-256 hash (no `unsafe-inline` for script), inline styles.

## Limitations
- Sources are only partially cited (no detailed bibliographic references); the bear population estimate now has a source (AGERPRES, 10 April 2025); the legislation on intervention regarding bears changes often (GEO 60/2025 and the subsequent law) and is not cited article by article: check legislatie.just.ro.
- The edibility test and the first-aid procedures are general summaries, not medical protocols.

## License

Apache-2.0 — see the `LICENSE` file. © 2026 Alexandru-Ionuț Chiuță (Alexio). Any third-party libraries included in the file keep their own licenses.

The "Report an error" link (GitHub) now points to `chiuta/vatra`. The medical/survival guidance (including the universal edibility test, marked "plants only, last resort") remains the author's content, with the disclaimer on the page and above.

Audit: 2026-10-10

## Pocket card and install (v2.1.0)

The **Print the pocket card** button (sidebar) prints a single pocket card (A4, cut along the dotted line) with the Rule of 3, the order of decisions, signals and the 112 call script, in the selected language; the rest of the guide is not printed. The texts come from the guide, so they stay in sync. **Installing as an app (PWA):** the manifest and service worker already existed; an **Install as an app** button now appears when the browser offers it, otherwise a text hint (works only from the published https page, not from a local file). An inline (blob) manifest was not used: it would require relaxing `manifest-src`.

## Pocket card with your own details (2.2.0)

If you filled in the **emergency note** (name, contacts, medical details, route, vehicle) and/or generated the **plan** in the app, the pocket card adds a block "My details (filled in by you in VATRA; not part of the guide)" when printing: the filled fields and the plan summary (environment, season, ticked gear). The block is emptied after printing (`afterprint`); the data stay in the app only, as before, and are sent nowhere. Your text is escaped (not interpreted as HTML). With nothing filled in, the card is identical to 2.1.

**Unchanged and why:** the "inline" (blob) PWA manifest was NOT done: `manifest.webmanifest` and `sw.js` already exist, and an inline manifest would require relaxing `manifest-src` in the CSP. The map and the kit are not on the card. The A4 fit was checked with `print` media emulation, not with a real printer. The new label in fr/it/es/pt/de/hu is a machine translation.

## History / Changelog

### 2.2.0 — 2026-10-27
- The pocket card optionally includes the user's emergency note and plan summary.

- **2.1.0 — 2026-10-27:** printable pocket card (CSS `@media print`) and PWA install button; Status/Offline lines; CHANGELOG.md (previous: v2.0.0).

### 1.3.10 — 2026-10-23
- Heat index: now follows the full NWS algorithm (simple formula first, Rothfusz regression only when it reaches 80 °F, plus the two documented corrections for very low and very high humidity); before, values near the 27 °C threshold and at humidity < 13 % or > 85 % were slightly off.
- Personal notes: at most 500 notes (restore, import and manual add), so a hostile file or backup cannot freeze the page or fill the storage.
- On touch screens (`pointer: coarse`) the menu, theme and language controls have a 44 px touch target.

### 1.3.9 — 2026-10-23
- fff-kit 1.2.0: the “reset checklist” confirmation now uses the kit's shared accessible dialog (FFF.dialog); the application's own copy of the dialog code (including its native `confirm` fallback) was removed. Behavior and translations are unchanged.

### 1.3.7 — 2026-10-22
- fff-kit 1.1.4: touch targets and minimum text size; touch targets/text fixed

### 1.3.6 — 2026-10-22
- Accessibility: the search field now shows a clear focus ring (contrast of at least 3:1) in both the night and day themes.

### 1.3.5 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600,000 iterations, anti-clickjacking protection.

### 1.3.4 — 2026-10-22
- The checklist-reset confirmation is a translated modal dialog instead of the browser confirm().
- Accessibility: the four import file fields (backup, checklist, review progress, notes) have names announced by screen readers.
- Mobile: text is at least 12 px and buttons and fields have larger touch targets on narrow screens.

### 1.3.3 — 2026-10-22
- in the Romanian interface, glossary terms, knots and quiz options that were left in English (sunk cost, debris hut, clove hitch, rolling hitch, bear spray, lean-to, PLB etc.) now have Romanian names with the English term in parentheses; "Home" in the Italian navigation is now "Inizio".

### 1.3.2 — 2026-10-22
- Meta description and the description in the fff-kit transparency panel now follow the interface language (previously Romanian only).

### 1.3.1 — 2026-10-19
- The whole guide, the glossary and the quiz are translated into en, fr, it, es, pt, de, hu (the file grows to about 1.5 MB); the interface is no longer only Romanian. The medical/survival content needs specialist review.

### 1.2.0 — 2026-10-19
- New: in the "Azimuth & distance" calculator, the link "↗ The sky right now, in Bolta" (position from the fields, rounded to ~1 km; opens in a new tab; history warning).

### 1.1.0 — 2026-10-14
- fff-kit: the "Transparency" window (click on the version) and unified `.fff.json` backup. The content and the spaced repetition did not change.

### 1.0.4 — 2026-10-12
- The version and the date of the last update are displayed in the app (sidebar).

### 1.0.3 — 11 October 2026 (round 7)
- New: search across the whole guide (field in the sidebar, shortcut `/`; diacritic-insensitive, results with a snippet and a jump to the passage found).
- Fixed: on sections other than Home the page had no level-1 heading (axe-core `page-has-heading-one`); now the "VATRA" header in the sidebar becomes a level-1 heading outside the Home page.

### 1.0.2 — 11 October 2026 (round 6)
- Added: automatic local saving of the kit, notes, quiz progress and theme (with a delete button); CSP with `script-src` by hash.

### 1.0.1 — 11 October 2026
- Fixed: the hero title no longer shows random characters during the animation (reveal effect; the final text is always in the page).
- Fixed: accessibility: the mobile header is `<header>`, the footer headings are h3 (correct order); 0 axe-core violations at 1280 and 360 px.
- Added: strict CSP policy; version 1.0.1 displayed in the sidebar.
- Updated: bear data verified on 11.10.2026 (source: AGERPRES, 10.04.2025); the wording about legislation no longer asserts an unverified change from May 2026. Sources verified on 11.10.2026.

