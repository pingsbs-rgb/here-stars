---
name: "Namsan StarMap"
description: "Retro arcade dark-mode stargazing design system with pixel headings, glowing neon cyan/magenta constellation lines, and deep-night astronomical surfaces."
---

## Overview

Namsan StarMap is a dark-themed mobile stargazing interface blending **retro arcade** pixel typography with precision astronomical cartography. Designed for night-sky observers in Seoul, it pairs a deep-night near-black canvas with glowing neon cyan and magenta constellation lines, crisp tabular coordinates, and tactile arcade-inspired controls.

## Colors

The palette is anchored in a deep-night sky (`#05070E`) to preserve night vision and make glowing stars and neon constellation vectors pop.

- **Neon Cyan (`#00F0FF`):** Primary constellation vectors, compass markers, and active UI highlights.
- **Neon Magenta (`#FF2A85`):** Secondary constellation vectors, accent tags, and interactive focus rings.
- **Saturn Gold (`#FFD166`):** Planetary markers and bright magnitude highlights.
- **Star Red (`#FF6B4A`):** Red giant star accents such as Aldebaran and Betelgeuse.

```yaml
colors:
  neon-cyan: "#00F0FF"
  neon-magenta: "#FF2A85"
  saturn-gold: "#FFD166"
  star-red: "#FF6B4A"
  night-sky: "#05070E"
  night-surface: "#0B0E18"
  night-surface-high: "#14192B"
  light:
    primary: "#006970"
    on-primary: "#FFFFFF"
    primary-container: "#00F0FF"
    on-primary-container: "#006970"
    secondary: "#B60059"
    on-secondary: "#FFFFFF"
    secondary-container: "#E30071"
    on-secondary-container: "#FFFBFF"
    tertiary: "#785A00"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#FFD472"
    on-tertiary-container: "#785A00"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    background: "#FAF8FF"
    on-background: "#191B23"
    surface: "#FAF8FF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F2F3FE"
    surface-container: "#ECEDF9"
    surface-container-high: "#E7E7F3"
    on-surface: "#191B23"
    on-surface-variant: "#3B494B"
    outline: "#6A7A7B"
    outline-variant: "#B9CACB"
  dark:
    primary: "#DBFCFF"
    on-primary: "#00363A"
    primary-container: "#00F0FF"
    on-primary-container: "#006970"
    secondary: "#FFB1C5"
    on-secondary: "#65002F"
    secondary-container: "#E30071"
    on-secondary-container: "#FFFBFF"
    tertiary: "#FFF4E5"
    on-tertiary: "#3F2E00"
    tertiary-container: "#FFD472"
    on-tertiary-container: "#785A00"
    error: "#FFB4AB"
    on-error: "#690005"
    background: "#05070E"
    on-background: "#E1E2ED"
    surface: "#0B0E18"
    surface-container-lowest: "#05070E"
    surface-container-low: "#0B0E18"
    surface-container: "#14192B"
    surface-container-high: "#1D243C"
    on-surface: "#E1E2ED"
    on-surface-variant: "#B9CACB"
    outline: "#849495"
    outline-variant: "#3B494B"
```

## Typography

**Silkscreen** delivers crisp retro-arcade pixel letterforms for headings, compass labels, constellation names, and accent badges. **Space Grotesk** provides clean geometric legibility for body text and settings labels, while **Space Mono** renders coordinates, dates, and times with `tabular-nums` precision.

```yaml
typography:
  display-md:
    fontFamily: "Silkscreen"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: 0.5px
  display-md-mobile:
    fontFamily: "Silkscreen"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0.5px
  headline-md:
    fontFamily: "Silkscreen"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0.5px
  headline-sm:
    fontFamily: "Silkscreen"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.5px
  title-sm:
    fontFamily: "Space Grotesk"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-md:
    fontFamily: "Space Grotesk"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Space Grotesk"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Silkscreen"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 14px
    letterSpacing: 0.5px
  label-sm:
    fontFamily: "Space Mono"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 14px
    letterSpacing: 0.2px
  mono-sm:
    fontFamily: "Space Mono"
    fontSize: 11px
    fontWeight: 700
    lineHeight: 14px
    letterSpacing: 0.3px
```

## Layout & Spacing

Mobile-first single-viewport layout (`390px` width) centered around a full-bleed circular sky dome with minimal top HUD chrome and an on-demand settings drawer/sheet. Spacing follows a strict `4px` / `8px` grid.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  page-margin: 16px
```

## Elevation & Depth

Depth is conveyed through crisp 1px neon-tinted borders (`outline-variant` or `neon-cyan` at low opacity) and subtle outer glow on constellation vectors and active arcade panels, without heavy drop shadows or frosted glass blurs.

## Shapes

Retro arcade geometry favors crisp, slightly chamfered or tight corners (`4px` to `8px`) for HUD cards, tooltips, and settings controls, paired with `9999px` circular geometry for the sky dome, star nodes, and compass ring.

```yaml
rounded:
  none: 0px
  sm: 4px
  DEFAULT: 6px
  md: 8px
  lg: 12px
  full: 9999px
```

## Motion & Micro-interaction

Snappy, arcade-crisp transitions: star tooltips pop in within `120ms`, and the settings panel slides in smoothly over `220ms` with decelerating easing.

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
    duration: 160ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

Concise, observational, and astronomical. Labels use crisp title or uppercase pixel styling for compass/constellation tags and exact tabular numerals for coordinates (`37.5512° N, 126.9882° E`) and timestamps (`Dec 3 · 8:00 PM`). Action buttons name their exact outcome (`Reset to current time & location`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Tooltip** → `@components/tooltip.html` — `tooltip-standard`, `tooltip-dismissible`
