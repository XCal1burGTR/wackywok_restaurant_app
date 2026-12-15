# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

WackyWok: a client-side food-ordering site (React 18 + Vite 5 + React Router 6, plain CSS, JavaScript not TypeScript). There is no backend and there are no tests.

## Commands

```bash
npm install
npm run dev       # Vite dev server
npm run build     # outputs dist/ (dist/ is committed to the repo; rebuild it deliberately, not as a side effect)
npm run lint      # eslint, --max-warnings 0
```

`npm run lint` expects an ESLint config, but no `.eslintrc*` is committed, so it will fail until one is added.

## Architecture

- `src/App.jsx` declares all routes (`/`, `/menu`, `/cart`, `/checkout`, `/orders`, `/user`, `/about`) inside `components/Layout`. `/about` is an inline placeholder.
- State is two React contexts, `context/CartContext.jsx` and `context/OrderContext.jsx`. Each hydrates from and writes back to `localStorage` (keys `cart` and `orders`), which is the only persistence: `pages/Checkout.jsx` calls `addOrder(order)`, then `clearCart()`, and navigates to `/menu`. Routing uses `BrowserRouter`, so a static host needs an SPA fallback to `index.html`.
- The menu is static data in `src/data/menuData.js`; changing menu items or categories means editing that file.
- All styling is one global stylesheet, `src/index.css`.
- `temp_assets/` is not imported by the app.
