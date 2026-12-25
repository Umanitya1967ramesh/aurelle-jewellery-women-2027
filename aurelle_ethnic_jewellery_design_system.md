---
name: "Aurelle Heritage"
description: "Vibrant ethnic jewellery design system pairing deep aubergine plum and burnished gold with rani magenta, peacock teal, and editorial serif typography."
---

## Overview

Aurelle — Women's Jewellery celebrates heirloom craftsmanship, vibrant festive colour, and contemporary wearability. Designed for women exploring handcrafted chains, pendant sets, artistic bangles, ear studs, jhumkas, nose rings, and statement rings, the interface balances warm editorial poise with jewel-toned vibrancy. Surfaces stay luminous and airy so gold, kundan, meenakari, and temple jewellery photography commands attention, while deep plum and rani crimson anchor key actions and brand moments.

## Colors

The palette pairs **Aurelle Plum** and **Champagne Gold** from the brand mark with vibrant **Rani Crimson** (`primary`), **Peacock Teal** (`secondary`), and **Marigold Gold** (`tertiary`). Light mode uses warm blush-ivory surfaces so intricate metalwork and gemstones pop without harsh glare.

```yaml
colors:
  brand-plum: "#301B2C"
  on-brand-plum: "#F5EFE6"
  brand-gold: "#D9BE80"
  brand-ivory: "#FFFBF7"
  light:
    primary: "#AE1E51"
    on-primary: "#FFEFF0"
    primary-container: "#FF7196"
    on-primary-container: "#4D001D"
    secondary: "#006666"
    on-secondary: "#BBFFFE"
    secondary-container: "#A0F0F0"
    on-secondary-container: "#005C5C"
    tertiary: "#7B5400"
    on-tertiary: "#FFF0E0"
    tertiary-container: "#FDBB48"
    on-tertiary-container: "#583A00"
    error: "#B31B25"
    on-error: "#FFEFEE"
    surface: "#FFF8F5"
    surface-dim: "#F5C7E8"
    surface-bright: "#FFFBF7"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF0EB"
    surface-container: "#FCE5E1"
    surface-container-high: "#F8D7D4"
    surface-container-highest: "#F2C7C5"
    on-surface: "#301B2C"
    on-surface-variant: "#6E5467"
    outline: "#8B6E83"
    outline-variant: "#D9C3CE"
  dark:
    primary: "#FF8AA5"
    on-primary: "#620027"
    primary-container: "#FF7196"
    on-primary-container: "#4D001D"
    secondary: "#A0F0F0"
    on-secondary: "#005C5C"
    secondary-container: "#016A6A"
    on-secondary-container: "#D9FFFE"
    tertiary: "#FFCC7D"
    on-tertiary: "#634300"
    tertiary-container: "#FDBB48"
    on-tertiary-container: "#583A00"
    error: "#FF716C"
    on-error: "#490006"
    surface: "#1A0717"
    surface-dim: "#1A0717"
    surface-bright: "#40213B"
    surface-container-lowest: "#000000"
    surface-container-low: "#210C1E"
    surface-container: "#291125"
    surface-container-high: "#30162C"
    surface-container-highest: "#381C33"
    on-surface: "#FEDCF3"
    on-surface-variant: "#C2A2B8"
    outline: "#896D82"
    outline-variant: "#594053"
```

## Typography

**Playfair Display** brings high-contrast editorial grace to hero statements, mission headings, and collection titles. **Raleway** handles navigation, descriptions, and action labels with crisp geometric clarity, while **Red Hat Mono** formats prices, weights, and purity stamps with `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Playfair Display"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 58px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Playfair Display"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Playfair Display"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 44px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Playfair Display"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: 0px
  headline-md:
    fontFamily: "Playfair Display"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Raleway"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Raleway"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Raleway"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0.1px
  body-md:
    fontFamily: "Raleway"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0.15px
  label-lg:
    fontFamily: "Raleway"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Raleway"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.4px
  mono-md:
    fontFamily: "Red Hat Mono"
    fontSize: 15px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop screens use a centered max-width grid (`max-w-7xl`) with a 12-column structure and generous `24px` gutters. Mobile screens collapse to single- or two-column product grids with `16px` page padding. Spacing follows an 8px base rhythm.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 56px
  page-margin: 24px
```

## Elevation & Depth

Depth is expressed through warm tonal surface steps (`surface` -> `surface-container-low` -> `surface-container`) paired with delicate `outline-variant` hairlines and soft warm-plum ambient shadows on elevated cards and modals. Avoid heavy drop shadows or glassmorphism blurs.

## Shapes

Cards and jewellery showcases use soft, welcoming corners (`12px` to `16px`), while buttons and category filter pills use full pill radii (`9999px`) to echo smooth gemstones and bangles.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Interactions feel poised and tactile. Hover state transitions on jewellery cards and buttons land in `150ms` with smooth deceleration; drawer and modal entrances take `250ms`. Only `transform`, `opacity`, and color properties animate.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Warm, celebratory, and knowledgeable — honouring artisan heritage without sounding stiff or archaic.
- **Capitalisation:** Title Case for collection names, product titles, and navigation links; Sentence case for mission copy, descriptions, and helper text.
- **Button and action labels:** Clear verb-led shopping actions (`Add to Bag`, `Inquire on WhatsApp`, `Explore Collection`, `Filter Designs`).
- **Numbers and pricing:** Use `tabular-nums` with Indian Rupee (`₹`) formatting and clear metal/craft notes (e.g., `22K Gold Plated · Handcrafted Kemp`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
