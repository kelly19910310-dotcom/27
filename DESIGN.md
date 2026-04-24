---
name: Gukeng Essence
colors:
  surface: '#fbf9f5'
  surface-dim: '#dbdad6'
  surface-bright: '#fbf9f5'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f5f3ef'
  surface-container: '#efeeea'
  surface-container-high: '#eae8e4'
  surface-container-highest: '#e4e2de'
  on-surface: '#1b1c1a'
  on-surface-variant: '#4e453d'
  inverse-surface: '#30312e'
  inverse-on-surface: '#f2f0ed'
  outline: '#80756c'
  outline-variant: '#d2c4ba'
  surface-tint: '#725a42'
  primary: '#33210d'
  on-primary: '#ffffff'
  primary-container: '#4b3621'
  on-primary-container: '#bd9f83'
  inverse-primary: '#e1c1a4'
  secondary: '#476642'
  on-secondary: '#ffffff'
  secondary-container: '#c3e7ba'
  on-secondary-container: '#496945'
  tertiary: '#391e00'
  on-tertiary: '#ffffff'
  tertiary-container: '#54330c'
  on-tertiary-container: '#cb9b6c'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#fedcbe'
  primary-fixed-dim: '#e1c1a4'
  on-primary-fixed: '#291806'
  on-primary-fixed-variant: '#59422c'
  secondary-fixed: '#c8ecbf'
  secondary-fixed-dim: '#add0a4'
  on-secondary-fixed: '#042105'
  on-secondary-fixed-variant: '#304e2d'
  tertiary-fixed: '#ffdcbd'
  tertiary-fixed-dim: '#f0bd8b'
  on-tertiary-fixed: '#2c1600'
  on-tertiary-fixed-variant: '#623f18'
  background: '#fbf9f5'
  on-background: '#1b1c1a'
  surface-variant: '#e4e2de'
typography:
  headline-xl:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Noto Serif
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Noto Serif
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
  label-sm:
    fontFamily: Be Vietnam Pro
    fontSize: 12px
    fontWeight: '500'
    lineHeight: '1.2'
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
  margin: 32px
---

## Brand & Style

The brand personality is rooted in the mist-covered peaks and rich volcanic soil of Yunlin's coffee country. It is **welcoming, authentic, and scenic**, aiming to evoke the quiet sensory experience of a morning in a Gukeng coffee plantation. The target audience includes discerning travelers and food enthusiasts seeking slow-travel experiences and artisanal culinary craftsmanship.

This design system utilizes a **Tactile Minimalism** style. It prioritizes clean layouts and generous white space to allow high-quality photography of mountain landscapes and plated dishes to breathe. The tactile element is introduced through subtle organic textures, soft layering, and a color palette that feels harvested rather than manufactured. The interface should feel like a well-curated travel journal: professional yet deeply personal and grounded in nature.

## Colors

The color palette is derived directly from the Gukeng landscape. 

- **Primary (Deep Coffee Brown):** Used for primary actions, navigation text, and core branding. It provides a grounded, sophisticated foundation.
- **Secondary (Forest Green):** Represents the lush mountain foliage. Used for accents, success states, and categories related to nature or outdoors.
- **Tertiary (Roasted Ochre):** A warm highlight color used for secondary buttons and interactive elements that require a softer touch than the primary brown.
- **Neutral (Cream/Beige):** The primary background color. Unlike a sterile white, this warm cream creates a comfortable, paper-like reading experience.
- **Functional Grays:** Low-saturation browns are used for borders and disabled states to maintain the earthy harmony.

## Typography

The typographic scale creates a rhythmic balance between editorial elegance and contemporary utility. 

**Noto Serif** is reserved for headlines to provide a sense of heritage and timelessness. It should be used with slightly tighter letter-spacing in larger formats to maintain a premium feel.

**Be Vietnam Pro** handles all functional and body text. Its friendly, open counters and contemporary geometric influence ensure high legibility even during long-form reading about restaurant histories or travel itineraries. Labels use a slightly increased letter-spacing and heavier weight to differentiate them from body prose.

## Layout & Spacing

This design system employs a **Fixed Grid** model for desktop to ensure a controlled, "magazine-like" composition, transitioning to a fluid model for mobile devices. 

- **Grid:** A 12-column grid with 24px gutters.
- **Rhythm:** An 8px baseline grid governs all vertical spacing, ensuring consistent alignment between text and UI components.
- **Whitespace:** Emphasize generous margins (xl spacing) between major sections to prevent visual clutter and maintain the "scenic" mood.

## Elevation & Depth

Depth is communicated through **Tonal Layers** and **Ambient Shadows** rather than stark borders.

- **Surfaces:** Use subtle shifts in background color (e.g., moving from the Cream neutral to a slightly lighter bone-white) to define card areas.
- **Shadows:** Shadows are extremely soft, utilizing the Primary Coffee color at very low opacities (3-5%) with a large blur radius. This makes elements appear to lift gently off a paper surface.
- **Interactions:** On hover, elements should utilize a subtle "squish" or slight lift rather than a harsh color change, reinforcing the tactile nature of the brand.

## Shapes

The shape language is organic and approachable. Standard UI elements use a 0.5rem radius to soften the interface. For larger content blocks like restaurant cards or hero images, use `rounded-xl` (1.5rem) to echo the rolling hills and natural curves of the Gukeng landscape. Icons should feature rounded terminals to match the soft-cornered aesthetics of the containers.

## Components

- **Buttons:** Primary buttons are solid Deep Coffee with Cream text. Secondary buttons use an outline of the primary color or a solid Roasted Ochre for "Discovery" actions.
- **Cards:** Content cards use `rounded-xl` corners. They feature a full-bleed image at the top with a generous padding (md) for the text content below. The background of the card should be a shade lighter than the page background to create a subtle lift.
- **Chips/Tags:** Used for food categories (e.g., "Organic," "Award-winning"). These are pill-shaped with Forest Green text on a very light green tinted background.
- **Input Fields:** Use a soft cream background and a bottom-border only or a very light outline. Focus states should be highlighted by a subtle thickening of the Forest Green border.
- **Imagery:** Photos should always have a slight warm tint. Use decorative organic masks (e.g., slight leaf or coffee bean silhouettes) sparingly for featured editorial content.
- **Specialty Component - "The Map Pin":** Custom icons for maps using the Forest Green color with a small coffee bean glyph in the center to denote restaurant locations.