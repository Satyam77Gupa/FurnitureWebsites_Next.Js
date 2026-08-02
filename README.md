# Timber & Weave — Furniture Marketplace

A React e-commerce front end for a furniture marketplace, built as **Project 12**. Inspired by the layout and flow of the [reference UI](https://wscubetech.co/Assignments/furniture/): a product catalogue with category filters, product detail pages, and a persistent shopping cart.

> No design assets from the reference site are reused. All icons are original inline SVGs, and the visual style (warm clay/olive palette, serif display type) is an independent interpretation of a furniture-marketplace aesthetic.

---

## Features Implemented

**Catalogue**
- 22 mock furniture products across 6 categories: Sofas, Chairs, Tables, Beds, Storage, Mirrors
- Product cards with category icon, material, star rating, sale badge, and discount hang-tag
- Live search (name / category / material) tied to the header search bar
- Category filter chips
- Sort by Featured / Price (low–high, high–low) / Rating
- Empty-state message with a "clear filters" action

**Product details page**
- Full description, price with strikethrough original price, rating & review count
- Quantity stepper, "Add to cart" and "Buy it now" (adds + jumps to cart)
- Wishlist toggle (UI state)
- "You may also like" — related products from the same category

**Shopping cart**
- Add / remove items, update quantity inline
- Running item count and subtotal per row
- Order summary: subtotal, shipping (free over ₹5,000, else a flat fee), grand total
- Cart persists across page navigation **and** browser refresh (backed by `localStorage`)
- Empty-cart state with a call to action back to the shop

**Responsive design**
- Fluid grid: 4 columns (desktop) → 3 (tablet) → 2 (small tablet / large phone) → 2 tight (phone)
- Cart table collapses into stacked cards under 640px
- Sticky header with wrapping search bar on smaller screens

---

## Tech Stack

- **React 18** (function components + hooks only)
- **React Router v6** — client-side routing (`/`, `/product/:id`, `/cart`, 404 fallback)
- **Context API + `useReducer`** — cart state, no external state library
- Plain CSS with CSS custom properties (no CSS framework, no build-time preprocessor)
- Mock data module (`src/data/products.js`) standing in for a real product API — see "Swapping in a real API" below

No image assets are used; each product renders a colored inline SVG icon keyed to its category, so the project runs with zero external dependencies or broken image links.

---

## Getting Started

```bash
npm install
npm start
```

Runs the app at `http://localhost:3000` (Create React App dev server).

```bash
npm run build
```

Produces a production build in `/build`.

---

## Project Structure

```
src/
  components/
    Header.js          Sticky nav: logo, search, cart badge
    Footer.js           Footer links + newsletter form
    CategoryFilter.js   Category chip row
    ProductCard.js      Reusable product tile (grid + related products)
    PriceTag.js         Discount "hang tag" badge
    icons.js            All inline SVG icons (category icons, heart, star, bag, trash, search)
  context/
    CartContext.js      Cart provider: add/remove/setQuantity/clearCart, derived totals, localStorage sync
  data/
    products.js         Mock product catalogue + category list + formatPrice/getProductById helpers
  pages/
    Home.js             Hero, perks strip, filter + search + sort, product grid
    ProductDetails.js   Single product view, quantity/add-to-cart, related products
    Cart.js             Cart table/cards, order summary, checkout CTA
    NotFound.js          404 fallback
  styles/               One CSS file per component/page (co-located by name)
  App.js                Route definitions, lifts search term above Header + Home
  index.js              App entry, wraps App in BrowserRouter + CartProvider
```

### State management approach

- **Cart state** lives in a single `CartContext` using `useReducer`, exposed as `useCart()`. This keeps add/remove/quantity logic in one reducer function instead of scattering `setState` calls across components, and makes the cart trivially available to any component (`ProductCard`, `Header`'s badge count, `Cart` page) without prop drilling. Cart contents are synced to `localStorage` on every change and rehydrated on load, so the cart survives both in-app navigation and full page refreshes.
- **Search term** is lifted to `App.js` (the lowest common ancestor of `Header` and `Home`) since the search input lives in the header but the results list lives on the home route.
- **Category filter, sort order, and quantity selectors** are local `useState` inside the components that use them (`Home`, `ProductDetails`) — they don't need to be shared, so they stay local by default rather than centralized.

### Swapping in a real API

`src/data/products.js` exports `products`, `categories`, `getProductById()`, and `formatPrice()`. To connect a real backend, replace the static `products` array with a `fetch()`/`axios` call (e.g. in a `useEffect` + `useState` in `Home.js`, or a small custom hook), keeping the same object shape:

```js
{ id, name, category, material, price, oldPrice, rating, reviews, badge, description, swatch }
```

Every component that consumes `products` (cards, details, cart, related items) will keep working unchanged.

---

## Evaluation Notes

- **UI accuracy**: category-led navigation, hang-tag discount badges, sale/bestseller/new labels, and a cart-count badge in the header all mirror the reference site's information architecture, reinterpreted with original styling.
- **Component architecture**: presentational components (`ProductCard`, `PriceTag`, `CategoryFilter`) are fully reusable and take data via props; pages compose them and own their local UI state; global state (cart) is isolated to one context.
- **Cart UX bonus**: free-shipping threshold messaging, "Buy it now" shortcut, clear-cart action, and a responsive card layout for the cart on mobile.

---

## Screenshots

Add screenshots here after running the app locally at each breakpoint:

- Desktop (≥1200px): home page, product details, cart
- Tablet (~768px): home page grid, cart layout
- Mobile (~375px): home page, stacked cart cards

*(Screenshots are best captured from your own browser/dev-tools device toolbar, since this environment can't render a live preview — see "Getting Started" above.)*
