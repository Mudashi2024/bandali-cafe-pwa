# Bandali Next.js App Router Pages Structure

## Directory Layout

```
src/app/
├── (auth)/                          # Authentication pages
│   ├── login/
│   │   └── page.tsx                # Staff login
│   ├── logout/
│   │   └── page.tsx                # Staff logout
│   └── layout.tsx                  # Auth layout wrapper
│
├── (customer)/                      # Customer-facing pages
│   ├── table/[tableId]/
│   │   ├── page.tsx                # QR scan → menu + cart (main customer UX)
│   │   ├── layout.tsx              # Customer layout
│   │   └── ...components
│   └── delivery/
│       ├── page.tsx                # Delivery order entry
│       └── ...components
│
├── (staff)/                         # Staff dashboards
│   ├── layout.tsx                  # Staff layout wrapper (header, nav)
│   │
│   ├── kitchen/
│   │   └── page.tsx                # Kitchen board: order queue, status buttons
│   │
│   ├── waiter/
│   │   ├── [staffId]/
│   │   │   ├── page.tsx            # Waiter's assigned orders + service requests
│   │   │   └── ...components
│   │   └── ...
│   │
│   ├── cashier/
│   │   ├── page.tsx                # Cashier dashboard: unpaid bills, payment input
│   │   └── ...components
│   │
│   ├── delivery/
│   │   ├── [riderId]/
│   │   │   ├── page.tsx            # Rider's active deliveries
│   │   │   └── ...components
│   │   └── ...
│   │
│   └── admin/
│       ├── page.tsx                # Admin dashboard
│       ├── menu/
│       │   ├── page.tsx            # Menu item CRUD
│       │   └── ...components
│       ├── tables/
│       │   ├── page.tsx            # Table CRUD + QR generation
│       │   └── ...components
│       ├── staff/
│       │   ├── page.tsx            # Staff management
│       │   └── ...components
│       ├── inventory/
│       │   ├── page.tsx            # Inventory tracking + low-stock alerts
│       │   └── ...components
│       └── reports/
│           ├── page.tsx            # Daily sales, waste log
│           └── ...components
│
├── api/                            # Cloudflare Workers API routes (served separately)
│   └── [route].ts                 # All routes delegated to worker
│
├── layout.tsx                      # Root layout
├── page.tsx                        # Home / redirect to /table or /staff
└── error.tsx                       # Global error page

src/
├── components/
│   ├── auth/
│   │   ├── LoginForm.tsx
│   │   └── AuthGuard.tsx
│   │
│   ├── customer/
│   │   ├── Menu.tsx
│   │   ├── Cart.tsx
│   │   ├── ServiceRequestButtons.tsx
│   │   ├── NotificationToast.tsx
│   │   └── useBandaliNotifications.ts
│   │
│   ├── kitchen/
│   │   ├── OrderQueue.tsx
│   │   ├── OrderCard.tsx
│   │   └── useKitchenStream.ts
│   │
│   ├── waiter/
│   │   ├── OrderCard.tsx
│   │   ├── ServiceRequestCard.tsx
│   │   └── useWaiterStream.ts
│   │
│   ├── cashier/
│   │   ├── BillCard.tsx
│   │   ├── PaymentForm.tsx
│   │   └── useCashierStream.ts
│   │
│   ├── delivery/
│   │   ├── DeliveryCard.tsx
│   │   └── useDeliveryStream.ts
│   │
│   ├── admin/
│   │   ├── MenuForm.tsx
│   │   ├── TableForm.tsx
│   │   ├── StaffManager.tsx
│   │   ├── InventoryTable.tsx
│   │   └── ReportsChart.tsx
│   │
│   └── shared/
│       ├── Header.tsx
│       ├── Sidebar.tsx
│       ├── LoadingSpinner.tsx
│       └── ErrorBoundary.tsx
│
├── hooks/
│   ├── useAuth.ts
│   ├── useOrders.ts
│   ├── useStaff.ts
│   ├── useInventory.ts
│   └── useRealtime.ts
│
├── lib/
│   ├── api.ts                      # Fetch helpers for worker endpoints
│   ├── auth.ts                     # Authentication utilities
│   ├── constants.ts                # Enums, types
│   └── utils.ts                    # Formatting, helpers
│
├── types/
│   ├── index.ts                    # Shared TypeScript interfaces
│   ├── orders.ts
│   ├── staff.ts
│   ├── inventory.ts
│   └── payments.ts
│
└── worker/
    ├── index.ts                    # Cloudflare Workers entry point
    ├── routes/
    │   ├── orders.ts
    │   ├── staff.ts
    │   ├── menu.ts
    │   ├── payments.ts
    │   ├── inventory.ts
    │   ├── serviceRequests.ts
    │   └── tips.ts
    ├── middleware/
    │   ├── auth.ts
    │   ├── errorHandler.ts
    │   └── validation.ts
    ├── services/
    │   ├── orders.ts
    │   ├── staff.ts
    │   ├── inventory.ts
    │   ├── payments.ts
    │   └── realtime.ts
    └── utils/
        ├── db.ts                  # D1 helpers
        ├── validation.ts
        └── constants.ts
```

---

## Key Page Flows

### Customer Flow: `(customer)/table/[tableId]/page.tsx`

1. QR scan redirects to `/table/:tableId`
2. Fetch menu + table info
3. Render menu categories, cart UI
4. Add items to cart with notes
5. Submit order → `POST /api/orders`
6. Show order confirmation with reference
7. Subscribe to SSE stream: `customer:${ref}`
8. Display toasts on order status changes
9. Show service request buttons (bill, waiter, soup, water)
10. Payment screen when order is served/ready

---

### Kitchen Flow: `(staff)/kitchen/page.tsx`

1. Kitchen login → redirects to `/kitchen`
2. Subscribe to SSE stream: `kitchen`
3. Fetch all `status = placed` orders on load
4. Display order cards in queue (grouped by status or timeline)
5. Buttons: Received → Preparing → Ready
6. On status update, broadcast to realtime and waiter dashboards
7. Auto-scroll or notification for new orders
8. Show inventory warnings if item is low

---

### Waiter Flow: `(staff)/waiter/[staffId]/page.tsx`

1. Waiter login → redirects to `/waiter/:staffId`
2. Clock in → `POST /api/staff/:id/clock-in`
3. Subscribe to SSE: `waiter:${staffId}`
4. Fetch assigned orders + service requests
5. Display:
   - **Assigned Orders**: ready to serve, pending service
   - **Service Requests**: bill, waiter, soup, water (grouped by table)
6. Buttons:
   - **Served** → `PATCH /api/orders/:ref/status` with `status: 'served'`
   - **Acknowledge** service request → `PATCH /api/service-requests/:id/ack`
7. Customer gets toast: "Meal is ready" → "Meal served"
8. Realtime updates push new orders and requests

---

### Cashier Flow: `(staff)/cashier/page.tsx`

1. Cashier login → redirects to `/cashier`
2. Clock in
3. Subscribe to SSE: `cashier`
4. Fetch all `status = served` and `status = delivered` orders with `payment_status = unpaid`
5. Display bill cards:
   - Order reference + items
   - Total amount
   - Payment method selector (Cash / Mobile Money)
   - Mobile money reference input (if selected)
6. On payment:
   - `POST /api/orders/:ref/payment` with method + amount
   - Update order's `payment_status`
   - Log tip if provided
7. Print receipt (optional)
8. Mark as done, order closes

---

### Rider Flow: `(staff)/delivery/[riderId]/page.tsx`

1. Rider login → redirects to `/delivery/:riderId`
2. Clock in
3. Subscribe to SSE: `delivery:${riderId}`
4. Fetch assigned deliveries with `status = ready`
5. Display:
   - Customer name + phone + address + landmark
   - Items in order
   - "Picked Up" button
   - "Delivered" button
6. On delivery:
   - `PATCH /api/orders/:ref/status` with `status: 'picked_up'` → `'delivered'`
   - Cashier notified for payment collection if COD

---

### Admin Flow: `(staff)/admin/page.tsx`

1. Admin login → redirects to `/admin`
2. Tabs or sidebar navigation:
   - **Menu**: Add/edit/delete items, set prices, toggle inventory tracking
   - **Tables**: Create/edit tables, generate QR codes
   - **Staff**: Create/edit staff, set roles, clock in/out
   - **Inventory**: Track items, set reorder levels, manual adjustments
   - **Reports**: Daily sales, waste log, payment methods breakdown

---

## Key Hooks

### `useAuth()`
Manages login state, token storage, staff info.

```typescript
const { user, login, logout, isAuthenticated } = useAuth();
```

---

### `useRealtime(room: string)`
Subscribes to SSE stream, returns event stream.

```typescript
const events = useRealtime('kitchen');
// events: Observable or callback-based
```

---

### `useOrders()`
Fetch and cache order list, with refetch on SSE updates.

```typescript
const { orders, loading, refetch } = useOrders();
```

---

### `useInventory()`
Fetch inventory items, highlight low-stock.

```typescript
const { items, lowStock } = useInventory();
```

---

## Next.js Config Essentials

### `next.config.js`

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  rewrites: async () => [
    {
      source: '/api/:path*',
      destination: 'http://localhost:8787/api/:path*', // dev: wrangler worker
    },
  ],
};

module.exports = nextConfig;
```

### PWA Manifest

`public/manifest.webmanifest`:
```json
{
  "name": "Bandali Cafe & Lounge",
  "short_name": "Bandali",
  "start_url": "/",
  "display": "standalone",
  "background_color": "#fff7ed",
  "theme_color": "#b45309",
  "icons": [
    { "src": "/icons/192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icons/512.png", "sizes": "512x512", "type": "image/png" }
  ]
}
```

### Service Worker

`src/app/sw.ts` or `public/sw.js` — cache menu, offline order queue, etc.

---

## Type Definitions

### `src/types/index.ts`

```typescript
// Orders
export type OrderType = 'dine_in' | 'delivery';
export type OrderStatus = 'placed' | 'received' | 'preparing' | 'ready' | 'served' | 'picked_up' | 'delivered' | 'cancelled';
export type PaymentStatus = 'unpaid' | 'pending_mobile_money' | 'paid' | 'failed' | 'refunded';

export interface Order {
  id: number;
  ref: string;
  type: OrderType;
  table_id?: number;
  customer_name?: string;
  customer_phone?: string;
  delivery_address?: string;
  status: OrderStatus;
  payment_status: PaymentStatus;
  total_cents: number;
  items: OrderItem[];
  waiter?: Staff;
  rider?: Staff;
  created_at: string;
}

// Staff
export type StaffRole = 'waiter' | 'chef' | 'cashier' | 'rider';

export interface Staff {
  id: number;
  name: string;
  role: StaffRole;
  is_active: boolean;
  current_load: number;
  last_ping_at?: string;
}

// More types...
```

---

## Deployment

1. **Frontend**: Deploy to Cloudflare Pages or Vercel
2. **Worker**: Deploy to Cloudflare Workers with D1 binding
3. **Database**: Cloudflare D1 (linked to worker)
4. **Realtime**: SSE from Workers (no separate service needed)

```bash
# Deploy worker
wrangler deploy

# Deploy Next.js frontend
npm run build
npm run deploy  # to Pages or Vercel
```
