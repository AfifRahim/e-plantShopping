# Paradise Nursery Shopping Application

Paradise Nursery is an online houseplant shop built with React and Redux Toolkit.

## Features
- **Landing page** with a background image, the company name, a short About Us section and a "Get Started" button.
- **Product listing page** with 18+ houseplants grouped into categories (Air Purifying, Aromatic Fragrant, Insect Repellent, Medicinal, Low Maintenance). Each plant shows a thumbnail, name, description and price.
- **Add to Cart** buttons that add the plant to the cart, update the cart icon count and become disabled once the plant is added.
- **Navbar** with links to Home, Plants and Cart, shown on the product and cart pages.
- **Shopping cart page** showing each plant's thumbnail, name, unit price, quantity controls (+ / -), per-item total, delete button, total cart amount, a Checkout button ("Coming Soon") and a Continue Shopping button.

## Tech stack
- React 18 + Vite
- Redux Toolkit (`CartSlice.jsx`, `store.js`) and React Redux

## Run locally
```bash
npm install
npm run dev
```
