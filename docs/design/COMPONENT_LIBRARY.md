# MakerLab Component Library
*Comprehensive Component Specifications for Engineers*

## Table of Contents
1. [Component Architecture](#component-architecture)
2. [Button Components](#button-components)
3. [Form Components](#form-components)
4. [Card Components](#card-components)
5. [Navigation Components](#navigation-components)
6. [Data Display Components](#data-display-components)
7. [Feedback Components](#feedback-components)
8. [Layout Components](#layout-components)
9. [Calculator Components](#calculator-components)
10. [Business Components](#business-components)

---

## Component Architecture

### Component Structure

```
MakerLab Component
├── Visual Layer (Styling)
├── Interaction Layer (Behavior)
├── Data Layer (Props/State)
└── Accessibility Layer (ARIA/Keyboard)
```

### Naming Convention

```
<ComponentType>.<Variant>.<State>.<Size>

Examples:
- Button.Primary.Default.Large
- Card.Recipe.Hover.Standard
- Input.Text.Error.Medium
```

### Component Categories

1. **Atomic**: Buttons, Inputs, Labels
2. **Molecular**: Form fields, Card headers
3. **Organism**: Forms, Navigation bars
4. **Templates**: Page layouts
5. **Pages**: Complete views

---

## Button Components

### Primary Button

#### Specifications

**Visual Design:**
- Background: primary-500 (#7a9b7e)
- Text: white (#ffffff)
- Border radius: 8px
- Padding: 12px 24px
- Font: Inter Medium 16px
- Min width: 120px
- Height: 44px

**States:**
| State | Background | Text | Shadow | Transform |
|-------|------------|------|--------|-----------|
| Default | primary-500 | white | 0 2px 4px rgba(0,0,0,0.1) | none |
| Hover | primary-600 | white | 0 4px 8px rgba(0,0,0,0.15) | translateY(-1px) |
| Active | primary-700 | white | inset 0 2px 4px rgba(0,0,0,0.1) | translateY(0) |
| Focus | primary-500 | white | 0 0 0 3px primary-500/20 | none |
| Disabled | neutral-300 | neutral-500 | none | none |
| Loading | primary-500/80 | transparent | 0 2px 4px rgba(0,0,0,0.1) | none |

**Variants:**
- **Large**: Height 52px, Padding 16px 32px, Font 18px
- **Medium**: Height 44px, Padding 12px 24px, Font 16px (default)
- **Small**: Height 36px, Padding 8px 16px, Font 14px

**Implementation Notes:**
```html
<!-- HTML Structure -->
<button class="btn btn-primary" data-size="medium" data-state="default">
  <span class="btn-text">Calculate Recipe</span>
  <span class="btn-loader" hidden>
    <svg class="spinner">...</svg>
  </span>
</button>
```

**Accessibility:**
- ARIA label when text is hidden
- Focus visible
- Keyboard activatable (Enter/Space)
- Disabled state conveyed

### Secondary Button

#### Specifications

**Visual Design:**
- Background: white
- Text: primary-600
- Border: 2px solid primary-500
- Other specs match Primary Button

**States:**
| State | Background | Border | Text |
|-------|------------|--------|------|
| Default | white | primary-500 | primary-600 |
| Hover | primary-50 | primary-600 | primary-700 |
| Active | primary-100 | primary-700 | primary-800 |
| Focus | white | primary-500 | primary-600 |
| Disabled | neutral-100 | neutral-300 | neutral-400 |

### Ghost Button

#### Specifications

**Visual Design:**
- Background: transparent
- Text: primary-600
- Border: none
- Padding: 8px 16px
- On hover: background primary-50

### Icon Button

#### Specifications

**Visual Design:**
- Square aspect ratio
- Icon size: 20px (Medium)
- Padding: 12px
- Total size: 44x44px

**Variants:**
- **Icon Only**: No text, tooltip required
- **Icon + Text**: Icon left, 8px gap
- **Text + Icon**: Icon right, 8px gap

---

## Form Components

### Text Input

#### Specifications

**Visual Design:**
- Height: 44px
- Padding: 12px 16px
- Border: 1px solid neutral-300
- Border radius: 8px
- Background: white
- Font: Inter Regular 16px

**States:**
| State | Border | Background | Label |
|-------|--------|------------|-------|
| Default | neutral-300 | white | neutral-700 |
| Focus | primary-500 (2px) | white | primary-600 |
| Filled | neutral-300 | white | neutral-700 |
| Error | error-500 (2px) | error-50 | error-600 |
| Success | success-500 (2px) | success-50 | success-600 |
| Disabled | neutral-200 | neutral-100 | neutral-400 |

**Structure:**
```html
<div class="form-field">
  <label class="field-label" for="input-id">
    Oil Amount
    <span class="required">*</span>
  </label>
  <div class="input-wrapper">
    <input 
      type="text" 
      class="input-text" 
      id="input-id"
      placeholder="e.g., 500"
    >
    <span class="input-suffix">grams</span>
    <span class="input-icon">
      <!-- Success/Error icon -->
    </span>
  </div>
  <span class="field-helper">Enter amount in grams</span>
  <span class="field-error" hidden>Amount is required</span>
</div>
```

**Variants:**
- **With Prefix**: $, %, etc.
- **With Suffix**: units, currency
- **With Icon**: Search, calendar
- **Multiline**: Textarea variant

### Select Dropdown

#### Specifications

**Visual Design:**
- Matches text input dimensions
- Chevron icon right-aligned
- Dropdown shadow: 0 10px 20px rgba(0,0,0,0.1)
- Max height: 300px
- Scroll: Custom styled

**Dropdown Behavior:**
- Opens on click/tap
- Keyboard navigation (arrows)
- Type to search
- Click outside to close
- Escape to close

### Checkbox

#### Specifications

**Visual Design:**
- Size: 20x20px
- Border: 2px solid neutral-400
- Checked: primary-500 background
- Check mark: White, 2px stroke
- Label: 8px gap, clickable

**States:**
- Unchecked
- Checked
- Indeterminate
- Disabled
- Focus

### Radio Button

#### Specifications

**Visual Design:**
- Size: 20x20px
- Border: 2px solid neutral-400
- Selected: primary-500 border
- Inner circle: 8px, primary-500
- Group spacing: 12px

### Toggle Switch

#### Specifications

**Visual Design:**
- Width: 48px
- Height: 24px
- Track: rounded-full
- Thumb: 20px circle
- Transition: 200ms ease-out

**States:**
| State | Track | Thumb Position |
|-------|-------|----------------|
| Off | neutral-300 | Left (2px) |
| On | primary-500 | Right (26px) |
| Disabled | neutral-200 | Reduced opacity |

### Range Slider

#### Specifications

**Visual Design:**
- Track height: 4px
- Track color: neutral-200
- Active track: primary-500
- Thumb: 20px circle, white
- Thumb shadow: 0 2px 4px rgba(0,0,0,0.2)

**Features:**
- Value tooltip on drag
- Tick marks optional
- Min/max labels
- Current value display

---

## Card Components

### Base Card

#### Specifications

**Visual Design:**
- Background: white
- Border: 1px solid neutral-100
- Border radius: 12px
- Padding: 24px
- Shadow: 0 1px 3px rgba(0,0,0,0.1)

**States:**
- Default: Base shadow
- Hover: Elevated shadow, translateY(-2px)
- Active: Pressed shadow
- Selected: Primary border

### Recipe Card

#### Structure

```
┌─────────────────────────┐
│ [Image/Gradient Header] │ 200px
├─────────────────────────┤
│ Recipe Name             │
│ Type • Difficulty       │
├─────────────────────────┤
│ Properties:             │
│ [Progress Bars]         │
├─────────────────────────┤
│ Created: Date           │
│ [Actions]               │
└─────────────────────────┘
```

**Specifications:**
- Width: Responsive (min 280px)
- Image height: 200px
- Content padding: 16px
- Action buttons: Bottom aligned

### Data Card

#### Specifications

**Visual Design:**
- Icon: Top left, 24px
- Title: Inter Semibold 14px
- Value: Inter Bold 32px
- Change: +/- with color coding
- Sparkline: Bottom section

### Feature Card

#### Specifications

**Visual Design:**
- Gradient background
- Icon: 48px centered
- Title: Centered, 20px
- Description: Centered, 14px
- CTA button: Bottom

---

## Navigation Components

### Top Navigation Bar

#### Specifications

**Visual Design:**
- Height: 64px
- Background: white/95% with backdrop blur
- Border bottom: 1px solid neutral-100
- Padding: 0 32px
- Position: Sticky top

**Structure:**
```
[Logo] [Primary Nav Items...] [Spacer] [Search] [User Menu]
```

**Responsive Behavior:**
- Desktop: Full navigation visible
- Tablet: Condensed navigation
- Mobile: Hamburger menu

### Sidebar Navigation

#### Specifications

**Visual Design:**
- Width: 240px (expanded), 64px (collapsed)
- Background: white
- Border right: 1px solid neutral-100
- Padding: 16px

**Nav Items:**
- Height: 44px
- Padding: 12px 16px
- Border radius: 8px
- Icon: 20px
- Text: 14px
- Gap: 12px

**States:**
- Default: Transparent
- Hover: neutral-50 background
- Active: primary-100 background, primary-600 text
- Collapsed: Icon only with tooltip

### Breadcrumbs

#### Specifications

**Visual Design:**
- Font: Inter Regular 14px
- Separator: / or >
- Color: neutral-600
- Current: neutral-900, not linked
- Spacing: 8px between items

**Truncation:**
- Mobile: Show first and last only
- Desktop: Show all with ellipsis if needed

### Tabs

#### Specifications

**Visual Design:**
- Height: 48px
- Border bottom: 2px solid neutral-200
- Active indicator: 2px primary-500
- Padding: 12px 24px
- Font: Inter Medium 16px

**Behavior:**
- Click to switch
- Keyboard navigation
- Swipe on mobile (optional)
- Loading state per tab

---

## Data Display Components

### Table

#### Specifications

**Visual Design:**
- Header: neutral-100 background
- Row height: 52px
- Border: 1px solid neutral-200
- Hover: neutral-50 background
- Selected: primary-50 background

**Features:**
- Sortable columns
- Resizable columns
- Fixed header on scroll
- Pagination
- Bulk actions

**Responsive:**
- Mobile: Card view
- Tablet: Horizontal scroll
- Desktop: Full table

### Progress Bar

#### Specifications

**Visual Design:**
- Height: 8px
- Background: neutral-200
- Fill: primary-500 gradient
- Border radius: 4px
- Animation: Width transition 500ms

**Variants:**
- **Determinate**: Shows percentage
- **Indeterminate**: Animated stripe
- **Segmented**: Multiple colors
- **With Label**: Text above/below

### Chart Components

#### Line Chart

**Specifications:**
- Grid: neutral-100 lines
- Line: 2px stroke, primary-500
- Points: 6px circles
- Hover: Tooltip with value
- Area fill: Optional gradient

#### Bar Chart

**Specifications:**
- Bar width: Dynamic based on count
- Bar radius: 4px top
- Colors: Primary palette
- Hover: Highlight + tooltip
- Grid: Horizontal only

#### Radar Chart

**Specifications:**
- Shape: Hexagonal or circular
- Grid: neutral-200
- Fill: primary-500 at 30% opacity
- Stroke: primary-500 2px
- Points: 6px circles
- Scale: 0-100

### Badge

#### Specifications

**Visual Design:**
- Padding: 4px 8px
- Border radius: 9999px
- Font: Inter Medium 12px
- Min width: 20px

**Variants:**
| Variant | Background | Text |
|---------|------------|------|
| Default | neutral-200 | neutral-700 |
| Primary | primary-100 | primary-700 |
| Success | success-100 | success-700 |
| Warning | warning-100 | warning-700 |
| Error | error-100 | error-700 |

---

## Feedback Components

### Toast Notification

#### Specifications

**Visual Design:**
- Width: 360px max
- Padding: 16px
- Border radius: 8px
- Shadow: 0 10px 20px rgba(0,0,0,0.15)
- Animation: Slide in from edge

**Structure:**
```
[Icon] [Title]
       [Message]
       [Action] [Dismiss]
```

**Position Options:**
- Top right (default)
- Top center
- Bottom right
- Bottom center

**Timing:**
- Show: 300ms animation
- Auto-dismiss: 5 seconds
- Hover: Pause auto-dismiss

### Modal Dialog

#### Specifications

**Visual Design:**
- Max width: 600px
- Min width: 320px
- Padding: 32px
- Border radius: 24px
- Background: white
- Shadow: 0 25px 50px rgba(0,0,0,0.2)

**Overlay:**
- Background: rgba(0,0,0,0.5)
- Backdrop blur: 4px (optional)
- Click to close (optional)

**Structure:**
```
┌─────────────────────────┐
│ [Close X]               │
│ Title                   │
│ ─────────────────────── │
│ Content                 │
│                         │
│ ─────────────────────── │
│ [Cancel] [Primary CTA]  │
└─────────────────────────┘
```

### Tooltip

#### Specifications

**Visual Design:**
- Background: neutral-900
- Text: white
- Padding: 8px 12px
- Border radius: 6px
- Font: Inter Regular 14px
- Arrow: 8px triangle

**Behavior:**
- Show delay: 500ms
- Hide delay: 0ms
- Position: Smart (avoid edges)
- Max width: 240px

### Alert Banner

#### Specifications

**Visual Design:**
- Full width
- Padding: 16px
- Border left: 4px solid
- Icon: 20px left side

**Variants:**
- Info: blue palette
- Success: green palette
- Warning: yellow palette
- Error: red palette

---

## Layout Components

### Container

#### Specifications

**Breakpoints:**
- Mobile: 100% - 32px padding
- Tablet: 100% - 48px padding
- Desktop: 1280px max
- Wide: 1440px max

### Grid System

#### Specifications

**Desktop (12 columns):**
- Column width: Flexible
- Gutter: 24px
- Margin: 32px

**Tablet (8 columns):**
- Gutter: 20px
- Margin: 24px

**Mobile (4 columns):**
- Gutter: 16px
- Margin: 16px

### Section

#### Specifications

**Visual Design:**
- Padding: 48px 0
- Background: Optional
- Border: Optional separator

**Variants:**
- Hero: 80px padding
- Standard: 48px padding
- Compact: 24px padding

---

## Calculator Components

### Ingredient Selector

#### Specifications

**Visual Design:**
- Card-based layout
- Drag handle: Left side
- Input field: Right side
- Delete: Hover state

**Structure:**
```
[≡] [Oil Name] [Amount][Unit] [%] [X]
```

**Features:**
- Drag to reorder
- Inline editing
- Auto-calculate percentage
- Validation feedback

### Formula Display

#### Specifications

**Visual Design:**
- Background: neutral-50
- Border: 1px solid neutral-200
- Padding: 24px
- Border radius: 12px

**Content:**
- Result values: Large, bold
- Units: Smaller, neutral-600
- Warnings: Yellow background
- Errors: Red background

### Property Gauge

#### Specifications

**Visual Design:**
- Width: 100%
- Height: 8px
- Background: neutral-200
- Fill: Gradient based on value
- Markers: Ideal range

**Color Coding:**
- Low: Blue
- Ideal: Green
- High: Orange
- Excessive: Red

---

## Business Components

### Inventory Widget

#### Specifications

**Visual Design:**
- List view default
- Grid view optional
- Stock level indicators
- Action buttons inline

**Stock Indicators:**
- In Stock: Green dot
- Low Stock: Yellow dot
- Out of Stock: Red dot
- Expiring: Orange dot

### Cost Calculator

#### Specifications

**Structure:**
```
┌─────────────────────────┐
│ Ingredient Costs        │
│ ├─ Item 1      $X.XX   │
│ ├─ Item 2      $X.XX   │
│ └─ Total       $XX.XX  │
├─────────────────────────┤
│ Labor          $XX.XX  │
│ Overhead       $XX.XX  │
├─────────────────────────┤
│ Total Cost     $XX.XX  │
│ Suggested Price $XX.XX │
│ Profit Margin   XX%    │
└─────────────────────────┘
```

### Production Calendar

#### Specifications

**Visual Design:**
- Month view default
- Week view optional
- Day indicators
- Batch markers

**Batch Markers:**
- Color coded by type
- Size indicates quantity
- Click for details
- Drag to reschedule

---

## Component States Documentation

### Universal States

All interactive components should handle:

1. **Default**: Resting state
2. **Hover**: Mouse over (desktop)
3. **Focus**: Keyboard navigation
4. **Active**: Being clicked/tapped
5. **Disabled**: Not interactive
6. **Loading**: Async operation
7. **Error**: Validation failed
8. **Success**: Action completed

### State Combinations

Some states can combine:
- Focus + Hover
- Disabled + Loading
- Error + Focus
- Success + Hover

### State Transition Timing

- Hover: 150ms
- Focus: Instant
- Active: Instant
- Loading: 200ms fade in
- Error/Success: 300ms

---

## Implementation Guidelines

### Technology Mapping

#### Livewire Components
- Form components → Livewire validation
- Data tables → Livewire pagination
- Modals → Livewire modals
- Real-time updates → Livewire polling

#### Alpine.js Enhancements
- Dropdowns → Alpine x-show
- Tabs → Alpine x-data
- Toggles → Alpine x-model
- Animations → Alpine transitions

#### Flux UI Integration
- Extend Flux base components
- Override with custom styles
- Maintain Flux conventions
- Use Flux utilities

### Performance Considerations

#### Component Optimization
- Lazy load heavy components
- Virtual scrolling for lists
- Debounce user input
- Memoize expensive calculations
- Code split by route

#### Asset Optimization
- SVG icons sprite sheet
- WebP images with fallback
- Critical CSS inline
- Lazy load images
- Preload key fonts

### Testing Requirements

#### Component Testing
- Visual regression tests
- Interaction tests
- Accessibility tests
- Performance tests
- Cross-browser tests

#### Test Coverage
- All states tested
- All variants tested
- All sizes tested
- Responsive behavior
- Error scenarios

---

## Version Control

### Component Versioning

**Format**: `v{major}.{minor}.{patch}`

- **Major**: Breaking changes
- **Minor**: New features
- **Patch**: Bug fixes

### Change Documentation

Each component change requires:
1. Version bump
2. Changelog entry
3. Migration guide (if breaking)
4. Updated documentation
5. Test updates

---

*This Component Library provides detailed specifications for building the MakerLab platform's UI components. All components should be built with accessibility, performance, and maintainability in mind.*