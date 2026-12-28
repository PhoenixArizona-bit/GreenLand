# Rocket Basket — Vercel-ready prototype

A mobile-first grocery marketplace prototype with four role experiences: customer, store, rider and operations/admin. Built with Vite and vanilla JavaScript so the app is lightweight and easy to deploy.

## Run locally

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
```

Vercel uses `npm install` and `npm run build`, with `dist` as the output directory. The root `vercel.json` rewrites app routes to `index.html` so direct navigation and refreshes work.

## Prototype capabilities

- Customer: onboarding, browse/search/categories, product quantity controls, basket, transparent delivery fee, COD checkout, order confirmation, order history and simulated tracking.
- Store: incoming orders, accept/decline, packing progression, catalogue/stock view and earnings overview.
- Rider: online/offline state, delivery queue, trip earnings and cash settlement demo.
- Admin: marketplace overview, order status controls, vendor list, catalogue reference, cash/payout overview and settings view.
- Shared localStorage state across role switching and browser tabs on the same device.

## Demo limitations

This is a front-end prototype, not a production marketplace backend. Authentication is a local demo form. Orders, rider matching, stock, price caps, notifications, GPS, payment and settlements are not securely synchronized between different devices. Demo price values are illustrative and must not be treated as official government price caps. Before launch, connect a secure backend (e.g. Supabase), implement server-side authorization and order orchestration, validate current official price notifications, and add real map/notification/payment integrations as required.

## Brand assets

- `public/assets/brand/` — logo mark, brand guide, product photography prompt.
- `public/assets/illustrations/` — nine individual illustrations and the original contact sheet.
