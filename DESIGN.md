---
name: Editorial Electric
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1b1b1b'
  on-surface-variant: '#4c4546'
  inverse-surface: '#303030'
  inverse-on-surface: '#f1f1f1'
  outline: '#7e7576'
  outline-variant: '#cfc4c5'
  surface-tint: '#5e5e5e'
  primary: '#000000'
  on-primary: '#ffffff'
  primary-container: '#1b1b1b'
  on-primary-container: '#848484'
  inverse-primary: '#c6c6c6'
  secondary: '#626200'
  on-secondary: '#ffffff'
  secondary-container: '#e7e700'
  on-secondary-container: '#666600'
  tertiary: '#000000'
  on-tertiary: '#ffffff'
  tertiary-container: '#380c06'
  on-tertiary-container: '#b87164'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e2e2e2'
  primary-fixed-dim: '#c6c6c6'
  on-primary-fixed: '#1b1b1b'
  on-primary-fixed-variant: '#474747'
  secondary-fixed: '#eaea06'
  secondary-fixed-dim: '#cdcd00'
  on-secondary-fixed: '#1d1d00'
  on-secondary-fixed-variant: '#494900'
  tertiary-fixed: '#ffdad4'
  tertiary-fixed-dim: '#ffb4a6'
  on-tertiary-fixed: '#380c06'
  on-tertiary-fixed-variant: '#6f362c'
  background: '#f9f9f9'
  on-background: '#1b1b1b'
  surface-variant: '#e2e2e2'
typography:
  display-lg:
    fontFamily: Playfair Display
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Playfair Display
    fontSize: 28px
    fontWeight: '600'
    lineHeight: '1.3'
  title-sm:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: 0.01em
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-caps:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.08em
  button-text:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: 0.02em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  base: 4px
  xs: 8px
  sm: 16px
  md: 24px
  lg: 32px
  xl: 48px
  grid-margin: 16px
  grid-gutter: 12px
---

## Brand & Style
This design system centers on a "Curation-First" philosophy, blending the editorial elegance of luxury fashion magazines with the high-energy accessibility of social media influencer feeds. Targeted at Gen-Z and Millennial Indian consumers, the aesthetic is a sophisticated hybrid of **Minimalism** and **High-Contrast Editorial Design**. It utilizes generous whitespace and a "Pinterest-inspired" masonry structure to create a sense of discovery, while injecting vibrant energy through bold color accents.

The emotional response should be one of aspiration and excitement—making the transition from "inspiration" to "purchase" feel seamless, premium, and trend-forward.

## Colors
The palette is rooted in a "High-Contrast Minimalist" foundation. 
- **Primary Black:** Used exclusively for high-contrast typography and primary action states to ensure a sharp, modern edge.
- **Electric Yellow (#f8f824):** Functions as the high-energy accent color. It is used for active states, highlighted filters, and promotional banners, providing a bold pop against the clean background.
- **Muted Rose & Sage:** Used sparingly for category tags or secondary indicators to maintain a touch of soft editorial styling without competing with the yellow.
- **White:** The primary workspace color to ensure maximum clarity and a "clean" interface.

## Typography
The typography strategy relies on the tension between a high-contrast serif and a utilitarian sans-serif. 
- **Playfair Display** is reserved for editorial moments: headings, "Outfit of the Day" titles, and brand storytelling. 
- **Inter** handles all functional data: product names, prices, and interface labels. 
- **Hierarchy Tip:** Use `label-caps` for metadata like "MYNTRA EXCLUSIVE" or "TOP PICK" to provide a sophisticated, magazine-style annotation.

## Layout & Spacing
The system utilizes a **Mobile-First Fluid Grid**. 
- **Masonry Layout:** For the main feed, a 2-column staggered masonry layout is preferred to mimic the Pinterest aesthetic, allowing varied aspect ratios for photography.
- **Rhythm:** A 4px baseline grid ensures vertical consistency. 
- **Margins:** Standard mobile screens should use a 16px side margin. Gutters between masonry items are kept tight (12px) to maximize the "wall of style" visual impact.

## Elevation & Depth
Depth is conveyed through **Contrast and Tonal Layers** rather than heavy shadows.
- **Surfaces:** Use light grey containers to subtly lift white cards. The Electric Yellow (#f8f824) acts as a flat highlight layer for interaction.
- **Shadows:** Only used on primary floating actions or main product cards. Shadows must be "Ambient"—highly diffused (20px-30px blur), low opacity (5-8%), and neutral in tone.
- **Interaction:** Upon hover or tap, elements should slightly scale (1.02x) and may transition to the Electric Yellow to provide immediate energetic feedback.

## Shapes
The shape language is "Soft-Modern." 
- **Standard Radius:** 0.5rem (8px) is the default for buttons and input fields.
- **Large Radius:** Product images and cards in the masonry feed use 1rem (16px) to evoke a friendly, approachable, "app-like" feel common in social media interfaces.
- **Badges:** Platform badges (Myntra, etc.) should use a fully rounded "pill" shape (999px) to distinguish them from interactive buttons.

## Components
- **View Product Button:** The signature element. It should be high-contrast (Black background, White text), or Electric Yellow for seasonal promotions, spanning the width of the card.
- **Platform Badges:** Small, pill-shaped tags with a subtle 1px border. They feature the logo of the partner (Amazon, Myntra, Flipkart) to build immediate trust.
- **In-Image Hotspots:** Small, translucent white or yellow circles placed on outfits in photography that, when tapped, reveal product details.
- **Masonry Cards:** Borderless cards with soft-rounded corners. The image is the primary element, with typography and price appearing immediately below the image.
- **Filters/Chips:** Use the **Electric Yellow** for active filter states to ensure high visibility, using white for the inactive states with a 1px black border.