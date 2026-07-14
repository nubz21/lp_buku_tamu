---
name: Lush Digital Heritage
colors:
  surface: '#f8faf7'
  surface-dim: '#d8dbd8'
  surface-bright: '#f8faf7'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f1'
  surface-container: '#eceeeb'
  surface-container-high: '#e7e9e6'
  surface-container-highest: '#e1e3e0'
  on-surface: '#191c1b'
  on-surface-variant: '#42493d'
  inverse-surface: '#2e312f'
  inverse-on-surface: '#eff1ee'
  outline: '#72796c'
  outline-variant: '#c2c9b9'
  surface-tint: '#3b6927'
  primary: '#3b6927'
  on-primary: '#ffffff'
  primary-container: '#a0d585'
  on-primary-container: '#2f5d1c'
  inverse-primary: '#a0d585'
  secondary: '#3d692b'
  on-secondary: '#ffffff'
  secondary-container: '#bdf1a4'
  on-secondary-container: '#436f31'
  tertiary: '#5d5f5f'
  on-tertiary: '#ffffff'
  tertiary-container: '#c6c7c7'
  on-tertiary-container: '#515353'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#bbf29e'
  primary-fixed-dim: '#a0d585'
  on-primary-fixed: '#062100'
  on-primary-fixed-variant: '#235110'
  secondary-fixed: '#bdf1a4'
  secondary-fixed-dim: '#a2d48a'
  on-secondary-fixed: '#052100'
  on-secondary-fixed-variant: '#265016'
  tertiary-fixed: '#e2e2e2'
  tertiary-fixed-dim: '#c6c6c7'
  on-tertiary-fixed: '#1a1c1c'
  on-tertiary-fixed-variant: '#454747'
  background: '#f8faf7'
  on-background: '#191c1b'
  surface-variant: '#e1e3e0'
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: 0em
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
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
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
  container-max: 1200px
  gutter: 24px
---

## Brand & Style

The brand personality for this design system is rooted in the concept of "Digital Growth." It targets event organizers, eco-conscious couples, and corporate hosts who value professional polish and environmental sustainability. The UI must evoke a sense of calm, hospitality, and modern efficiency.

The design style is **Minimalism** infused with **Soft Elevation**. By utilizing generous whitespace and a restricted, nature-inspired palette, the interface feels breathable and high-end. The aesthetic avoids unnecessary decoration, focusing instead on clear paths to action and a "paperless" digital tactility that feels as intentional as a physical guest book.

## Colors

The palette is anchored by a refreshing, organic green that symbolizes new beginnings and sustainability.

- **Primary (#A0D585):** Used for primary call-to-actions, brand accents, and success states. It provides a vibrant but soft focal point.
- **Secondary (#5E8C4A):** Used for high-contrast text, icons, and deep interactive states. This ensures legibility and adds a layer of professional maturity.
- **Neutral / Background (#F5F7F4):** A cool, slightly "leafy" grey used for page backgrounds and section dividers to reduce eye strain compared to pure white.
- **Surface (#FFFFFF):** Reserved for cards, input fields, and elevated containers to create a clear "layering" effect against the neutral background.

## Typography

This design system utilizes **Inter** for all roles to achieve a systematic, utilitarian, yet modern look. The typeface's tall x-height ensures excellent readability on mobile devices.

The hierarchy relies on subtle weight shifts rather than drastic size changes. Headlines use a tighter letter-spacing to feel more authoritative and "editorial," while body text maintains a generous line height to ensure maximum legibility for guests of all ages. Label styles are set in medium weights to distinguish them from standard body copy without requiring increased size.

## Layout & Spacing

The design system follows a **Fluid Grid** model based on an 8px square rhythm. 

- **Desktop:** A 12-column grid with a 1200px max-width container. Content is centered with large 80px (xl) vertical padding between major landing page sections to reinforce the minimalist aesthetic.
- **Tablet:** Shifts to an 8-column grid with 48px (lg) side margins. 
- **Mobile:** A 4-column grid with 24px (md) side margins. Typography scales down slightly, and multi-column card layouts stack vertically.

Margins and gutters are intentionally spacious to allow the "Eco-friendly" brand personality to breathe, preventing the UI from feeling cluttered or overwhelming.

## Elevation & Depth

Depth is achieved through **Ambient Shadows** and **Tonal Layers**. Instead of harsh borders, we use soft shadows to lift white surface containers off the light-grey background.

- **Level 1 (Base):** Neutral background (#F5F7F4).
- **Level 2 (Cards/Inputs):** White (#FFFFFF) surfaces with a very soft, 10% opacity shadow (Blur: 15px, Y: 4px) tinted with the Secondary color (#5E8C4A) to maintain a natural look.
- **Level 3 (Modals/Popovers):** Higher elevation with a 15% opacity shadow (Blur: 30px, Y: 10px).

Background blurs (Glassmorphism) are used sparingly for navigation bars (10px blur) to maintain context while scrolling.

## Shapes

The shape language is consistently **Rounded**. This softens the professional tone, making the digital guest book feel approachable and welcoming.

- **Standard Buttons & Inputs:** 0.5rem (8px) corner radius.
- **Content Cards:** 1rem (16px) corner radius for a friendly, modern container feel.
- **Feature Tags / Chips:** 1.5rem (24px) to create a "pill" shape that contrasts against square blocks of text.

## Components

### Buttons
- **Primary:** Solid #A0D585 with #5E8C4A text. High-contrast, no border.
- **Secondary:** Transparent background with a 1.5px border of #A0D585.
- **Hover States:** Subtle darken (5%) of background and a slight upward translate (-2px) to signify interactivity.

### Input Fields
- **Design:** White background with a soft 1px border (#E0E5DF). On focus, the border transitions to #A0D585 with a 4px soft glow (outer shadow).
- **Labels:** Small caps or medium weight Inter, placed above the field with 8px of spacing.

### Cards (Guest Entries)
- **Style:** White background, rounded-lg (16px), with the ambient shadow defined in the Elevation section. Guest names should use `headline-sm`, and timestamps should use `label-sm` in a muted secondary color.

### Chips & Badges
- **Status Tags:** Pill-shaped with a light tint of the primary color (15% opacity) and dark green text. Used for categories like "VIP," "RSVP Confirmed," or "Note Left."

### Navigation
- **Floating Header:** A slim, white, semi-transparent bar at the top with a subtle backdrop blur and a bottom-only soft shadow.