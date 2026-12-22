---
name: "BrightMath Academy"
description: "Sunlit Parchment & Terracotta editorial design system for BrightMath Academy, an international online Mathematics tutoring platform led by Sabeen Nida."
---

## Overview

BrightMath Academy embodies an **Academic Editorial** aesthetic: warm, intellectually grounded, and approachable without childish clutter. Designed for parents and international students in Grades 6–10 across the US, UK, Canada, UAE, and Australia, the interface pairs sunlit parchment surfaces with crisp terracotta and deep teal accents, geometric academic typography, and interactive 3D mathematical geometry powered by Three.js.

- **Brand Personality:** Encouraging, structured, concept-first, globally minded.
- **Design Style:** Sharp Editorial — warm tonal surfaces, hairline borders, zero drop shadows, generous whitespace, and purposeful 3D geometric motion.

## Colors

The palette is built on a warm **Sunlit Parchment** canvas (`#FFF8F1`) paired with a deep **Terracotta** primary (`#781F00` for high-contrast interactive elements, `#9A3412` for rich containers) and **Deep Academic Teal** secondary (`#006A63`) for conceptual highlights, progress indicators, and mathematical accents.

```yaml
colors:
  primary: "#781F00"
  on-primary: "#FFFFFF"
  primary-container: "#9A3412"
  on-primary-container: "#FFBDA9"
  secondary: "#006A63"
  on-secondary: "#FFFFFF"
  secondary-container: "#99EFE5"
  on-secondary-container: "#003733"
  tertiary: "#004172"
  on-tertiary: "#FFFFFF"
  tertiary-container: "#005999"
  on-tertiary-container: "#ABCFFF"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  background: "#FFF8F1"
  on-background: "#1E1B17"
  surface: "#FFF8F1"
  surface-dim: "#DFD9D1"
  surface-bright: "#FFF8F1"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#F9F3EB"
  surface-container: "#F4EDE5"
  surface-container-high: "#EEE7DF"
  surface-container-highest: "#E8E1DA"
  on-surface: "#1E1B17"
  surface-variant: "#FCDCD3"
  on-surface-variant: "#57423C"
  outline: "#8B716A"
  outline-variant: "#DEC0B7"
  inverse-surface: "#33302B"
  inverse-on-surface: "#F7F0E8"
```

## Typography

A **Geometric Academic** pairing balances expressive clarity with mathematical precision:
- **Outfit** for display headlines and section titles, bringing geometric poise.
- **Inter** for body copy, curriculum descriptions, and form controls, ensuring effortless readability across viewports.
- **Space Mono** for grade ranges, experience metrics, step indices, and mathematical notation.

```yaml
typography:
  display-lg:
    fontFamily: "Outfit"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 62px
    letterSpacing: -1.2px
  display-lg-mobile:
    fontFamily: "Outfit"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  display-md:
    fontFamily: "Outfit"
    fontSize: 40px
    fontWeight: 600
    lineHeight: 46px
    letterSpacing: -0.8px
  display-md-mobile:
    fontFamily: "Outfit"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.4px
  headline-lg:
    fontFamily: "Outfit"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.4px
  headline-md:
    fontFamily: "Outfit"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.2px
  title-lg:
    fontFamily: "Outfit"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Space Mono"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.6px
  mono-md:
    fontFamily: "Space Mono"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

The desktop layout uses a **12-column Fixed-Max-Width Grid** (`max-w-7xl`, 1280px container) with `24px` page margins on mobile and `48px` on desktop. A strict `8px` base rhythm governs all section gaps and card padding, keeping internal card spacing (`16px`–`24px`) distinct from section vertical rhythm (`64px`–`96px`).

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-lg: 80px
  page-margin: 24px
```

## Elevation & Depth

**Sharp Editorial** relies on **tonal surface layering** (`surface` → `surface-container-low` → `surface-container-lowest`) and **1px hairline borders** (`outline-variant`) rather than drop shadows. Zero box shadows are used on cards or buttons; depth in the hero is instead provided by the live Three.js 3D geometric wireframe canvas.

## Shapes

Sharp architectural corners (`4px`) define cards, buttons, and input fields, reinforcing mathematical precision. Status tags and country/grade badges use full pill radii (`9999px`) to contrast cleanly with rectangular editorial blocks.

```yaml
rounded:
  none: 0px
  sm: 2px
  DEFAULT: 4px
  md: 4px
  lg: 8px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp, purposeful, and physics-inspired. Interactive elements respond within `150ms`, scroll-triggered section reveals decelerate smoothly over `500ms`, and the hero Three.js polyhedra rotate continuously at a calm, non-distracting angular velocity while responding subtly to cursor parallax. All animations respect `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  reveal-enter:
    duration: 500ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
  ambient-float:
    duration: 4000ms
    delay: 0ms
    timingFunction: ease-in-out
```

## Voice & Content Strategy

- **Tone of voice:** Warm, clear, and encouraging—speaking directly to both parents seeking trustworthy instruction and students building confidence.
- **Capitalisation:** Sentence case for body copy and feature descriptions; Title Case for section headlines and navigation links.
- **Action labels:** Verb-led outcomes (`Book a Demo Lesson`, `Message on WhatsApp`, `Explore Teaching Method`).
- **Numbers:** Always use `tabular-nums` (`Space Mono`) for grade ranges (`Grades 6–10`), years of experience (`8+ Years`), and step numbers (`01`–`05`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
