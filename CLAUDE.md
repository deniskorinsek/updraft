# Updraft-Web — instructions for Claude Code

Promo website for the UPDRAFT Android game: landing page, privacy policy, terms of use and support/FAQ, in English and Slovenian. A static site for GitHub Pages: plain HTML, CSS and JavaScript. No framework, no bundler, no npm, no build step, no tracking. **Edit the files in this folder directly; they are the source.** The generator scripts used for v1.0–v1.2 are not part of the repo and are not needed. `../Claude outputs/Updraft-Web_v1.2.zip` is an older copy: ignore it.

Everything in this folder is published (GitHub Pages serves every file, this one included). Keep secrets, private notes, test scripts and `node_modules` out of it; put tooling outside the repo, e.g. `../web-tools/`.

## Repository and deployment

- Own git repo: `github.com/deniskorinsek/updraft` (public, because free GitHub Pages needs a public repo), branch `main`. The "no git" rule in `../CLAUDE.md` applies to the Android project only.
- GitHub Pages: deploy from branch `main`, folder `/ (root)` → **https://deniskorinsek.github.io/updraft/**. Every push to `main` republishes within about a minute.
- Pages status: `~/bin/gh api repos/deniskorinsek/updraft/pages --jq '.status, .html_url'` (expect `built`). If Pages is not enabled: `~/bin/gh api --method POST repos/deniskorinsek/updraft/pages -f "source[branch]=main" -f "source[path]=/"`.
- Git and gh are authenticated machine-wide (macOS Keychain; `~/bin/gh` is logged in as deniskorinsek). Never ask for tokens. Never write tokens, keystores, service-account keys or `.env` files into the repo. Keep `.gitignore`.

## Files

| Path | Contents |
|---|---|
| `index.html` | landing page: inline icon sprite, nav with scroll-progress feather, `#hero` (playable feather), `#how` (+ wind trail), `#flyers`, `#worlds` (+ sticky `#journey`), `#winter` = the Christmas season (pre-rendered village + sleigh + snow canvas), `#daily` (+ screen marquee), `#privacy` strip, `#download` (button, QR, store link), sticky CTA on phones, footer |
| `privacy.html`, `terms.html`, `support.html` | EN and SL as two blocks: `<div data-lang="en">` and `<div data-lang="sl" hidden>`; SL heading ids end in `-sl` so each block's table of contents works |
| `404.html` | not-found page; fixes the base path for the `/updraft/` project URL at runtime |
| `css/site.css` | all styles, in this order: tokens (`:root`) → base → buttons → nav → hero → scroll reveal → sections → inner pages → motion layer → reduced motion (last block) |
| `js/config.js` | Play Store URL, optional official badge image (keep it empty while the buttons say "coming soon"), support e-mail, default language |
| `js/strings.js` | all landing-page copy: `window.UPDRAFT_STRINGS = { en: {…}, sl: {…} }` |
| `js/biomes.js` | biome list for the Worlds section (from `../design/specs/biomes.json`; the Paper Plane's Paper Sky, world `paper`, from `../updraft-android/art/generated/biomes.json`, names = the game's `biome_*` strings) |
| `js/site.js` | all behaviour, one IIFE (map below) |
| `assets/` | `brand/` (logo, icons, `og.jpg`, `qr-play.svg`), `flyers/` + `skins/` (the Paper Plane's `paperplane_*.svg`: generated from the game's code-drawn dart, `PaperPlaneArt` / `PlaneView`, DEC-241 / DEC-259), `world/` (clouds incl. the cut-paper `cloud_paper_*.svg`, stars, `village_sleigh.svg`), `biomes/` (SVG reference, 1x WebP for the no-JS grid, `@2x.webp` for the journey phone, `village_scene@2x.webp`), `screens/` (real app screens, 520 px WebP, from `../distribution/captures/` via `../web-tools/make_site_assets.py`), `fonts/` (Cormorant Garamond + Jost, OFL), `icons.svg` |
| `README.md` | human docs: publishing, go-live checklist, editing copy |

`site.js`, top to bottom: config wiring → scroll hub (`onMeasure`, `onFrame`, one rAF per scroll) → i18n (`t()`, `fmt()`, `applyLang()`; fires the `updraft:lang` event) → nav (solid on scroll, mobile menu) → nav progress feather → sticky CTA (phones) → reveal (`.rv` gets `.in`) and `whenVisible()` → hero engine `initHero()` (canvas wind particles, feather physics, skins, microphone, altitude and sky, toast) → motion layer (`splitWords`, `pxMeasure`/`pxUpdate`, `initTrail`, marquee) → flyer card tilt → `initJourney()` → `initSnow()` → first `scTick()`.

## Christmas season (added 25 Nov 2026)

- `html.xmas` is set by the inline script in `<head>` from the visitor's local date, 25 November – 6 January (same window as the game). `?christmas=1` / `?christmas=0` force it on or off for previews and checks.
- In season: the hero shows the red ribbon (`xmas.ribbon`) and light snow (`#hero-snow`, the same `initSnow()` as the village; one still frame with reduced motion); `#winter` shows the "Now in the sky" chip (`winter.now`); the marquee shows the Christmas Home screen (`figure.xmas-only`). Out of season none of it renders (CSS `display: none`), and `#winter` still describes the yearly season.
- The app icon on every page and in the manifest is "Sunset Glide" (DEC-155): `assets/brand/icon-512.png`, `icon-192.png`, `favicon-32.png`, `apple-touch-icon.png`; `og.jpg` is the store feature graphic. Regenerate them and the marquee screens with `../web-tools/make_site_assets.py` (Pillow; see its header) when the store art changes.

## Rules

- **Copy lives in three places**: the English fallback in the HTML (`data-i18n="key"` replaces innerHTML; `data-i18n-attr="aria-label:key;alt:key2"` sets attributes) and the `en` and `sl` entries in `js/strings.js`. Change all three. Both languages keep the same keys.
- **Facts must match the game.** Sources: the GDD (`../documentation/UPDRAFT_Master_Game_Design_Physics_Art_Marketing_v7.md`, content v9: Part I and the §504 decisions) and the Android project. Claims on the site today:
  - free to play; on Google Play (`storeLive: true` in `js/config.js`: the buttons say "Get it on Google Play" and open the listing — until production it opens only for testers);
  - **from 1.4.0 (DEC-268):** no banner ads and never an ad during a flight; a short interstitial may show between some flights, before the results (not in the first 3 flights of an install, at most every 2nd flight, ≥ 75 s apart, ≤ 10 a day, never before a new record's results — GDD §493.5), and **any purchase removes those for good** ("No ads between flights" 2.99 € or any other product); rewarded ads optional (revive, double reward, Daily Bonus, free Stardust, try a style, an extra reroll of a daily goal — DEC-160) and capped at 20 a day (`ads.rewardedDailyCap`); ad content limited to the G rating;
  - in the EEA, the UK and Switzerland every ad request is tagged as under the age of digital consent, so ads are never personalised and no consent form is shown (`ads.underAgeOfConsentAll`, legal review L-07 option A);
  - **from the first release built with the Firebase configuration (DEC-269):** anonymous gameplay statistics through Google Analytics for Firebase — only outside the EEA / UK / CH and only while the player's "Share anonymous gameplay stats" switch is on; a random installation id, game events, app version, device model, OS version, language, country; never audio, the advertising id or personal data; kept 2 months (GDD §494.3). No crash-reporting SDK; crashes only through Google Play Android vitals (DEC-140);
  - no Google Play Games in V1: no leaderboards, achievements or cloud save on the site (legal review L-15);
  - small, fair shop: skins (since 1.1.7 every skin is a character with its own physics — strengths and weaknesses, never simply stronger; the Daily Challenge flies the classic flyer; DEC-182), trails and Zefi's outfits (looks only), packs incl. UPDRAFT Complete, Stardust packs, and the Bubble / Snowflake / Paper Plane for 0.99 € each (they also unlock by playing; DEC-161, DEC-171, DEC-172, DEC-259); no loot boxes, no timers; the currency is **Stardust** (SL "zvezdni prah"), never "Wind Dust" — earned by playing and also sold (terms say so);
  - flyer levels (DEC-235, DEC-238; from versionCode 25): every reached goal of a flyer's story is a level and a talent point; some levels bring a reward; the Bubble opens at Feather level 12, the Snowflake at Bubble level 12 and the Paper Plane at Feather level 20 (`sky.levelUnlocks`; each also for 0.99 €); talents are sidegrades (a strength and a weakness, never simply stronger) and the Daily Challenge flies without them. The three small daily tasks are **Daily goals** (SL "dnevni cilji"), never "tonight's stars"; SL "level" = "raven"; since DEC-239 each flyer's story (its 10 constellations) lives on its flyer screen — there is no separate "Sky" screen and no star count, so the site never promises "fill your sky" or "30 constellations" as a counter;
  - four future flyers are teased in the game as "coming soon" (DEC-172; the Paper Plane was the fifth and arrived in 1.3, DEC-259) — the site doesn't promise them or any date;
  - microphone analysed on the device, never recorded, stored or sent;
  - the Christmas season (DEC-154): every year 25 November – 6 January (the game's `events.christmasSeason*`) — snow in every world, Santa's sleigh on Home, carols with sleigh bells in the menus, Zefi's Santa hat (the hero is Zefi since DEC-165, never "Kit"), the Snowflake lent to every player as a **limited edition** — the free time is what's limited, it can be kept from the shop (DEC-171; never call the Snowflake itself limited); the Winter Winds event (event track, event leaderboard) is post-launch and not on the site;
  - version 1.1 (DEC-168 … DEC-171): each world is climbed **stage by stage** (6 + 4 + 5 = fifteen stages, "2 · Forest"), Star Gates lead into each new sky, a stage star on the first visit; new elements higher up (dandelion seeds, kites, pulsars, moth swarms, aurora ribbons); `js/biomes.js` altitudes = the game's stage starts (`world.biomeStarts*`);
  - version 1.3.1 (game DEC-265, controls): a hold lifts and a tap fires a Gust whatever the input mode ("Touch" in Settings only keeps the microphone off), a dragging finger steers (the flyer follows it), the tilt takes the hold at lift-off as neutral — `support.html` (two answers, EN + SL) and `how.note` say so; **publish these with the 1.3.1 release, not before**;
  - version 1.3 "Paper Plane" (DEC-259): the fourth flyer, the **Paper Plane** (SL "Papirnato letalo"), "The Daredevil" (SL "Drznež"): speed is lift (blow harder = faster = higher), let go and it stalls and dives, rain soaks the paper, a hit creases it; its story *Airmail* (a child's letter to Grandma across the sea); six papers (Classic, Newsprint, Ruled Notebook, Old Map, Washi, Gold Foil); its world **Paper Sky** (SL "Papirnato nebo") in six stages — Windowsill 0, Paper Rooftops 1,200, Clock Tower 2,550, Kite & Lantern Festival 4,500, Storm Front 8,400, Paper Moon 13,800 m (`world.biomeStartsPaper`; twice as long since DEC-263, finish 18,000 m) — so four worlds, 6 + 4 + 5 + 6 = **twenty-one stages**;
  - the game in 10 languages (DEC-163);
  - publisher: Denis Korinšek, an individual developer who acts as a trader on Google Play (since 2026-11-25; terms and privacy say so since 8 December 2026), Slovenia; support e-mail `korinsekdenis@gmail.com`;
  - minimum Android version = `minSdk` in `../updraft-android/gradle/libs.versions.toml` (29 = Android 10, DEC-19).

  When the game changes, update the site.
- **Visuals** come from the design package (`../design/`). Colour and type tokens come from `design/tokens/design-tokens.json`. Replace assets from a newer package instead of editing them by hand. `design/` and `documentation/` are read-only for website work.
- **Paths stay relative** (the site lives under `/updraft/`). Use absolute URLs only in the canonical and `og:` tags.
- **Motion hooks**:
  - `data-px="k"` is parallax: the element moves at (1 − k)× the scroll speed (k > 0 is farther, k < 0 is closer).
  - `data-pxx` adds sideways drift; `data-pxmax` clamps the offset (px).
  - Positions are cached in `pxMeasure()` (an `onMeasure` handler) and re-measured on resize, load, fonts ready, language change and body resize.
  - Hero clouds use `data-climb` (the camera climb of the hero game), not `data-px`.
  - `h2.split` headings are split into word spans and rise when their `.rv` parent gets `.in`.
- **Reduced motion**: every animation needs a still final state. Use the CSS block at the end of `site.css` and the `reduced` flag in `site.js`.
- **App ID** is `com.updraft` (owner decision 16 Nov 2026; it cannot change after the first Play upload). If the store URL ever changes, update:
  - `js/config.js → playUrl`;
  - every Play link in the HTML (`grep -n "details?id=" *.html`);
  - the QR code (regenerate it as described in README, outside the repo, and check that it decodes).

## Check after every change

1. Preview: `python3 -m http.server 8000` → http://localhost:8000/ (the microphone demo needs localhost or HTTPS).
2. Check widths 1440, 1280, 768 and 390, in EN and SL. The header toggle saves the language in localStorage `updraft-lang`, which wins over `#sl` in the URL and over the browser language. Also check `privacy.html`, `terms.html`, `support.html` and `404.html`.
3. No console errors, no failed requests, no horizontal scroll (`scrollWidth === clientWidth`).
4. With reduced motion on, the page is still and complete.
5. Hero:
   - steer with the pointer;
   - hold or press Space to blow, tap for a Gust;
   - switch skins;
   - the altitude climbs;
   - a toast with the Play button appears after a flight above 300 m.
6. Commit, `git push`, then check the live URL.

## Performance

Scrolling was measured and tuned on 14 Oct 2026 (see `../web-tools/`, outside the repo: `scrollbench.py` scrolls the page at a fixed speed in Playwright Chromium and records rAF frame intervals, long tasks, CDP metrics and a trace with dropped compositor frames; `shots.py` takes before/after section screenshots; `results/*.json` keeps every run). Rules that came out of it:

- **No `backdrop-filter`** except on `.nav.is-solid` under `@media (hover: hover)`. Glass surfaces are semi-opaque colours.
- **No `mix-blend-mode`.** The hero light leaks are four discs painted into one `.leaks` layer.
- **One scroll loop.** Every scroll-driven effect registers `onMeasure(fn)` (layout reads, cached) and `onFrame(fn)` (writes only: transform, opacity, classes) with the scroll hub at the top of `site.js`. Never add a second `scroll` listener or read layout in a frame handler. Measures re-run on resize, load, fonts ready, `updraft:lang` and when the body resizes.
- **Finite decorative animations** in the hero (shimmer and sheen run 3 times); the button glow fades a pseudo-element's shadow. Infinite animations must only touch transform or opacity.
- **Pre-rendered heavy art**: the winter village is `assets/biomes/village_scene@2x.webp` with the sleigh as `assets/world/village_sleigh.svg` moved by a transform (`cqw` units; without container-query support it stays still). The journey phone shows `assets/biomes/<id>@2x.webp` (from `../design/reference/biomes/*.png`, quality 80; the six Paper Sky screens `windowsill` … `papermoon` are composed from the game's cut-paper layers in `../updraft-android/art/generated/png` over each stage's sky stops — no design reference exists yet) and waits for `img.decode()` before the crossfade. The 1x `.webp` files serve the no-JS grid; the biome `.svg` files are kept for reference only.
- Canvas DPR caps: hero 1.25 (1 under 700 px wide), snow 1.5. The hero loop stops below 25 % visibility. Canvases are resized only when their size really changes (phones fire `resize` when the address bar moves, and resizing clears a canvas). A half-rate hero loop while scrolling was tried and removed: the particles stuttered.
- **Fast-scroll flicker** (fixed 14 Oct 2026, found in WebKit with `../web-tools/wkflick.py`): the Worlds sky colours are registered with `@property` and transition, so a fast scroll eases the background instead of strobing it through every biome; the journey phone crossfades at most every 600 ms and skips the biomes in between, and its caption follows the image shown; the marquee's scroll-linked drift is capped per frame. Keep any per-section colour change transitioned the same way.
- Tried and rejected: pausing CSS animations in off-screen sections (`animation-play-state`) caused layer churn and more dropped frames on desktop.

To re-measure: `cd ../web-tools && ./venv/bin/python scrollbench.py --label <name>` (add `--headed` for the real GPU), then compare with `results/baseline.json` / `results/gpu-baseline.json`.

## Open work (handover, 14 Oct 2026)

### Before launch (owner and legal) — updated 16 Nov 2026 after the legal review
- Privacy policy, terms and footer legal notice were rewritten from the legal review (`privacy.html`, `terms.html`, every footer). Still open, marked in HTML comments (`grep -n "TODO" *.html`):
  - `TODO owner`: postal address (L-16) in privacy, terms and every footer; the developer name shown on Google Play (L-02); the 24-month retention for support e-mails;
  - `TODO lawyer`: the legal bases for ads under option A, the right-of-withdrawal sentence (L-11), and the whole `terms.html` draft (L-03).
- 25 Nov 2026: `#how` got the promo video (`.how-video`: a 9:16 card + line, `assets/video/`; loads only when scrolled into view, plays muted at ≥ 40 % visible, pauses when out of view, the Christmas cut when `html.xmas`, native controls and no autoplay with reduced motion; a "Sound on / off" button, strings `how.video.*` EN + SL) and fresher How copy (Star Gate, "Ride the light", star chains instead of wind rings / combos / Wind Energy; SL "Ne želiš pihati?"). Local `python3 -m http.server` doesn't serve byte ranges well — a reset on the first video request there is harmless; GitHub Pages is fine.
- Keep `privacy.html` in line with the Play Data safety form; when an SDK is added (analytics, crash reporting, Play Games), update the policy in the same release. 25 Nov 2026: added the Play in-app review card ("Ratings", EN + SL) and the share text's plain Google Play link; "Last updated 25 November 2026" (`js/strings.js` `page.privacy.meta`). 29 Nov 2026: the microphone is also open on the in-app Breath check screen and the Breath check report (phone model, Android version, app version, microphone numbers; never audio) is listed under "Messages you send us" (EN + SL, DEC-173); "Last updated 29 November 2026".
- SEO (29–30 Nov 2026, DEC-174, DEC-175): `<title>` / meta description in `index.html` **and** `js/strings.js` (`meta.title`, `meta.description`, EN + SL — `site.js` swaps them per language), Open Graph and the JSON-LD `VideoGame` block follow the Play **evergreen** title "UPDRAFT: Blow & Play Mic Game" (SL "Pihni, igraj, poleti"; the Play listing shows a Christmas title from 25 Nov to 6 Jan, the site doesn't switch); keep them in step when the store title changes. Keywords: blow game, blow and play, mic / microphone game, breath game, Christmas / winter game. Not "blowing game" (Play corrects it to "bowling"). At launch add the Play URL to the JSON-LD (`installUrl`).
- The privacy URL is already set in the app (`PRIVACY_POLICY_URL` in `MetaInfoComponents.kt`); the terms URL `https://deniskorinsek.github.io/updraft/terms.html` still has to go into the app's About → terms row and the Play Console (trader status, L-03) — Android work, not this repo.
- `404.html` has no footer (no legal notice or terms link); add one if needed, with paths fixed through `window.__base`.
- 17 Dec 2026, the Paper Plane (1.3, DEC-259): fourth flyer card (`.flyer.is-paperplane`, the flyers grid is 2 × 2 on desktop), the Paper Sky tab (`data-world="paper"`), copy in EN + SL. Its art is generated, like the game's (pending Design review there, `../LAUNCH_CHECKLIST.md`): `assets/flyers/paperplane_classic.svg` + six `assets/skins/paperplane_*.svg` (the classic's coral / blue airmail band is site-only), `assets/world/cloud_paper_0[12].svg`, the Paper Sky screens in `assets/biomes/`. Replace them when Design delivers; refresh the marquee with a Paper Plane screen once captures exist.
- Optional: the official Google Play badge (after launch) and a custom domain (`CNAME`); see README.

Remove items here when they are done.
