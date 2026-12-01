# Plan: remake the cinematic home page

Status: draft, under /plan-design-review. Nothing here is built yet.

## Why

The owner does not like the live cinematic home page (`/`) and wants it remade
from scratch, not polished. In their words: "Not nice to even go through. I like
a simplistic one but with cinematic powers."

What they reject in the current page:

- The dark sci-fi HUD look (black and cyan, brackets, monospace labels, glow).
- Too busy and hard to read (too many effects and labels competing).
- The 3D particle shapes (the particle brain and the shapes it morphs into).
- Too long and slow to reach the content (boot screen, prologue, chapter openings).

Chosen direction: **bold and premium**. Simple to move through, with a few
cinematic moments that earn their place.

## Requirements carried over (non-negotiable)

- **The one-way door stays.** The cinematic page may hand a visitor to
  `/professional`; nothing on `/professional` may ever lead back. The four
  layers in `src/lib/mode.ts` and `src/proxy.ts`, and
  `scripts/check-one-way-door.mjs`, must keep passing.
- **One content source.** Everything the page says comes from
  `src/data/content.ts`, so both modes stay in sync. Sections whose entries
  are all `sample: true` stay hidden.
- **Nothing copied** from Batore's or Noomo's sites (assets, copy or layouts).
- **Stack:** Next.js 16 (read `node_modules/next/dist/docs/` before writing
  code), React 19, Tailwind 4, deployed to Cloudflare Workers via OpenNext.
- `/professional` is out of scope for this remake.

## Content the page must present

From `src/data/content.ts`: name, role and studio; the short bio and the
talk/model/build/run loop; projects (Perfect Study Space, Bites by Batore,
OurGlass, Alpenglow Global); currently building; experience and key numbers;
tech stack; GitHub/coding; contact (email, LinkedIn, GitHub, studio, résumé
PDF) and the hand-off to Professional mode.

## Approved design decisions

### D-1. First screen: person-first type hero (approved)

Visible at first paint, from server HTML. No boot screen, no scroll lock, no
gate of any kind.

```
+------------------------------------------------------------------+
| SV                                                  Résumé view → |
|                                                                  |
|  SRINIVAAS                                                       |   1st: the name, set huge
|  VAIBHAV                                                         |
|                                                                  |
|  I build software that local businesses actually run on.         |   1st: the one-line promise
|                                                                  |
|  Perfect Study Space · ~2,000 students                           |   2nd: one proof line
|                                                                  |
|  [ See the work ]   Email me                                     |   3rd: primary + secondary action
+------------------------------------------------------------------+
```

- The promise line is `profile.tagline`'s second sentence; no other tagline
  appears on the first screen.
- Amended by D-10: a calm 3D scene sits to the right of this text on
  desktop (below it on phones). The text block itself is unchanged.
- "See the work" scrolls to the Work section. "Email me" is a `mailto:` link.
- "Résumé view" is the hand-off to `/professional` (see its own decision).

### D-2. Five sections, one job each (approved)

```
  1. Hero          who he is, why believe it, what to do next
  2. Work          Perfect Study Space first, then Bites by Batore, OurGlass,
                   Alpenglow Global (experience folds in here)
  3. How I work    talk / model / build / run, plus one stack list
  4. Now           what he is building right now (currentlyBuilding)
  5. Contact       email, LinkedIn, GitHub, studio, résumé PDF, résumé view
```

(Order amended by D-5b: How I work before Now, so the page ends on momentum
and then the invitation.)

- The experience timeline, commit log, achievements row and separate GitHub
  section are dropped from this page; they stay complete on `/professional`.
- Sample-only sections (certifications, writing, testimonials) stay hidden.
- **Engineering constraint:** `storyline` in `src/data/content.ts` feeds both
  the cinematic order and `professionalOrder`. The new cinematic order must
  live in its own list so `/professional` is not changed by this remake.

### D-3. Résumé view hand-off: clear label, no dialog (approved)

- Label "Résumé view →" top-right on the first screen, and again in Contact.
- Under the Contact link: "Plain, printable version. This page won't reopen
  this session."
- One click, a 300ms fade, then `/professional` via `location.replace()`.
  The confirmation dialog and the power-down animation are removed.
- The one-way door is unchanged: same cookie, proxy redirect, pre-paint guard
  and `pageshow` guard; `scripts/check-one-way-door.mjs` must still pass.

### D-4. States (approved)

```
  FEATURE          | LOADING                  | EMPTY / MISSING          | ERROR                     | SUCCESS            | PARTIAL
  -----------------|--------------------------|--------------------------|---------------------------|--------------------|---------------------------
  Page text, links | server HTML, readable    | —                        | JS fails: all text and    | —                  | motion simply absent
                   | before any script        |                          | links still work          |                    |
  Fonts            | fallback face shown at   | —                        | font fails: fallback stays| swap, no layout    | —
                   | once (font-display swap) |                          |                           | jump (size-adjust) |
  Motion moments   | finished frame is the    | —                        | —                         | —                  | reduced motion: no
                   | default, motion layers on|                          |                           |                    | animation, final frames
  Copy email       | —                        | —                        | clipboard blocked: the    | "Copied" for 2s    | —
                   |                          |                          | address is selectable text|                    |
  Résumé PDF link  | —                        | file absent at build:    | —                         | download           | —
                   |                          | link not rendered        |                           |                    |
  Project rows     | —                        | no metric (Alpenglow):   | —                         | —                  | —
                   |                          | lighter row, no number;  |                           |                    |
                   |                          | never count up to 0 or 1 |                           |                    |
  Locked visitor   | redirected before paint  | —                        | —                         | —                  | —
                   | (existing guard), no flash|                         |                           |                    |
```

### D-5. Story arc: the visitor's questions (approved)

Recognition → proof → range → momentum → invitation. Plain-language
headlines carry the arc; no theme names (no "Weights", "Inference").

```
  STEP | USER DOES                     | USER FEELS                 | PLAN SPECIFIES
  -----|-------------------------------|----------------------------|-----------------------------------------
  1    | Lands on Hero                 | "Who is this?" → oriented  | D-1: name, promise, proof line, actions,
       |                               | within 3 seconds           | instant render (D-4)
  2    | Scrolls into Work             | "He ships real things"     | D-2: Perfect Study Space first, real
       |                               | (proof)                    | numbers beside each claim
  3    | Reads How I work              | "He covers it end to end"  | D-2: the loop + one stack list
       |                               | (range)                    |
  4    | Reaches Now                   | "He's still shipping"      | D-2: currentlyBuilding
       |                               | (momentum)                 |
  5    | Arrives at Contact            | "I want to talk to him"    | D-2/D-3: email first, links, résumé
       |                               | (invitation)               | view with its one-line warning
```

Time horizons: 5 seconds (name and promise land), 5 minutes (one project
understood in depth), 5 years (remembered as the person who builds what local
businesses run on).

### D-6. Visual anchor: real product screens (approved)

- The page's one cinematic visual is the real product: 3–4 Perfect Study
  Space screens (personal data blurred) and 2 Bites by Batore screens.
- In Work, the Perfect Study Space screen scales up into view as the visitor
  scrolls, while its real numbers (~2,000 students, 25+ tables, ~90 backend
  actions) count up beside it. Each number sits next to the claim it proves.
- **Owner supplies:** the screenshots, plus the client's OK to show Perfect
  Study Space. Until they arrive, the build uses a typed placeholder frame
  (product name and numbers set in type), never a stock image or a fake UI.
- Loading: a solid poster in the page background colour holds the frame's
  exact size until the image loads, so nothing jumps; images are served as
  sized, compressed WebP/AVIF.

### D-7. Work layout: one feature, three rows (approved)

```
  WORK
  +--------------------------------------------------------------+
  |  PERFECT STUDY SPACE                      full-width feature  |
  |  [ product screen scales into view on scroll ]                |
  |  ~2,000 students    25+ tables    ~90 backend actions         |
  +--------------------------------------------------------------+
  Bites by Batore   hyperlocal daily discovery · founder
  OurGlass          AI personal assistant · founder
  ADR Reporter      AI-assisted ADR reporting · built with Adharsh Kirtan · demo
  Alpenglow Global  lead management · built for a client
```

- Rows are full width, never cards; no card grid and no carousel anywhere.
- Each row: name, one line on what it does, his role, at most one real
  number (or none, per D-4), and a link where one exists.
- No "View in AR" links (AR is cut, see D-8).

**Added at the owner's request: ADR Reporter** (`github.com/batoredev/ADR-Reporter`,
live demo at `adr-reporter.pages.dev`). AI-assisted adverse drug reaction
reporting aligned with the official PvPI Suspected ADR Reporting Form v1.4:
guided reporting, AI document reading with source-linked suggestions a person
must confirm, consistency checks, an institutional review queue with urgent
escalation, the filled official PDF, and an append-only audit log. Stack:
Next.js on Cloudflare Pages, a Supabase Edge Function API, PostgreSQL with
Prisma, and an Ollama → Gemini AI provider chain.
- The row must say "academic proof of concept, fictional data" in plain
  words; the copy never implies real patients or hospital use.
- Credit (owner-confirmed): built with Adharsh Kirtan (PharmD, MCOPS
  Manipal), who brings the pharmacovigilance domain; Srinivaas as developer.
- It is added to `projects` in `src/data/content.ts` (one content source), so
  it also appears on `/professional`, unchanged in design.

### D-8. AR is cut (approved)

- Remove the "View in AR" buttons, the AR dialog, the `/ar/[model]` pages,
  the self-hosted model-viewer script, the GLB models and their generator
  (`src/components/cinematic/ar/`, `public/ar-models/`, `public/vendor/`,
  `scripts/export-ar-models.mjs`, the `ar:models` script).
- The proxy matcher and `isCinematic` go back to `/` only, and the `/ar`
  checks leave `scripts/check-one-way-door.mjs`. Every remaining one-way-door
  check must still pass on Node and on the Cloudflare runtime.
- Reason: the hologram models belong to the old sci-fi look, most visitors
  are on laptops, and the real product screens (D-6) now carry the cinematic
  role.

### D-9. Copy: say it once, then proof (approved)

- The hero carries the promise ("I build software that local businesses
  actually run on."). How I work says "end to end" once, with the loop.
- Work, Now and Contact carry facts only: what it is, who uses it, the
  numbers. No section restates the promise.
- `profile.about` paragraphs and `shortBio` leave the cinematic page; they
  stay on `/professional`.

### D-10. Hero visual: a model learning on its loss landscape (approved; amends D-1)

The owner pointed at the hero of `batoredev/Adharsh-Portfolio` as a reference
(reference only: nothing is copied, no layouts, assets or code). What it does
well: a real mechanism from his field, shown as solid, softly lit 3D forms in
a slow loop, with a caption naming each phase and a real proof number nearby.
This hero does the same for AI/ML.

- **The scene:** one smooth, glossy surface of hills and valleys (a loss
  landscape). A small sphere (the model) starts high, rolls down step by
  step and settles into the lowest valley as it trains, then the surface
  calmly resets. One loop, 10–12 seconds.
- **Captions** (small, under the scene, one at a time): "Initialised",
  "Learning", "Converged".
- **Look:** calm, gentle, powerful. Solid forms with soft studio light and
  gentle shadows; one accent colour on the sphere and its path; no particles,
  no glow, no HUD lines, no grid.
- **Layout:** name, promise, proof line and actions stay exactly as D-1, on
  the left; the scene sits to the right on desktop and below the text on
  phones. The text never sits on top of the scene.
- **Rendering and states:** WebGL, loaded after the text has painted, paused
  when off screen. Reduced motion: a still frame of the converged state.
  WebGL unavailable: the same still frame as an image. The text never waits
  for the scene.
- The Work section's Perfect Study Space feature (D-6) stays the product's
  cinematic moment; the hero shows the AI/ML craft, Work shows the products.

### D-11. Colour: light and calm (approved)

```
  token          value     use                                   contrast on ground
  -------------  --------  ------------------------------------  ------------------
  --ground       #efede8   page background (soft stone)          —
  --ink          #17171a   headings, body text                   15.29:1
  --muted        #6a6862   secondary text, captions              4.76:1 (AA body)
  --accent       #2643e9   actions, links, the learning sphere   5.86:1 as text
  --on-accent    #ffffff   text on accent buttons                6.86:1 on accent
```

- One accent only. No gradients, no glow, no second brand colour.
- Distinct from `/professional` (#fbfaf7 paper, navy #1f4b6e, Inter + serif)
  through the stone ground, the cobalt accent, bold display type and
  full-width layout.
- Browser surfaces are themed from these tokens: text selection, caret,
  focus ring (2px `--accent` with 2px offset), link underline offset.
- Contrast ratios computed with the WCAG 2.x formula.

### D-12. Type: Bricolage Grotesque + Hanken Grotesk (approved)

Both ship with this Next.js version's `next/font/google` (verified in its
font data: Bricolage Grotesque has `opsz`, `wdth` and `wght` axes; Hanken
Grotesk has `wght`). Loaded with `display: swap` and size-adjusted
fallbacks (D-4).

```
  role        face                 weight  size                          line   tracking
  ----------  -------------------  ------  ----------------------------  -----  --------
  name (h1)   Bricolage Grotesque  700     clamp(56px, 8vw, 96px)         0.95   -0.02em
  section h2  Bricolage Grotesque  700     clamp(36px, 5vw, 56px)         1.05   -0.01em
  row title   Bricolage Grotesque  600     clamp(24px, 2.4vw, 32px)       1.15   0
  body        Hanken Grotesk       400     18px                          1.6    0
  lead        Hanken Grotesk       400     clamp(20px, 2vw, 24px)        1.45   0
  caption     Hanken Grotesk       500     15px, --muted                 1.4    0.01em
  numbers     Hanken Grotesk       600     tabular-nums                  —      —
```

- Two faces only; no monospace anywhere. Body measure at most 64ch.
- Bold Bricolage for display only; Hanken carries everything read.
- Distinct from Adharsh's site (Instrument Sans, Space Grotesk, Manrope) and
  from `/professional` (Inter, Source Serif 4).

### D-13. Motion: three moments, gentle reveals, smooth scroll (approved)

Authored moments (the only things that move on their own or on scroll):

1. **Hero:** the loss-landscape loop (D-10), 10–12s, paused off screen.
2. **Work:** the Perfect Study Space screen rises into view and its numbers
   count up once, scrubbed by scroll over at most 1.5 viewports. Never pinned
   on phones (under 768px it plays once as a plain reveal).
3. **Résumé view:** a 300ms fade before `location.replace()` (D-3).

Plus, at the owner's choice:

- **Section reveals:** each section's content fades in and rises 12px over
  500ms with ease-out `cubic-bezier(0.16, 1, 0.3, 1)`, once, when it first
  enters the viewport. Applied by script after hydration, only to elements
  still below the fold, so content is never hidden when scripts are slow or
  absent (D-4). No stagger cascades, no scale or blur entrances.
- **Smooth scroll:** Lenis stays for wheel and trackpad, with a short,
  light easing (duration about 0.9s). Native scrolling on touch devices and
  for keyboard, anchor and find-in-page navigation must keep working.
- Hover motion only on links and buttons. Nothing else animates.
- **Reduced motion:** no loop (still frame), no reveals, no count-up (final
  numbers), no smooth scroll, the hand-off switches without the fade.

### D-14. DESIGN.md written now (approved)

`DESIGN.md` at the repo root holds every token from D-11 to D-13, plus:
an 8px spacing scale (4 to 160px), sections 160px apart on desktop and 96px
under 768px, 6px corners on buttons and the product frame only, rows and
sections square, and one offset soft shadow under the product frame only.
It validates as the open DESIGN.md format (`gstack-design-md check` →
`DESIGN_MD_FORMAT: spec`). It covers the cinematic page only.

### D-15. Phone and tablet layout (approved)

Under 768px:

```
  +------------------------------+
  | SV              Résumé view →|
  |                              |
  | SRINIVAAS                    |   name 56px, two lines
  | VAIBHAV                      |
  | I build software that local  |
  | businesses actually run on.  |
  | Perfect Study Space · ~2,000 |
  | [      See the work       ]  |   full width, 52px tall
  |  Email me                    |
  |  ~~ loss landscape scene ~~  |   below the text, live but lightened
  +------------------------------+
```

- Work: the Perfect Study Space screen full width, plays its reveal once on
  arrival and never locks scrolling; its three numbers in one row; other
  projects as stacked rows.
- How I work: the four steps as a vertical list. Now: a short list.
  Contact: the email address is the largest tap target, then the links.
- Every tap target at least 44px; nothing depends on hover; smooth scroll
  off on touch.
- **Hero scene on phones:** live, lightened. Device pixel ratio capped at
  1.5, paused when scrolled out of view or when the tab is hidden; still
  frame for reduced motion and when WebGL is unavailable (D-10).
- 768–1023px (tablets): the desktop layout with hero text and scene side by
  side, gutters 32px.

### D-16. Accessibility (approved)

- **Structure:** one `h1` (the name), one `h2` per section, landmarks
  `header`, `nav`, `main`, `footer`; sections labelled by their `h2`.
- **Keyboard:** everything reachable with Tab in reading order; a "Skip to
  work" link first; a visible 2px `--accent` focus ring with 2px offset; no
  traps. Smooth scroll never breaks anchor or keyboard scrolling.
- **Screen readers:** the hero canvas is `aria-hidden`, with a one-line text
  description beside it ("A model learning: a sphere settles into the lowest
  valley of its loss landscape."); counting numbers expose only their final
  value; "Copied" is announced through a polite live region.
- **Contrast:** all text AA or better (D-11, computed).
- **Motion:** reduced motion honoured everywhere (D-13).
- **Pointer and touch:** 44px minimum targets (D-15); the custom reticle
  cursor is removed and the system pointer stays.
- **Check:** an automated accessibility scan (axe-core in the browser test
  run) reports zero serious or critical issues on `/` at 1440px and 390px.

### D-17. Old features are cut (approved)

Removed with their code: the boot sequence, the prologue beats, the guided
auto-glide, the particle Core and its shapes (`CoreWorld`, `coreShapes`,
`brainGen`, the worker), the chapter interludes and narrator, the HUD chrome
(chapter capsule, clock, chapter rail, sync counter, coordinates), the
"Retrain the Core" toy, synthesised sound, and the reticle cursor. Together
with D-8 (AR), nothing from the old cinematic look remains.

The one-way door's pre-paint guard and `pageshow` guard live in the cinematic
layout and stay (D-3).

### D-18. The page ends on a direct email (approved)

- Contact: one warm line of invitation, the email address set large as the
  main link (`mailto:`), a "Copy" button beside it (D-4 states), then
  LinkedIn, GitHub, Batore studio, the résumé PDF and "Résumé view →" with
  its one-line warning (D-3).
- The mail-app form ("Transmit") is removed.
- Footer: one quiet line, "© 2026 Srinivaas Vaibhav · Batore, Coimbatore".
  No session stats, no replay button.

## NOT in scope

- `/professional`: no design change (it only gains the ADR Reporter project
  through the shared content file).
- Visual mockups: none were generated. The designer needs an image API key
  and the owner declined to add one; `/design-shotgun` is the next step for
  visual exploration.
- A real sending contact form (D-18 chose a direct email).
- AR and its models (D-8), sound and the retrain toy (D-17).
- Dark mode (D-11 chose light only).
- New copy beyond what `content.ts` holds, apart from the hero captions,
  section headlines and the ADR Reporter row.

## What already exists (reuse)

- `src/data/content.ts`: every word and number the page shows.
- The one-way door: `src/lib/mode.ts`, `src/proxy.ts`, the pre-paint and
  `pageshow` guards in the cinematic layout, and
  `scripts/check-one-way-door.mjs` (run on Node and the Cloudflare runtime).
- Installed libraries: `three` and `@react-three/fiber` (hero scene), `motion`
  (reveals and the Work scene), `lenis` (smooth scroll), `next/font/google`.
- `src/components/cinematic/three/Stage.tsx`: a canvas that mounts near the
  viewport and stops rendering off screen; fits the hero scene.
- `DESIGN.md` (D-14): the tokens every new component uses.

## TODOS.md updates

None proposed. Every approved fix is an implementation task below; the
owner-supplied screenshots are task T13, not deferred debt.

## Implementation Tasks
Synthesized from this review's findings. Each task derives from a specific
finding above. Run with Claude Code or Codex; checkbox as you ship.
Effort ratio assumption: features ~30x, scaffolding ~100x, tests ~50x.

- [ ] **T1 (P1, human: ~2h / CC: ~5min)** — content — Give the cinematic page its own section order and add ADR Reporter
  - Surfaced by: D-2 (engineering constraint) and D-7 (ADR Reporter)
  - Files: `src/data/content.ts`
  - Verify: `/professional` renders the same sections as before plus ADR Reporter; typecheck passes
- [ ] **T2 (P1, human: ~1 day / CC: ~20min)** — cleanup — Remove AR and every old cinematic feature
  - Surfaced by: D-8, D-17
  - Files: `src/components/cinematic/**` (old sections, hud, three, ar, ui), `public/ar-models/`, `public/vendor/`, `scripts/export-ar-models.mjs`, `package.json`, `src/proxy.ts`, `scripts/check-one-way-door.mjs`, `eslint.config.mjs`, `README.md`
  - Verify: one-way-door checks pass on `npm start` and `wrangler dev`; lint and build clean
- [ ] **T3 (P1, human: ~4h / CC: ~10min)** — design system — Rebuild cinematic tokens and fonts from DESIGN.md
  - Surfaced by: D-11, D-12, D-14
  - Files: `src/app/(cinematic)/cinematic.css`, `src/app/(cinematic)/layout.tsx`
  - Verify: computed colours and fonts match DESIGN.md; selection, caret and focus ring themed
- [ ] **T4 (P1, human: ~4h / CC: ~10min)** — hero — Server-rendered hero text block, skip link and top bar
  - Surfaced by: D-1, D-3, D-16
  - Files: `src/components/cinematic/sections/Hero.tsx`, `src/components/cinematic/CinematicApp.tsx`
  - Verify: with JavaScript disabled the name, promise, proof line and actions are visible
- [ ] **T5 (P1, human: ~3 days / CC: ~1h)** — hero scene — Loss-landscape WebGL loop with captions and still frame
  - Surfaced by: D-10, D-13, D-15, D-16
  - Files: new `src/components/cinematic/three/LossLandscape.tsx`, a still image in `public/`
  - Verify: 10–12s loop; paused off screen and in hidden tabs; still frame with reduced motion and without WebGL; DPR capped at 1.5 on phones
- [ ] **T6 (P1, human: ~2 days / CC: ~45min)** — work — Perfect Study Space feature and four project rows
  - Surfaced by: D-6, D-7, D-9, D-13
  - Files: new `src/components/cinematic/sections/Work.tsx`
  - Verify: no cards or carousel; placeholder frame holds its size; numbers count up once and show final values with reduced motion; never pinned under 768px
- [ ] **T7 (P2, human: ~4h / CC: ~10min)** — sections — How I work and Now
  - Surfaced by: D-2, D-5, D-9
  - Files: new `src/components/cinematic/sections/HowIWork.tsx`, `Now.tsx`
  - Verify: "end to end" appears once on the page
- [ ] **T8 (P1, human: ~4h / CC: ~10min)** — contact — Direct-email Contact, footer and résumé-view hand-off
  - Surfaced by: D-3, D-4, D-18
  - Files: `src/components/cinematic/sections/Contact.tsx`, `Footer.tsx`, `src/lib/mode.ts` callers
  - Verify: Copy shows "Copied" and is announced; the hand-off fades 300ms then replaces history; one-way-door checks pass
- [ ] **T9 (P2, human: ~3h / CC: ~10min)** — motion — Section reveals and Lenis settings
  - Surfaced by: D-13
  - Files: `src/components/cinematic/CinematicApp.tsx`, a small reveal helper
  - Verify: content above the fold never hidden; no reveals or smooth scroll with reduced motion; anchors and keyboard scrolling work
- [ ] **T10 (P1, human: ~3h / CC: ~10min)** — states — Implement the D-4 state table
  - Surfaced by: D-4
  - Files: across T4–T8
  - Verify: each row of the D-4 table checked in the browser
- [ ] **T11 (P1, human: ~4h / CC: ~15min)** — responsive — Phone and tablet layouts
  - Surfaced by: D-15
  - Files: section components, `cinematic.css`
  - Verify: no horizontal overflow at 390px; tap targets ≥44px
- [ ] **T12 (P1, human: ~4h / CC: ~15min)** — accessibility — Landmarks, focus, screen-reader text and an axe check
  - Surfaced by: D-16
  - Files: section components, a browser test with axe-core
  - Verify: zero serious or critical axe issues at 1440px and 390px
- [ ] **T13 (P2, owner input)** — assets — Supply Perfect Study Space (3–4) and Bites (2) screens with the client's OK, then swap out the placeholder
  - Surfaced by: D-6
  - Files: `public/work/`, `Work.tsx`
  - Verify: personal data blurred; images sized and served as WebP/AVIF
- [ ] **T14 (P2, human: ~1h / CC: ~5min)** — docs — Update README for the remade page
  - Surfaced by: D-8, D-17
  - Files: `README.md`
  - Verify: no mention of removed features remains

## Design Review Completion Summary

```
  +====================================================================+
  |         DESIGN PLAN REVIEW — COMPLETION SUMMARY                    |
  +====================================================================+
  | System Audit         | no DESIGN.md at start (now written); UI scope |
  |                      | = cinematic home page remake                  |
  | Step 0               | 2/10 initial; all 7 areas reviewed            |
  | Pass 1  (Info Arch)  | 1/10 → 9/10 after fixes                       |
  | Pass 2  (States)     | 1/10 → 9/10 after fixes                       |
  | Pass 3  (Journey)    | 1/10 → 9/10 after fixes                       |
  | Pass 4  (AI Slop)    | 2/10 → 8/10 after fixes                       |
  | Pass 5  (Design Sys) | 0/10 → 9/10 after fixes                       |
  | Pass 6  (Responsive) | 1/10 → 9/10 after fixes                       |
  | Pass 7  (Decisions)  | 2 resolved, 0 deferred                        |
  +--------------------------------------------------------------------+
  | NOT in scope         | written (6 items)                             |
  | What already exists  | written                                       |
  | TODOS.md updates     | 0 items proposed                              |
  | Approved Mockups     | 0 generated, 0 approved (no image API key)    |
  | Decisions made       | 19 added to plan (D-1 to D-18, plus D-5b)     |
  | Decisions deferred   | 0                                             |
  | Overall design score | 0/10 → 8/10                                   |
  +====================================================================+
```

Remaining gaps keeping passes below 10:
- No visual mockups exist yet, so every pass is judged on text, not pixels.
- Pass 4 stays at 8: the owner chose a reveal on every section (D-13), a
  pattern gstack lists as generic; D-13 limits it (once, 12px, no cascade).
- The product screens (D-6) depend on owner-supplied assets (T13).

### Unresolved Decisions

None.

## GSTACK REVIEW REPORT

| Review | Trigger | Why | Runs | Status | Findings |
|--------|---------|-----|------|--------|----------|
| CEO Review | `/plan-ceo-review` | Scope & strategy | 0 | — | — |
| Outside Review | native Claude subagent via `/plan-design-review` (Codex not installed) | Independent 2nd opinion | 1 | issues_found (native); Codex unavailable | 12 findings (3 critical), all addressed by D-1 to D-18 |
| Eng Review | `/plan-eng-review` | Architecture & tests (required) | 0 | — | — |
| Design Review | `/plan-design-review` | UI/UX gaps | 1 | clean | score: 0/10 → 8/10, 19 decisions |
| DX Review | `/plan-devex-review` | Developer experience gaps | 0 | — | — |

- **OUTSIDE COVERAGE:** design phase: Codex unavailable (CLI not installed), no
  outside provider completed; a native Claude subagent review completed and its
  findings were folded into the passes. Native review is not outside coverage.
- **VERDICT:** DESIGN CLEARED (PLAN) — eng review required.

NO UNRESOLVED DECISIONS
