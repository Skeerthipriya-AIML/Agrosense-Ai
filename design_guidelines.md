# AgroSense AI Design Guidelines

## Design Approach

**Selected Approach**: Material Design System with E-commerce Reference Integration

**Justification**: AgroSense AI serves farmers who need clear, accessible information at a glance. Material Design provides strong visual hierarchy, excellent mobile responsiveness, and proven patterns for data-heavy applications. For the e-commerce sections, we'll draw inspiration from BigHaat's clean product card layouts and filtering systems while maintaining Material Design consistency throughout.

**Core Principles**:
- Clarity over cleverness - farmers need instant comprehension
- Touch-friendly sizing for field use on mobile devices
- Strong visual feedback for all interactions
- Iconography that transcends language barriers
- Progressive disclosure - don't overwhelm with all data at once

---

## Typography System

**Font Families**:
- Primary: 'Roboto' (Google Fonts) - headers, navigation, CTAs
- Secondary: 'Inter' (Google Fonts) - body text, data displays, forms

**Type Scale**:
- Hero/Dashboard Headers: text-4xl to text-5xl, font-bold
- Section Headers: text-2xl to text-3xl, font-semibold
- Card Titles: text-lg to text-xl, font-medium
- Body Text: text-base, font-normal
- Data Labels: text-sm, font-medium
- Helper Text: text-xs to text-sm, font-normal

**Hierarchy Rules**:
- Dashboard metrics: Large numbers (text-3xl, font-bold) with small labels (text-xs, uppercase)
- Product cards: Medium titles (text-lg) with prominent pricing
- Forms: Clear labels (text-sm, font-medium) above inputs

---

## Layout System

**Spacing Primitives**: Use Tailwind units of 2, 4, 6, and 8 consistently
- Component padding: p-4 (mobile), p-6 (tablet), p-8 (desktop)
- Section spacing: py-8 (mobile), py-12 (tablet), py-16 (desktop)
- Card gaps: gap-4 to gap-6
- Form field spacing: space-y-4
- Grid gutters: gap-4 to gap-6

**Container Strategy**:
- Full-width dashboard: w-full with max-w-7xl mx-auto
- Content sections: max-w-6xl mx-auto
- Form containers: max-w-2xl mx-auto
- Reading content: max-w-prose

**Grid Patterns**:
- Environmental metrics: 2x2 grid (mobile), 4 columns (desktop)
- Product cards: 1 column (mobile), 2 columns (tablet), 3-4 columns (desktop)
- Marketplace listings: 1 column (mobile), 2 columns (desktop) with details sidebar

---

## Component Library

### Navigation
**Main Header**:
- Fixed top navigation with elevation shadow
- Logo left, primary actions right
- Hamburger menu for mobile
- Language selector (Tamil/Telugu/Hindi flags or text)
- Profile dropdown with field location indicator
- Height: h-16

**Dashboard Sidebar** (Desktop):
- Width: w-64
- Icons with labels for all sections
- Collapsible to icon-only on smaller screens
- Active state with subtle indicator

### Cards & Containers
**Metric Cards** (Soil, Weather, Humidity):
- Rounded corners: rounded-lg
- Elevation: shadow-md, hover:shadow-lg transition
- Icon or visual indicator at top
- Large metric value with unit
- Trend indicator (arrow up/down)
- Last updated timestamp

**Product Cards** (E-commerce):
- Aspect ratio 4:3 for product images
- Product name truncated to 2 lines
- Price prominent (text-xl, font-bold)
- Rating stars with review count
- "Add to Cart" button full-width at bottom
- Quick view icon overlay on image hover

**Profile Cards** (Farmer-Buyer Marketplace):
- Avatar/photo: w-16 h-16 rounded-full
- Name and location (with pin icon)
- Contact button and whatsapp link
- Crop specialization tags
- Verification badge if applicable

### Forms & Inputs
**Standard Text Inputs**:
- Height: h-12 (touch-friendly)
- Rounded: rounded-md
- Border: border-2 with focus ring
- Labels above inputs (text-sm, font-medium)
- Helper text below (text-xs)

**Upload Components** (Disease Detection):
- Large drag-and-drop zone: min-h-48
- Camera icon with upload instruction
- Preview thumbnail after selection
- "Analyze" button prominent below

**Voice Input Button**:
- Floating action button style
- Large circular button: w-16 h-16
- Microphone icon
- Pulsing animation when active
- Language indicator nearby

### Data Displays
**Dashboard Overview**:
- Grid of metric cards (2x2 mobile, 4 columns desktop)
- Weather widget with 5-day forecast
- Soil moisture gauge (circular progress)
- Quick actions row: "Test Soil", "Check Prices", "Scan Disease"

**Irrigation Progress Tracker**:
- Horizontal timeline/stepper
- Stage indicators: Preparation → Planting → Growth → Harvest
- Current stage highlighted
- Progress percentage bar
- Days remaining counter
- Activity log below with date stamps

**Price Forecasting Chart**:
- Line graph showing historical and predicted prices
- Time period selector (1 month, 3 months, 6 months)
- Data points with tooltips
- Legend for different crops
- Export/share options

**Satellite Imagery Viewer**:
- Full-width map container
- Field boundaries overlay
- Zoom controls
- Layer toggle (Satellite, Soil Health, Moisture)
- Measurement tools
- Timestamp indicator

### E-commerce Specific
**Product Listing Page**:
- Filters sidebar (Categories, Price, Brand, Rating)
- Sort dropdown (Price, Popularity, Rating)
- 3-4 column grid of product cards
- Pagination or infinite scroll
- Location-based availability badge

**Product Detail**:
- Large image gallery (thumbnail strip below)
- Product name (text-2xl, font-bold)
- Price and quantity selector
- "Add to Cart" and "Buy Now" buttons
- AI Recommendations section: "Best for your soil type"
- Reviews and ratings section
- Related products carousel

**Shopping Cart**:
- Item list with thumbnails
- Quantity adjusters (+/-)
- Remove item icon
- Subtotal and delivery estimate
- "Proceed to Checkout" sticky button at bottom

### Disease Detection Flow
**Upload Screen**:
- Large upload zone with camera/gallery options
- Recent scans thumbnail history
- Tips for good photo quality

**Analysis Results**:
- Disease name (text-2xl, font-bold)
- Confidence percentage with icon
- Detailed description card
- Symptoms checklist
- Treatment recommendations section with priority badges
- "Shop Recommended Products" button linking to filtered e-commerce

### Marketplace
**Farmer Profile View** (Buyer Perspective):
- Cover photo of farm/crops
- Profile details: Name, location (with map pin), contact
- Crop catalog with images and prices
- Certifications/badges
- Contact buttons: Call, WhatsApp, Message
- Reviews from other buyers

**Buyer Directory** (Farmer Perspective):
- Search and filter by location radius
- List/grid toggle view
- Buyer cards with business name, location, crops interested
- Contact information with call-to-action buttons

### Notifications
**Alert Cards**:
- Icon indicating type (weather, price, disease outbreak)
- Title and brief message
- Timestamp
- Dismiss or view details buttons
- Critical alerts with urgent visual treatment

**Weather Alert Modal**:
- Weather icon (rain, storm, heat)
- Alert message (text-lg, font-semibold)
- Recommended actions list
- "Got it" acknowledgment button

---

## Images

**Hero Section**: Full-width hero image showing vibrant green agricultural fields or farmer working with crops (1920x800px). Overlay with subtle gradient for text readability. Primary CTA buttons on hero use backdrop-blur-lg for floating effect.

**Dashboard Background**: Subtle texture or pattern suggesting agricultural theme (light crop pattern or field lines) at low opacity.

**Product Images**: High-quality product photos on white background (e-commerce standard). Aspect ratio 4:3 or 1:1 for consistency.

**Satellite/Map Imagery**: Real satellite integration via Google Maps API showing actual farm locations with field boundary overlays.

**Disease Detection**: Before/after treatment images in results section showing healthy vs diseased plants.

**Farmer/Buyer Profiles**: Profile photos (circular avatars) and optional farm cover photos (16:9 aspect ratio).

**Empty States**: Friendly illustrations for empty cart, no notifications, or first-time dashboard with prompts to "Add your first field" or "Scan your first plant".

---

## Responsive Behavior

**Mobile First** (320px+):
- Single column layouts
- Bottom navigation bar for main sections
- Floating action button for voice assistant
- Collapsible filters and details
- Swipeable cards and galleries

**Tablet** (768px+):
- 2-column grids where appropriate
- Sidebar appears for dashboard
- Product cards increase to 2-3 columns
- Enhanced spacing (p-6 instead of p-4)

**Desktop** (1024px+):
- Full sidebar navigation
- 3-4 column product grids
- Side-by-side forms and previews
- Hover states active
- Multi-panel views (list + details)

---

## Accessibility & Localization

- All interactive elements minimum 44x44px touch targets
- Form inputs with clear focus indicators (ring-2)
- Icon buttons paired with text labels where space allows
- Language switcher prominent in header
- RTL support consideration for future languages
- ARIA labels for all icon-only buttons
- Keyboard navigation support throughout
- High contrast ratios for text and data readability in outdoor lighting conditions