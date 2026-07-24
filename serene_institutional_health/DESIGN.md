---
name: Serene Institutional Health
colors:
  surface: '#f8f9ff'
  surface-dim: '#c4dcff'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d2e4ff'
  on-surface: '#001c37'
  on-surface-variant: '#43474f'
  inverse-surface: '#18324e'
  inverse-on-surface: '#eaf1ff'
  outline: '#737780'
  outline-variant: '#c3c6d0'
  surface-tint: '#3d608e'
  primary: '#002040'
  on-primary: '#ffffff'
  primary-container: '#083561'
  on-primary-container: '#7c9fd1'
  inverse-primary: '#a6c8fd'
  secondary: '#006491'
  on-secondary: '#ffffff'
  secondary-container: '#52bdfe'
  on-secondary-container: '#004a6c'
  tertiary: '#00222d'
  on-tertiary: '#ffffff'
  tertiary-container: '#003949'
  on-tertiary-container: '#59a6c3'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d4e3ff'
  primary-fixed-dim: '#a6c8fd'
  on-primary-fixed: '#001c39'
  on-primary-fixed-variant: '#224875'
  secondary-fixed: '#c9e6ff'
  secondary-fixed-dim: '#8aceff'
  on-secondary-fixed: '#001e2f'
  on-secondary-fixed-variant: '#004b6f'
  tertiary-fixed: '#b9eaff'
  tertiary-fixed-dim: '#85d1ef'
  on-tertiary-fixed: '#001f29'
  on-tertiary-fixed-variant: '#004d62'
  background: '#f8f9ff'
  on-background: '#001c37'
  surface-variant: '#d2e4ff'
typography:
  headline-xl:
    fontFamily: Lora
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-lg:
    fontFamily: Lora
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Lora
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Lora
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Lora
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style

This design system is built to convey institutional authority, family-centered care, and medical excellence for hospital networks. Drawing inspiration from the provided logo, the visual language utilizes a "Shield of Care" motif—combining the reliability of deep blues with the approachable warmth of light, airy backgrounds.

The aesthetic follows a **Minimalist Corporate** approach. It avoids clinical coldness by utilizing generous whitespace, soft-edged geometry, and editorial-grade typography. The goal is to evoke a sense of calm, precision, and premium hospitality within a high-stakes healthcare environment. The focus is exclusively on hospital systems, emergency departments, and specialized clinics rather than individual practitioner branding.

## Colors

The palette is anchored by **Primary Dark (#083561)**, used for navigation and high-level structural elements to instill confidence. **Primary Blue (#32A5E5)** serves as the main interactive color for actions and highlights, while **Light Blue (#89D5F3)** is reserved for soft accents and subtle status indicators.

The **Background (#ECF8FA)** is a cool-tinted off-white, providing a softer alternative to pure white that reduces eye strain and reinforces a clean, sanitized, yet welcoming atmosphere. **Secondary Blue Gray (#5C7494)** is used primarily for secondary text and borders to maintain high legibility without the harshness of pure black.

## Typography

The design system uses **Lora** as the primary typeface for both headlines and body copy. As a modern serif with brushed curves, it provides the intellectual weight of a medical journal while remaining legible and elegant. For functional elements, **Plus Jakarta Sans** is introduced as a supporting sans-serif for labels, buttons, and navigation items to ensure clarity and modern utility.

For mobile devices, `headline-xl` should scale down to 32px, and `headline-lg` should scale to 24px. Body sizes remain consistent across devices to prioritize readability for all age groups.

## Layout & Spacing

The layout utilizes a **Fixed Grid** model on desktop (1280px max-width) and a **Fluid Grid** on mobile. The spacing rhythm is intentionally generous, using "breathable" margins to reduce cognitive load—crucial in a healthcare context.

- **Desktop:** 12-column grid, 24px gutters, 64px side margins.
- **Tablet:** 8-column grid, 20px gutters, 32px side margins.
- **Mobile:** 4-column grid, 16px gutters, 16px side margins.

Horizontal sections should utilize the `lg` (48px) or `xl` (80px) spacing units to separate distinct hospital departments or service categories.

## Elevation & Depth

Visual hierarchy is established through **Ambient Shadows** and **Tonal Layering**. Surfaces do not use heavy black shadows; instead, they utilize a soft, diffused Primary Dark tint: `0px 4px 20px rgba(8, 53, 97, 0.08)`.

Lower-level containers (like background cards) use a simple 1px border in `Secondary Blue Gray` at 10% opacity, while primary interactive cards (like hospital finders) use the soft shadow to appear "lifted." This creates a tactile sense of depth without overwhelming the minimalist aesthetic.

## Shapes

The shape language is defined by the **Rounded (16px)** standard for all primary containers and buttons. This radius removes sharp, clinical edges, replacing them with a friendlier, human-centric geometry. 

- **Primary Cards:** 16px (rounded-lg).
- **Secondary Buttons/Inputs:** 8px (standard).
- **Full Radius:** Used for status chips (e.g., "Open 24/7") and iconography backgrounds to maintain the "Shield" and "Heart" themes from the logo.

## Components

### Buttons
- **Primary:** Solid `Primary Blue` with white `Plus Jakarta Sans` text. High contrast, 8px rounded corners.
- **Secondary:** Outlined `Primary Dark` (1.5px stroke) with a subtle hover state using a 5% opacity `Primary Dark` fill.

### Input Fields
Inputs should be clean with a 1px `Secondary Blue Gray` border. On focus, the border transitions to `Primary Blue` with a 4px soft glow in `Light Blue`.

### Hospital Cards
These are the core of the design. They feature a 16px radius, a soft ambient shadow, and a top-aligned image. Metadata (e.g., "Emergency Services") should use `label-sm` in all-caps for high scannability.

### Search & Filters
A prominent, centered search bar on the landing page should use a large 24px shadow and a 32px height to signify its importance as the primary tool for locating care centers.

### Chips & Badges
Use `Light Blue` backgrounds with `Primary Dark` text for tags like "Specialist," "General Surgery," or "Pediatrics." These help users filter complex hospital service lists quickly.