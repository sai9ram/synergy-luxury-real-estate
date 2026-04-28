---
name: Synergy Elite Narrative
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f4'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#444748'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f0f1f1'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1c1b1b'
  on-primary-container: '#858383'
  inverse-primary: '#c8c6c5'
  secondary: '#775a19'
  on-secondary: '#ffffff'
  secondary-container: '#fed488'
  on-secondary-container: '#785a1a'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#1c1c19'
  on-tertiary-container: '#858480'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1c1b1b'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#ffdea5'
  secondary-fixed-dim: '#e9c176'
  on-secondary-fixed: '#261900'
  on-secondary-fixed-variant: '#5d4201'
  tertiary-fixed: '#e5e2dd'
  tertiary-fixed-dim: '#c9c6c2'
  on-tertiary-fixed: '#1c1c19'
  on-tertiary-fixed-variant: '#474743'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  display-xl:
    fontFamily: Manrope
    fontSize: 64px
    fontWeight: '200'
    lineHeight: 72px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Manrope
    fontSize: 40px
    fontWeight: '300'
    lineHeight: 48px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '500'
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
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.1em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1440px
  gutter: 24px
  margin-desktop: 64px
  section-padding: 120px
---

## Brand & Style

The brand personality is curated, architectural, and exclusive. This design system targets high-net-worth individuals and institutional investors who value discretion, precision, and timelessness. The aesthetic is a fusion of **Modern Minimalism** and **Glassmorphism**, creating a digital experience that feels like walking through a gallery-grade penthouse. 

The emotional response should be one of "quiet luxury"—calm, confident, and effortless. By utilizing expansive whitespace and high-end material effects, the UI recedes to let high-resolution property imagery take center stage.

## Colors

The palette is rooted in a "Warm Monochrome" foundation with metallic accents.
- **Primary (Obsidian):** Used for primary text and high-contrast UI elements to ground the design.
- **Secondary (Champagne Gold):** Reserved for interactive calls to action, focus states, and premium badges. It should be used sparingly to maintain its value.
- **Tertiary (Soft Beige):** Acts as the primary surface color for layout sections, providing a warmer, more sophisticated feel than pure white.
- **Neutral (Gallery White):** Used for the base background and glass cards to ensure maximum clarity.

## Typography

This design system utilizes a high-contrast typographic scale to establish authority. **Manrope** is used for headlines; its refined, geometric curves evoke modern architecture. Use light weights for large displays to appear more "editorial."

**Inter** provides a highly legible, utilitarian balance for data-heavy property specifications and long-form investment descriptions. All labels should utilize increased letter spacing when in uppercase to reinforce the premium feel.

## Layout & Spacing

The layout follows a **Fixed Grid** model on desktop to mirror the structured nature of high-end floor plans. It uses a 12-column system with generous margins to create a "frame" effect around the content. 

Rhythm is driven by significant vertical breathing room. Section padding is intentionally oversized (120px+) to prevent the interface from feeling cluttered, ensuring the user feels unhurried while browsing properties.

## Elevation & Depth

Depth is achieved through **Glassmorphism** rather than traditional heavy shadows. Surfaces use a "Frosted Glass" effect (Backdrop Blur: 20px-40px) with a 10% white fill and a subtle 1px inner border in a lighter beige or white to simulate light hitting the edge of glass.

Shadows are "Ambient Shadows"—extremely diffused (Blur: 50px+), very low opacity (3-5%), and slightly tinted with the secondary gold or beige color to create a soft glow rather than a dark drop. This creates a "floating" effect for property cards and navigation bars.

## Shapes

The shape language is "Softly Architectural." By using a subtle `0.25rem` radius (Soft), the design system maintains the crisp lines of modern buildings while avoiding the clinical sharpness of brutalism. Buttons and input fields should strictly follow the soft radius, while larger property cards can scale up to `0.5rem` to feel more approachable as "containers."

## Components

- **Buttons:** Primary buttons are solid Obsidian with White text. Secondary buttons use a transparent background with a 1px Gold border. All hover states should involve a subtle shift in opacity rather than color change.
- **Input Fields:** Minimalist design with only a bottom border or a very faint glass background. Labels remain in the "label-caps" style above the field.
- **Property Cards:** The centerpiece of the system. Utilize a glass background for the content area overlaying the property image. Information should be strictly categorized using the typography hierarchy.
- **Chips/Badges:** Small, pill-shaped tags with a subtle beige background and obsidian text. Used for status indicators like "Newly Listed" or "Sold."
- **Navigation:** A persistent, glassmorphic top-bar that blurs the property images as the user scrolls.
- **Floor Plan Viewer:** An interactive component with a high-contrast line-art style and gold accents for selected rooms.