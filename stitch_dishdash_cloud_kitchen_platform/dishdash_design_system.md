---
name: "DishDash Culinary Marketplace"
description: "A warm, editorial light-mode design system for DishDash, pairing vermilion kitchen energy with forest-green community trust."
---

## Overview

DishDash is a cloud-kitchen and home-chef marketplace that brings home-cooked meals to your doorstep while empowering local culinary entrepreneurs. The design system balances vibrant appetite appeal with grounded, neighborhood authenticity—combining warm cream surfaces, crisp 12px cards, and editorial serif headlines with humanist body copy.

- **Audience:** Hungry neighborhood diners seeking authentic home-cooked meals, and aspiring home chefs launching zero-overhead cloud kitchens.
- **Style:** Warm Editorial Marketplace—tonal surface layering without heavy drop shadows, generous whitespace, and clear dual-sided calls to action.

## Colors

The palette pairs DishDash's signature vermilion (`primary` / `primary-container`) with a grounded forest green (`secondary`) that highlights chef empowerment, zero-commission fairness, and fresh local ingredients. Surfaces step warmly from `#FFF8F6` cream to `#FFFFFF` elevated cards.

```yaml
colors:
  brand-vermilion: "#E03A00"
  brand-forest: "#1E4D3B"
  light:
    primary: "#AD2B00"
    on-primary: "#FFFFFF"
    primary-container: "#D93800"
    on-primary-container: "#FFFBFF"
    secondary: "#396754"
    on-secondary: "#FFFFFF"
    secondary-container: "#BBEED5"
    on-secondary-container: "#204F3D"
    tertiary: "#0055C7"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#006CF9"
    on-tertiary-container: "#FEFCFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFF8F6"
    on-background: "#281813"
    surface: "#FFF8F6"
    surface-dim: "#F2D3CC"
    surface-bright: "#FFF8F6"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF1ED"
    surface-container: "#FFE9E4"
    surface-container-high: "#FFE2DB"
    surface-container-highest: "#FBDCD4"
    on-surface: "#281813"
    surface-variant: "#FFDBD1"
    on-surface-variant: "#5C4039"
    outline: "#906F67"
    outline-variant: "#E5BEB4"
    inverse-surface: "#3F2C27"
    inverse-on-surface: "#FFEDE9"
    inverse-primary: "#FFB5A1"
  dark:
    primary: "#FFB5A1"
    on-primary: "#601400"
    primary-container: "#FF5626"
    on-primary-container: "#1A0200"
    secondary: "#A0D1B9"
    on-secondary: "#033827"
    secondary-container: "#204F3D"
    on-secondary-container: "#8FC0A8"
    tertiary: "#B0C6FF"
    on-tertiary: "#002C6F"
    tertiary-container: "#578CFF"
    on-tertiary-container: "#00071F"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#1F0F0B"
    on-background: "#FBDCD4"
    surface: "#1F0F0B"
    surface-dim: "#1F0F0B"
    surface-bright: "#48352F"
    surface-container-lowest: "#190A07"
    surface-container-low: "#281813"
    surface-container: "#2C1B17"
    surface-container-high: "#382621"
    surface-container-highest: "#43302B"
    on-surface: "#FBDCD4"
    surface-variant: "#5C4039"
    on-surface-variant: "#E5BEB4"
    outline: "#AC8980"
    outline-variant: "#5C4039"
    inverse-surface: "#FBDCD4"
    inverse-on-surface: "#3F2C27"
    inverse-primary: "#B22C00"
```

## Typography

**Fraunces** brings editorial warmth and craft to display and section headlines, **Proza Libre** delivers crisp humanist legibility for UI controls and descriptions, and **Fragment Mono** formats prices, delivery times, and kitchen metrics with tabular precision.

```yaml
typography:
  display-lg:
    fontFamily: "Fraunces"
    fontSize: 52px
    fontWeight: 700
    lineHeight: 58px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Fraunces"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Fraunces"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 44px
    letterSpacing: -0.4px
  headline-lg-mobile:
    fontFamily: "Fraunces"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Fraunces"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.2px
  title-lg:
    fontFamily: "Proza Libre"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Proza Libre"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Proza Libre"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Proza Libre"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Proza Libre"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Proza Libre"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Proza Libre"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Fragment Mono"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop layouts use a **Fixed-Max-Width 12-column grid** (`max-w-7xl` / `1280px`) with `24px` page margins and `24px` column gutters, collapsing cleanly to single-column fluid stacks on mobile. Sections breathe with `80px` vertical rhythm (`section`) so each story—ordering, chef empowerment, and waitlist—has clear focus.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 80px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layering** (`surface` → `surface-container-low` → `surface-container-lowest`) and subtle `1px` `outline-variant` borders rather than heavy drop shadows. Interactive cards lift slightly on hover via border contrast and tonal shift.

## Shapes

Cards use a crisp `12px` (`md`) radius, primary action buttons and inputs use `8px` (`DEFAULT`), and status tags or category pills use `9999px` (`full`).

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Interactions are brisk and grounded: button and card state transitions settle in `120ms`, while panels and drawers enter smoothly in `220ms`. Respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color.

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
```

## Voice & Content Strategy

- **Tone:** Warm, neighborly, and direct. Celebrate real home cooks and real food without corporate buzzwords.
- **Capitalisation:** Sentence case for headings and body copy; concise verb-first labels on buttons (`Browse Kitchens`, `Open Your Kitchen`, `Join Waitlist`).
- **Metrics & Pricing:** Always display delivery times (`22–30 min`), ratings (`4.9`), and commission rates (`0% platform fee`) with `tabular-nums`.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
