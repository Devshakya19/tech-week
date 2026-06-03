---
name: RailGuide Systematic Design
colors:
  surface: '#f9f9ff'
  surface-dim: '#cfdaf2'
  surface-bright: '#f9f9ff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f0f3ff'
  surface-container: '#e7eeff'
  surface-container-high: '#dee8ff'
  surface-container-highest: '#d8e3fb'
  on-surface: '#111c2d'
  on-surface-variant: '#464554'
  inverse-surface: '#263143'
  inverse-on-surface: '#ecf1ff'
  outline: '#767586'
  outline-variant: '#c7c4d7'
  surface-tint: '#494bd6'
  primary: '#4648d4'
  on-primary: '#ffffff'
  primary-container: '#6063ee'
  on-primary-container: '#fffbff'
  inverse-primary: '#c0c1ff'
  secondary: '#4e45d5'
  on-secondary: '#ffffff'
  secondary-container: '#6860ef'
  on-secondary-container: '#fffbff'
  tertiary: '#5b5b65'
  on-tertiary: '#ffffff'
  tertiary-container: '#74747e'
  on-tertiary-container: '#fffbff'
  error: '#EF4444'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e1e0ff'
  primary-fixed-dim: '#c0c1ff'
  on-primary-fixed: '#07006c'
  on-primary-fixed-variant: '#2f2ebe'
  secondary-fixed: '#e3dfff'
  secondary-fixed-dim: '#c3c0ff'
  on-secondary-fixed: '#100069'
  on-secondary-fixed-variant: '#372abf'
  tertiary-fixed: '#e3e1ed'
  tertiary-fixed-dim: '#c7c5d1'
  on-tertiary-fixed: '#1a1b23'
  on-tertiary-fixed-variant: '#46464f'
  background: '#f9f9ff'
  on-background: '#111c2d'
  surface-variant: '#d8e3fb'
  success: '#10B981'
  warning: '#F59E0B'
  info: '#3B82F6'
  surface-subtle: '#F8FAFC'
  border-low-contrast: '#E2E8F0'
typography:
  headline-xl:
    fontFamily: Manrope
    fontSize: 40px
    fontWeight: '700'
    lineHeight: 48px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Manrope
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Manrope
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
  label-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.01em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
  headline-lg-mobile:
    fontFamily: Manrope
    fontSize: 28px
    fontWeight: '700'
    lineHeight: 36px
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
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  gutter: 24px
  margin-mobile: 16px
  margin-desktop: 64px
---

## Brand & Style

The brand identity for this design system is centered on **Reliability, Precision, and Ease of Movement**. As a railway booking platform, the interface must prioritize high-utility information density while maintaining a calm, trustworthy atmosphere. The target audience ranges from daily commuters requiring speed to leisure travelers seeking clarity.

The chosen style is **Corporate / Modern** with a focus on **Functional Minimalism**. It utilizes a systematic approach to hierarchy, where the purple brand color acts as a navigational beacon rather than a decorative element. The interface leverages ample whitespace to reduce cognitive load during complex booking flows, while subtle elevation and clear borders ensure that interactive elements are immediately recognizable and accessible (WCAG AA).

## Colors

The color palette is built around a vibrant **Indigo-Purple** primary color, chosen for its modern feel and high legibility against white backgrounds. 

- **Primary (#6366F1):** Used for primary actions, active navigation states, and key brand moments.
- **Secondary (#4338CA):** A deeper shade for hover states and high-contrast text elements to ensure WCAG AA compliance.
- **Tertiary (#F5F3FF):** A soft tinted background for cards or section highlighting, providing a cohesive brand feel without overwhelming the user.
- **Neutral (#1E293B):** A slate-based neutral system used for text and structural elements, avoiding the harshness of pure black to improve long-term readability.

Accessibility is paramount: all primary action buttons use white text over the primary color, exceeding the 4.5:1 contrast ratio.

## Typography

This design system uses a dual-font strategy to balance character with utility. **Manrope** is used for headlines to provide a modern, slightly geometric personality that feels professional. **Inter** is used for all body copy and UI labels due to its exceptional legibility at small sizes and its neutral, systematic aesthetic.

A strict 4px/8px baseline rhythm is applied to line heights to maintain vertical alignment. For mobile devices, top-level headlines scale down (e.g., `headline-lg` to `headline-lg-mobile`) to prevent awkward line breaks on narrow viewports.

## Layout & Spacing

The system follows a strict **8-point grid** for all dimensions, padding, and margins. This ensures a consistent visual rhythm and simplifies developer implementation.

- **Layout Model:** A **Fixed Grid** approach is used for desktop (12 columns, 1200px max-width) to ensure the booking experience remains focused and readable. On mobile, a **Fluid Grid** is used with 16px side margins.
- **Breakpoints:**
  - **Mobile:** < 640px (1-2 columns)
  - **Tablet:** 640px - 1024px (6 columns)
  - **Desktop:** > 1024px (12 columns)
- **Rhythm:** Use `md` (16px) for standard component spacing and `lg` (24px) for section-level separation.

## Elevation & Depth

Hierarchy is established using **Tonal Layers** supplemented by **Ambient Shadows**. This approach creates a clear distinction between the canvas and interactive surfaces.

- **Level 0 (Base):** The main background using white or `surface-subtle`.
- **Level 1 (Cards/Inputs):** White surfaces with a `border-low-contrast` (1px) and a very soft, diffused shadow (0px 2px 4px rgba(0,0,0,0.05)).
- **Level 2 (Dropdowns/Modals):** White surfaces with a more pronounced shadow (0px 10px 15px -3px rgba(0,0,0,0.1)) to signify they sit atop the primary interface.

Tinted shadows (using a fraction of the primary purple) are reserved for primary button hover states to give a subtle "glow" effect.

## Shapes

The shape language is defined as **Rounded**, utilizing a 0.5rem (8px) corner radius for most standard UI elements like buttons and input fields. This radius strikes a balance between the precision of a professional tool and the approachability of a travel service.

- **Small elements (Checkboxes):** 4px radius.
- **Standard elements (Buttons/Inputs):** 8px radius.
- **Large containers (Cards):** 16px (`rounded-lg`) radius.
- **Search bars:** Often use `rounded-xl` (24px) to distinguish them as high-level entry points.

## Components

### Buttons
- **Primary:** Solid `primary-500` background with white text. 8px border radius. On hover, darken to `secondary-color` and apply Level 1 elevation.
- **Secondary:** `primary-500` outline (2px) with `primary-500` text. Clear background.
- **Tertiary/Ghost:** No border or background. Purple text. Used for less frequent actions like "Cancel."

### Input Fields
- **Default:** 1px `border-low-contrast`, 8px radius, 12px horizontal padding.
- **Focus:** 2px `primary-500` border with a subtle 3px spread outer glow in `primary-color` at 10% opacity.
- **Accessibility:** Labels must always be visible (never placeholder-only).

### Cards (Ticket Details)
- Cards use a white background, 1px `border-low-contrast`, and 16px padding.
- Use a vertical divider (dashed or light gray) to separate "Origin/Destination" from "Price/Action" to mimic traditional ticket stubs.

### Chips (Train Status)
- Rounded-pill shapes. 
- Use semantic colors: Green for "On Time," Amber for "Delayed," Red for "Cancelled." Backgrounds should be 10% opacity of the semantic color with high-contrast text.

### Selection (Checkboxes & Radios)
- Checkboxes use the 4px radius; Radios are circular.
- Both use `primary-500` when selected and must include a high-contrast white inner mark.