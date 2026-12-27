# GutenbergX Frontend V2

A redesigned, responsive React + Vite digital library frontend using black, white and light-green colors.

## Main navigation
- Home, Discover, Categories, Kids, Community, About
- Search shortcut, light/dark theme, wishlist, cart
- Account dropdown: Sign in, Create account, Reader dashboard, Library, Profile settings, Admin preview
- Responsive mobile navigation and animated dropdowns

## Pages
Home, Explore Books, Categories, Book Details, Animated Reader, Cart, Checkout, Login, Register, Forgot Password, Reader Dashboard, Profile, Settings, Library, Wishlist, Reading History, Orders, Admin Dashboard Preview, Kids, Community, About, Contact, Privacy, Terms, Not Found.

## Interactions
- React Router navigation with Framer Motion page transitions
- Hover animations and responsive menu
- Cart quantity updates and LocalStorage persistence
- Wishlist persistence and toast notifications
- Animated add-to-cart confirmation
- Reader chapter page-flip transition, chapter navigation, font controls and night mode
- Search, category filters and sorting
- Demo login/register, checkout, contact and preference forms

## Run locally
Node.js 20+ recommended:
```bash
npm install
npm run dev
```
Open the Vite local URL, usually http://localhost:5173.

Production:
```bash
npm run build
npm run preview
```

## Important
This is a frontend prototype. Authentication, payments, orders, admin actions and user account data are demo-only. Connect Django REST Framework and PostgreSQL for production persistence and security. Book covers load from Open Library Covers and need an internet connection.
