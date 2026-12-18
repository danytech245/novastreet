---
name: "New STREET — Concrete Pulse"
description: "Contemporary, urban, minimalist streetwear e-commerce design system built on warm chalk surfaces, obsidian ink, acid lime highlights, and bold geometric typography."
---

## Overview

New STREET is a contemporary urban streetwear label built around raw concrete textures, heavyweight silhouettes, and stripped-back editorial clarity. The interface pairs warm chalk surfaces with deep obsidian ink, deep forest accents, and sharp acid-lime highlights. Typography leads every screen: oversized geometric display titles, crisp technical metadata, and generous negative space let product photography and garment details command attention without visual clutter.

## Colors

The palette anchors on a warm chalk canvas (`#F7F5F0`) and obsidian primary (`#141413`), punctuated by deep forest (`#2C694E`) for trust/availability states and acid lime (`#9EF01A`) for drop highlights and shipping progress. The announcement bar and sticky dark accents use `#111111` (`inverse-surface`).

- **Primary:** Obsidian `#141413` for primary CTAs, active size/filter states, and high-contrast ink.
- **Secondary:** Deep forest `#2C694E` for free-shipping confirmation and stock/trust indicators.
- **Tertiary:** Acid lime `#9EF01A` paired with `#112000` ink for Drop 01 badges and progress bars.
- **Surfaces:** Warm chalk `#F7F5F0` page ground with crisp `#FFFFFF` (`surface-container-lowest`) summary cards and `#F0EEE9` (`surface-container`) product image frames.

```yaml
colors:
  light:
    primary: "#141413"
    on-primary: "#FFFFFF"
    primary-container: "#1C1C1A"
    on-primary-container: "#F3F0EE"
    secondary: "#2C694E"
    on-secondary: "#FFFFFF"
    secondary-container: "#AEEECB"
    on-secondary-container: "#003824"
    tertiary: "#9EF01A"
    on-tertiary: "#112000"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FBF9F4"
    on-background: "#1B1C19"
    surface: "#F7F5F0"
    on-surface: "#1B1C19"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F5F3EE"
    surface-container: "#F0EEE9"
    surface-container-high: "#EAE8E3"
    surface-container-highest: "#E4E2DD"
    on-surface-variant: "#464742"
    outline: "#767872"
    outline-variant: "#C7C7C0"
    inverse-surface: "#111111"
    inverse-on-surface: "#F2F1EC"
  dark:
    primary: "#C9C6C4"
    on-primary: "#31302F"
    primary-container: "#141413"
    on-primary-container: "#F3F0EE"
    secondary: "#95D4B3"
    on-secondary: "#003824"
    secondary-container: "#12533A"
    on-secondary-container: "#B1F0CE"
    tertiary: "#8EDC00"
    on-tertiary: "#203600"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#131411"
    on-background: "#E4E2DD"
    surface: "#131411"
    on-surface: "#E4E2DD"
    surface-container-lowest: "#0E0E0C"
    surface-container-low: "#1B1C19"
    surface-container: "#1F201D"
    surface-container-high: "#2A2A27"
    surface-container-highest: "#353532"
    on-surface-variant: "#C7C7C0"
    outline: "#90918B"
    outline-variant: "#464742"
    inverse-surface: "#E4E2DD"
    inverse-on-surface: "#30312E"
```

## Typography

**Red Hat Display** drives uppercase drop headlines and product titles with heavy geometric authority. **Commissioner** handles product descriptions, navigation, and UI labels with high legibility at small mobile sizes. **Spline Sans Mono** formats prices, garment weights, SKUs, and announcement bar copy.

```yaml
typography:
  display-lg:
    fontFamily: "Red Hat Display"
    fontSize: 56px
    fontWeight: 900
    lineHeight: 60px
    letterSpacing: -1.2px
  display-lg-mobile:
    fontFamily: "Red Hat Display"
    fontSize: 32px
    fontWeight: 900
    lineHeight: 36px
    letterSpacing: -0.8px
  headline-lg:
    fontFamily: "Red Hat Display"
    fontSize: 36px
    fontWeight: 800
    lineHeight: 42px
    letterSpacing: -0.6px
  headline-lg-mobile:
    fontFamily: "Red Hat Display"
    fontSize: 26px
    fontWeight: 800
    lineHeight: 30px
    letterSpacing: -0.4px
  headline-md:
    fontFamily: "Red Hat Display"
    fontSize: 24px
    fontWeight: 800
    lineHeight: 28px
    letterSpacing: -0.3px
  title-lg:
    fontFamily: "Commissioner"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Commissioner"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Commissioner"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Commissioner"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0.4px
  label-md:
    fontFamily: "Commissioner"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.5px
  label-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.6px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Mobile-first fluid grid with 16px outer margins and 12px product card gutters (`gap-3`), expanding on desktop (`md:` / `lg:`) to a 1280px max-width container with 24px–32px margins and 24px grid gutters (`gap-6`). Base spacing unit is 4px.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 48px
  page-margin: 16px
```

## Elevation & Depth

Flat editorial layering with zero drop shadows on cards. Hierarchy relies on tonal surface contrast (`#F7F5F0` ground vs `#FFFFFF` summary panels vs `#F0EEE9` image frames) and crisp 1px structural borders (`outline-variant` `#C7C7C0`). Sticky bars (announcement bar, filter bar, mobile PDP action dock) use solid opaque backgrounds with 1px borders—never `backdrop-blur`.

## Shapes

Sharp architectural `0px` corners on all product photography frames, size selectors, and structured summary boxes, contrasted with full `9999px` pill geometry on primary CTAs, filter chips, and collection badges.

```yaml
rounded:
  none: 0px
  sm: 2px
  DEFAULT: 0px
  md: 4px
  lg: 8px
  full: 9999px
```

## Motion & Micro-interaction

Snappy, mechanical state transitions (`120ms` ease-out) for size selection, filter pills, and hover states. Drawers, toasts, and accordions enter at `220ms` decelerating smoothly without layout bounce.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Direct, urban, French editorial streetwear—concise and assertive without marketing fluff.
- **Capitalisation:** Uppercase for drop titles, primary CTAs (`DÉCOUVRIR LA COLLECTION`, `AJOUTER AU PANIER`, `COMMANDER`), and technical badges (`DROP 01`, `NEW`, `SOLD OUT`); sentence case for product descriptions and navigation links.
- **Numbers & currency:** Euro suffix without space or with standard French formatting (`120€`, `65€`), tabular figures (`tabular-nums`).
- **Error & empty states:** Explicit, actionable French copy—e.g. `"Veuillez sélectionner une taille avant d'ajouter au panier."` and `"Votre panier est vide"` with a direct CTA back to the catalogue.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Accordion** → `@components/accordion.html` — `accordion-single`, `accordion-group`
- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Toast** → `@components/toast.html` — `toast-success`
