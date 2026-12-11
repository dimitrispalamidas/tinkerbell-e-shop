# Tinkerbell: Full-Stack E-Commerce Store & Admin Dashboard

Full-stack e-commerce storefront and back-office management platform built for a children's clothing and baptism retailer in Kalamata, Greece.

*Note: The physical retail business has since closed; the application remains deployed online as a live full-stack engineering reference.*

- **Live demo:** [tinkerbell-e-shop.vercel.app](https://tinkerbell-e-shop.vercel.app)
- **Case study:** [dimitrispalamidas.com/work/tinkerbell](https://www.dimitrispalamidas.com/work/tinkerbell)
- **Built by:** [Dimitris Palamidas](https://www.dimitrispalamidas.com)

## Key Features

- Bilingual (EL/EN) storefront powered by `next-intl` with category, variant, and baptism gallery browsing.
- Full shopping cart, checkout flow, **Viva Wallet** payments, and **BoxNow** locker shipping integration.
- Admin dashboard for managing products, inventory, orders, and transactional emails (`@react-email/components`).
- Production observability with Sentry, Vercel Analytics, and Speed Insights.

## Tech Stack

- **Framework:** Next.js 16 (App Router), React, TypeScript, Tailwind CSS
- **Backend & Database:** Supabase (`@supabase/ssr`, `@supabase/supabase-js`)
- **Payments & Logistics:** Viva Wallet, BoxNow
- **i18n & Email:** `next-intl`, React Email
- **Monitoring:** Sentry, Vercel Analytics

## Local Development

```bash
pnpm install
pnpm dev
```
