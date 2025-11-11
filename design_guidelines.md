# O-AMR-SAS Design Guidelines

## Design Approach4GJKKAZLp:PXC               T5T 

**Selected Approach:** Design System - Material Design 3  
**Justification:** Government/healthcare utility application requiring accessibility, clarity, and standardized interaction patterns for rural users with varying tech literacy.

**Key Principles:**
- Clarity over creativity: Information hierarchy prioritized
- Touch-friendly targets (minimum 44px) for mobile/rural usage
- Progressive disclosure: Show essential info first
- Consistent patterns across all role dashboards

---

## Typography

**Font Family:** Inter (via Google Fonts CDN)
- Primary: Inter (400, 500, 600, 700 weights)
- Fallback: system-ui, sans-serif

**Hierarchy:**
- Page Titles: text-3xl md:text-4xl font-bold
- Section Headers: text-xl md:text-2xl font-semibold
- Card Titles: text-lg font-semibold
- Form Labels: text-sm font-medium uppercase tracking-wide
- Body Text: text-base font-normal
- Helper Text: text-sm font-normal
- Button Text: text-sm md:text-base font-medium

---

## Layout System

**Spacing Primitives:** Tailwind units of 2, 4, 6, 8, 12, 16
- Component padding: p-4 md:p-6
- Section spacing: space-y-6 md:space-y-8
- Form field gaps: gap-4
- Card spacing: p-6

**Grid Structure:**
- Container: max-w-7xl mx-auto px-4
- Role Selection: grid-cols-1 md:grid-cols-2 lg:grid-cols-4
- Forms: Single column (max-w-2xl) for optimal mobile readability
- Dashboards: grid-cols-1 lg:grid-cols-3 for stats/metrics

---

## Component Library

### Role Selection Screen
- Full-height landing (min-h-screen) with centered grid
- Four large role cards (aspect-square on desktop)
- Icon + Role Name + Brief description structure
- Clear visual hierarchy with role icons (Heroicons)

### Navigation
- Persistent top navbar: Logo + Role Name + Logout
- Sticky positioning (sticky top-0)
- Mobile: Hamburger menu with slide-out drawer

### Forms
**Structure:**
- Grouped fieldsets with subtle borders (border rounded-lg)
- Labels above inputs (not floating)
- Inline validation with icon indicators
- Dynamic fields with "Add Another" button (outline style)
- Remove buttons for dynamic entries (destructive red variant)

**Input Fields:**
- Standard height: h-12
- Border: border-2 with focus:ring-4
- Rounded: rounded-lg
- Full width: w-full

### Buttons
**Primary CTA:** Solid fill, shadow-md
**Secondary:** Outline variant (border-2)
**Destructive:** Red variant for remove actions
**Icon Buttons:** p-2 with hover:bg-opacity-10

### Cards
- Shadow: shadow-lg hover:shadow-xl transition
- Rounded: rounded-xl
- Padding: p-6
- Border: Optional subtle border for definition

### Dashboard Components
**Stat Cards:**
- Compact layout: Icon + Number + Label
- grid-cols-1 md:grid-cols-3 arrangement

**Data Tables:**
- Zebra striping for readability (even:bg-gray-50)
- Sticky headers on scroll
- Mobile: Card view transformation (hidden table on sm)

**Surveillance Map (Government):**
- Full-width container (aspect-video minimum)
- Interactive markers with info tooltips
- Use Leaflet/Mapbox placeholder

### Chatbot Integration
- Floating action button (FAB) bottom-right
- Fixed positioning: fixed bottom-6 right-6
- Modal overlay when activated (full-screen on mobile)
- Clear "AMR Awareness Assistant" branding

---

## Images

**Role Selection Icons:** Use Heroicons solid variants:
- Farmer: User icon or Plant/Farm imagery
- Pharmacist: Beaker/Medicine bottle
- Company: Building/Office icon  
- Government: Shield/Badge icon

**Dashboard Illustrations:** Minimal, functional icons only (no decorative imagery)

**No Hero Image** - This is a utility application; role selection cards serve as visual entry points.

---

## Accessibility Features

- ARIA labels on all form inputs
- Focus visible states (ring-4 offset-2)
- Skip to main content link
- Error messages announced to screen readers
- Minimum contrast ratio 4.5:1 for text
- Keyboard navigation support throughout
- Touch targets minimum 44x44px

---

## Mobile Optimization

**Responsive Breakpoints:**
- Mobile-first approach (base styles for mobile)
- md: 768px (tablet)
- lg: 1024px (desktop)

**Mobile-Specific:**
- Full-width forms on mobile
- Stacked navigation menu
- Bottom sheet for dynamic form additions
- Larger touch targets (p-4 instead of p-2)

---

## Low-Bandwidth Considerations

- Minimize external font weights (load only 400, 600)
- Use system icons where possible
- Lazy load dashboard data
- Skeleton screens during loading
- No background images or decorative assets
- Compress and optimize all imagery

---

## User Feedback & States

**Loading:** Spinner with "Loading..." text
**Success:** Green checkmark toast notification (top-right)
**Error:** Red alert banner with icon and message
**Empty States:** Helpful message + primary action button