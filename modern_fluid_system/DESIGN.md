---
name: Modern Fluid System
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
  on-surface-variant: '#424754'
  inverse-surface: '#213145'
  inverse-on-surface: '#eaf1ff'
  outline: '#727785'
  outline-variant: '#c2c6d6'
  surface-tint: '#005ac2'
  primary: '#0058be'
  on-primary: '#ffffff'
  primary-container: '#2170e4'
  on-primary-container: '#fefcff'
  inverse-primary: '#adc6ff'
  secondary: '#585f67'
  on-secondary: '#ffffff'
  secondary-container: '#dce3ec'
  on-secondary-container: '#5e656d'
  tertiary: '#924700'
  on-tertiary: '#ffffff'
  tertiary-container: '#b75b00'
  on-tertiary-container: '#fffbff'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#d8e2ff'
  primary-fixed-dim: '#adc6ff'
  on-primary-fixed: '#001a42'
  on-primary-fixed-variant: '#004395'
  secondary-fixed: '#dce3ec'
  secondary-fixed-dim: '#c0c7d0'
  on-secondary-fixed: '#151c23'
  on-secondary-fixed-variant: '#40484f'
  tertiary-fixed: '#ffdcc6'
  tertiary-fixed-dim: '#ffb786'
  on-tertiary-fixed: '#311400'
  on-tertiary-fixed-variant: '#723600'
  background: '#f8f9ff'
  on-background: '#0b1c30'
  surface-variant: '#d3e4fe'
typography:
  display:
    fontFamily: Inter
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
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
    lineHeight: '1.4'
    letterSpacing: 0.01em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  container-padding: 2rem
  card-padding: 1.5rem
  gutter: 1rem
  stack-sm: 0.5rem
  stack-md: 1rem
  stack-lg: 2rem
---

## Brand & Style
The design system is rooted in a refined Minimalist aesthetic that prioritizes clarity, motion, and accessibility. It is designed for modern SaaS and professional tools where high information density must be balanced with visual breathing room. The emotional response is intended to be one of "effortless efficiency"—reducing cognitive load through soft geometry and a serene color palette. By combining expansive whitespace with high-radius containers, the system creates a friendly yet sophisticated environment that feels more like a premium lifestyle application than a rigid corporate tool.

## Colors
The color strategy centers on the "Simplers Blue" (#3B82F6) as the primary action color. To soften the interface, the system utilizes secondary tints derived from the primary hue (notably #EFF6FF) for large background areas and subtle highlights. 

The neutral palette leverages high-quality greys with a slight blue undertone (Cool Greys) to ensure harmony between text and the primary brand color. 
- **Primary**: Brand actions and key indicators.
- **Surface/Subtle**: Used for card backgrounds and secondary buttons to prevent "white-wall" fatigue.
- **Neutrals**: Used for hierarchy in typography, with a focus on #1E293B for headings and #64748B for secondary text.

## Typography
This design system utilizes **Inter** exclusively to achieve a systematic and utilitarian feel. The type scale is generous, favoring larger line heights to ensure readability and a "spacious" quality. Headlines use a tighter letter spacing and heavier weights to provide a strong visual anchor, while body copy remains neutral and open. 

Vertical rhythm is maintained through a base 4px grid, ensuring that line heights always align with the overall spacing system. High-contrast levels are used to distinguish between metadata (labels) and primary content (body).

## Layout & Spacing
The layout philosophy is based on a **Fluid Grid** model. Content is housed within adaptive cards that expand or contract based on viewport size. 

Key characteristics include:
- **Generous Internal Padding**: Cards use a minimum of 24px (1.5rem) internal padding to ensure content never feels cramped.
- **Dynamic Margins**: Outer container margins scale with the screen, maintaining a breathable gutter between the edge of the viewport and the content.
- **Logical Stacking**: Elements within cards follow a strict vertical rhythm, using 8px, 16px, or 32px increments to define relationships between components.

## Elevation & Depth
Depth in this design system is achieved through **Ambient Shadows** and **Tonal Layers**. Instead of harsh borders, the system uses extremely soft, multi-layered shadows with a high blur radius (typically 20px to 40px) and low opacity (5% to 8%). 

Shadows should be tinted with the primary blue or a cool grey to prevent a "dirty" appearance. Surfaces are layered to create hierarchy:
- **Level 0**: Background (#F8FAFC).
- **Level 1**: Main content cards, slightly elevated or pure white.
- **Level 2**: Overlays, menus, and modals, featuring the softest, most expansive shadows to indicate interaction priority.

## Shapes
The shape language is characterized by "Hyper-Roundness." This creates a friendly, approachable aesthetic that removes the clinical feeling of traditional SaaS.
- **Main Containers/Cards**: Use `rounded-3xl` (1.5rem / 24px) to create a soft frame for content.
- **Secondary Elements**: Small cards and interactive areas use `rounded-2xl` (1rem / 16px).
- **Buttons & Inputs**: Use `rounded-xl` (0.75rem / 12px) or full pill-shapes for smaller utility items like tags and chips.
Consistency in corner radii is vital; never mix sharp 90-degree angles with the system's rounded language.

## Components
- **Buttons**: Primary buttons are solid #3B82F6 with white text and `rounded-xl` corners. Secondary buttons use the subtle blue tint (#EFF6FF) with blue text.
- **Cards**: The signature component. Pure white background, `rounded-3xl` corners, and a 1px soft border (#F1F5F9) combined with an ambient shadow.
- **Input Fields**: Soft grey backgrounds (#F1F5F9) that transition to a white background with a blue glow/shadow on focus.
- **Chips**: Pill-shaped with semi-bold labels. Use subtle background colors to denote status without overwhelming the user.
- **Lists**: Clean, borderless rows with generous vertical padding (16px) and subtle hover states using #F8FAFC.
- **Modals**: Centered, `rounded-3xl` containers with a backdrop blur (glassmorphism effect) on the page overlay to maintain context while focusing attention.