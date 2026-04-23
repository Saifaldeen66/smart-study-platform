---
name: Cognitive Clarity Dark
colors:
  surface: '#0b1326'
  surface-dim: '#0b1326'
  surface-bright: '#31394d'
  surface-container-lowest: '#060e20'
  surface-container-low: '#131b2e'
  surface-container: '#171f33'
  surface-container-high: '#222a3d'
  surface-container-highest: '#2d3449'
  on-surface: '#dae2fd'
  on-surface-variant: '#c6c5d5'
  inverse-surface: '#dae2fd'
  inverse-on-surface: '#283044'
  outline: '#908f9e'
  outline-variant: '#454653'
  surface-tint: '#bdc2ff'
  primary: '#bdc2ff'
  on-primary: '#131e8c'
  primary-container: '#818cf8'
  on-primary-container: '#101b8a'
  inverse-primary: '#4953bc'
  secondary: '#44e2cd'
  on-secondary: '#003731'
  secondary-container: '#03c6b2'
  on-secondary-container: '#004d44'
  tertiary: '#b9c8de'
  on-tertiary: '#233143'
  tertiary-container: '#8897ac'
  on-tertiary-container: '#212f40'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e0e0ff'
  primary-fixed-dim: '#bdc2ff'
  on-primary-fixed: '#000767'
  on-primary-fixed-variant: '#2f3aa3'
  secondary-fixed: '#62fae3'
  secondary-fixed-dim: '#3cddc7'
  on-secondary-fixed: '#00201c'
  on-secondary-fixed-variant: '#005047'
  tertiary-fixed: '#d4e4fa'
  tertiary-fixed-dim: '#b9c8de'
  on-tertiary-fixed: '#0d1c2d'
  on-tertiary-fixed-variant: '#39485a'
  background: '#0b1326'
  on-background: '#dae2fd'
  surface-variant: '#2d3449'
typography:
  headline-xl:
    fontFamily: Lexend
    fontSize: 40px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Lexend
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.25'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Lexend
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Lexend
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Lexend
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  body-sm:
    fontFamily: Lexend
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-md:
    fontFamily: Lexend
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Lexend
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1'
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 24px
  margin: 32px
---

## Brand & Style

The design system is engineered for deep focus, academic rigor, and cognitive efficiency. It is designed for researchers, students, and professionals who require a high-information-density environment that remains calm and legible. 

The style is **Minimalist and Corporate**, prioritizing functional clarity over decorative flair. In dark mode, the aesthetic shifts toward a "Mission Control" or "Digital Library" feel—authoritative yet unobtrusive. Every element exists to facilitate the absorption of information, using a dark, low-fatigue palette to reduce eye strain during long-form reading and analysis.

## Colors

The palette is anchored by a deep slate background to provide a sophisticated, non-black void that maintains a sense of depth. 

- **Primary (Indigo):** Used for primary actions, focus states, and key navigational elements.
- **Secondary (Teal):** Used for success states, data visualizations, and highlighting secondary insights.
- **Surface & Elevation:** Containers use a slightly lighter slate to create a tiered information hierarchy without relying on harsh shadows.
- **Typography:** High-contrast slate shades (50 and 100) ensure maximum readability against the dark backdrop, meeting strict accessibility standards for educational content.

## Typography

This design system utilizes **Lexend** exclusively. Originally designed to reduce visual stress and improve reading speed, Lexend provides the "academic" clarity required for high-density information.

Headlines use semi-bold weights with slight negative letter spacing to feel tight and authoritative. Body text maintains a generous line height (1.6x) to ensure large blocks of text are digestible. Labels utilize medium weights and uppercase styling for quick scanning of metadata and categories.

## Layout & Spacing

The layout follows a **Fixed Grid** philosophy for desktop (1280px max-width) and a **Fluid Grid** for smaller breakpoints. This ensures that academic content—like journals or data tables—remains centered and easy to track visually.

A strict 8px rhythm governs all spatial relationships. Elements are grouped using generous whitespace to prevent cognitive overload. Sidebars and navigation rails are fixed to provide constant context while the primary content area scrolls.

## Elevation & Depth

Depth is conveyed through **Tonal Layers** rather than heavy shadows. In this dark mode environment, higher elevation is represented by lighter surface colors.

- **Level 0 (Background):** #0F172A (The base canvas).
- **Level 1 (Cards/Surfaces):** #1E293B (Primary content containers).
- **Level 2 (Modals/Popovers):** #334155 (Used for temporary overlays).

A very subtle, low-opacity indigo stroke (1px, 10% opacity) may be applied to Level 1 and 2 surfaces to provide crisp definition against the background without appearing "heavy."

## Shapes

The design system uses a "ROUND_EIGHT" standard, applying a **0.5rem (8px)** corner radius to most UI components. This choice strikes a balance between the precision of sharp corners and the modern friendliness of fully rounded elements.

- **Buttons & Inputs:** 8px radius.
- **Cards & Containers:** 12px or 16px radius for larger surface areas.
- **Chips/Badges:** Fully pill-shaped to differentiate them from interactive buttons.

## Components

### Buttons
Primary buttons use the Vibrant Indigo (#818CF8) with white or Slate 50 text. Secondary buttons use a Slate 700 background or a ghost-style teal outline. 

### Input Fields
Inputs are styled with the #1E293B surface color and a subtle Slate 700 border. Upon focus, the border transitions to Vibrant Indigo with a soft outer glow of the same color (20% opacity).

### Cards
Cards are the primary container for academic modules. They use the #1E293B background with no shadow, relying on the contrast between the surface and the background for definition.

### Chips & Badges
Used for tagging topics or status. They should have a subtle background tint of the accent color (e.g., Teal at 15% opacity) with the foreground text using the full-strength accent color.

### Progress Bars & Indicators
Use the Vibrant Teal (#2DD4BF) for completion states and Indigo (#818CF8) for active/loading states to provide a clear distinction between "action" and "result."