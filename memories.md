# Memories — what has been done & lessons learned

> Read this file before starting new work. When you finish something worth remembering, append an entry at the end.
> Template: `## YYYY-MM-DD — What was done` → **What**, **Decisions**, **Lessons / bugs hit**.

## Current state — read first (updated 2026-12-14)

> This section is the source of truth. The chronological log below is history; older entries (pixel-art room, gold/teal "classic page", Skip button, "10 games") are partly outdated — if they disagree with this section or the code, trust this section and the code.

### Site & deploy
- Live: https://www.linhnguyen.cloud/ (custom domain; https://taishi90.github.io/portfolio/ redirects there). Repo: github.com/Taishi90/portfolio (public).
- GitHub Pages via `.github/workflows/deploy.yml` on every push to `main`; `vite.config.js` has `base: './'`.
- The OWNER pushes with GitHub Desktop (the git CLI on this Mac has no GitHub credentials). Claude commits but NEVER pushes.
- After the owner says "pushed": check the Actions run via `api.github.com` (`repos/Taishi90/portfolio/actions/runs`) and grep the live JS bundle on the domain for the new text.
- Commit only files related to the change. `AGENTS.md` and `PORTFOLIO_RESTYLE.md` are the owner's untracked files — never commit them (the repo is public).

### What the site is
- Two modes, switched by the fixed "Game | Portfolio" switch (`#mode-switch`, in `index.html`):
  - Game: Phaser room game with a door-opening intro (`IntroScene`, `RoomScene` in `src/scenes/`); `src/art.js` draws all art in code (casual mobile-game style). 4 objects open an in-game info panel (`#panel`).
  - Portfolio: page `#classic` built in `src/ui.js` (`renderClassic()`), "toy diorama / claymorphism" style.
- Day/night follows the viewer's local time (6:00–18:00 = day) via `isDaytime()` in `src/view.js`; test with `?sky=day` or `?sky=night`. It drives the intro sky, room window, portfolio theme (`<html data-theme="day|night">`), game UI and transition tiles.
- Pixel-tile transition between modes (`switchMode()` in `ui.js`); returning to the game replays the intro.
- **Start page = Portfolio** (since 2026-12-04). `/#game` opens the game directly; old `#classic` and section links (`#projects`…) open the Portfolio. The address bar shows `#game` in the game and a clean URL in the Portfolio.

### Where content lives (the owner edits these, not code)
- `src/content.js`:
  - `PROFILE`: name "Linh Nguyen", role "Game Development Lead", `cv` link, `about` paragraphs, `projects` array, `contact`.
  - `STATS`: first item = years, shown as the "Lv." badge; then "Studio games" (projects without `personal`, 10) and "Personal games" (`personal: true`, 2), both computed from the data; then Unity.
- `skill.md`: skill groups (`## Group` / `- skill`), read by both game and portfolio.
- `src/projectDetails.js`: full description + 4 screenshots per project id (`DETAILS[id]`).
- Assets: `public/assets/projects/<id>.webp` (192px icon) and `public/assets/projects/<id>/1.webp…4.webp` (720px tall).
- Project fields: `id`, `name`, `desc`, `tags`, `link`, `image`, optional `personal: true` (shows a "Personal project" badge on the island, list row, popup and in-game panel). The first project is the featured island.

### How to add a project (checklist)
1. Get name, short desc, full desc, genre, icon and screenshots from the store page with `curl` (NOT Python urllib — no SSL certs on this Mac).
2. Icon: `=s192-rw`; screenshots: `=h720-rw-v1` (lossy; without `-v1` Google may return a ~1 MB lossless file).
3. Check portrait vs landscape with `file`; set `COVERS` in `src/ui.js` (`'portrait'` or a landscape shot index).
4. Strip social links, support emails, terms and hashtags from descriptions; otherwise keep them verbatim.
5. Add the entry to `src/content.js` and `src/projectDetails.js`.
6. Verify map view, list view, popup with ←/→, and the in-game panel; then commit.

### Settled decisions (do not re-ask)
- Replies to the owner in Vietnamese; all code, comments, commit messages and on-site text in English.
- Keep the game, intro and switch; the portfolio restyle applies to the portfolio page only.
- No year / role / team size / platforms / "my part" / loot fields for projects (owner declined).
- Only real projects: 10 team titles + 2 personal games (Munchling, Element Match — the owner's own, at the end of the list). Tactic Manager stays featured.
- "Overload" = Overload: Online Car Shooting; "I Am Hero" = I Am Hero: AFK Teamfight; the Suga Studio games are delisted and link to the AppMagic publisher page (`SUGA_STUDIO`).
- Portfolio hero = player card (chibi avatar from the game, Lv. 10+, name, role, about, stats, View projects / Get CV / Contact). No room picture in the hero, no "LN" badge.
- The optional "pop" sound (`#sound-toggle`) is OFF by default.

### Portfolio design rules (from `PORTFOLIO_RESTYLE.md` + taste review)
- Clay tokens on `:root` with a night override `html[data-theme='night']`: `--bg --card --text --line --mint --peach --sky --lilac --sand --wood --accent --focus --radius --radius-sm --border --shadow-clay`, `--font-display` (Baloo 2), `--font-body` (Nunito). Portfolio CSS uses tokens only (no hex/rgba).
- Text contrast >= 4.5:1 day AND night; touch targets >= 44px; focus ring 3px `var(--focus)`; reduced-motion turns off bobbing/scale; no horizontal scroll at 375/768/1024/1440.
- Project popup (`#project-modal`, `role="dialog"`, `aria-modal`) has a focus trap and returns focus to the opener.
- In-game UI (panel / hint / D-pad) keeps its own dark/light glass style; portfolio-only popup styles are under `body.classic-mode`.

### Working method & gotchas
- Small steps: build (`npx vite build`), check in the browser at 375/768/1024/1440 in day and night, then commit.
- When slicing blocks out of `ui.js` with Python, search the end marker AFTER the start and assert the slice size (an empty slice once inserted text everywhere).
- Day-theme rules such as `html[data-theme='day'] #panel .chips li` are strong; new rules for the game panel may need an `html` prefix to win.
- A hidden browser pane freezes Phaser (`requestAnimationFrame`) and lazy images — not a site bug.
- AppMagic "App Page History" needs login: never log in; use the Wayback Machine CDX API for delisted store pages.

### Not yet verified / open ideas
- Not verified: real phone touch, hearing the pop sound, the OS reduced-motion setting, Safari/Firefox, screen readers, clipboard on iOS.
- Ideas offered but not done: make Munchling the featured island; `artImage('room')` exists but is unused.

## Project overview (update when the structure changes)

- Portfolio as a 2D pixel art game: **Phaser 3 + Vite**, plain JavaScript (no TypeScript, no framework).
- All content and code are in **English**; replies to the user are in Vietnamese.
- Run: `npm install` → `npm run dev` (http://localhost:5173). Build: `npm run build` → `dist/`.
- Structure:
  - `src/content.js` — ALL content (about, projects, contact). Shared by the game and the classic page.
  - `skill.md` — skills. Imported with `?raw` and parsed as `## Group` / `- skill`.
  - `src/art.js` — placeholder pixel art drawn in code (player, 4 objects, room).
  - `src/scenes/IntroScene.js` — door-opening intro shown on every load/reload, then starts RoomScene.
  - `src/scenes/RoomScene.js` — room, collisions, movement, trigger zones (the `OBJECTS` array).
  - `src/ui.js` — HTML info panel, Skip button, classic page, D-pad.
  - `src/touch.js` — D-pad button state, read by the scene every frame.
- World is 320×240, 16px tiles, `pixelArt: true`, `Scale.FIT`. The top wall is 48px tall. The canvas is `320*ZOOM × 240*ZOOM` and every scene calls `setupCamera()` (src/view.js) — all game coordinates stay in 320×240 world pixels.
  - `src/view.js` — `ZOOM`, `FONT` (Nunito), `setupCamera()`, `crispText()` for ALL in-game text.

## 2026-10-19 — Built the first full version

**What**
1. Vite + Phaser 3 skeleton (its own commit).
2. Room + player + 4 objects: framed portrait = About, computer desk = Projects, bookshelf = Skills, mailbox = Contact.
3. Touch D-pad, Skip button → classic page, links `#classic` / `#about|#projects|#skills|#contact`.

**Decisions**
- Text/info is shown as **HTML over the canvas**, not drawn in Phaser → crisp text, scrollable, clickable links, proper diacritics.
- The info panel **opens automatically when entering a zone** and closes when leaving; closing it with × keeps it closed until the next visit.
- Placeholder art **drawn in code** instead of downloading itch.io assets → runs immediately, no license worries. To swap in real art: see README.
- A single content source (`content.js` + `skill.md`) for both the game and the classic page.
- Phone portrait: game on top, panel in the middle, D-pad at the bottom (panel never covers the room, you can keep walking while reading).

**Lessons / bugs hit**
- Vite reported **500 "Failed to resolve import"** while new files were being created → transient (file did not exist yet when HMR ran). Reloading fixes it.
- Phaser labels looked jagged because of `pixelArt: true` → (superseded 2026-10-22, see "Readable game text").
- Phaser starts its loop **right after** the `ready` event → to `game.loop.sleep()` at startup, wait one tick with `setTimeout`.
- Automated testing: synthetic `KeyboardEvent`s have no `keyCode`, so Phaser ignores them → test movement by firing `pointerdown/pointerup` on the `#dpad` buttons, or move the player with `game.scene.keys.Room.player.body.reset(x, y)` (`window.game` only exists under `npm run dev`).
- When the browser tab is hidden, `requestAnimationFrame` does not run → `game.loop.frame` stays at 0. The tab must be visible to test.
- The **phone landscape** layout is not verified yet (the emulator does not enable touch in landscape) → try it on a real device.

## 2026-10-19 — Switched everything to English

**What** — Translated all UI text, content, `skill.md`, code comments, README, CLAUDE.md and this file to English.
**Decisions** — Section titles are now About / Projects / Skills / Contact; `<html lang="en">`. Replies to the user stay in Vietnamese.

## 2026-10-19 — Rug message

**What** — "From Pixel / To Picture" fades in inside the red rug while the player stands on it (`checkRug()` in RoomScene; rug size is `RUG` in `art.js`, shared by drawing and the trigger zone).
**Decisions** — Text depth 1 so the player walks over it. The player spawns on the rug but the message stays hidden at start (`onRug = true` initially); it only appears from the second time the player steps on the rug.

## 2026-10-21 — Real projects from Google Play

**What** — Replaced the sample projects with 7 released games (Tactic Manager, Garden Guardians TD, Pop Clover, Dunk Beetle, Bomber Wasp, Winged Survivors Rush, SwatzZapz), in the order the user gave. Each is a block: icon, name (links to Google Play), short description, genre tags.
**Decisions**
- Name = Play Store title, desc = Play Store short description (`<meta name="description">`), tags = Play Store genre. Field `tech` was renamed to `tags`.
- Icons are stored locally in `public/assets/projects/<slug>.webp` (192px), referenced via `icon('<slug>')` in `content.js` — no dependency on Google links.
- To fetch a new icon: `curl -o <slug>.webp "https://play-lh.googleusercontent.com/<id>=s192-rw"` (`=s<size>` resizes, `-rw` returns WebP). The `<id>` comes from the Play page's `og:image`.
**Lessons / bugs hit**
- To scrape several Play pages at once: open one Play page in the browser, then `fetch('/store/apps/details?id=...&hl=en')` from it (same origin) and regex the `<meta>` tags. `DOMParser` is blocked there (TrustedHTML).

## 2026-10-21 — Suga Studio games (delisted)

**What** — Added I Am Hero, Overload: Online Car Shooting, Overleague after the 7 Google Play games.
- "I Am Hero" = **I Am Hero: AFK Teamfight** (iOS/iPad 1499340388, 2020, idle RPG + auto chess), NOT "I Am Hero: Superheroes Epic Battles" (Android com.HoGa.IAmHero, 2019) — corrected 2026-10-22 by the user. On the AppMagic publisher page it only shows up as an `/ipad/` link, so search the page text, not just Google Play/iPhone links.
**Decisions**
- All 3 are removed from the stores (Play returns 404), so info + icons come from AppMagic (publisher page `appmagic.rocks/publisher/suga-studio/2_1497860569`). Their title links to the Suga Studio AppMagic publisher page (`SUGA_STUDIO` in content.js, added 2026-10-22 at the user's request). A project without `link` still renders as a plain name.
- "Overload" on AppMagic has two games; the user chose **Overload: Online Car Shooting** (iOS 1064842104, 2017), NOT "Overload Arena: Metal Revenge" (2024).
- Descriptions are the first two sentences of each official store description, VERBATIM (user asked on 2026-10-22), except Overleague's original typo "is a one of" fixed to "is one of" at the user's request.
**Lessons / bugs hit**
- AppMagic is an Angular SPA: read it in the browser. Icon URLs sit in `images.appmagic.rocks/?uri=<original>`; download the original URL at 192px (`=s192-rw` for Google, `/192x192bb.webp` for Apple mzstatic).

## 2026-10-21 — Bigger trigger zones

**What** — The 4 object trigger zones (`zone` in `OBJECTS`, RoomScene.js) were enlarged so walking NEAR an object opens its panel (about 20–35px around each object instead of one exact spot).
**Decisions** — Zones must not overlap each other or the rug, and the spawn point (160,150) must stay outside all of them. Added `?debug` (e.g. `http://localhost:5173/?debug`) to draw the zones (yellow) and rug (pink) for tuning.

## 2026-10-22 — Trigger zones shrunk by 50%

**What** — User found the enlarged zones too big: each zone's AREA was halved (width/height ×0.7), kept anchored on its object (≈8–18px around each object). The `?debug` zone overlay was removed at the user's request (no zone visuals at all).
**Decisions** — Current zones: about [47,48,50,25], projects [220,48,57,42], skills [16,122,42,53], contact [265,168,39,45]. History: original (too small, exact spot) → enlarged (too big) → this. Tune in small steps from here.

## 2026-10-22 — Door-opening intro

**What** — New `IntroScene` runs on every load/reload before the room (~4s): house front at night with "WELCOME" sign, name + role, player walks up, double doors swing open (leaf `scaleX` → 0.12 + darkening tint), warm light spills out, player steps in while the camera pans/zooms into the doorway, fade to warm white → `RoomScene` fades in from the same color (`DOOR_LIGHT`).
**Decisions**
- Click / tap / any key skips straight to the fade. `prefers-reduced-motion` skips the animation after 0.6s.
- Hint text and D-pad are hidden during the intro via `body.intro` (removed by `enterRoom()` in ui.js when RoomScene starts). The Skip (classic view) button stays visible.
- Door/lamp textures and `drawFacade()` live in `art.js`; walk animations moved to `createPlayerAnims()` in art.js so both scenes share them.
**Lessons / bugs hit**
- Don't tween `tint` directly (it interpolates the hex number → wrong colors). Use `tweens.addCounter` + `Phaser.Display.Color.Interpolate.ColorWithColor`.

## 2026-10-22 — I Am Hero: use the page's header icon + official text

**What** — I Am Hero: AFK Teamfight now uses the icon shown at the top of its AppMagic page (`appmagic.rocks/ipad/i-am-hero-afk-teamfight/1499340388`, a Google Play icon `cCZqs_…`) and the first two sentences of the official description verbatim.
**Lessons** — An AppMagic page can group several store apps ("5 APPS SUMMARY"); the `images.appmagic.rocks` URLs further down may belong to a different app in the group. Take the icon at the header (the image next to the `h1` title, top-left) and compare it visually with a screenshot. When the user gives a specific link, prefer the official description text over a paraphrase.

## 2026-10-22 — Readable game text (no more pixelated labels)

**What** — Object labels, rug text and intro texts were blurry/pixelated because the canvas itself was only 320×240 and got upscaled. Now the canvas is drawn at `ZOOM` (2–6, ≈ screen size × devicePixelRatio, computed once at load) and each camera zooms by `ZOOM`; text uses the **Nunito** 800 font (Google Fonts in index.html, `document.fonts.load` before the game starts, 1.5s timeout).
**Decisions** — Use `crispText(scene, x, y, text, sizeInWorldPx, {color, stroke, strokeColor, lineSpacing})` for any game text; never `scene.add.text` directly. Removed `canvas { image-rendering: pixelated }` (canvas is ~screen resolution now). Physics world bounds must be set to 320×240 explicitly (`physics.world.setBounds`), otherwise they follow the big canvas. Camera tweens that zoom must multiply by `ZOOM` (intro: `zoomTo(5 * ZOOM)`).
**Lessons / bugs hit** — Intro stars were never visible: `drawFacade()` paints the sky over them → stars must be added after the facade.

## 2026-10-22 — Classic view redesign + pixel-wipe transition

**What** — Classic page is now a modern "gaming" dark theme: sticky top bar (initials badge, section links, gold "Play the game" button), hero (role chip, big name, about text, stats from `STATS` in content.js, CTA buttons, faint grid + gold/teal glows), numbered sections (01 Projects, 02 Skills, 03 Contact) as hover-lift cards, footer. Sections fade up when scrolled into view (IntersectionObserver), hero animates in each time the page is shown.
**Transition** — `switchMode(mode)` in ui.js: a grid of 64px tiles (`#transition`) sweeps in diagonally from the top-right (Skip button corner) with a gold leading edge, the view swaps while covered, tiles sweep out. Used by Skip and "Play the game" both ways. Direct links (#classic, #projects…) and `prefers-reduced-motion` skip it.
**Decisions**
- Palette (CSS vars on `#classic`): bg #0e0c18, surfaces #17142a/#1f1b38, text #ece8f7, muted #a49dc4, **gold #ffcc4d = main accent** (from the game), **teal #5fe3d0 = secondary** (links, chips). Red only stays in the game panel. Font: Nunito 400–800.
- All classic styles are scoped under `#classic`, so the in-game info panel keeps its own look. Skills html now wraps each group in `.skill-group` (inside `.skill-groups`) for card layout.
- About is shown in the hero (`id="about"`), not as a separate card section.

## 2026-10-22 — "View Portfolio" button + intro replays on return

**What** — The in-game "Skip ⏭ Classic view" button is now **"View Portfolio →"**, styled like the classic page (gold outline pill on dark glass, Nunito, fills gold on hover). Coming back from the classic page always restarts `IntroScene` from the beginning (Room and Intro are stopped, Intro started; panel closed, D-pad state reset, `body.intro` re-added) — the game no longer resumes where it was paused.
**Note** — README/older entries may still say "Skip button": it is the same `#skip-btn`, only the label changed.

## 2026-10-22 — Game UI matches the portfolio theme; intro waits for the transition; Tools skills

**What**
- Returning to the game: Room/Intro are stopped while the tiles cover/uncover; `startIntro()` runs only after the tiles have fully opened (reduced-motion: right away).
- Game HTML UI restyled to the portfolio theme: info panel = dark glass card with gold edge + gold title bar, round close button; hint = glass pill; D-pad = glass keys with gold outline (gold when pressed). Phaser `backgroundColor` = `#0e0c18`. The pixel-art room itself is unchanged.
- skill.md: new **Tools** group (Git, Jira, Google Workspace) after Database Management.
**Decisions**
- Theme vars (`--c-*`, `--font` = Nunito) live on `:root` now. Card styles for projects / skill groups / contact / chips are shared via `:is(#classic, #panel)` so the panel and the portfolio page always look the same. Panel-only tweaks use the `#game-view #panel …` prefix (higher specificity than the shared rules).
- The old pixel-style global `button` look (thick border + drop shadow) is gone.

## 2026-10-22 — Game | Portfolio switch replaces the two buttons

**What** — `#skip-btn` ("View Portfolio") and `#play-btn` ("Play the game") were removed. One `#mode-switch` (🎮 Game | 📄 Portfolio segmented control, gold sliding thumb) sits outside both views, `position: fixed`, so it is in exactly the same spot on both screens: `right: max(16px, (100vw - --c-max)/2 + 20px)`, top 10px (aligned with the portfolio top bar's content edge).
**Decisions** — The thumb moves immediately on click (`updateSwitch`), then the pixel-wipe transition runs; clicking the active side does nothing. `setMode()` keeps the switch in sync (also for direct #classic links). The portfolio top bar reserves `padding-right: 260px` (mobile: the brand row has `padding-right: 206px`) so links never go under the switch. z-index: switch 20 > top bar 10, < transition tiles 100.

## 2026-10-22 — Casual mobile-game art style (replaces pixel art)

**What** — Player, room, 4 objects, plant, "!" badge and the intro house/door were redrawn in the style of the user's reference (Layerlab "GUI Pro – Casual Game" on the Unity Asset Store — used only as visual inspiration, nothing downloaded): chunky rounded shapes, thick navy outline `#1c2541`, vertical gradients, glossy top highlight + darker bottom band, soft drop shadows, saturated colors (blue walls, warm wood floor, red/yellow/green accents). Player = chibi (big head, big eyes, blush). Intro = night sky with moon, blue house, red roof, lit windows, bushes, yellow WELCOME plaque.
**How** — `src/art.js` draws everything with Canvas 2D (`canvasTexture`, helpers `blob/box/ball/shadow`) at `R = ZOOM` texture px per world px; scenes show them with `setScale(1 / R)`. Room and facade are single big canvas textures (`room-bg`, `facade`). `pixelArt` is off (`antialias: true`).
**Lessons / gotchas**
- Arcade body `setSize`/`setOffset` on a scaled sprite are in TEXTURE pixels. The player is shown `PLAYER_SCALE` (1.25, user request 2026-10-22) bigger: scale `PLAYER_SCALE / R`, body `10R/PLAYER_SCALE × 6R/PLAYER_SCALE` at the bottom of the 16R frame → still a 10×6 world-px feet hitbox; depth = `y + 8 * PLAYER_SCALE`.
- Use `img.displayHeight` (not `img.height`) for world positions of scaled images. Door swing tween: `scaleX: 0.12 / R`.
- World layout, collisions, trigger zones and RUG/DOORWAY rects did not change.
- The old pixel-art module is in git history (commit before this one) if ever needed.

## 2026-10-22 — No black gap when returning to the game

**What** — Coming back from the portfolio, `IntroScene` is started with `{ hold: true }` while the tiles are still covering: the house is drawn under the tiles (no fade from black), and `startIntro()` → `IntroScene.begin()` starts the walk/door animation only once the tiles are fully gone. First page load still fades in from black and calls `begin()` right away.
**Lesson** — "Intro only after the tiles open" means the ANIMATION waits, not the scene: stopping all scenes left a dark canvas that the user saw as a black loading gap.

## 2026-10-22 — Intro day / night by real local time

**What** — The intro picks its sky from the viewer's local clock (`isDaytime()` in IntroScene.js): **day 6:00–17:59** = bright blue sky, rotating sun (`'sun'` texture, 24s per turn), 3 clouds drifting right and wrapping (`'cloud'`), clear blue windows, lamps steady; **night 18:00–5:59** = old look (moon, twinkling stars, warm lit windows, pulsing lamps). Facade textures are `'facade-day'` / `'facade-night'` (`drawFacade(scene, W, H, day)`).
**Testing** — add `?sky=day` or `?sky=night` to the URL to force one.
**Room window** — also follows `isDaytime()` (added same day at the user's request): `drawRoom(..., day)` → `'room-bg-day'` (blue sky + cloud) / `'room-bg-night'` (night sky, moon, stars). The portfolio page follows it too (see next entry).

## 2026-10-22 — Portfolio page day / night theme

**What** — `isDaytime()` moved to `src/view.js` (shared by IntroScene, RoomScene, ui.js). Each time the portfolio page is shown, `setMode('classic')` sets `<html data-theme="day|night">`. Day = light theme: bg #f4f7ff, white cards with soft navy shadows, text navy #1c2541 (= game outline), muted #56608a, accents deepened for contrast (gold #e8930c, teal #0d9488; primary button stays #ffcc4d), light Game | Portfolio switch. Night = the dark theme as before.
**Decisions** — Day overrides live in one CSS block `html[data-theme='day'] #classic …` (it redefines the `--c-*` vars on `#classic` + the few hardcoded rgba colors). The transition tiles stay dark in both themes.
**Update (same day)** — the game UI follows the theme too: `applyTheme()` in ui.js runs at load and on every mode switch; the day CSS block scopes the vars to `:is(#classic, #game-view, #mode-switch)` and adds light styles for `#panel`, `#hint`, `#dpad button` (+ `.active`) and the switch. The page background around the canvas stays dark.

## 2026-10-22 — Transitions follow day / night

**What** — All scene transitions use the theme:
- Game ↔ Portfolio pixel tiles: CSS vars `--tile` / `--tile-edge` on `#transition` (night `#0e0c18`, day `#f4f7ff`, gold edge in both). `switchMode()` calls `applyTheme()` before covering so the tiles get the current colors.
- Intro first appearance: fades in from `fadeColors(day).start` (day = light #f4f7ff, night = black).
- Intro → room: fade through `fadeColors(day).door` (day = pale warm `255,246,216`, night = deeper amber `255,205,120`); RoomScene fades in from the same color. `DOOR_LIGHT` constant was replaced by `fadeColors()` in IntroScene.js.

## 2026-10-22 — GitHub Pages setup (not pushed yet)

**What** — `vite.config.js` (`base: './'` = relative asset paths, `chunkSizeWarningLimit: 1600` because Phaser is ~1.2 MB) and `.github/workflows/deploy.yml` (on push to `main`: npm ci → build → upload `dist` → deploy-pages). Tested by serving `dist` under `/portfolio/`: game, fonts and all 10 icons load.
**State** — Remote is `https://github.com/Taishi90/portfolio.git`; GitHub only has the initial commit. `git fetch` failed with "Invalid username or token" → the user must fix GitHub login on this Mac before pushing (e.g. GitHub CLI `gh auth login`, or GitHub Desktop). After the first push: Settings → Pages → Source: GitHub Actions. Expected URL: https://taishi90.github.io/portfolio/
**Rule** — never push without the user's explicit OK.

## 2026-10-22 — Panel scroll reset (mobile bug)

**Bug** — Scrolling an info panel, closing it, then opening another object's panel kept the old scroll position (noticed on mobile, where the panel is short and scrolls a lot).
**Fix** — `showPanel()` resets `#panel.scrollTop` (the panel itself is the scroll box, not `#panel-body`) AFTER `hidden = false` (scrollTop on a `display:none` element is ignored).
**Deploy** — the site is live at https://www.linhnguyen.cloud/ (custom domain, set up 2026-10-22; https://taishi90.github.io/portfolio/ redirects there) via GitHub Pages + Actions. A push to `main` redeploys; the user pushes with GitHub Desktop — never push without asking.

## 2026-10-23 — Project details window (click a project block)

**What** — Clicking (or Enter/Space on) any project block, on the portfolio page or in the game panel, opens `#project-modal`: icon, name, tags, 4 swipeable screenshots, full description, store button ("Google Play ↗" / "AppMagic ↗"). Closes with ×, Esc (Esc closes the modal before the game panel), or clicking the backdrop. Phone: bottom sheet. Follows the day/night theme. The player can't move while it is open (`isModalOpen()` checked in RoomScene.update). Switching Game ↔ Portfolio closes it.
**Data (stored locally, user's choice)** — `src/projectDetails.js` (`DETAILS[id] = { screenshots, description }`, generated once by a scratch script) + screenshots in `public/assets/projects/<id>/1.webp…4.webp` (720px tall, ~3.8 MB total, loaded only when a details window opens). Each project in content.js now has an `id` (= icon slug).
- Sources: 7 games = live Google Play pages (first 4 store screenshots). I Am Hero = AppMagic description + iPad screenshots from its "App Page History" tab. Overload = AppMagic description + 4 iPhone screenshots from the Wayback Machine copy of its App Store page (2019). Overleague = description + screenshots from the Wayback Machine copy of its Google Play page (Dec 2022).
- Removed from descriptions (user request): social links, Discord, support emails/pages, terms/privacy, hashtags, review-request/footer lines. Overleague "is a one of" → "is one of"; Overload "carís/thatís" encoding glitches fixed.
**Lessons**
- Google image CDN: `=h720-rw` can return LOSSLESS WebP (~1 MB); add `-v1` (`=h720-rw-v1`) for lossy (~130 KB).
- Apple mzstatic: replace the size suffix with `/0x720h.webp`.
- AppMagic "App Page History" and some data need login — never log in; Wayback CDX API (`web.archive.org/cdx/search/cdx?url=…&output=json`) finds old store pages; fetch with `id_` in the URL and `curl --compressed`.
- This Mac's Python has no SSL certs → download with `curl`, parse local files with `python3 -I`.
- Description formatter (ui.js `formatDescription`): ALL-CAPS lines or short lines without end punctuation followed by text → `<h4>`; lines starting with "-", "•" → bullet list; else `<p>`.

## 2026-10-24 — "Get CV" button

**What** — Portfolio hero has a gold-outlined **Get CV ↗** button (between "View projects" and "Get in touch") that opens `PROFILE.cv` (Canva link, set in content.js; changed to canva.link/iukktj9gpdvah4h on 2026-11-07) in a new tab. Style: `#classic .btn-cv`. Not shown in the game.

## 2026-10-31 — Portfolio page reworked after a taste-skill review

**Review** — The user asked whether https://github.com/Leonxlnx/taste-skill (anti-"AI-template" web design skill: dated list of "tells", 14-pass critique, Awwwards-style score) helps. Verdict: useful for the portfolio page, not for the Phaser game. Not installed; its criteria were applied by hand. First score ≈ 6.5/10 (capped by eyebrow label, 01/02/03 numbering, glows; biggest weakness: the page did not carry the game's idea).
**Group A (removed tells)** — eyebrow pill + glowing dot → plain gold role line under the name; 01/02/03 → game object icons; tracked-caps labels; glows (buttons, switch thumb); 1px borders on cards/chips/stats (62 → 0) and resting shadows (14 → 0); hero grid + radial glows; fade-up on every section + hover-lift; translucent blurred top bar (now opaque); type scale 10 sizes → 5 (`--fs-s 13 / --fs-b 16 / --fs-m 20 / --fs-l 36 / --fs-xl`).
**Group B (the idea)** — (the hero room picture was added, then REMOVED the same day at the user's request: the Game | Portfolio switch already leads to the game; hero is text only, max-width 720px. `artImage('room')` still exists but is unused.) Section titles use the object that holds them in the room (desk / bookshelf / mailbox). Each section has its own layout: Projects = one featured game (big screenshot) + grid of screenshot covers (`COVERS` in ui.js: landscape shot index, or 'portrait' = 3 portrait shots side by side); Skills = two-column `<dl>` list; Contact = one big email line + LinkedIn / Get CV buttons.
**How** — art.js now separates painting from textures: `paint(ctx, scale, draw)`, `defineObjects(def)`, `roomPainter`, `facadePainter`; `artImage(key, {day, scale})` renders game art to a PNG data URL for HTML (`ROOM_LAYOUT` mirrors OBJECTS positions in RoomScene). The portfolio page has its own markup in ui.js (`projectsHtml/skillsHtml/contactHtml`); the in-game panel keeps the compact cards from content.js (now `#panel`-scoped styles, tone instead of borders). Click handler matches any `[data-project]`.
**Day theme note** — filled gold (primary button, room label, badge) stays `#ffcc4d` by day; `--c-gold` (#e8930c) is only for gold text on white.

## 2026-11-19 — Portfolio restyle to "toy diorama" (PORTFOLIO_RESTYLE.md), phases 1–2

**Brief** — `PORTFOLIO_RESTYLE.md` (user's file, untracked, not committed; same for `AGENTS.md`). Work phase by phase and STOP at each checkpoint for the user to review. The brief was written for a different (arcade/CRT) version, so the user settled these at Checkpoint 1:
- Restyle ONLY the portfolio page. Keep the Phaser room game, the door intro and the Game | Portfolio switch.
- Do NOT add the brief's new data fields (year, role, team size, platforms, "my part", loot). Use the existing data only.
- Only the 10 real games (no Lever & Leap, no sample projects). Name/role stay "Linh Nguyen · Game Development Lead".
- KEEP the day/night switch by local time → the clay style has a night variant.
- UI text stays English (project rule). Data stays where it is (content.js / skill.md / projectDetails.js) — no CONTENT merge needed.
**Phase 2 done** — clay tokens from the brief on `:root` (`--bg --card --text --line --mint --peach --sky --lilac --sand --accent --radius --border --shadow-clay --font-display` = Baloo 2 …) with a night override on `html[data-theme='night']`. `#classic` maps the old `--c-*` names to the clay tokens so later sections still work until restyled. Sky gradient page background, clay top bar, clay buttons (3px outline, solid 6px drop, sinks 4px on press, lifts 2px on hover only for mouse). Hero = player card: chibi avatar from the game (`artImage('player')`), "Lv. 10+" badge (first STATS item), name, role, about, other stats as badges, buttons View projects / Get CV / Contact. Contrast checked ≥ 6.5:1 day and night; buttons ≥ 44px; no horizontal scroll at 375/768/1024/1440.
**Lesson** — when slicing a block out of ui.js with Python, search the end marker AFTER the start (`s.index(end, a)`): ui.js has an earlier `</header>` (project modal) and an empty slice made `str.replace` insert text everywhere. Assert the slice size before writing.
**Next** — Phase 3: island map (projects), list view toggle, project popup with ←/→, keyboard nav → Checkpoint 3.
**Phase 3 done (2026-11-19)** — Projects = archipelago: `.islands` grid (3 cols ≥1024, 2 cols 768–1023, 1 col <768), first project = featured island (2×2). Island = `<button class="island isl-{mint|peach|sky|lilac|sand}">` (colour cycles by index): grassy top (`.isl-top`, screenshot cover + 2 bush pseudo-elements), rocky underside with strata (`.isl-cliff`), wooden name sign (`--wood` token) with the icon, genre badge = first tag (no year data). Islands bob 6px (4.8s/5.6s, phase via `--i`), hover/focus scale 1.04 on `.isl-body`; reduced motion turns both off. "List view ↔ Map view" toggle (`#view-toggle`, remembered in localStorage `portfolio-projects-view`) shows `.proj-list` clay rows. Arrow keys move focus between projects; Enter/Space open. Popup: ←/→ buttons + arrow keys (wrap around), Tab focus trap, focus returns to the opener (or the same project in the visible view); clay look only under `body.classic-mode` (the in-game popup keeps its old look, only gained the ←/→ buttons). Store descriptions still contain their own emoji (content, not UI icons).
**Phase 4 done (2026-11-19)** — Skills = backpack (`.backpack` sand bag with flap + buckle, one `.bp-pocket` per skill.md group, each skill a `.bp-slot`, slot colour cycles mint/sky/lilac/peach/sand; no % bars). Contact = mailbox island (`.mb-art` reuses `.isl-top/.isl-cliff` with the game's mailbox art) + clay card: email link, **Copy** button (clipboard API, textarea fallback) → toast "Email copied" for 3 s (`#toast`, role=status), LinkedIn + Get CV. No GitHub (user has none). Optional "pop" sound made with Web Audio (no file), toggle `#sound-toggle` in the top bar, OFF by default, stored in localStorage `portfolio-sound`; pops on project open, view toggle, copy.
**Handoff checklist (automated)** — no hex/rgba in portfolio CSS (tokens only); every text ≥ 4.5:1 day and night; every link/button ≥ 44px; reduced-motion rules present (islands, scale, buttons, toast, popup = fade only); Baloo 2 + Nunito render Vietnamese diacritics; long project names wrap; no horizontal scroll at 375/768/1024/1440; sound off by default. NOT verified: real phone touch, hearing the pop sound, the OS reduced-motion setting itself, screen readers, Safari/Firefox, clipboard on iOS.

## 2026-11-29 — Munchling (personal project)

**What** — Added Munchling (Google Play `com.taishi.munchling`, the user's own game, developer "Taishi Nguyen") as the 11th project, at the END of `projects` (Tactic Manager stays the featured island). Data: `personal: true`, desc = store short description, tags `['Simulation', 'Virtual Pet']`, full store description verbatim in projectDetails.js (no social/support lines to strip), icon + 4 portrait screenshots (405×720, `=h720-rw-v1`) → `COVERS.munchling = 'portrait'`.
**Personal label** — "Personal project" shows in all 4 render paths: island (gold pill top-left, `.isl-personal`; genre badge stays top-right), list row (`.personal-badge`), portfolio popup chip (`li.personal`), in-game panel card (content.js SECTIONS) + in-game popup (`html :is(#panel, #project-modal) .chips li.personal` — the `html` prefix is needed to beat the day-theme chip rule). aria-labels say "(personal project)".
**Side effect** — STATS "Games released" = projects.length → now **11**, while About still says "With my teams, I've shipped 10 titles" (both true). User decided (2026-11-29): keep 11 (personal games count).
**Note** — the user edited About themselves on 2026-11-20 (removed "of around 7 people"); keep it.

## 2026-12-04 — Portfolio is the start page

**What** — Visiting the site now opens the Portfolio (was: the game). `index.html` starts in classic mode (`body.classic-mode`, `#game-view hidden`, switch on Portfolio) so there is no game flash. `initUI()`: `#game` → game view + intro; anything else → `setMode('classic', section)`; the Phaser loop is put to sleep after 'ready'. `setMode()` writes `#game` / a clean URL (keeps `?sky=`) with `history.replaceState`.
**Gotcha** — Phaser boots inside the hidden `#game-view` and measures a 0×0 parent. `game.scale.refresh()` alone does NOT re-measure (it reuses `parentSize`), so `fitGame()` calls `game.scale.getParentBounds()` first; used on every switch to the game and on a direct `#game` load (now + on 'ready'). Section links: the browser resets the scroll while loading, so `initUI` scrolls to the section again after `load`.

## 2026-12-12 — Privacy policy page for the owner's games

**What** — `public/privacy/index.html` (static, copied as is by Vite) → live at https://www.linhnguyen.cloud/privacy/ once pushed. One developer-wide policy ("Games covered" table; first game: Element Match). Source of truth is `Art/Store/privacy-policy.md` in the element-match repo; the HTML was generated from it with a small md→html script, so edit the markdown there and regenerate rather than hand-editing the HTML.
**Decisions** — Not linked from the portfolio page (Play Console only needs the URL). Plain light page, no site CSS/JS.

## 2026-12-14 — Element Match (personal) + studio/personal stats

**What** — Added "Element Match - Magic Match 3" (Google Play `com.taishi.elementmatch`, the owner's own game) at the END of `projects`, same wiring as Munchling: `personal: true`, tags `['Puzzle', 'Match 3']`, short + full store description verbatim (nothing to strip; the free-to-play/ads line is kept like Munchling), icon `=s192-rw` + 4 of the 6 portrait screenshots (405×720, `=h720-rw-v1`) → `COVERS['element-match'] = 'portrait'`.
**Stats** — the user asked to split "Games released" (was 11): hero badges are now 10 Studio games · 2 Personal games · Unity (counts computed in `STATS`). Mobile `.stats` gap 24 → 12px because the 3 badges wrap to two rows at 375px.
**Process** — first feature under the new CLAUDE.md rules: a Sonnet subagent did the data/assets/stat edits, Opus reviewed the diff and tested (375px night, popup, no console errors, no horizontal scroll).
**Superseded** — the 2026-11-29 "keep 11 Games released" decision.
**Fix (2026-12-14)** — the first Element Match description was the "What's new" release note: on Google Play pages BOTH sections use `itemprop="description"`. The About text is the one in `<div data-g-id="description">` — always take that. Munchling was checked: it already has the About text.

## 2026-12-30 — Hang Tight in the privacy policy; terms and account deletion pages

**What** — Added Hang Tight to `public/privacy/index.html` and two new static pages for it: `public/terms/index.html` (https://www.linhnguyen.cloud/terms/) and `public/delete-account/index.html` (https://www.linhnguyen.cloud/delete-account/), in the same plain style.
**Decisions** — Element Match and Hang Tight handle data differently (Hang Tight has a cloud save, optional Google sign-in, banners and Google Analytics), so each statement now names its game; the facts about Element Match did not change. The policy's source is still `Art/Store/privacy-policy.md` in the element-match repo and was updated there too. The two new pages have no markdown source: edit the HTML.
**Gotcha** — The Hang Tight game (Settings) opens `/privacy/` and `/terms/`, and Google Play needs `/delete-account/`: do not move these addresses. The deletion page promises an answer within 30 days.
