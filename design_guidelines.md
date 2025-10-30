# TOTO GO - Design Guidelines

## Design Approach

**Reference-Based Approach**: Drawing inspiration from Uber, Ola, and Grab for ride-booking patterns, combined with modern Indian mobility app aesthetics. The design prioritizes mobile-first experiences with clear visual hierarchy for split user journeys (Rider vs Driver).

**Design Principles**:
- Trust through simplicity: Clean interfaces that build confidence in local transportation
- Cultural accessibility: Bilingual support (English/Bengali) as a core design element
- Action-oriented: Clear CTAs that guide users through booking flows efficiently
- Real-time clarity: Live tracking and status updates prominently displayed

## Core Design Elements

### Typography

**Font Family**: Inter (primary) with Poppins (headings)
- **Hero/Display**: Poppins Bold, 32-40px (mobile), 48-64px (desktop)
- **Page Headings**: Poppins SemiBold, 24-28px (mobile), 32-40px (desktop)
- **Section Titles**: Inter SemiBold, 18-20px (mobile), 24px (desktop)
- **Body Text**: Inter Regular, 15-16px (mobile), 16-18px (desktop)
- **Captions/Meta**: Inter Medium, 13-14px
- **Buttons**: Inter SemiBold, 15-16px
- **Bengali Text**: Ensure Bengali-compatible weights; use 600 weight minimum for readability

### Layout System

**Spacing Units** (Tailwind): Consistent use of 2, 4, 6, 8, 12, 16 units
- **Micro spacing** (within components): p-2, gap-2, space-y-2
- **Component padding**: p-4, p-6 (cards, forms)
- **Section spacing**: py-8, py-12 (mobile), py-16, py-20 (desktop)
- **Gutters**: px-4 (mobile), px-6 (tablet), px-8 (desktop)
- **Vertical rhythm**: space-y-4, space-y-6, space-y-8

**Grid Structure**:
- Mobile: Single column, max-w-screen-xl centered
- Tablet/Desktop: Grid system for dashboard layouts (grid-cols-2, grid-cols-3)
- Map views: Full-width containers with overlay UI elements

### Component Library

#### Navigation & Headers
- **Top Bar**: Fixed position, h-16, backdrop-blur for overlay contexts
  - Logo placement: left-aligned, h-8
  - Language toggle: icon button (English/বাংলা)
  - Profile/Menu: right-aligned icon button
  - Shadow: subtle drop shadow on scroll

#### Cards & Containers
- **Ride Request Cards**: Rounded-2xl, p-4 to p-6
  - White background with light gray border (border-gray-200)
  - Shadow: shadow-sm default, shadow-md on hover
  - Internal spacing: space-y-3
  
- **Dashboard Widgets**: Rounded-xl, p-6
  - Grid layout for stats (grid-cols-2 lg:grid-cols-4)
  - Icon + Number + Label structure

#### Forms & Inputs
- **Text Inputs**: Rounded-lg, h-12, px-4
  - Border: 1px solid gray-300
  - Focus state: ring-2 with primary color
  - Placeholder text: gray-400
  
- **Location Inputs**: With map pin icons (leading icon)
  - Auto-complete dropdown: white, shadow-lg, rounded-lg
  
- **Toggle Switches**: For online/offline, payment modes
  - Track: w-12, h-6, rounded-full
  - Thumb: w-5, h-5, transition-all

#### Buttons
- **Primary CTA**: Rounded-lg, h-12, px-6
  - Font: Inter SemiBold, 16px
  - Blur background when overlaying images: backdrop-blur-sm, bg-primary/90
  
- **Secondary**: Outlined variant with border-2
  
- **Icon Buttons**: Rounded-full, w-10, h-10 (or w-12, h-12 for important actions)

#### Maps & Location
- **Map Container**: Rounded-t-3xl for bottom sheets, square for full-screen
  - Height: 60vh (rider booking), 100vh (driver active ride)
  - Overlay controls: absolute positioning, z-10
  
- **Driver Markers**: Custom icons (TOTO vehicle illustration)
  - Active state: pulsing animation
  
- **Bottom Sheet**: Drag handle, rounded-t-3xl
  - Pull-up interaction for ride details
  - Heights: h-1/3 (collapsed), h-2/3 (expanded)

#### Status Indicators
- **Ride Status Badges**: Rounded-full, px-3, py-1, text-sm
  - Pending: yellow-100 background, yellow-800 text
  - Active: green-100 background, green-800 text
  - Completed: gray-100 background, gray-800 text
  
- **Availability Toggle**: Prominent placement in driver dashboard
  - Online: green badge with pulse
  - Offline: gray badge

#### Data Display
- **Fare Breakdown**: Line-item list with dividers
  - Base fare, Distance charge, Total in bold
  
- **Driver Info Card**: Horizontal layout
  - Avatar (rounded-full, w-12, h-12), Name, Rating (stars), Vehicle number
  
- **Earnings Summary**: Large number display
  - Today's earnings: text-4xl font-bold
  - Supporting stats: grid-cols-3

#### Feedback & Support
- **Rating Component**: Star icons (1-5), tappable
  - Size: w-8, h-8, spacing gap-2
  
- **Feedback Form**: Textarea with max-width prose
  - Submit button: full-width on mobile

### Language Toggle
- **Position**: Top-right header, icon or text toggle
- **Implementation**: Flag icons or EN/বাং text
- **Behavior**: Instant switch without page reload
- **All text elements**: Store in translation objects

### Branding Elements
- **Logo Usage**: 
  - Splash screen: Large centered, h-24 to h-32
  - App header: Small, h-8
  - Loading states: Medium, h-16 with spin animation
  
- **Tagline Display**: 
  - "Amader Ride, Amader App" - Inter Regular, 16px, gray-600
  - Below logo on splash/onboarding

### Images
- **Splash Screen**: Full-screen gradient background (#1E3A8A to #10B981)
  - No photograph, logo centered with tagline
  
- **Onboarding**: Illustrations of TOTO vehicles (vector graphics)
  - Swiper/carousel, 3 slides explaining app benefits
  
- **Driver/Vehicle Photos**: Rounded-lg, aspect-square or 4:3
  - Registration: Upload placeholder with camera icon
  - Dashboard: Small avatar sizes (w-12, h-12)

- **No hero images**: App-style interface, map-first design

### Responsive Behavior
- **Mobile-first**: All layouts start from 375px viewport
- **Breakpoints**: sm:640px, md:768px, lg:1024px
- **Admin Dashboard**: Sidebar navigation collapses to bottom nav on mobile
- **Maps**: Full-height on mobile, constrained on desktop (max-h-screen)

### Animations
**Minimal and purposeful only**:
- **Page transitions**: Simple fade or slide (200ms)
- **Map markers**: Subtle bounce on placement
- **Driver availability**: Pulse effect on "Online" badge
- **Bottom sheet**: Smooth drag with spring physics
- **Loading states**: Skeleton screens, not spinners
- **No**: Excessive micro-interactions, parallax, or complex scroll-driven animations

### Accessibility
- **Touch targets**: Minimum 44x44px (iOS), 48x48px (Material)
- **Contrast**: WCAG AA compliance for all text
- **Bengali typography**: Ensure proper line-height (1.6-1.8) for readability
- **Form labels**: Always visible, not just placeholders
- **Focus states**: Clear ring indicators on all interactive elements