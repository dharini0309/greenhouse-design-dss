---
name: "Greenhouse Designer — Smart DSS"
description: "Precision agricultural engineering design system combining a dark navy navigation rail with a crisp light-grey workspace, teal and cyan telemetry accents, and technical typography."
---

## Overview

Greenhouse Designer — Smart DSS is a commercial agricultural engineering and smart decision-support platform. Its visual language projects technical authority, spatial clarity, and environmental precision. A deep navy navigation rail anchors the application, while a bright, clean white and cool-slate workspace keeps complex engineering calculations, psychometric charts, and 2D/3D structural blueprints legible without visual fatigue. Teal and cyan accents highlight active telemetry, airflow vectors, and primary actions—avoiding heavy green backgrounds in favor of crisp engineering contrast.

## Colors

The palette establishes a refined agricultural engineering SaaS aesthetic anchored by Deep Navy (`#14243A`), Slate Blue (`#263B53`), and Teal (`#159B91`) against a crisp `#F4F6F9` workspace with pure `#FFFFFF` cards and `#E3E8EF` hairline borders.

```yaml
colors:
  primary: "#14243A"
  on-primary: "#FFFFFF"
  primary-container: "#E6F4F3"
  on-primary-container: "#14243A"
  secondary: "#263B53"
  on-secondary: "#FFFFFF"
  secondary-container: "#EBF1F6"
  on-secondary-container: "#1C2938"
  tertiary: "#924628"
  on-tertiary: "#FFFFFF"
  tertiary-container: "#FFEDE7"
  on-tertiary-container: "#370E00"
  sidebar: "#14243A"
  on-sidebar: "#FFFFFF"
  sidebar-hover: "#263B53"
  sidebar-active: "#1B3B4B"
  on-sidebar-active: "#FFFFFF"
  sidebar-muted: "#CBD5E1"
  sidebar-border: "#263B53"
  background: "#F4F6F9"
  on-background: "#1C2938"
  surface: "#F4F6F9"
  surface-container-lowest: "#FFFFFF"
  surface-container-low: "#F8FAFC"
  surface-container: "#EEF2F6"
  surface-container-high: "#E3E8EF"
  on-surface: "#1C2938"
  on-surface-variant: "#5A677D"
  outline: "#5A677D"
  outline-variant: "#E3E8EF"
  success: "#047857"
  on-success: "#FFFFFF"
  success-container: "#D1FAE5"
  on-success-container: "#064E3B"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
  error-container: "#FFDAD6"
  on-error-container: "#93000A"
  cyan-accent: "#2DD4BF"
  teal-accent: "#159B91"
```

## Typography

**Inter** provides crisp, modern SaaS legibility across all headings, navigation, labels, and form controls, paired with **Spline Sans Mono** for coordinates, engineering formulas, dimensional measurements, and tabular telemetry.

```yaml
typography:
  display-lg:
    fontFamily: "Inter"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Inter"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Inter"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.2px
  headline-sm:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.1px
  title-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  title-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 18px
    letterSpacing: 0px
  label-md:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.1px
  mono-lg:
    fontFamily: "Spline Sans Mono"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

The application uses a fixed 260px dark navy left navigation sidebar on desktop (`>= 1024px`) paired with a fluid workspace container (`max-w-[1440px]`) on a 12-column CSS Grid with `24px` gutters (`gap-6`) and `24px`–`32px` outer padding. On mobile and tablet viewports, the sidebar collapses behind a top header drawer toggle and multi-column grids stack cleanly to single or two-column layouts.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 24px
```

## Elevation & Depth

Cards sit on `#FFFFFF` (`surface-container-lowest`) against the `#F4F7FB` (`surface`) workspace with crisp `1px` `outline-variant` (`#CBD5E1`) borders and subtle ambient shadows (`0 1px 3px rgba(12, 27, 51, 0.06)`). Interactive 2D/3D engineering viewports use a dark technical blueprint frame (`#0C1B33`) to make structural lines, airflow vectors, and measurement callouts pop with CAD-grade precision.

## Shapes

Rounded architectural corners (`12px` for cards, `8px` for inputs and buttons, `9999px` for status pills and step badges) balance technical precision with approachable clarity.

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

Interactions are crisp and engineering-focused. State changes on buttons, tabs, and sidebar items resolve in `120ms` with `ease-out`, while view transitions and modal/drawer entrances settle in `220ms`. Airflow vector arrows in 2D/3D diagrams animate smoothly along their flow axis to communicate ventilation direction without distracting from numeric readings.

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

Copy is clear, technical, and action-oriented—designed for agricultural engineers, researchers, and commercial growers. Use sentence case for headings and labels, explicit SI units (`m`, `m²`, `m³`, `m³/h`, `°C`, `%`, `m/s`, `kW`, `L/h`) on every metric, `tabular-nums` on all numeric readouts, and verb-led primary actions (e.g., `Create New Design`, `Calculate Cooling Load`, `Export Engineering PDF`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
