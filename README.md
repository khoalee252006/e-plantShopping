# Paradise Nursery — e-plantShopping

**Paradise Nursery** is an online plant shop built with React and Redux Toolkit.

## Overview

Paradise Nursery is a shopping cart application where customers can browse houseplants, see each plant's
image, name, description and price, add plants to a shopping cart, and manage the items in the cart.

## Features

- **Landing page** with a background image, the company name, a short description (About Us) and a **Get Started** button.
- **Product listing page** with 18 houseplants grouped into three categories:
  Air Purifying Plants, Aromatic Fragrant Plants and Low Maintenance Plants.
- **Add to Cart** button on every plant, disabled once the plant is in the cart.
- **Navbar** on the product and cart pages with links to Home, Plants and Cart, plus a cart icon showing the total number of items.
- **Shopping cart page** showing each plant's thumbnail, name, unit price, quantity and subtotal, the total cart amount,
  increase / decrease / delete buttons, a Checkout button (Coming Soon) and a Continue Shopping button.

## Technologies

- React 18 + Vite
- Redux Toolkit and React Redux (cart state in `CartSlice.jsx`)
- CSS

## Run locally

```bash
npm install
npm run dev
```
