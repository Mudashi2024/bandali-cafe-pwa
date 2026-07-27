# Bandali Cafe & Lounge POS

A lightweight PWA-based point-of-sale system for restaurant dine-in and delivery operations.

**Stack:** Next.js PWA + Cloudflare Workers + D1 SQLite + SSE Realtime

**Budget:** ~$8/month (Cloudflare Workers Paid $5 + buffer $3)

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

✅ **Cashier:**
- Bill consolidation dashboard
- Cash / Mobile Money payment recording
- Tip logging

✅ **Delivery:**
- Rider assignment
- Pickup / Delivered status tracking
- Customer address + landmark info

✅ **Admin:**
- Menu CRUD (items, prices, inventory tracking)
- Table management + QR code generation
- Staff presence (clock in/out, load balancing)
- Inventory tracking + low-stock alerts
- Daily sales & waste reports

---

## Architecture

```
Customer PWA (Next.js)
         ↓
    API Gateway (Cloudflare Workers)
         ↓
    D1 SQLite Database
         ↓
    SSE Realtime Event Hub
```

### Key Design Decisions

1. **Order & Payment Status Separate**
   - Kitchen finishes food independently of payment
   - Supports pay-later dine-in workflows

2. **Active Staff Load Balancing**
   - `current_load` + `last_ping_at` for simple orchestration
   - No need for external job queue

3. **Inventory Reservation on "Preparing"**
   - Stock deducted when kitchen starts cooking
   - Released on cancellation or completed service

4. **Service Requests Separate Table**
   - Bill/waiter/soup/water requests independent of order status
   - Simpler queue management

---

## Getting Started

### Prerequisites

- Node.js 20+
- Cloudflare Account (free tier OK for prototype, paid Workers plan for MVP)
- git

### 1. Clone & Install

```bash
git clone https://github.com/Mudashi2024/bandali-cafe-pwa.git
cd bandali-cafe-pwa
npm install
```

### 2. Configure Cloudflare

```bash
npm install -g wrangler
wrangler login
wrangler d1 create bandali-dev  # Create local dev database
```

Copy `wrangler.toml.example` → `wrangler.toml` and update database binding.

### 3. Initialize Database Schema

```bash
wrangler d1 execute bandali-dev --file migrations/001-init.sql
```

### 4. Run Dev Server

```bash
# Terminal 1: Next.js frontend
npm run dev

# Terminal 2: Cloudflare Workers
npm run dev:worker

# Or both:
npm run dev:all
```

Open `http://localhost:3000` for frontend, `http://localhost:8787` for worker.

---

## Database Schema

See [docs/SCHEMA.md](docs/SCHEMA.md) for full documentation.

**Key tables:**
- `tables` — dine-in table references
- `orders` — order header (separate status + payment_status)
- `order_items` — line items with name snapshots
- `staff` — presence + load tracking
- `menu_items` — pricing + inventory tracking flag
- `recipes` — menu item → ingredient mapping
- `inventory_items` — stock levels + reorder points
- `stock_movements` — audit log
- `service_requests` — dine-in requests (bill, waiter, etc.)
- `payments` — payment records
- `tips` — tip tracking

---

## API Routes

See [docs/API_ROUTES.md](docs/API_ROUTES.md) for full endpoint documentation.

**Main endpoints:**
- `POST /api/orders` — create order (auto-assign staff)
- `PATCH /api/orders/:ref/status` — update order status
- `POST /api/service-requests` — dine-in service request
- `POST /api/staff/:id/clock-in` — staff presence
- `GET /api/stream?room=<room>` — SSE realtime events
- `POST /api/orders/:ref/payment` — record payment
- `GET /api/inventory` — fetch stock levels

---

## Pages & Components

See [docs/PAGES_STRUCTURE.md](docs/PAGES_STRUCTURE.md) for full app router layout and component organization.

**Main pages:**
- `/table/[tableId]` — customer menu + cart (PWA)
- `/kitchen` — kitchen board
- `/waiter/[staffId]` — waiter dashboard
- `/cashier` — cashier dashboard
- `/delivery/[riderId]` — rider tracking
- `/admin/*` — menu, tables, staff, inventory, reports

---

## Development Roadmap

### Phase 1 (Week 1) — MVP Core
- [ ] Customer QR → menu → cart → order submission
- [ ] Kitchen board with status buttons
- [ ] Waiter "served" confirmation
- [ ] Cashier bill view + payment input
- [ ] Real-time toast notifications
- [ ] Staff clock in/out

### Phase 2 (Week 2) — Delivery & Inventory
- [ ] Delivery toggle + rider assignment
- [ ] Rider pickup / delivered flow
- [ ] Inventory deduction on "preparing"
- [ ] Low-stock alerts in admin
- [ ] Mobile money reference capture

### Phase 3 (After Launch) — Polish
- [ ] Push notifications (FCM)
- [ ] Analytics dashboard
- [ ] Printable kitchen slips
- [ ] Daily sales close report
- [ ] Multi-branch support
- [ ] Receipt generation

---

## Deployment

### Production: Cloudflare Pages + Workers + D1

```bash
# 1. Build Next.js
npm run build

# 2. Deploy to Cloudflare Pages
wrangler pages deploy out/

# 3. Deploy worker
npm run build:worker
wrangler deploy --env production

# 4. Migrate production database
wrangler d1 execute bandali-prod --file migrations/001-init.sql --env production
```

### Environment Variables

Set in `wrangler.toml` or via Cloudflare dashboard:

```
ENVIRONMENT=production
```

---

## Cost Breakdown

| Service | Cost | Notes |
|---------|------|-------|
| Cloudflare Workers (Paid) | $5/month | 10M req/month, 30M CPU-ms |
| Cloudflare D1 | $0 @ MVP scale | Included in workers plan |
| Cloudflare Pages | $0 | Static frontend hosting |
| Firebase Cloud Messaging | $0 | Push notifications (optional) |
| **Total** | **~$5-8/month** | With buffer |

**Scaling:** If load exceeds 10M requests/month, overage is $0.50 per million requests.

---

## Contributing

Contributions welcome! Please open issues or PRs for:
- Bug fixes
- New features
- Documentation improvements
- Performance optimizations

---

## License

MIT

---

## Support

For questions or issues:
1. Check [docs/](docs/) for guides
2. Open a GitHub issue
3. Contact: [your contact info]
