---
name: Media Strategy System
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#44474f'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#747780'
  outline-variant: '#c4c6d0'
  surface-tint: '#425e91'
  primary: '#002452'
  on-primary: '#ffffff'
  primary-container: '#1b3a6b'
  on-primary-container: '#89a5dd'
  inverse-primary: '#acc7ff'
  secondary: '#006c4e'
  on-secondary: '#ffffff'
  secondary-container: '#83f5c6'
  on-secondary-container: '#007151'
  tertiary: '#755b00'
  on-tertiary: '#ffffff'
  tertiary-container: '#cfa61e'
  on-tertiary-container: '#4f3d00'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d7e2ff'
  primary-fixed-dim: '#acc7ff'
  on-primary-fixed: '#001a40'
  on-primary-fixed-variant: '#294678'
  secondary-fixed: '#86f8c9'
  secondary-fixed-dim: '#68dbae'
  on-secondary-fixed: '#002115'
  on-secondary-fixed-variant: '#00513a'
  tertiary-fixed: '#ffe08f'
  tertiary-fixed-dim: '#eec13c'
  on-tertiary-fixed: '#241a00'
  on-tertiary-fixed-variant: '#584400'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  h1:
    fontFamily: Inter
    fontSize: 40px
    fontWeight: '700'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  h2:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.3'
    letterSpacing: -0.01em
  h3:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.4'
    letterSpacing: '0'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.5'
  label-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '500'
    lineHeight: '1.2'
    letterSpacing: 0.01em
  data-mono:
    fontFamily: Inter
    fontSize: 15px
    fontWeight: '600'
    lineHeight: '1'
    letterSpacing: -0.01em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 4px
  container-padding: 32px
  gutter: 24px
  section-gap: 80px
  card-padding: 24px
---

## Brand & Style

The design system is engineered to evoke high-level professionalism, data-driven authority, and strategic reliability. It is tailored for advertising media proposals where the clarity of information directly correlates with client trust. 

The aesthetic follows a **Corporate / Modern** approach. It balances the "heavy" traditional weight of navy blue with modern "tech-forward" teal and strategic yellow accents. The interface prioritizes clarity through generous whitespace, structured data visualization, and a modular layout that guides the viewer through complex media planning narratives. The overall emotional response should be one of "certainty" and "calculated success."

## Colors

This color palette is strategically layered to establish a hierarchy of information. 
- **Primary Navy (#1B3A6B):** Used for structural elements, headers, and primary branding to instill a sense of depth and corporate stability.
- **Point Teal (#1D9E75):** Utilized for positive growth metrics, "Call to Action" buttons, and success states.
- **Secondary Yellow (#F5C842):** Reserved for "Insights," critical highlights, or identifying high-value opportunities within data tables.
- **Background (#F8FAFC):** A cool-toned off-white that reduces eye strain during long proposal reviews and provides a clean canvas for colorful data visualizations.

## Typography

This design system utilizes **Inter** for its exceptional legibility in data-dense environments. The typography system is built on a modular scale that favors vertical rhythm and clear scannability.

- **Headlines:** Use heavy weights (700) for H1 and slightly tighter letter spacing to create a compact, authoritative look.
- **Body Text:** Set with generous line heights (1.5 - 1.6) to ensure media descriptions and strategy rationales are easy to digest.
- **Data Weights:** For tables and Chart.js labels, use the "data-mono" style or Inter’s Medium/SemiBold weights to ensure numbers are distinguished from descriptive text.

## Layout & Spacing

The layout utilizes a **12-column Fixed Grid** (max-width: 1280px) to maintain a polished, document-like feel that scales elegantly. 

- **The 8px Rule:** All margins and paddings are multiples of 4px or 8px, ensuring a consistent rhythm throughout the proposal.
- **Sectioning:** Large gaps (80px+) are used between major proposal phases (e.g., from "Market Analysis" to "Media Mix") to provide visual breathing room.
- **Data Density:** Content inside tables and charts uses a tighter "unit" (4px/8px) to keep metrics grouped logically, while overall page margins remain wide (32px+) to signify premium quality.

## Elevation & Depth

This design system conveys hierarchy through **Tonal Layers** and **Ambient Shadows**. The goal is to make the proposal feel structured rather than flat, without the clutter of heavy borders.

- **Surface Levels:** The background (#F8FAFC) is level 0. White cards (#FFFFFF) sit at level 1.
- **Shadow Profile:** Shadows are extremely diffused (Blur: 20px, Spread: 0, Opacity: 6%) using a subtle Navy tint (#1B3A6B) instead of pure black. This creates a "soft lift" that makes cards and persona profiles feel touchable.
- **Interactive States:** On hover, interactive elements (like chart segments or navigation links) slightly increase in shadow depth and utilize a 1px border stroke in the Point Teal color to signal engagement.

## Shapes

The shape language is defined by **Rounded (level 2)** corners, which humanize the corporate navy palette.

- **Standard Elements:** Buttons, input fields, and small cards use a 0.5rem (8px) radius.
- **Large Containers:** Persona cards and Roadmap containers use "rounded-lg" (16px) or "rounded-xl" (24px) to create a soft, modern enclosure.
- **Data Points:** In Chart.js implementations, bar charts should have slightly rounded top corners (4px radius) rather than sharp 90-degree angles to maintain stylistic consistency.

## Components

The components in the design system are optimized for presenting complex media data.

- **Interactive Charts (Chart.js):** Chart area should use the Neutral background. Lines should be 3px thick using Point Teal. Grid lines must be subtle (#E2E8F0) to keep the focus on the data trend.
- **Data Tables:** Headers are styled in Primary Navy with white text or a light grey (#F1F5F9) with Navy text. Rows use a "zebra-stripe" pattern with subtle background shifts on hover.
- **Target Persona Cards:** Features a circular avatar frame, a Navy header for the persona name, and Teal-colored "interest chips" to categorize behavior.
- **Timeline Roadmap:** A horizontal or vertical track using a 4px Navy line. Key milestones are marked with Teal circles, and "current phase" is highlighted with a Secondary Yellow glow.
- **Buttons:** Primary buttons are solid Navy with white text; Secondary buttons use a Teal border with Teal text. All buttons feature a 300ms transition on hover for a premium feel.
- **Status Chips:** Small, pill-shaped labels used in tables to indicate "Planned," "Active," or "Completed" status, utilizing low-saturation versions of the system's primary and secondary colors.