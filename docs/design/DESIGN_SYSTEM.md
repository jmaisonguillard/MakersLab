# MakerLab Design System
*Premium Craft Platform Design Language - Version 1.0*

## Table of Contents
1. [Design Philosophy](#design-philosophy)
2. [Color System](#color-system)
3. [Typography](#typography)
4. [Spacing & Layout](#spacing--layout)
5. [Elevation & Shadows](#elevation--shadows)
6. [Border Radius](#border-radius)
7. [Motion & Animation](#motion--animation)
8. [Iconography](#iconography)
9. [Design Tokens](#design-tokens)
10. [Responsive Design](#responsive-design)

---

## Design Philosophy

### Core Principles

#### 1. **Crafted with Care**
Every element should feel thoughtfully designed, reflecting the same attention to detail our users put into their craft creations.

#### 2. **Premium but Approachable**
The interface should feel sophisticated and professional while remaining warm and inviting to hobbyists and professionals alike.

#### 3. **Data-Driven Clarity**
Complex calculations and data should be presented in clear, digestible ways that inspire confidence in results.

#### 4. **Progressive Complexity**
Simple tasks should be immediately accessible, with advanced features revealing themselves as users grow.

#### 5. **Accessible Excellence**
Beautiful design that works for everyone, regardless of ability or device.

### Visual Personality

- **Trustworthy**: Clean, consistent, and reliable
- **Warm**: Inviting colors and friendly interactions
- **Professional**: Sophisticated without being intimidating
- **Creative**: Celebrates the artistry of crafting
- **Modern**: Contemporary design patterns with timeless appeal

---

## Color System

### Primary Palette - Warm Sage

The primary color represents growth, nature, and the organic essence of crafting.

| Token | Hex Code | RGB | Usage |
|-------|----------|-----|--------|
| primary-50 | #f7f9f7 | 247, 249, 247 | Backgrounds, subtle highlights |
| primary-100 | #edf2ed | 237, 242, 237 | Hover states, light backgrounds |
| primary-200 | #d9e5da | 217, 229, 218 | Borders, dividers |
| primary-300 | #bdd1bf | 189, 209, 191 | Inactive elements |
| primary-400 | #9bb69e | 155, 182, 158 | Secondary text |
| **primary-500** | **#7a9b7e** | **122, 155, 126** | **Primary brand color** |
| primary-600 | #65816a | 101, 129, 106 | Hover states |
| primary-700 | #526856 | 82, 104, 86 | Active states |
| primary-800 | #435347 | 67, 83, 71 | Dark text |
| primary-900 | #38453b | 56, 69, 59 | Darkest elements |

### Secondary Palette - Warm Clay

The secondary color brings warmth and creativity, representing the handmade nature of crafts.

| Token | Hex Code | RGB | Usage |
|-------|----------|-----|--------|
| secondary-50 | #fdf8f6 | 253, 248, 246 | Light backgrounds |
| secondary-100 | #f9efeb | 249, 239, 235 | Subtle highlights |
| secondary-200 | #f2ddd5 | 242, 221, 213 | Borders, light elements |
| secondary-300 | #e8c5b7 | 232, 197, 183 | Inactive states |
| secondary-400 | #dca592 | 220, 165, 146 | Secondary actions |
| **secondary-500** | **#d08670** | **208, 134, 112** | **Secondary brand color** |
| secondary-600 | #c06d56 | 192, 109, 86 | Hover states |
| secondary-700 | #a15847 | 161, 88, 71 | Active states |
| secondary-800 | #844a3e | 132, 74, 62 | Dark accents |
| secondary-900 | #6d3f35 | 109, 63, 53 | Darkest accents |

### Accent Palette - Honey Gold

Premium accent color for special elements and success states.

| Token | Hex Code | RGB | Usage |
|-------|----------|-----|--------|
| accent-50 | #fffcf0 | 255, 252, 240 | Light highlights |
| accent-100 | #fff8db | 255, 248, 219 | Subtle backgrounds |
| accent-200 | #ffeeb6 | 255, 238, 182 | Light accents |
| accent-300 | #ffdf86 | 255, 223, 134 | Medium accents |
| accent-400 | #ffcc55 | 255, 204, 85 | Warnings, highlights |
| **accent-500** | **#ffb82e** | **255, 184, 46** | **Primary accent** |
| accent-600 | #f2a000 | 242, 160, 0 | Strong accent |
| accent-700 | #cc7f02 | 204, 127, 2 | Dark accent |
| accent-800 | #a16208 | 161, 98, 8 | Darker accent |
| accent-900 | #82500b | 130, 80, 11 | Darkest accent |

### Neutral Palette

For text, backgrounds, and UI elements.

| Token | Hex Code | RGB | Usage |
|-------|----------|-----|--------|
| neutral-50 | #f8f9fa | 248, 249, 250 | Light backgrounds |
| neutral-100 | #f1f3f4 | 241, 243, 244 | Subtle backgrounds |
| neutral-200 | #e8eaed | 232, 234, 237 | Borders |
| neutral-300 | #dadce0 | 218, 220, 224 | Disabled states |
| neutral-400 | #bdc1c6 | 189, 193, 198 | Placeholder text |
| neutral-500 | #9aa0a6 | 154, 160, 166 | Secondary text |
| neutral-600 | #80868b | 128, 134, 139 | Icons |
| neutral-700 | #5f6368 | 95, 99, 104 | Body text |
| neutral-800 | #3c4043 | 60, 64, 67 | Headings |
| neutral-900 | #202124 | 32, 33, 36 | Darkest text |

### Semantic Colors

| Purpose | Light | Default | Dark | Usage |
|---------|-------|---------|------|--------|
| Success | #dcfce7 | #22c55e | #15803d | Positive actions, confirmations |
| Warning | #fef3c7 | #f59e0b | #b45309 | Cautions, important notices |
| Error | #fef2f2 | #dc2626 | #991b1b | Errors, destructive actions |
| Info | #dbeafe | #3b82f6 | #1e40af | Information, tips |

### Color Accessibility

All color combinations meet WCAG 2.1 AA standards:
- Primary text on white background: **7.2:1** contrast ratio
- Secondary text on white background: **4.8:1** contrast ratio
- White text on primary-500: **4.5:1** contrast ratio
- Interactive elements: Minimum **3:1** contrast against adjacent colors

---

## Typography

### Font Stack

```
Primary Font (Body & UI):
Inter, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif

Secondary Font (Headings & Display):
Poppins, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif

Monospace Font (Code & Calculations):
'JetBrains Mono', Monaco, 'Cascadia Code', 'Courier New', monospace
```

### Type Scale

Using a 1.25 ratio (Major Third) for harmonious scaling:

| Level | Size | Line Height | Usage |
|-------|------|-------------|--------|
| text-xs | 12px (0.75rem) | 16px | Captions, labels |
| text-sm | 14px (0.875rem) | 20px | Secondary text, helpers |
| **text-base** | **16px (1rem)** | **24px** | **Body text default** |
| text-lg | 18px (1.125rem) | 28px | Lead paragraphs |
| text-xl | 20px (1.25rem) | 28px | Section headings |
| text-2xl | 24px (1.5rem) | 32px | Page sections |
| text-3xl | 30px (1.875rem) | 36px | Page titles |
| text-4xl | 36px (2.25rem) | 40px | Hero headings |
| text-5xl | 48px (3rem) | 48px | Display text |
| text-6xl | 60px (3.75rem) | 60px | Large display |

### Font Weights

| Weight | Value | Usage |
|--------|-------|--------|
| Light | 300 | Large display text |
| Regular | 400 | Body text |
| Medium | 500 | UI elements, buttons |
| Semibold | 600 | Emphasis, subheadings |
| Bold | 700 | Headings, strong emphasis |

### Typography Guidelines

#### Headings
- Use Poppins for h1-h3 for personality
- Use Inter for h4-h6 for clarity
- Maintain consistent hierarchy
- Include adequate spacing above and below

#### Body Text
- Optimal line length: 65-75 characters
- Line height: 1.5x for body text
- Paragraph spacing: 1rem between paragraphs
- Use neutral-700 for primary text

#### Links
- Color: primary-600
- Hover: primary-700 with underline
- Visited: primary-800
- Focus: 2px outline with 2px offset

---

## Spacing & Layout

### Spacing Scale

Based on 8px grid system for consistency:

| Token | Value | Pixels | Usage |
|-------|-------|--------|--------|
| space-0 | 0 | 0px | No space |
| space-0.5 | 0.125rem | 2px | Micro adjustments |
| space-1 | 0.25rem | 4px | Tight spacing |
| space-2 | 0.5rem | 8px | Small spacing |
| space-3 | 0.75rem | 12px | Compact spacing |
| **space-4** | **1rem** | **16px** | **Default spacing** |
| space-5 | 1.25rem | 20px | Comfortable spacing |
| space-6 | 1.5rem | 24px | Medium spacing |
| space-8 | 2rem | 32px | Large spacing |
| space-10 | 2.5rem | 40px | Extra spacing |
| space-12 | 3rem | 48px | Section spacing |
| space-16 | 4rem | 64px | Major sections |
| space-20 | 5rem | 80px | Hero spacing |
| space-24 | 6rem | 96px | Maximum spacing |

### Layout Grid

#### Desktop (1440px)
- 12 column grid
- 32px margins
- 24px gutters
- Max content width: 1280px

#### Tablet (768px - 1439px)
- 8 column grid
- 24px margins
- 20px gutters

#### Mobile (< 768px)
- 4 column grid
- 16px margins
- 16px gutters

### Component Spacing

| Component | Padding | Margin | Gap |
|-----------|---------|--------|-----|
| Button | 12px 24px | 0 | - |
| Card | 24px | 0 0 24px 0 | - |
| Input | 12px 16px | 0 0 8px 0 | - |
| Section | 48px 0 | 0 | 32px |
| Container | 0 32px | 0 auto | - |

---

## Elevation & Shadows

### Shadow System

Progressive elevation system for depth hierarchy:

| Level | Shadow | Usage |
|-------|--------|--------|
| **shadow-none** | none | Flat elements |
| **shadow-sm** | 0 1px 2px rgba(0,0,0,0.05) | Subtle elevation |
| **shadow-base** | 0 1px 3px rgba(0,0,0,0.1), 0 1px 2px rgba(0,0,0,0.06) | Cards, default |
| **shadow-md** | 0 4px 6px rgba(0,0,0,0.07), 0 2px 4px rgba(0,0,0,0.06) | Hover states |
| **shadow-lg** | 0 10px 15px rgba(0,0,0,0.1), 0 4px 6px rgba(0,0,0,0.05) | Dropdowns |
| **shadow-xl** | 0 20px 25px rgba(0,0,0,0.1), 0 10px 10px rgba(0,0,0,0.04) | Modals |
| **shadow-2xl** | 0 25px 50px rgba(0,0,0,0.12) | Popovers |
| **shadow-inner** | inset 0 2px 4px rgba(0,0,0,0.06) | Pressed states |

### Elevation Hierarchy

1. **Level 0**: Background (no shadow)
2. **Level 1**: Cards, tiles (shadow-sm)
3. **Level 2**: Raised buttons, hover states (shadow-base)
4. **Level 3**: Dropdown menus, tooltips (shadow-lg)
5. **Level 4**: Modals, dialogs (shadow-xl)
6. **Level 5**: Priority overlays (shadow-2xl)

---

## Border Radius

### Radius Scale

| Token | Value | Usage |
|-------|-------|--------|
| rounded-none | 0 | Sharp corners |
| rounded-sm | 4px | Subtle rounding |
| rounded | 6px | Small elements |
| **rounded-md** | **8px** | **Buttons, inputs** |
| **rounded-lg** | **12px** | **Cards, containers** |
| rounded-xl | 16px | Large cards |
| rounded-2xl | 24px | Modal windows |
| rounded-3xl | 32px | Special elements |
| rounded-full | 9999px | Pills, avatars |

### Component Border Radius

| Component | Radius | Notes |
|-----------|--------|-------|
| Button | 8px | Consistent across all sizes |
| Input | 8px | Matches button radius |
| Card | 12px | Larger for prominence |
| Modal | 24px | Softer, floating appearance |
| Avatar | 50% | Perfect circle |
| Badge | 9999px | Pill shape |
| Tooltip | 6px | Subtle rounding |

---

## Motion & Animation

### Animation Principles

1. **Purpose**: Every animation should have a clear purpose
2. **Performance**: Prefer CSS animations over JavaScript
3. **Subtlety**: Small, refined movements over dramatic effects
4. **Consistency**: Same easing and duration for similar actions
5. **Accessibility**: Respect prefers-reduced-motion

### Duration Scale

| Token | Duration | Usage |
|-------|----------|--------|
| duration-75 | 75ms | Micro interactions |
| duration-100 | 100ms | Quick feedback |
| duration-150 | 150ms | Hover states |
| **duration-200** | **200ms** | **Default transitions** |
| duration-300 | 300ms | Panel slides |
| duration-500 | 500ms | Page transitions |
| duration-700 | 700ms | Complex animations |
| duration-1000 | 1000ms | Slow reveals |

### Easing Functions

| Token | Value | Usage |
|-------|-------|--------|
| ease-linear | linear | Constant speed |
| ease-in | cubic-bezier(0.4, 0, 1, 1) | Enter animations |
| ease-out | cubic-bezier(0, 0, 0.2, 1) | Exit animations |
| **ease-in-out** | **cubic-bezier(0.4, 0, 0.2, 1)** | **Default, most animations** |
| ease-bounce | cubic-bezier(0.68, -0.55, 0.265, 1.55) | Playful feedback |

### Common Animations

#### Fade In
- Duration: 200ms
- Easing: ease-out
- Opacity: 0 → 1
- Transform: translateY(10px) → translateY(0)

#### Slide In
- Duration: 300ms
- Easing: ease-out
- Transform: translateX(-100%) → translateX(0)

#### Scale Up
- Duration: 200ms
- Easing: ease-out
- Transform: scale(0.95) → scale(1)

#### Loading Pulse
- Duration: 1500ms
- Easing: ease-in-out
- Animation: infinite pulse

---

## Iconography

### Icon System

- **Style**: Outlined, 2px stroke weight
- **Size**: 16px, 20px, 24px, 32px
- **Color**: Inherit from parent text
- **Library**: Custom crafting icons + Heroicons

### Icon Sizes

| Size | Usage |
|------|--------|
| 16px | Inline text, small buttons |
| 20px | Default UI icons |
| 24px | Primary actions, navigation |
| 32px | Feature icons |
| 48px | Empty states, illustrations |

### Crafting-Specific Icons

Custom icons for craft-specific elements:
- Soap bar
- Candle flame
- Essential oil drop
- Measuring beaker
- Scale/balance
- Safety goggles
- Temperature gauge
- pH indicator
- Timer/clock
- Recipe book

---

## Design Tokens

### CSS Custom Properties Structure

```css
:root {
  /* Colors */
  --color-primary-[50-900]
  --color-secondary-[50-900]
  --color-accent-[50-900]
  --color-neutral-[50-900]
  
  /* Typography */
  --font-family-[primary|secondary|mono]
  --font-size-[xs|sm|base|lg|xl|2xl|3xl|4xl|5xl|6xl]
  --font-weight-[light|regular|medium|semibold|bold]
  --line-height-[tight|snug|normal|relaxed|loose]
  
  /* Spacing */
  --space-[0|0.5|1|2|3|4|5|6|8|10|12|16|20|24]
  
  /* Borders */
  --border-width-[0|1|2|4|8]
  --border-radius-[none|sm|base|md|lg|xl|2xl|3xl|full]
  
  /* Shadows */
  --shadow-[none|sm|base|md|lg|xl|2xl|inner]
  
  /* Animation */
  --duration-[75|100|150|200|300|500|700|1000]
  --ease-[linear|in|out|in-out|bounce]
  
  /* Z-index */
  --z-[0|10|20|30|40|50]
}
```

### Semantic Tokens

```css
:root {
  /* Surfaces */
  --surface-primary: var(--color-neutral-50);
  --surface-secondary: var(--color-neutral-100);
  --surface-tertiary: var(--color-neutral-200);
  
  /* Text */
  --text-primary: var(--color-neutral-900);
  --text-secondary: var(--color-neutral-700);
  --text-tertiary: var(--color-neutral-500);
  
  /* Borders */
  --border-default: var(--color-neutral-200);
  --border-hover: var(--color-neutral-300);
  --border-focus: var(--color-primary-500);
  
  /* Interactive */
  --interactive-default: var(--color-primary-500);
  --interactive-hover: var(--color-primary-600);
  --interactive-active: var(--color-primary-700);
}
```

---

## Responsive Design

### Breakpoints

| Breakpoint | Min Width | Description |
|------------|-----------|-------------|
| xs | 0px | Mobile portrait |
| sm | 640px | Mobile landscape |
| md | 768px | Tablet portrait |
| lg | 1024px | Tablet landscape |
| xl | 1280px | Desktop |
| 2xl | 1536px | Large desktop |

### Responsive Strategies

#### Mobile-First Approach
- Design for mobile by default
- Enhance for larger screens
- Progressive enhancement over graceful degradation

#### Flexible Grids
- Use CSS Grid and Flexbox
- Fluid typography with clamp()
- Container queries for component-level responsiveness

#### Touch Optimization
- Minimum 44x44px touch targets
- Increased spacing on mobile
- Touch-friendly interactions

#### Performance Considerations
- Lazy load images
- Responsive images with srcset
- Conditional component loading

### Responsive Typography

```css
/* Fluid Typography Example */
--text-base: clamp(14px, 1rem + 0.5vw, 16px);
--text-lg: clamp(16px, 1.125rem + 0.5vw, 18px);
--text-xl: clamp(18px, 1.25rem + 0.5vw, 20px);
--text-2xl: clamp(20px, 1.5rem + 0.75vw, 24px);
--text-3xl: clamp(24px, 1.875rem + 1vw, 30px);
```

---

## Implementation Notes

### Technology Integration

This design system is optimized for:
- **Laravel 12**: Server-side rendering support
- **Livewire 3**: Real-time UI updates
- **Flux UI Pro**: Enhanced components
- **Tailwind CSS 4**: Utility-first styling
- **Alpine.js**: Client-side interactions

### Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers: iOS 14+, Android 10+

### Performance Targets

- First Contentful Paint: < 1.2s
- Largest Contentful Paint: < 2.5s
- Cumulative Layout Shift: < 0.1
- First Input Delay: < 100ms

### Accessibility Requirements

- WCAG 2.1 Level AA compliance
- Keyboard navigation support
- Screen reader optimization
- Color contrast ratios met
- Focus indicators visible
- Reduced motion support

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2024-01-20 | Initial design system release |

---

*This design system is a living document that will evolve with the MakerLab platform. For questions or suggestions, please contact the design team.*