---
# gstack: design-md-format=spec
name: Srinivaas Vaibhav · Cinematic
description: Calm daylight, bold crafted type, one cobalt accent; a few slow, meaningful motions.
colors:
  primary: "#2643e9"
  primary-hover: "#1d35c4"
  on-primary: "#ffffff"
  surface: "#efede8"
  text: "#17171a"
  text-muted: "#6a6862"
  rule: "#d6d3cc"
typography:
  display:
    fontFamily: Bricolage Grotesque
    fontWeight: 700
    fontSize: clamp(56px, 8vw, 96px)
    lineHeight: 0.95
    letterSpacing: -0.02em
  headline:
    fontFamily: Bricolage Grotesque
    fontWeight: 700
    fontSize: clamp(36px, 5vw, 56px)
    lineHeight: 1.05
    letterSpacing: -0.01em
  title:
    fontFamily: Bricolage Grotesque
    fontWeight: 600
    fontSize: clamp(24px, 2.4vw, 32px)
    lineHeight: 1.15
  lead:
    fontFamily: Hanken Grotesk
    fontWeight: 400
    fontSize: clamp(20px, 2vw, 24px)
    lineHeight: 1.45
  body:
    fontFamily: Hanken Grotesk
    fontWeight: 400
    fontSize: 18px
    lineHeight: 1.6
  caption:
    fontFamily: Hanken Grotesk
    fontWeight: 500
    fontSize: 15px
    lineHeight: 1.4
    letterSpacing: 0.01em
  numbers:
    fontFamily: Hanken Grotesk
    fontWeight: 600
    fontFeature: tnum
rounded:
  none: 0px
  sm: 6px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  3xl: 64px
  4xl: 96px
  5xl: 128px
  section: 160px
  section-mobile: 96px
components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    rounded: "{rounded.sm}"
  button-primary-hover:
    backgroundColor: "{colors.primary-hover}"
  link:
    textColor: "{colors.primary}"
  project-row:
    borderColor: "{colors.rule}"
    rounded: "{rounded.none}"
  product-frame:
    rounded: "{rounded.sm}"
---

# Srinivaas Vaibhav · Cinematic

## Overview

**Creative North Star:** calm daylight and confident type, with a few slow,
meaningful motions: simple to move through, with cinematic moments that earn
their place.
**Product context:** the cinematic home page (`/`) of a personal portfolio for
a founder and full-stack developer whose work is AI/ML-assisted software that
local businesses run on. Visitors are recruiters, clients and collaborators,
mostly on daytime laptops. This file covers the cinematic page only;
`/professional` keeps its own styles in `src/app/(professional)/professional.css`.
**Mode per surface:** Hero and Work are Experience (the work and the hero scene
own the space); How I work, Now and Contact are Read.
**Reference sites:** `batoredev/Adharsh-Portfolio`, used as a reference for
the hero's approach only (a real mechanism from the field, calm and solid, in
a slow loop). Nothing is copied from it.
**Key characteristics:**
- The name, the promise and one proof line are readable at first paint.
- One glossy, softly lit 3D scene: a model settling on its loss landscape.
- Real product screens as proof, real numbers next to each claim.
- Plenty of stone-coloured space; one cobalt accent for anything you can act on.

## Colors

**Strategy:** Restrained. One accent, used only for actions, links and the
learning sphere in the hero, so it always means "this is the active thing".
**Light or dark:** light. The owner found the previous dark page too dark, and
the use scene is daytime laptops; soft light on glossy forms reads as calm and
premium.
Text, muted text and the accent all pass WCAG AA on the surface. Dividers use
`rule` and are decorative only. No gradients, no glow, no second brand colour.
Browser surfaces follow the palette: text selection, caret, a 2px focus ring in
`primary` with a 2px offset, and the link underline offset.

## Typography

Bricolage Grotesque carries the voice: bold, crafted, slightly characterful at
large sizes, used for display, headlines and project titles only. Hanken
Grotesk carries everything read. Two faces only, no monospace anywhere, and
none of the faces used by `/professional` (Inter, Source Serif 4) or by the
reference site (Instrument Sans, Space Grotesk, Manrope). Both load through
`next/font/google` with `display: swap` and size-adjusted fallbacks so text
never waits for a font. Body text keeps a measure of at most 64ch. Numbers use
tabular figures.

## Layout

Content max width 1280px with 48px side gutters on desktop and 24px on
phones. Sections sit `section` apart on desktop and `section-mobile` apart
under 768px. Desktop uses a 12-column grid; the hero puts the text block in
columns 1–6 and the 3D scene in 7–12, and on phones the scene sits below the
text. The Perfect Study Space feature breaks the grid to full bleed; every
other project is a full-width row, never a card, separated by a `rule` line.
More space above a heading than below it.

## Elevation & Depth

One shadow in the whole page, under the product frame only: an offset, soft
shadow (y 24px, blur 48px, spread -24px, ink at 25% opacity) so the screen
sits on the page like an object. No zero-offset halos, no glass or blur
effects.

## Shapes

`sm` corners on buttons and the product frame; `none` on rows and sections.
Nothing else is rounded.

## Components

- **Primary button** ("See the work"): `primary` fill, `on-primary` text;
  hover darkens to `primary-hover` over 120ms; visible focus ring; at least
  44px tall.
- **Text link** ("Email me", "Résumé view →"): `primary` text with an
  underline; visited links keep the same colour except inline body links,
  which use a muted visited state.
- **Project row:** title in `title`, one line in `body`, role and at most one
  real number; full width; no hover lift.
- **Product frame:** the real screen inside `sm` corners with the one shadow;
  a surface-coloured poster holds its exact size until the image loads.
- **Hero scene:** WebGL canvas, painted after the text, paused off screen; a
  still frame of the converged state for reduced motion and when WebGL is
  unavailable. Captions in `caption`, `text-muted`.

## Do's and Don'ts

- Do keep the name, promise and proof line in the server HTML at first paint.
- Do put a real number or a real screen next to every claim, or cut the claim.
- Do use the accent only for things you can act on (and the learning sphere).
- Don't add cards, card grids, carousels, pills, eyebrow chips or icon tiles.
- Don't bring back the old look: no neon, glow, HUD lines, brackets,
  particles, monospace labels, gradients or dark backgrounds.
- Don't animate anything outside the motion budget below.

## Motion

- **Approach:** intentional. Three authored moments, gentle section reveals,
  and light smooth scrolling.
- **Easing:** ease-out `cubic-bezier(0.16, 1, 0.3, 1)` to enter; ease-in-out
  `cubic-bezier(0.65, 0, 0.35, 1)` to move; never ease-in on UI.
- **Authored moments:** the hero's loss-landscape loop (10–12s, paused off
  screen); the Perfect Study Space screen rising into view with its numbers
  counting up once, scrubbed by scroll over at most 1.5 viewports and never
  pinned on phones; a 300ms fade when switching to the résumé view.
- **Section reveals:** fade in and rise 12px over 500ms, once, applied by
  script only to content still below the fold, so nothing is hidden when
  scripts are slow or absent. No stagger cascades, no scale or blur.
- **Scrolling:** Lenis for wheel and trackpad with a light easing (about
  0.9s); native scrolling on touch, keyboard, anchors and find-in-page.
- **Reduced motion:** still frames, no reveals, final numbers, no smooth
  scroll, no fade on the hand-off.

## Decisions Log
| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-12-01 | Initial design system created | From the approved decisions in `docs/plans/cinematic-remake.md` (/plan-design-review): the owner rejected the dark HUD page and chose bold, premium, calm and simple |
