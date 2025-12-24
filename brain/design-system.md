# Design System

## Color Palette

### Primary Colors
- **Dark Blue**: `#0a1929` - Main background
- **Dark Blue Light**: `#132f4c` - Secondary background
- **Gold**: `#d4af37` - Primary accent
- **Gold Light**: `#f4d03f` - Secondary accent

## Glassmorphic Effects

### Glass Classes
- `.glass`: Base glassmorphic effect
  - Background: `rgba(19, 47, 76, 0.3)`
  - Backdrop blur: `10px`
  - Border: `1px solid rgba(212, 175, 55, 0.2)`

- `.glass-strong`: Enhanced glass effect
  - Background: `rgba(19, 47, 76, 0.5)`
  - Backdrop blur: `15px`
  - Border: `1px solid rgba(212, 175, 55, 0.3)`

- `.glass-glow`: Glass with glow effect
  - Background: `rgba(19, 47, 76, 0.4)`
  - Backdrop blur: `12px`
  - Border: `1px solid rgba(212, 175, 55, 0.4)`
  - Box shadow with glow

## Typography
- Font family: System fonts (San Francisco, Segoe UI, etc.)
- Headings: Bold, gradient text for titles
- Body: Regular weight, white/gray text

## Components

### Buttons
- Primary: Glass-glow with hover effects
- Secondary: Glass with hover transition
- Disabled: Reduced opacity

### Cards
- Glassmorphic background
- Rounded corners (xl)
- Padding: 6 (p-6)
- Hover effects with transition

### Tables
- Glass-glow container
- Gold borders for headers
- Hover effects on rows
- Status badges with color coding

### Forms
- Glass input fields
- Gold focus ring
- Placeholder text in gray
- Validation error styling

## Status Colors
- **Open**: Blue (`bg-blue-500/20 text-blue-400`)
- **In-Progress**: Yellow (`bg-yellow-500/20 text-yellow-400`)
- **Closed**: Green (`bg-green-500/20 text-green-400`)
- **Active**: Green
- **Inactive**: Red

## Spacing
- Consistent spacing scale using Tailwind defaults
- Padding: 4, 6, 8 units
- Margins: 4, 6, 8 units
- Gap: 4, 6 units for grids

## Animations
- Smooth transitions on hover
- Loading spinners with gold color
- Fade effects for modals
- Smooth sidebar collapse/expand

## Responsive Design
- Mobile-first approach
- Grid layouts: 1 column (mobile) → 2-3 columns (desktop)
- Sidebar collapses on smaller screens
- Tables scroll horizontally on mobile

