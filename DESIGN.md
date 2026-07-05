---
name: Cosmic Minimalism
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
  on-surface-variant: '#c4c7c8'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#303030'
  outline: '#8e9192'
  outline-variant: '#444748'
  surface-tint: '#c6c6c7'
  primary: '#ffffff'
  on-primary: '#2f3131'
  primary-container: '#e2e2e2'
  on-primary-container: '#636565'
  inverse-primary: '#5d5f5f'
  secondary: '#c0c1ff'
  on-secondary: '#1000a9'
  secondary-container: '#3131c0'
  on-secondary-container: '#b0b2ff'
  tertiary: '#ffffff'
  on-tertiary: '#2b3137'
  tertiary-container: '#dde3eb'
  on-tertiary-container: '#5f656c'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c7'
  on-primary-fixed: '#1a1c1c'
  on-primary-fixed-variant: '#454747'
  secondary-fixed: '#e1e0ff'
  secondary-fixed-dim: '#c0c1ff'
  on-secondary-fixed: '#07006c'
  on-secondary-fixed-variant: '#2f2ebe'
  tertiary-fixed: '#dde3eb'
  tertiary-fixed-dim: '#c1c7cf'
  on-tertiary-fixed: '#161c22'
  on-tertiary-fixed-variant: '#41474e'
  background: '#131313'
  on-background: '#e2e2e2'
  surface-variant: '#353535'
typography:
  display-2xl:
    fontFamily: Sora
    fontSize: 72px
    fontWeight: '700'
    lineHeight: 80px
    letterSpacing: 0.05em
  display-2xl-mobile:
    fontFamily: Sora
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 52px
    letterSpacing: 0.02em
  headline-lg:
    fontFamily: Sora
    fontSize: 40px
    fontWeight: '600'
    lineHeight: 48px
    letterSpacing: 0.02em
  headline-lg-mobile:
    fontFamily: Sora
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 38px
    letterSpacing: 0.01em
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
    letterSpacing: 0em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: 0em
  label-sm:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.1em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-max: 1440px
  gutter: 32px
  margin-desktop: 80px
  margin-mobile: 24px
  section-gap: 160px
---

## Brand & Style
The design system embodies "Cosmic Minimalism"—a premium, high-fidelity aesthetic that blends the precision of aerospace engineering with the sleekness of modern consumer electronics. It targets an audience that values sophistication, quiet luxury, and technological prowess.

The UI should evoke a sense of vastness and cinematic focus. By utilizing a pure black foundation, the interface mimics the vacuum of space, allowing content to "float" as singular, luminous focal points. The style is a hybrid of **Minimalism** and **Glassmorphism**, characterized by ultra-thin strokes, refined transparency, and subtle atmospheric glows that suggest light reflecting off high-end materials.

## Colors
The palette is strictly anchored in a true-black environment to maximize OLED contrast and depth. 

- **Background:** Always `#000000`. Use varying levels of transparency and blur for layering rather than lighter solid grays.
- **Primary:** Pure White (`#FFFFFF`) for high-priority typography and essential icons.
- **Accent (Deep Indigo):** Used sparingly for interactive states or subtle "starlight" glows.
- **Neutral (Orbit Grays):** A range of cool-toned grays used for borders and secondary metadata.
- **Glass:** Semi-transparent whites (5-10% opacity) with high background blur (20px+) to create depth without sacrificing the black base.

## Typography
Typography is the primary driver of the premium feel. **Sora** provides a wide, geometric structure for headlines, evoking technical precision. **Inter** handles body copy for maximum legibility, while **Geist** is reserved for labels and mono-style data points to lean into the "Nothing" tech aesthetic.

Key principles:
- **Wide Tracking:** Increase letter spacing for all uppercase labels and display headlines.
- **Vertical Rhythm:** Use generous line heights to prevent "cluttering" the vacuum of the layout.
- **Contrast:** High contrast between oversized headlines and petite, technical labels.

## Layout & Spacing
This design system utilizes a **Fluid Grid** with asymmetric focal points. The goal is to avoid perfectly symmetrical blocks, instead using whitespace to direct the eye toward cinematic imagery or key messaging.

- **Desktop:** 12-column grid. Elements often span 5 or 7 columns to create visual tension.
- **Whitespace:** Use "Massive Whitespace"—double the standard industry padding (e.g., 160px between sections) to simulate the scale of space.
- **Alignment:** Mix center-aligned hero typography with left-aligned technical data lists to create a sophisticated, editorial rhythm.

## Elevation & Depth
Elevation is achieved through **Glassmorphism** and light-based hierarchy rather than traditional shadows.

1.  **Level 0 (Base):** Pure `#000000`.
2.  **Level 1 (Plates):** High-blur (40px) surfaces with 1px border at 10% opacity. Borders should have a slight linear gradient (top-left to bottom-right) to simulate a light source.
3.  **Level 2 (Active):** Subtle "Starlight" glow. Use a 15% opacity Indigo drop shadow with a massive blur (50px+) to create an atmospheric aura around interactive elements.
4.  **Transitions:** Content should fade in and scale up slightly (1% zoom) when entering the viewport, mimicking a camera lens focusing.

## Shapes
Shapes are disciplined and geometric. While the "Rounded" setting is used (0.5rem base), it is applied with mechanical precision. Large containers and cards should use `rounded-xl` (1.5rem) to feel more like high-end industrial design (similar to a smartphone chassis), while buttons remain more conservatively rounded to maintain a serious tone.

## Components
- **Buttons:** Primary buttons are solid White with Black text. Secondary buttons are "Ghost" style with a 1px White border (30% opacity) and no fill. On hover, the border opacity hits 100%.
- **Cards:** Glassmorphic plates. Use `backdrop-filter: blur(24px)` and a thin `0.5px` border. Background should be `rgba(255, 255, 255, 0.03)`.
- **Inputs:** Underline-only or very subtle glass containers. Focus state is indicated by the 1px border glowing white or indigo.
- **Chips/Labels:** Small, all-caps, monospaced text (Geist) inside a pill-shaped border.
- **Lists:** Clean dividers using 10% white opacity. Metadata is right-aligned in a secondary gray color.
- **Orbital Elements:** Circular decorative elements with rotating gradients can be used as background accents behind key products or planetary imagery.