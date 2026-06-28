---
name: High-Performance Monolith
colors:
  surface: '#131313'
  surface-dim: '#131313'
  surface-bright: '#393939'
  surface-container-lowest: '#0e0e0e'
  surface-container-low: '#1b1b1b'
  surface-container: '#1f1f1f'
  surface-container-high: '#2a2a2a'
  surface-container-highest: '#353535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#cfc4c5'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#303030'
  outline: '#988e90'
  outline-variant: '#4c4546'
  surface-tint: '#c6c6c6'
  primary: '#c6c6c6'
  on-primary: '#303030'
  primary-container: '#000000'
  on-primary-container: '#757575'
  inverse-primary: '#5e5e5e'
  secondary: '#c6c6c7'
  on-secondary: '#2f3131'
  secondary-container: '#454747'
  on-secondary-container: '#b4b5b5'
  tertiary: '#c6c6c6'
  on-tertiary: '#303030'
  tertiary-container: '#000000'
  on-tertiary-container: '#757575'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c6'
  on-primary-fixed: '#1b1b1b'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#e2e2e2'
  secondary-fixed-dim: '#c6c6c7'
  on-secondary-fixed: '#1a1c1c'
  on-secondary-fixed-variant: '#454747'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c6'
  on-tertiary-fixed: '#1b1b1b'
  on-tertiary-fixed-variant: '#474747'
  background: '#131313'
  on-background: '#e2e2e2'
  surface-variant: '#353535'
typography:
  display:
    fontFamily: Geist
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.1'
    letterSpacing: -0.04em
  headline-lg:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.03em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Geist
    fontSize: 20px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: -0.02em
  body-lg:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
    letterSpacing: -0.01em
  body-md:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
    letterSpacing: '0'
  label-sm:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.02em
  mono:
    fontFamily: jetbrainsMono
    fontSize: 13px
    fontWeight: '400'
    lineHeight: '1.5'
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 4px
  container-max: 1440px
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 32px
  stack-xs: 4px
  stack-sm: 8px
  stack-md: 16px
  stack-lg: 24px
---

## Brand & Style
The design system embodies a "High-Performance Monolith" aesthetic—prioritizing speed, precision, and executive clarity. It is designed for power users who manage complex social data and AI-driven workflows. 

The style is a fusion of **Minimalism** and **Modern Corporate**, drawing inspiration from developer-centric tools. It utilizes high-density layouts, purposeful whitespace, and a strict adherence to a monochromatic foundation. The emotional response should be one of "engineered reliability"—where the UI feels like a professional instrument rather than a consumer toy. Key visual markers include razor-thin strokes, high-contrast typography, and a rejection of decorative flourishes in favor of functional elegance.

## Colors
The palette is rooted in a strict monochromatic scale to ensure that content and AI insights remain the focal point. 

- **Primary & Neutral:** True Black (#000000) and Pure White (#FFFFFF) form the base. In Dark Mode, backgrounds are pure black to maximize contrast and reduce power consumption on OLED displays. In Light Mode, a slight off-white (#FAFAFA) may be used for secondary containers to prevent eye strain.
- **Accents:** "Performance Blue" (#0066FF) is used exclusively for primary actions, active states, and progress indicators. "Success Emerald" (#10B981) is reserved for growth metrics and positive AI confirmations.
- **Status Colors:** Use a neutral grey scale for inactive elements, only introducing color for functional signaling.

## Typography
The system uses **Geist** for its technical, systematic feel. The type hierarchy is built on "Tight Tracking"—negative letter spacing on larger headlines to create a compact, high-end editorial look.

- **Headlines:** Should be bold and impactful, using optical sizing to ensure legibility at large scales.
- **Body:** Set at 14px for standard dashboard views to maximize information density.
- **Labels:** Used for metadata and small UI triggers, often in uppercase with slight tracking increase to ensure readability at 12px.
- **Mono:** JetBrains Mono is utilized for AI prompts, raw data strings, and timestamp IDs.

## Layout & Spacing
This design system utilizes a **Fixed Grid** philosophy for desktop dashboards to maintain alignment across complex data visualizations, transitioning to a **Fluid Grid** for mobile.

- **Grid:** A 12-column grid with 16px gutters. In dense "Command Center" views, the grid can be subdivided into 24 columns for micro-aligning small widgets.
- **Rhythm:** All spacing is derived from a 4px base unit. 
- **Desktop:** 32px outer margins. Content is centered with a max-width of 1440px for standard views.
- **Mobile:** 16px margins. Complex sidebars collapse into a bottom navigation bar or a "Command K" style search overlay.

## Elevation & Depth
Depth is achieved through **Tonal Layers** and **Low-Contrast Outlines** rather than heavy shadows.

- **Borders:** A universal 1px border is the primary separator. In Dark Mode, use `rgba(255,255,255,0.1)`. In Light Mode, use `rgba(0,0,0,0.08)`.
- **Glassmorphism:** Use sparingly for elevated surfaces like Modals or Popovers. Apply a 20px backdrop blur with a semi-transparent background (`#000000` at 70% opacity in dark mode).
- **Z-Index Strategy:**
  - Level 0: Pure Black background.
  - Level 1: Mapped containers (1px border, no fill).
  - Level 2: Floating menus/tooltips (Backdrop blur + subtle 1px border).

## Shapes
The shape language is "Engineered Precision." Avoid large radii that create a "bubbly" appearance.

- **Standard Elements:** 4px (Soft) for buttons, inputs, and small cards.
- **Large Containers:** 8px (rounded-lg) for main dashboard panels or modal windows.
- **Interactive States:** Use sharp corners for focus rings to maintain the technical aesthetic.

## Components
- **Buttons:** 
  - *Primary:* Solid White (Dark Mode) or Solid Black (Light Mode). No gradients. 
  - *Secondary:* Ghost style with 1px border. 
  - *Size:* Compact height (32px or 36px) to maintain density.
- **Inputs:** 1px border, 4px radius. On focus, the border changes to Performance Blue. Placeholder text should be low-contrast grey.
- **Chips/Tags:** Rectangular with 2px radius. Use for category labels or AI confidence scores. Monospace font preferred for numeric values.
- **Cards:** No shadows. Use 1px borders to define boundaries. Headers within cards should have a subtle bottom border.
- **Lists:** High-density rows (40px height). Hover states should use a subtle grey highlight (#111111 in dark mode).
- **Command Menu:** A central UI component. High-blur background, 100% width on mobile, centered modal on desktop. Features "Search" with a Geist Mono shortcut indicator (e.g., `⌘K`).