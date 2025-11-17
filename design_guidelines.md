# Point of Sale System - Design Guidelines

## Design Approach
**Selected Framework:** Modern iOS-inspired Design System with Material Design principles for clarity and efficiency. This POS system prioritizes clean, uncluttered screens with intuitive navigation patterns reminiscent of premium mobile applications.

**Key Design Principles:**
- One screen, one purpose - avoid information overload
- Card-based layouts with clear visual hierarchy
- Smooth transitions between screens
- Touch-friendly interface elements (minimum 44px touch targets)
- Immediate visual feedback for all interactions

## Typography System

**Font Family:** Inter (via Google Fonts CDN)
- **Primary:** Inter for all interface text
- **Monospace:** Inter for numerical displays (prices, totals, PIN)

**Hierarchy:**
- Page Titles: text-2xl font-semibold (24px)
- Section Headers: text-lg font-medium (18px)
- Body Text: text-base font-normal (16px)
- Buttons: text-sm font-medium (14px)
- Labels/Captions: text-xs font-medium (12px)
- Large Numbers (totals, prices): text-3xl font-bold (30px)

## Layout System

**Spacing Units:** Tailwind units of 2, 4, 6, and 8 for consistent rhythm
- Component padding: p-4, p-6
- Section gaps: gap-4, gap-6
- Page margins: p-6, p-8
- Card spacing: space-y-4

**Container Strategy:**
- Full-screen layouts with max-w-7xl centered containers
- Card-based sections with rounded-xl borders
- Generous whitespace between functional groups

## Screen Structure & Navigation

**Multi-Screen Architecture:**
1. **PIN Login Screen:** Centered card with numeric keypad
2. **Lobby Dashboard:** 2x2 grid of large navigation cards
3. **Sales Screen:** Split layout - product grid (left) + cart (right)
4. **Admin Sections:** Sidebar navigation + content area
5. **Modal Overlays:** For quick actions (add discount, change quantity)

**Navigation Pattern:**
- Top bar with breadcrumb navigation and logout
- Sidebar for admin panel (collapsible on mobile)
- Bottom action bar for primary CTAs in sales flow
- Back buttons consistently placed top-left

## Component Library

### Core UI Elements

**Cards:**
- Elevated cards with shadow-lg
- rounded-xl corners
- Border: border border-gray-200 (subtle)
- Padding: p-6 for content areas

**Buttons:**
- **Primary:** Full rounded-lg, py-3 px-6, font-medium
- **Secondary:** Outline style with border-2
- **Icon Buttons:** Square 44x44px minimum
- **Danger:** For delete/return actions
- States: Distinct hover, active, disabled appearances

**Input Fields:**
- Rounded-lg borders
- py-3 px-4 padding
- Clear focus states with ring
- Inline validation messages

**PIN Keypad:**
- 3x4 grid of large circular buttons (60px diameter)
- Numbers 1-9, 0, delete, enter
- Tactile feedback on press

### Sales System Components

**Product Grid:**
- Grid of product cards (grid-cols-3 lg:grid-cols-4)
- Each card: emoji icon, name, price
- Active state when selected
- Search/filter bar above grid

**Shopping Cart:**
- Fixed right panel (30% width on desktop)
- Line items with: emoji, name, quantity controls, price
- Quantity controls: - and + buttons
- Subtotal, discount row (if applicable), total
- Action buttons stacked at bottom

**Payment Screen:**
- Large total display at top
- Payment method selector (tabs or chips)
- For split payments: show running total/remaining
- Numeric keypad for cash amounts
- Complete transaction button (prominent, bottom)

### Admin Panel Components

**Data Tables:**
- Striped rows for readability
- Action buttons in last column (edit, delete icons)
- Search and filter controls above table
- Pagination if needed

**Forms:**
- Grouped fields with labels above inputs
- Clear section dividers
- Submit button bottom-right
- Cancel/back button bottom-left

**Dashboard Cards:**
- Icon + title + metric display
- Quick action links
- Visual hierarchy: icon (top), metric (large, center), label (small, bottom)

## Specific Features

**Customer Selection Modal:**
- Search bar at top
- Scrollable list of customer cards
- "New Customer" button prominent
- Customer level badges (Bronze, Silver, Gold)

**Discount Interface:**
- Radio buttons: Percentage / Fixed amount
- Large numeric input
- Preview of discounted total
- Apply/Cancel buttons

**Inventory Management:**
- Tabs: Inwentaryzacja, Przyjęcie towaru, Straty
- Form + table split view
- Stock level indicators (color-coded: low, medium, high)

**Settings Screen:**
- Segmented control for app style selection (2 styles: "Modern Light", "Dark Professional")
- Toggle switches for features
- Dropdown for currency selection
- Payment methods checklist

## Icons
**Library:** Heroicons (via CDN)
- Use outline style for navigation and secondary actions
- Use solid style for active states and primary actions
- Size: h-5 w-5 for inline icons, h-6 w-6 for standalone

## Animations
**Minimal & Purposeful:**
- Screen transitions: Slide in/out (100ms duration)
- Modal overlays: Fade + scale (150ms)
- Button feedback: Scale down on press
- Success states: Checkmark with subtle bounce

## Images
**No hero images required** - this is a functional business application
**Product Icons:** Use emoji (💎, 🥦) as specified, displayed at 48x48px minimum
**User avatars:** Circular placeholders for customer profiles (40x40px)

## Responsive Behavior
- **Desktop (lg+):** Sidebar + content, split-screen sales view
- **Tablet (md):** Collapsible sidebar, stacked sales components
- **Mobile:** Single column, bottom navigation bar, full-screen modals

This POS system prioritizes clarity, speed, and professional aesthetics suitable for daily business use while maintaining the polish of modern consumer applications.