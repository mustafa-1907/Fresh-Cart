# Fresh Cart

A full e-commerce storefront built with Next.js 16, React 19 and TypeScript. Product browsing by category and brand, product details, cart, checkout, and credentials login with NextAuth.

**Live demo:** https://fresh-cart-phi-drab.vercel.app

## Features

- Browse products by category and brand, with product detail pages
- Cart: add, update quantity, remove
- Checkout flow with order placement and PayPal action
- Signup and login with NextAuth credentials, JWT-decoded session, protected routes
- Form validation with React Hook Form + Zod
- Responsive layout with Tailwind CSS v4 and shadcn-style UI components

## Tech stack

- Next.js 16 (App Router) · React 19
- TypeScript
- Tailwind CSS v4
- NextAuth (credentials provider)
- React Hook Form + Zod
- Axios

## Run locally

```bash
git clone https://github.com/mustafa-1907/Fresh-Cart.git
cd Fresh-Cart
npm install
```

Create `.env.local` in the project root:

```
NEXT_PUBLIC_BASE_URL=https://ecommerce.routemisr.com
NEXTAUTH_SECRET=any-long-random-string
NEXTAUTH_URL=http://localhost:3000
```

Then:

```bash
npm run dev
```

Open http://localhost:3000

## Screenshots

<!-- Add two: the home page with products, and the cart or checkout page -->
