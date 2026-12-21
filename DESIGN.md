---
name: Rex Lorenzo Index
description: Root hub page for rlorenzo.github.io; shares the portfolio's design system so the two surfaces read as one identity.
colors:
  brand: "oklch(53% 0.14 50)"
  brand-deep: "oklch(38% 0.11 50)"
  brand-soft: "oklch(96% 0.025 60)"
  paper: "oklch(98% 0.008 60)"
  paper-soft: "oklch(95% 0.014 60)"
  rule: "oklch(88% 0.012 60)"
  ink: "oklch(22% 0.012 50)"
  ink-soft: "oklch(46% 0.012 50)"
  brand-dark: "oklch(75% 0.13 55)"
  brand-deep-dark: "oklch(85% 0.10 55)"
  brand-soft-dark: "oklch(28% 0.045 50)"
  paper-dark: "oklch(18% 0.008 50)"
  paper-soft-dark: "oklch(22% 0.011 50)"
  rule-dark: "oklch(30% 0.013 50)"
  ink-dark: "oklch(95% 0.008 50)"
  ink-soft-dark: "oklch(72% 0.012 50)"
typography:
  body:
    fontFamily: "Bricolage Grotesque, system-ui, sans-serif"
    fontWeight: 400
    lineHeight: 1.5
  display:
    fontFamily: "Bricolage Grotesque, system-ui, sans-serif"
    fontWeight: 600
    lineHeight: 1.0
rounded:
  focus: "2px"
  control: "4px"
  pill: "999px"
spacing:
  transitionFast: "0.15s"
  transitionNormal: "0.3s"
  transitionSlow: "0.5s"
  ease: "cubic-bezier(0.22, 1, 0.36, 1)"
---

<!-- markdownlint-disable-next-line MD025 -->
# Design System: Rex Lorenzo Index

> **This page shares the portfolio's design system.** The canonical source is
> `rlorenzo.github.io/portfolio`'s own DESIGN.md. This file records how that system
> is applied to the self-contained pages at the site root. When the
> portfolio's tokens change, update them here too so the two surfaces stay in sync.

## 1. Overview

**Creative North Star: "The Practitioner's Portfolio," front door edition.**

The root index is a hub that routes to Rex's projects and games and serves as the
content-rich page submitted to Google AdSense. It inherits the portfolio's voice:
the design is the work sample, typography breathes, motion earns its frame budget,
copy is one confident first-person voice. The only divergence is tone: this surface
is allowed to be a little more playful, because it points at games and experiments
rather than a resume.

**Key characteristics:**

- Brand register. The page IS the product.
- Self-contained HTML pages (`index.html`, `recommends/index.html`, `bake-my-day/`) with
  inline CSS and JS. No build step; right for a tiny static site on GitHub Pages
  (deployed with `path: .`). Shared rules are duplicated by hand, so a change to
  one page's shared CSS or JS must be made in the others.
- Bricolage Grotesque is self-hosted from `/assets/fonts/` (the portfolio's latin
  file), preloaded; no third-party font origin.
- Theme changes snap as one; there is no cross-fade between themes.
- Light theme default; dark theme opt-in via a persisted toggle, with FOUC prevention.
- Flat. Hairline `--rule` borders and `--paper-soft` fills separate surfaces; no
  decorative shadows, no grain, no glow.
- Type-led, editorial. Projects are a list, not a card grid.
- Motion respects `prefers-reduced-motion`.
- WCAG 2.1 AA floor in both themes.

## 2. Colors

Identical to the portfolio: one warm-amber brand hue plus warm-tinted neutrals, in
`oklch`. Light and dark share the hue; only lightness shifts. No second accent hue;
emphasis comes from weight, scale, and rule lines.

- **Brand** `oklch(53% 0.14 50)` (light) / `oklch(75% 0.13 55)` (dark): links on
  hover, the role line, the project arrow, group labels, focus ring.
- **Paper / Paper Soft / Rule:** page background, sunken sections, hairlines.
- **Ink / Ink Soft:** body text and headings / secondary text.

**The Single-Hue Rule** and **The Tint-Over-Color Rule** carry over from the
portfolio. One brand color per screen; reach for `--brand-soft`/`--paper-soft`
before a second hue.

## 3. Typography

**Bricolage Grotesque** (variable, 400 to 700), `system-ui, sans-serif` fallback.
One family carries everything; weight and size do the hierarchy. Headings set
`font-variation-settings: 'opsz' <size>, 'wdth' 100` to match the portfolio's
optical sizing, with tight negative tracking on display sizes.

- **Display** (600, fluid clamp, line-height ~1.0): hero name.
- **Headline** (600, clamp ~2.25–3.25rem): section heading ("Projects").
- **Title** (600, ~1.4–1.9rem): project name.
- **Body / Lede** (400, line-height 1.5–1.6): paragraph and lede copy.
- **Label** (600, 0.75rem, uppercase, tracked): group labels.

Carried-over copy rules: **One Voice**, **No-Repeat** (no section intro restates its
heading), **No-Em-Dash**.

## 4. Elevation

Flat-first, same as the portfolio. Hairline `--rule` + `--paper-soft` fills + white
space before any shadow. The fixed header gains a `--rule` bottom border only after
the page scrolls past a threshold.

## 5. Components

- **Header:** fixed top, `--paper` background, transparent bottom border that becomes
  `--rule` once scrolled; wordmark fades in on scroll (always visible on subpages);
  theme toggle; skip link. The toggle's label names the action ("Switch to dark
  theme"); it carries no `aria-pressed`. `theme-color` metas hold the resolved sRGB
  of `--paper` and follow the toggle.
- **Hero:** type-led, asymmetric, staggered entrance. Name + role line + lede + a
  utility row of profile links (GitHub, LinkedIn, Sponsor) using inline SVG icons.
- **Projects:** editorial list (two-column grid on desktop: title/tech left,
  description right), hairline dividers, whole row is the link target, tech as
  `·`-separated text. Hover (4% brand tint, brand title, arrow) is gated to
  `(hover: hover)`. The arrow is `→` for same-tab links and `↗` for links that open
  a new tab. No cards, no chips, no glow.
- **Group labels:** small uppercase tracked brand labels ("Try it now", "More")
  split the list, mirroring `.projects__eyebrow` in the portfolio.
- **Compact list:** the "More" group. Two columns from 640px, smaller title and
  copy, no dividers.
- **Footer:** editorial colophon. Hairline rule, signature wordmark (inline SVG,
  pen-sweep reveal on first view, static under reduced motion and in print) +
  copyright, then a typeface and source credit line.
- **Recommendations page (`/recommends/`):** same header, hero, and footer. Each
  row is a service name link with `↗`, a category, a pill "Referral link" badge
  (`--brand-soft` fill, `--brand-deep` text), a description, and an optional perk
  line. Closes with a bordered sponsor link (4px radius).
- **Bake My Day pages (`/bake-my-day/`, `/bake-my-day/privacy/`):** the App Store
  product/support page and the app's privacy policy. Same header, tokens and footer,
  but **no AdSense and nothing third-party** (their CSP allows only `'self'`),
  because their readers are parents of young children. The product page leads
  with the app icon and title, a row of `dt`/`dd` facts, and game screenshots
  (`.screen`: WebP, rounded, hairline outline, no shadow) in an editorial step
  list. The privacy page is a single 42rem reading column with a `--brand-soft`
  summary box. Built from the recommends page's shared head, header and footer.
- **Hit areas:** text links that stand alone (header wordmark, recommendation
  names) extend to 44px with an invisible `::after`, without changing their box.

## 6. Do's and Don'ts

### Do

- **Do** keep tokens in lockstep with the portfolio's DESIGN.md.
- **Do** keep the palette to one brand hue plus warm neutrals.
- **Do** respect `prefers-reduced-motion` on every animation.
- **Do** keep a visible focus ring on every interactive element.
- **Do** keep copy in the no-em-dash, one-voice style.

### Don't

- **Don't** reintroduce the grain overlay, hover glow gradients, oversized serif
  numerals, or card grid from the previous version.
- **Don't** add a second brand hue, a second typeface, or gradient text.
- **Don't** put an eyebrow kicker above a heading. The portfolio's chapter mark is not
  used here; the only small labels are the group labels inside the project list.
- **Don't** let the page read as a thin AdSense doorway: each project carries a real,
  specific description.
