# NightBite — Hostel Late-Night Quick-Commerce Store

> **Live Website:** [Open NightBite Live](https://nightbite-hostel-store.vercel.app)

A custom **quick-commerce web app (PWA)** built exclusively for college hostel students — solving late-night hunger when mess food isn't an option. Pre-stocked snacks (Maggi, Lay's, Kurkure, Cup Noodles, Cold Coffee, drinks & combos) delivered straight to hostel rooms in **8 minutes** or grabbed via free 2-minute pickup.

![NightBite Preview](./preview.png)

---

### Live Platform & Access
- **Live Website:** [https://nightbite-hostel-store.vercel.app](https://nightbite-hostel-store.vercel.app)
- **Status:** Active & Deployed on Vercel
- **Source Code:** Proprietary / Private (Not published publicly)

---

### Key Features

- **Original Warm Café UI:** Crafted with Velvet Teal (`#0F5257`), Spiced Terracotta (`#C84321`), Warm Oat-Cream (`#F8F4EE`), and a 2 AM **Midnight Espresso Dark Mode** — fully responsive across Mobile (2-col), Tablet (4-col), and Desktop (5-col).
- **Live Public Stock Counts & Zero Overselling:** Every product card displays its live remaining stock badge (`Stock: 5 left!`, `Stock: 18`), locks quantity at stock limit, auto-decrements on orders, and flips cleanly to `OUT OF STOCK` at `0`.
- **Zero-Redirect Checkout:** Students pick **Room Delivery** or **Self Pickup**, pay via **live scannable UPI QR** or **Cash on Delivery**, and tap **Submit Order** — no manual redirects to WhatsApp or email apps.
- **4+1 Loyalty Stamp & Certified Coupons:** Four ₹100+ orders automatically unlock a unique single-use coupon code (`NB20-XXXX`) granting **20% OFF on ₹100–₹200** (max ₹40 off) — auto-applied on the customer's phone or shareable with friends.
- **7-Day Inactive Customer Win-Back:** Automatically tracks customer history and triggers a **10% OFF welcome-back coupon** (`BACK10-XXXX`, capped on ₹100–₹200 / max ₹20 off) for students inactive for 7+ days.
- **Owner Admin Dashboard:** PIN-protected control center for store **OPEN/CLOSED** toggle, live order progression, manual stock/price updates, customer database, coupon tracking, UPI QR configuration, and hostel-only invite code gate.
- **Installable PWA:** Supports **Add to Home Screen** on Android & iOS with custom icon and manifest.

---

### Tech Stack
- **Frontend:** React 19, Vite, Tailwind CSS v4, Lucide Icons, `qrcode.react`
- **Backend Architecture (Proprietary):** Node.js, Express, Server-Sent Events (SSE), HMAC-signed Admin Sessions, Nodemailer / WhatsApp / SMS alert pipeline
- **Hosting:** Vercel

---

### Notice
This repository is a **public showcase only** containing project documentation and the live demo link. Source code is intentionally kept private.

© 2026 Sunny Kumar. All rights reserved.
