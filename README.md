# Bandali Cafe & Lounge POS

A lightweight PWA-based point-of-sale system for restaurant dine-in and delivery operations.

**Stack:** Next.js PWA + Cloudflare Workers + D1 SQLite + SSE Realtime

**Budget:** ~$8/month (Cloudflare Workers Paid $5 + buffer $3)


---

## Project Plan

See the full project plan: [docs/plans.md](./docs/plans.md)

---

## Features

✅ **Customer-facing:**
- QR table menu scan
- Add items to cart with notes
- Service request buttons (bill, waiter, soup, water)
- Real-time order status toast notifications
- Tip & payment UI

✅ **Kitchen:**
- Order queue board
- Status progression: received → preparing → ready
- Inventory-aware preparation

✅ **Waiter:**
- Assigned orders + service requests dashboard
- "Served" button to confirm delivery
- Real-time notifications

(remaining README content unchanged)
