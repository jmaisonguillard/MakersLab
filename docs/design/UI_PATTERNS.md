# MakerLab UI Patterns & Interactions
*Advanced Interface Patterns for Premium Craft Platform*

## Table of Contents
1. [Modern Premium Effects](#modern-premium-effects)
2. [Calculator Interfaces](#calculator-interfaces)
3. [Data Visualization](#data-visualization)
4. [Interactive Components](#interactive-components)
5. [Form Patterns](#form-patterns)
6. [Navigation Patterns](#navigation-patterns)
7. [Feedback & Notifications](#feedback--notifications)
8. [Mobile Interactions](#mobile-interactions)
9. [Loading & Progress](#loading--progress)
10. [Empty States](#empty-states)

---

## Modern Premium Effects

### Glass Morphism Implementation

#### Design Specifications
Create translucent, frosted glass effects for overlays and floating elements.

**Visual Properties:**
- Background: rgba(255, 255, 255, 0.7)
- Backdrop blur: 12px
- Border: 1px solid rgba(255, 255, 255, 0.2)
- Shadow: 0 8px 32px rgba(0, 0, 0, 0.1)

**Use Cases:**
- Modal overlays
- Dropdown menus
- Floating action buttons
- Navigation bars (on scroll)
- Tooltip backgrounds

**Implementation Notes:**
- Ensure fallback for browsers without backdrop-filter support
- Test performance on mobile devices
- Avoid overuse to maintain performance

### Neumorphism Elements

#### Soft UI Design
Subtle 3D effects using shadows and highlights.

**Visual Properties:**
- Background: Linear gradient matching surface
- Outer shadow: 6px 6px 12px rgba(0, 0, 0, 0.1)
- Inner shadow: -6px -6px 12px rgba(255, 255, 255, 0.7)
- Border radius: 12px minimum

**Use Cases:**
- Calculator input fields
- Toggle switches
- Pressed button states
- Card containers
- Progress indicators

**Accessibility Considerations:**
- Ensure sufficient contrast
- Provide clear focus states
- Don't rely solely on shadows for interaction feedback

### Advanced Shadow Layering

#### Multi-Layer Shadow System

**Level 1 - Resting State:**
```
Shadow 1: 0 1px 2px rgba(0, 0, 0, 0.07)
Shadow 2: 0 2px 4px rgba(0, 0, 0, 0.05)
```

**Level 2 - Hover State:**
```
Shadow 1: 0 4px 8px rgba(0, 0, 0, 0.08)
Shadow 2: 0 8px 16px rgba(0, 0, 0, 0.06)
Translate: translateY(-2px)
```

**Level 3 - Active/Pressed:**
```
Shadow: inset 0 2px 4px rgba(0, 0, 0, 0.1)
Translate: translateY(0)
```

### Gradient Overlays

#### Premium Gradient System

**Primary Gradient:**
- Direction: 135deg
- Start: primary-400 (0%)
- Mid: primary-500 (50%)
- End: primary-600 (100%)
- Opacity: 0.9

**Accent Gradient:**
- Direction: 45deg
- Start: accent-400 (0%)
- End: accent-600 (100%)
- Use: CTAs, highlights

**Mesh Gradients:**
- Multiple color stops
- Blur: 40px
- Use for backgrounds and hero sections

---

## Calculator Interfaces

### Soap Calculator Design

#### Layout Structure
```
┌─────────────────────────────────────┐
│         Calculator Header           │
├──────────────┬──────────────────────┤
│              │                      │
│  Ingredient  │    Live Results      │
│    Panel     │      Display         │
│              │                      │
│              ├──────────────────────┤
│              │                      │
│              │  Property Charts     │
│              │                      │
├──────────────┴──────────────────────┤
│         Action Buttons              │
└─────────────────────────────────────┘
```

#### Ingredient Selection Panel

**Visual Design:**
- Each oil as a card with visual preview
- Drag handle on left side
- Weight input with +/- steppers
- Percentage display
- Delete button on hover

**Interaction Patterns:**
- Drag to reorder
- Click to expand properties
- Inline editing of values
- Auto-calculation on change
- Visual feedback for changes

#### Live Results Display

**Real-time Updates:**
- Animated number transitions
- Color-coded safety indicators
- Progress bars for properties
- Pulsing effect on recalculation

**Visual Hierarchy:**
1. Lye amount (largest, primary color)
2. Water amount (secondary size)
3. Total batch weight
4. Safety warnings (if any)

#### Property Visualization

**Radar Chart Design:**
- Hexagonal grid
- Animated transitions
- Interactive tooltips
- Ideal range overlay
- Color coding by value

**Properties Displayed:**
- Hardness
- Cleansing
- Conditioning
- Bubbly
- Creamy
- Longevity

### Candle Calculator Design

#### Container Visualization
```
┌──────────────┐
│   Visual     │
│  Container   │
│   Preview    │
├──────────────┤
│ Dimensions   │
│    Input     │
├──────────────┤
│     Wax      │
│   Selector   │
├──────────────┤
│  Fragrance   │
│  Calculator  │
├──────────────┤
│    Wick      │
│   Guidance   │
└──────────────┘
```

**Interactive Elements:**
- 3D container preview
- Slider for dimensions
- Visual wax type selector
- Fragrance load gauge
- Wick size recommendation cards

### Lotion Calculator Design

#### Phase-Based Interface

**Three-Column Layout:**
1. Water Phase (Blue accent)
2. Oil Phase (Orange accent)
3. Cool Down Phase (Green accent)

**Visual Indicators:**
- Phase percentage bars
- Total must equal 100% indicator
- Incompatibility warnings
- pH range visualization
- Temperature guidelines

---

## Data Visualization

### Chart Components

#### Progress Bars

**Standard Progress Bar:**
- Height: 8px
- Border radius: 4px
- Background: neutral-200
- Fill: Primary gradient
- Animation: Smooth fill from 0

**Segmented Progress:**
- Multiple colored segments
- Labels above/below
- Tooltips on hover
- Animated transitions

#### Circular Progress

**Design Specifications:**
- Size: 120px default
- Stroke width: 8px
- Background: neutral-200
- Progress: Primary color
- Center text: Percentage or value

**Animation:**
- Draw from 0 to value
- Duration: 1000ms
- Easing: ease-out

#### Sparkline Charts

**Mini Trend Indicators:**
- Height: 32px
- Width: 64px
- No axes or labels
- Smooth curves
- Gradient fill below line

### Dashboard Metrics

#### KPI Cards

**Structure:**
```
┌────────────────────┐
│ Icon    Label      │
│                    │
│   42,350           │
│   ↑ 12.5%          │
│                    │
│ [Sparkline Graph]  │
└────────────────────┘
```

**Visual Design:**
- Soft shadow
- Hover: Slight elevation
- Click: Expand for details
- Color coding for trends

#### Comparison Charts

**Bar Chart Design:**
- Rounded bar ends
- Gradient fills
- Hover: Show exact value
- Click: Drill down
- Animated entry

**Donut Chart Design:**
- Center: Total or percentage
- Segments: Interactive
- Legend: Clickable filters
- Animation: Sequential reveal

---

## Interactive Components

### Advanced Button States

#### Primary Button Evolution

**Default State:**
- Background: primary-500
- Text: White
- Shadow: 0 2px 4px rgba(0,0,0,0.1)
- Border: None

**Hover State:**
- Background: primary-600
- Shadow: 0 4px 8px rgba(0,0,0,0.15)
- Transform: translateY(-1px)
- Transition: 200ms ease-out

**Active/Pressed:**
- Background: primary-700
- Shadow: inset 0 2px 4px rgba(0,0,0,0.1)
- Transform: translateY(0)

**Loading State:**
- Background: primary-500 (reduced opacity)
- Spinner: White, centered
- Text: Hidden or "Loading..."
- Disabled interaction

**Disabled State:**
- Background: neutral-300
- Text: neutral-500
- Shadow: None
- Cursor: not-allowed

### Toggle Switches

**Design Specifications:**
- Width: 48px
- Height: 24px
- Track: Rounded rectangle
- Thumb: Circle, 20px
- Transition: 200ms ease-out

**States:**
- Off: neutral-300 background
- On: primary-500 background
- Hover: Slight brightness increase
- Focus: Ring outline
- Disabled: Reduced opacity

### Segmented Controls

**Visual Design:**
- Container: neutral-100 background
- Active segment: White with shadow
- Border radius: 8px
- Padding: 4px
- Gap: 2px between segments

**Interaction:**
- Click to select
- Keyboard navigation
- Smooth slide animation
- Clear active indicator

---

## Form Patterns

### Input Field Design

#### Text Input States

**Default:**
- Border: 1px solid neutral-300
- Background: White
- Padding: 12px 16px
- Border radius: 8px

**Focus:**
- Border: 2px solid primary-500
- Ring: 4px primary-500 at 20% opacity
- Label: Animated to top
- Helper text: Visible

**Filled:**
- Border: 1px solid neutral-300
- Check icon: Right side
- Background: White

**Error:**
- Border: 2px solid error-500
- Icon: Error icon right side
- Message: Below field in error-600
- Shake animation: 200ms

**Success:**
- Border: 2px solid success-500
- Icon: Check icon right side
- Background: success-50

### Select Dropdowns

**Closed State:**
- Similar to text input
- Chevron icon right side
- Click anywhere to open

**Open State:**
- Dropdown shadow: 0 10px 20px rgba(0,0,0,0.1)
- Max height: 300px
- Scroll: Custom styled
- Search: Optional filter input

**Options:**
- Hover: neutral-100 background
- Selected: primary-100 background
- Icon: Check mark for selected
- Disabled: Reduced opacity

### Multi-Step Forms

**Progress Indicator:**
```
○────○────○────○
1    2    3    4

Completed: ●
Current: ◉
Future: ○
```

**Step Transitions:**
- Slide animation between steps
- Progress bar updates
- Breadcrumb navigation
- Save progress indicator

---

## Navigation Patterns

### Primary Navigation

#### Desktop Sidebar

**Collapsed State:**
- Width: 64px
- Icons only
- Tooltip on hover
- Expand button at bottom

**Expanded State:**
- Width: 240px
- Icons + labels
- Nested items indented
- Active item highlighted

**Visual Design:**
- Background: White
- Border right: 1px neutral-200
- Active item: primary-100 background
- Hover: neutral-50 background

#### Mobile Navigation

**Hamburger Menu:**
- Three lines → X animation
- Slide from left
- Full height overlay
- Touch-friendly spacing

**Bottom Navigation:**
- Fixed bottom bar
- 4-5 items maximum
- Icon + label
- Active state prominent

### Breadcrumbs

**Design Pattern:**
```
Home / Calculators / Soap Calculator / New Recipe
```

**Visual Style:**
- Separator: / or >
- Current page: Bold, no link
- Hover: Underline
- Mobile: Truncate middle items

### Tabs

**Horizontal Tabs:**
- Border bottom on container
- Active tab: Border bottom primary-500
- Hover: Background neutral-50
- Transition: Sliding indicator

**Vertical Tabs:**
- Left side navigation
- Active: Left border + background
- Icons optional
- Scrollable if needed

---

## Feedback & Notifications

### Toast Notifications

#### Position & Behavior

**Placement:**
- Top right: Default
- Top center: Important system messages
- Bottom right: Action confirmations
- Bottom center: Mobile

**Animation:**
- Slide in from edge
- Fade in opacity
- Auto-dismiss: 5 seconds
- Manual dismiss: X button

#### Types

**Success Toast:**
- Background: success-500
- Icon: Check circle
- Text: White
- Action: Optional undo

**Error Toast:**
- Background: error-500
- Icon: X circle
- Text: White
- Persist until dismissed

**Warning Toast:**
- Background: warning-500
- Icon: Exclamation triangle
- Text: Dark
- Action button prominent

**Info Toast:**
- Background: info-500
- Icon: Info circle
- Text: White
- Link to more info

### Modal Dialogs

#### Design Structure

**Container:**
- Max width: 600px
- Padding: 32px
- Border radius: 24px
- Shadow: 0 25px 50px rgba(0,0,0,0.2)

**Overlay:**
- Background: rgba(0,0,0,0.5)
- Blur background: 4px
- Click to close: Optional

**Animation:**
- Scale + fade in
- Duration: 300ms
- Easing: ease-out

### Tooltips

**Design Specifications:**
- Background: neutral-900
- Text: White
- Padding: 8px 12px
- Border radius: 6px
- Arrow: Pointing to trigger

**Behavior:**
- Show on hover (desktop)
- Show on tap (mobile)
- Position: Smart positioning
- Delay: 500ms show, 0ms hide

---

## Mobile Interactions

### Touch Gestures

#### Swipe Actions

**Swipe to Delete:**
- Reveal red delete button
- Requires confirmation
- Animation: Smooth slide
- Undo option

**Swipe to Archive:**
- Reveal archive button
- Instant action
- Show toast with undo

**Pull to Refresh:**
- Elastic overscroll
- Loading indicator
- Haptic feedback
- Success animation

#### Long Press

**Context Menu:**
- Vibration feedback
- Blurred background
- Menu appears at touch point
- Common actions listed

### Mobile-Specific Components

#### Bottom Sheets

**Design:**
- Slide up from bottom
- Drag handle at top
- Swipe down to dismiss
- Multiple snap points

**Content:**
- Action lists
- Forms
- Filters
- Extended information

#### Floating Action Button (FAB)

**Position:**
- Bottom right standard
- 16px from edges
- Above bottom navigation

**Behavior:**
- Hide on scroll down
- Show on scroll up
- Expand for multiple actions
- Morph into full screen

---

## Loading & Progress

### Skeleton Screens

#### Content Placeholders

**Text Skeleton:**
- Height: Match line height
- Width: Variable (60-90%)
- Animation: Shimmer effect
- Color: neutral-200

**Card Skeleton:**
```
┌─────────────────┐
│ ███████████████ │ <- Image
│ ████████        │ <- Title
│ ███████████     │ <- Text
│ ████████████    │ <- Text
└─────────────────┘
```

**Animation:**
- Linear gradient
- Move across element
- Duration: 1.5s
- Infinite loop

### Progress Indicators

#### Linear Progress

**Determinate:**
- Show exact percentage
- Smooth animation
- Color change at milestones
- Text label above/below

**Indeterminate:**
- Moving bar animation
- Unknown duration
- Continuous movement
- Subtle pulse effect

#### Circular Loader

**Spinner Design:**
- Size: 24px default
- Stroke: 3px
- Color: Primary
- Animation: Rotate 1s infinite

**With Progress:**
- Circular track
- Progress fill
- Center percentage
- Color transitions

### Loading States

#### Page Loading

**Initial Load:**
- Logo animation
- Progress bar
- Skeleton content
- Staggered reveal

**Lazy Loading:**
- Placeholder images
- Load on scroll
- Blur to sharp transition
- Progressive enhancement

---

## Empty States

### Design Principles

#### Visual Hierarchy

**Structure:**
1. Illustration (optional)
2. Headline
3. Description
4. Action button
5. Alternative actions

**Illustration Style:**
- Simple, friendly
- Brand colors
- Not too large
- Relevant to context

### Common Empty States

#### No Data

**First Time User:**
- Welcome message
- Feature explanation
- Clear CTA to start
- Optional tour

**No Results:**
- "No results found"
- Search suggestions
- Clear filters option
- Try again prompt

#### Error States

**404 Page:**
- Friendly illustration
- "Page not found"
- Search bar
- Popular pages links

**Connection Error:**
- Offline indicator
- Retry button
- Cached content if available
- Status information

### Success States

#### Task Completion

**Visual Feedback:**
- Check mark animation
- Confetti (sparingly)
- Success message
- Next steps

**Recipe Saved:**
- Green check circle
- "Recipe saved successfully"
- View recipe button
- Create another option

---

## Implementation Guidelines

### Performance Considerations

#### Animation Performance

**Best Practices:**
- Use CSS transforms over position
- Leverage GPU acceleration
- Avoid animating expensive properties
- Test on low-end devices
- Respect prefers-reduced-motion

#### Image Optimization

**Loading Strategy:**
- Lazy load below fold
- Progressive JPEGs
- WebP with fallbacks
- Responsive images
- Blur-up technique

### Accessibility Requirements

#### Interaction Accessibility

**Keyboard Support:**
- All interactive elements reachable
- Logical tab order
- Visible focus indicators
- Escape key handling
- Arrow key navigation where appropriate

**Screen Reader Support:**
- Descriptive labels
- ARIA attributes
- Live regions for updates
- Landmark navigation
- Status announcements

### Cross-Browser Compatibility

#### Progressive Enhancement

**Feature Detection:**
- Check for support
- Provide fallbacks
- Core functionality first
- Enhance when possible

**Testing Checklist:**
- Chrome/Edge latest
- Firefox latest
- Safari latest
- Mobile browsers
- Older versions (1 year)

---

## Pattern Library Maintenance

### Documentation Standards

**Each Pattern Should Include:**
1. Visual example
2. Use cases
3. Implementation notes
4. Accessibility considerations
5. Code snippets
6. Do's and don'ts

### Version Control

**Change Tracking:**
- Document updates
- Migration guides
- Deprecation notices
- Breaking changes

---

*This UI Patterns document provides detailed specifications for implementing premium, modern interfaces in the MakerLab platform. All patterns should be tested across devices and user scenarios before implementation.*