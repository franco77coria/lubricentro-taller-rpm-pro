---
name: Mechanical Premium
colors:
  surface: '#f8f9ff'
  surface-dim: '#cbdbf5'
  surface-bright: '#f8f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#eff4ff'
  surface-container: '#e5eeff'
  surface-container-high: '#dce9ff'
  surface-container-highest: '#d3e4fe'
  on-surface: '#0b1c30'
  on-surface-variant: '#45464d'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#76777d'
  outline-variant: '#c6c6cd'
  surface-tint: '#565e74'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#131b2e'
  on-primary-container: '#7c839b'
  inverse-primary: '#bec6e0'
  secondary: '#ac3400'
  on-secondary: '#ffffff'
  secondary-container: '#fd6b36'
  on-secondary-container: '#5d1900'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#271901'
  on-tertiary-container: '#98805d'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dae2fd'
  primary-fixed-dim: '#bec6e0'
  on-primary-fixed: '#131b2e'
  on-primary-fixed-variant: '#3f465c'
  secondary-fixed: '#ffdbd0'
  secondary-fixed-dim: '#ffb59d'
  on-secondary-fixed: '#390c00'
  on-secondary-fixed-variant: '#832600'
  tertiary-fixed: '#fcdeb5'
  tertiary-fixed-dim: '#dec29a'
  on-tertiary-fixed: '#271901'
  on-tertiary-fixed-variant: '#574425'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
  slate-surface: '#F8FAFC'
  electric-blue: '#3B82F6'
  success-green: '#10B981'
  warning-amber: '#F59E0B'
typography:
  display-lg:
    fontFamily: Hanken Grotesk
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Hanken Grotesk
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Hanken Grotesk
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  title-md:
    fontFamily: Hanken Grotesk
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-caps:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
  status-label:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '500'
    lineHeight: 16px
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 8px
  container-margin: 24px
  gutter: 16px
  stack-sm: 12px
  stack-md: 24px
  stack-lg: 48px
---

## Brand & Style
The design system is engineered to feel like a high-performance diagnostic tool—precise, reliable, and premium. It targets workshop owners and mechanics who require a professional interface that balances automotive grit with Apple-native elegance.

The aesthetic follows a **Modern/Apple-Native** direction. It leverages "Mechanical Premium" cues: deep, industrial charcoals paired with high-contrast surfaces and surgical hits of accent color. The UI utilizes generous whitespace to reduce cognitive load in busy workshop environments, while glassmorphism and subtle gradients provide a sense of depth and technical sophistication.

## Colors
The palette is rooted in industrial efficiency. 
- **Primary:** A deep Slate Charcoal (#0F172A) used for text, primary navigation, and structural elements to provide a grounded, professional foundation.
- **Secondary:** A vibrant Automotive Orange (#C2410C) reserved for primary actions, status indicators, and critical highlights, ensuring high visibility against the dark primary tones.
- **Neutral:** A functional Slate Grey (#64748B) for secondary text and borders.
- **Surface:** The background defaults to a crisp, airy Off-White (#F8FAFC), providing an "Apple-native" canvas that makes the industrial colors pop. 

On mobile devices, a `dark` mode preference is supported, swapping the Off-White surface for a deep Charcoal to reduce glare in low-light garages.

## Typography
Typography is split between precision and readability. 
- **Headlines:** Use **Hanken Grotesk** for its sharp, modern geometric profile, echoing the precision of modern machinery.
- **Body:** **Inter** provides high legibility for technical data and customer information.
- **Labels:** **JetBrains Mono** is introduced for technical IDs (VIN numbers, part codes, timestamps) to evoke a diagnostic/mechanical feel.

Hierarchy should be strictly enforced with significant size differentials between display text and body copy.

## Layout & Spacing
This design system utilizes a **12-column fluid grid** for desktop and a **4-column grid** for mobile. 
- **Desktop:** Emphasis on a left-hand sidebar for navigation, with content grouped into distinct "work cards."
- **Mobile:** Transition to a native iOS-style layout with a fixed bottom navigation bar featuring a glassmorphism (backdrop-blur) effect.
- **Rhythm:** An 8px base grid ensures consistent alignment. Use generous 24px margins on mobile to ensure touch targets are comfortable and content doesn't feel cramped.

## Elevation & Depth
Depth is created using a "Layered Surface" approach rather than traditional heavy shadows.
- **Base Level:** Surface-Slate (#F8FAFC).
- **Raised Level (Cards):** Pure White (#FFFFFF) with a very soft, high-diffusion shadow (0px 4px 20px rgba(15, 23, 42, 0.05)).
- **Glassmorphism:** Navigation bars and modal overlays use a 20px backdrop blur with a 70% opacity white tint to maintain the "Apple-native" feel.
- **Interactive:** Active states for buttons and cards should slightly scale (98%) and increase shadow depth to provide tactile feedback.

## Shapes
The shape language is defined by the **Apple-style squircle**. 
- **Standard (0.5rem):** Used for buttons and small input fields.
- **Large (1rem):** Used for cards, containers, and modals.
- **Extra Large (1.5rem):** Used for primary dashboard widgets.

Avoid sharp corners entirely to maintain a premium, approachable software aesthetic.

## Components
- **Buttons:** Primary buttons use a solid Automotive Orange background with white text. Secondary buttons use a Ghost style with a subtle Slate border. All buttons must have a height of 44px (mobile) or 40px (desktop) for optimal hit areas.
- **Inputs:** High-contrast fields with 1px Slate borders. On focus, the border transitions to Automotive Orange with a 2px outer glow.
- **Chips/Badges:** Used for vehicle status (e.g., "In Service," "Ready"). These should have a light tinted background and dark text of the same hue for a sophisticated "tonal" look.
- **Cards:** The primary layout unit. Must include a consistent 1rem padding and 1rem corner radius.
- **Bottom Navigation (Mobile):** High-blur glass background with active icons highlighted in Automotive Orange. Use SF-style iconography for familiarity.
- **Data Tables:** Clean, no vertical borders. Use JetBrains Mono for numeric values to ensure alignment and readability.