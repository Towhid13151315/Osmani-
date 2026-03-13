# Osmani Orosh Birany - Food Delivery App

## 📁 Project Structure

```
src/
├── app/
│   ├── components/          # Reusable UI components
│   │   ├── Navbar.tsx      # Navigation with cart badge
│   │   ├── ProductCard.tsx # Product display with bounce animation
│   │   ├── CategoryButton.tsx # Glassmorphism category filter
│   │   ├── SearchBar.tsx   # Search input component
│   │   ├── ui/             # Base UI components (shadcn/ui)
│   │   └── index.ts        # Component exports
│   │
│   ├── pages/              # Route pages
│   │   ├── Home.tsx        # Main product listing page
│   │   ├── Cart.tsx        # Shopping cart page
│   │   ├── Checkout.tsx    # Checkout with payment options
│   │   └── OrderTracking.tsx # Real-time order tracking
│   │
│   ├── context/            # React Context API
│   │   └── CartContext.tsx # Global cart state management
│   │
│   ├── data/               # Static data
│   │   └── products.ts     # Product catalog
│   │
│   ├── routes.tsx          # React Router configuration
│   └── App.tsx             # Root component
│
└── styles/                 # Global styles
    ├── fonts.css           # Font imports (Poppins)
    ├── theme.css           # Design tokens & CSS variables
    ├── index.css           # Custom utilities & animations
    └── tailwind.css        # Tailwind base imports

## 🎨 Design System

### Colors
- **Primary (Maroon)**: `#800000`
- **Accent (Gold)**: `#D4AF37`
- **Light Gold**: `#F4E5C2`
- **Dark Maroon**: `#5C0000`

### Typography
- **Font Family**: Poppins (300, 400, 500, 600, 700)

### Features
- ✅ Mobile-first responsive design (max-width: 448px)
- ✅ Glassmorphism effects on category buttons
- ✅ Bounce animations on "Add to Cart" button
- ✅ Pulsing cart badge animation
- ✅ React Context for state management
- ✅ React Router for navigation

## 🚀 Key Components

### Navbar
- Shopping cart badge with item count
- Pulsing animation when items in cart
- Glassmorphism effect

### ProductCard
- Product image with hover effects
- Price display
- Add button with bounce animation on click
- Product description with line clamping

### CategoryButton
- Glassmorphism background when inactive
- Gold background when active
- Smooth transitions

### SearchBar
- Icon with search functionality
- Focus ring with gold accent
- Real-time filtering

## 📱 Pages

1. **Home** - Product catalog with search & filters
2. **Cart** - Review items, adjust quantities
3. **Checkout** - Delivery info & payment (bKash/Nagad)
4. **Order Tracking** - Real-time order status with map

## 🔧 Tech Stack

- React 18.3.1
- React Router 7
- TypeScript
- Tailwind CSS 4
- Lucide React (icons)
- Poppins Font
