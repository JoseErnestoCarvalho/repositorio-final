---
name: Aura Dental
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
  on-surface-variant: '#524345'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f0f1f1'
  outline: '#857374'
  outline-variant: '#d7c1c3'
  surface-tint: '#8c4b55'
  primary: '#8a4853'
  on-primary: '#ffffff'
  primary-container: '#a6606b'
  on-primary-container: '#fffbff'
  inverse-primary: '#ffb2bc'
  secondary: '#70585b'
  on-secondary: '#ffffff'
  secondary-container: '#f8d8db'
  on-secondary-container: '#755d5f'
  tertiary: '#7a524b'
  on-tertiary: '#ffffff'
  tertiary-container: '#966a62'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#ffd9dd'
  primary-fixed-dim: '#ffb2bc'
  on-primary-fixed: '#3a0915'
  on-primary-fixed-variant: '#70343e'
  secondary-fixed: '#fbdbde'
  secondary-fixed-dim: '#debfc2'
  on-secondary-fixed: '#281719'
  on-secondary-fixed-variant: '#574144'
  tertiary-fixed: '#ffdad4'
  tertiary-fixed-dim: '#efbab1'
  on-tertiary-fixed: '#30130e'
  on-tertiary-fixed-variant: '#623d37'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  h1:
    fontFamily: Noto Serif
    fontSize: 48px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Noto Serif
    fontSize: 36px
    fontWeight: '500'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  h3:
    fontFamily: Noto Serif
    fontSize: 28px
    fontWeight: '500'
    lineHeight: '1.4'
    letterSpacing: '0'
  body-lg:
    fontFamily: Manrope
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Manrope
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-sm:
    fontFamily: Manrope
    fontSize: 12px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin: 32px
  section-padding: 80px
---

## Brand & Style

The design system is defined by an atmosphere of "Radiant Serenity." It targets a discerning clientele seeking a dental experience that feels like a wellness retreat rather than a clinical procedure. The brand personality is sophisticated and nurturing, blending high-end fashion aesthetics with professional medical integrity.

The style leverages **Minimalism** with **Glassmorphic** accents. High amounts of white space ensure the UI feels breathable and hygienic, while rose gold accents and soft pink gradients add warmth and a premium feminine touch. The interface should evoke feelings of calm, luxury, and meticulous care.

## Colors

The color palette is rooted in the soft, metallic warmth of rose gold and the gentleness of blush tones.

- **Primary (Rose Gold):** Used for key calls to action and active states. It provides a sense of premium quality.
- **Secondary (Soft Pink):** Used for subtle backgrounds, hover states, and decorative elements to soften the clinical edge.
- **Tertiary (Dusty Rose):** Utilized for accents and secondary buttons, bridging the gap between the primary color and the neutrals.
- **Neutral (White & Off-White):** The foundation of the system, ensuring a clean, modern, and trustworthy medical environment.
- **Accent (Metallic Gold):** Reserved for high-end decorative details, such as thin borders or iconography.

## Typography

This design system utilizes a high-contrast typographic pairing to balance tradition with modernity. **Noto Serif** provides the editorial, high-fashion elegance required for headlines, evoking authority and timelessness. **Manrope** is used for body copy and UI labels to ensure maximum legibility and a clean, technical feel that conveys medical precision.

Headline sizes should be generous to allow for a luxury editorial layout. All labels should use increased letter spacing and uppercase styling to maintain a sophisticated architectural feel.

## Layout & Spacing

The layout philosophy follows a **Fixed Grid** model for desktop to maintain a controlled, gallery-like experience. It uses a 12-column structure with wide gutters to prevent information density. 

Spacing is intentionally expansive. The "Radiant Serenity" style requires significant vertical padding between sections (80px+) to create a feeling of ease. Content should be centered or staggered in an asymmetrical editorial fashion to mirror high-end lifestyle magazines.

## Elevation & Depth

Hierarchy is established through **Glassmorphism** and **Ambient Shadows**. Instead of harsh shadows, this design system uses soft, diffused rose-tinted blurs (`rgba(183, 110, 121, 0.08)`) to lift elements from the page.

Floating cards should utilize a backdrop blur (10px-20px) and a semi-transparent white fill (80% opacity) with a 1px solid white border to simulate polished glass. This creates depth while maintaining the light, airy aesthetic of the clinic.

## Shapes

The shape language is "Softly Geometric." All UI elements—from buttons to patient cards—feature a **Rounded** (0.5rem) corner radius. This strikes a balance between the precision of medical science and the soft approachability of a feminine brand. Circles and organic ellipses are encouraged for image masks to provide a nurturing, non-aggressive visual flow.

## Components

### Buttons
Primary buttons feature a solid Rose Gold fill with white text. Secondary buttons are "Ghost" style with a 1px Rose Gold border and a subtle pink background on hover. Use Noto Serif for button labels in larger formats to maintain the premium feel.

### Cards
Cards are the primary container. They should use the glassmorphic treatment: semi-transparent white background, 1px white border, and a very soft, wide rose-tinted shadow.

### Inputs & Forms
Input fields are minimalist, utilizing a bottom-border only or a very light soft-pink background. Focus states transition the border to Rose Gold.

### Chips & Tags
Used for service categories (e.g., "Cosmetic," "Preventative"). These should be pill-shaped with a light pink fill and Rose Gold text in the Manrope font.

### Additional Components
- **Appointment Picker:** A high-end calendar widget using the primary Rose Gold for selection states and soft pink for current day highlights.
- **Testimonial Slider:** Large Noto Serif italicized quotes with a signature-style attribution.
- **Service Icons:** Custom-drawn line icons in Rose Gold with thin, consistent 1.5pt stroke weights.