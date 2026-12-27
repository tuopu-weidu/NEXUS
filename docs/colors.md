# NEXUS Brand Color System

**Document:** Brand Color Guidelines  
**Version:** 1.0  
**Status:** Official Design Specification  
**Product:** NEXUS  
**Design Direction:** Aerospace Industrial Minimalism

---

## 01. Overview

NEXUS adopts a monochromatic industrial color system inspired by aerospace engineering, spacecraft interfaces, and modern industrial control systems.

The color system is built around three fundamental colors:

- Black
- White
- Industrial Gray

The purpose is to create a professional, precise, minimal, and highly readable visual identity.

### Brand Philosophy

**BLACK IS THE FOUNDATION.  
WHITE IS THE PRIMARY SIGNAL.  
GRAY DEFINES THE HIERARCHY.**

NEXUS does not rely on colorful visual decoration. Information hierarchy, contrast, typography, and precise spacing define the visual experience.

---

## 02. Primary Brand Colors

### 2.1 NEXUS Black

| Property | Value |
|---|---|
| Name | NEXUS Black |
| HEX | `#080808` |
| RGB | `8, 8, 8` |
| Role | Primary Brand Background |

Usage:

- Application background.
- Main navigation background.
- Full-screen interfaces.
- Brand presentations.
- Marketing materials.

NEXUS Black is the primary foundation of the visual identity.

### 2.2 NEXUS White

| Property | Value |
|---|---|
| Name | NEXUS White |
| HEX | `#FFFFFF` |
| RGB | `255, 255, 255` |
| Role | Primary Brand Foreground |

Usage:

- Main headings.
- Primary text.
- Active navigation.
- Primary buttons.
- Important numerical information.
- Key interface indicators.

White should be used selectively to establish visual hierarchy.

### 2.3 NEXUS Industrial Gray

| Property | Value |
|---|---|
| Name | Industrial Gray |
| HEX | `#777777` |
| RGB | `119, 119, 119` |
| Role | Secondary Brand Color |

Usage:

- Secondary text.
- Metadata.
- Supporting information.
- Inactive navigation.
- Technical labels.

---

## 03. UI Color Palette

### 3.1 Background Colors

| Token | HEX | Usage |
|---|---|---|
| `background` | `#080808` | Main application background |
| `background_secondary` | `#0D0D0D` | Secondary background |
| `surface` | `#121212` | Cards and containers |
| `surface_elevated` | `#191919` | Dialogs and elevated surfaces |
| `surface_highlight` | `#222222` | Highlighted surfaces |

### 3.2 Text Colors

| Token | HEX | Usage |
|---|---|---|
| `text_primary` | `#FFFFFF` | Primary text |
| `text_secondary` | `#A1A1A1` | Secondary text |
| `text_muted` | `#777777` | Supporting text |
| `text_disabled` | `#555555` | Disabled text |

### 3.3 Border Colors

| Token | HEX | Usage |
|---|---|---|
| `border_default` | `#282828` | Default component borders |
| `border_strong` | `#3A3A3A` | Emphasized borders |
| `border_subtle` | `#1D1D1D` | Subtle separators |

---

## 04. Semantic Colors

Semantic colors are used exclusively for functional status communication.

They must not replace the primary monochromatic identity.

| Token | HEX | Meaning |
|---|---|---|
| `status_success` | `#A7C8A8` | Successful operations |
| `status_warning` | `#E5B567` | Warnings |
| `status_danger` | `#D66B6B` | Errors and critical states |
| `status_info` | `#8BAED0` | Informational states |

### Status Examples

- ONLINE: Success
- OFFLINE: Muted Gray
- CONNECTING: Info
- WARNING: Warning
- ERROR: Danger
- COMPLETED: Success

Status indicators must include text or an appropriate icon. Color alone must never communicate critical information.

---

## 05. Color Usage Rules

### 5.1 General Distribution

Recommended visual balance:

| Color Group | Approximate Usage |
|---|---:|
| Black / Dark Backgrounds | 70% |
| Gray / Secondary Surfaces | 20% |
| White / Primary Elements | 9% |
| Semantic Colors | 1% |

These percentages are visual guidelines, not strict rendering requirements.

### 5.2 Primary Interface Rules

1. Main application background must use `#080808`.
2. Cards must use `#121212` or another approved surface token.
3. Primary text must use `#FFFFFF`.
4. Secondary text must use approved gray tokens.
5. Borders must remain subtle.
6. Semantic colors must only communicate functional states.
7. Gradients are not part of the default brand system.

### 5.3 Button Colors

**Primary Button**

- Background: `#FFFFFF`
- Text: `#080808`
- Border: None

**Secondary Button**

- Background: `#121212`
- Text: `#FFFFFF`
- Border: `#3A3A3A`

**Destructive Button**

- Background: `#121212`
- Text: `#D66B6B`
- Border: `#3A3A3A`

### 5.4 Card Colors

Default card:

- Background: `#121212`
- Border: `#282828`
- Title: `#FFFFFF`
- Description: `#A1A1A1`

Highlighted card:

- Background: `#191919`
- Border: `#3A3A3A`

Do not use colorful card backgrounds.

---

## 06. Typography and Color

Typography must maintain clear contrast.

| Element | Color |
|---|---|
| Main Heading | `#FFFFFF` |
| Section Heading | `#FFFFFF` |
| Body Text | `#A1A1A1` |
| Metadata | `#777777` |
| Disabled Text | `#555555` |
| Important Numbers | `#FFFFFF` |

Technical numerical values should use JetBrains Mono.

---

## 07. Android Implementation

All colors must be defined centrally in the NEXUS Design System.

Do not hardcode colors throughout individual screens.

### Kotlin Color Definitions

```kotlin
package com.nexus.core.designsystem.theme

import androidx.compose.ui.graphics.Color

object NexusColors {

    // Brand
    val Black = Color(0xFF080808)
    val White = Color(0xFFFFFFFF)
    val IndustrialGray = Color(0xFF777777)

    // Background
    val Background = Color(0xFF080808)
    val BackgroundSecondary = Color(0xFF0D0D0D)
    val Surface = Color(0xFF121212)
    val SurfaceElevated = Color(0xFF191919)
    val SurfaceHighlight = Color(0xFF222222)

    // Text
    val TextPrimary = Color(0xFFFFFFFF)
    val TextSecondary = Color(0xFFA1A1A1)
    val TextMuted = Color(0xFF777777)
    val TextDisabled = Color(0xFF555555)

    // Borders
    val BorderDefault = Color(0xFF282828)
    val BorderStrong = Color(0xFF3A3A3A)
    val BorderSubtle = Color(0xFF1D1D1D)

    // Semantic
    val Success = Color(0xFFA7C8A8)
    val Warning = Color(0xFFE5B567)
    val Danger = Color(0xFFD66B6B)
    val Info = Color(0xFF8BAED0)
}
```

### Implementation Requirements

- All colors must use centralized tokens.
- Components must reference design tokens.
- No arbitrary colors in feature modules.
- Theme changes must propagate consistently.
- Color contrast must be tested.

---

## 08. Accessibility

Color combinations must maintain readable contrast.

Requirements:

- Important text must meet WCAG AA contrast requirements where applicable.
- Disabled states must remain distinguishable.
- Status colors must include labels or icons.
- Avoid low-contrast text on dark backgrounds.
- Support Android accessibility settings.

---

## 09. Prohibited Color Usage

The following are not part of the default NEXUS brand identity:

- Neon gradients.
- Rainbow color palettes.
- Large purple or blue backgrounds.
- Excessive glowing effects.
- Decorative multicolor cards.
- Unnecessary colorful icons.
- Random accent colors.

Any future introduction of new colors must be documented and approved as part of the design system.

---

## 10. Brand Color Principles

**BLACK IS THE FOUNDATION.**

**WHITE IS THE PRIMARY SIGNAL.**

**GRAY DEFINES THE HIERARCHY.**

**COLOR COMMUNICATES STATUS.**

NEXUS maintains a disciplined monochromatic visual identity inspired by aerospace engineering and industrial precision.

**NEXUS — CONTROL YOUR DIGITAL WORLD.**
