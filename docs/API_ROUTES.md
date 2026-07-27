# Bandali Cloudflare Workers API Routes

All endpoints are on Cloudflare Workers (`src/worker.ts`).

## Authentication

All endpoints require a Bearer token (staff only, customer routes are read-only or no auth).

```typescript
const auth = (req: Request) => {
  const authHeader = req.headers.get('Authorization') || '';
  const token = authHeader.replace('Bearer ', '');
  // Verify token against staff table or external JWT provider
  return !!token; // replace with real verification
};
```

---

## Menu

### `GET /api/menu`
Fetch active menu items.

**Query:**
- `category?` (optional): filter by category

**Response:**
```typescript
{
  ok: true,
  items: [
    {
      id: number,
      name: string,
      price_cents: number,
      category: string
    }
  ]
}
```

---

## Orders

### `POST /api/orders`
Create a new order (dine-in or delivery).

**Body:**
```typescript
{
  type: 'dine_in' | 'delivery';
  table_id?: number; // required for dine_in
  customer_name?: string; // required for delivery
  customer_phone?: string; // required for delivery
  delivery_address?: string; // required for delivery
  landmark?: string; // optional
  note?: string; // optional
  items: [
    {
      menu_item_id: number;
      name: string;
      qty: number;
      price_cents: number;
      note?: string; // e.g., "no garlic", "allergy"
    }
  ];
}
```

**Response:**
```typescript
{
  ok: true,
  orderId: number,
  ref: string, // e.g., "TBL-123456" or "DLV-789012"
  total_cents: number,
  assigned: {
    id: number,
    name: string,
    assigned_role: 'waiter' | 'rider' | 'waiter_fallback'
  }
}
```

**Logic:**
1. Assign least-loaded active waiter (dine-in) or rider (delivery)
2. Fallback to waiter if no rider available (delivery)
3. Generate ref: `TBL-${timestamp.slice(-6)}` or `DLV-${timestamp.slice(-6)}`
4. Insert order + order_items
5. Increment assigned staff's `current_load`
6. Broadcast event to realtime: `order:placed`

---

### `GET /api/orders/:ref`
Fetch order details by reference.

**Response:**
```typescript
{
  ok: true,
  order: {
    id: number,
    ref: string,
    type: 'dine_in' | 'delivery',
    status: string, // placed, received, preparing, ready, served/picked_up/delivered
    payment_status: string, // unpaid, pending_mobile_money, paid, failed, refunded
    total_cents: number,
    items: [
      {
        id: number,
        name_snapshot: string,
        qty: number,
        unit_price_cents: number,
        line_total_cents: number,
        note?: string
      }
    ],
    waiter?: { id: number, name: string },
    rider?: { id: number, name: string }
  }
}
```

---

### `PATCH /api/orders/:ref/status`
Update order status (kitchen → waiter → delivery progression).

**Body:**
```typescript
{
  status: 'received' | 'preparing' | 'ready' | 'served' | 'picked_up' | 'delivered'
}
```

**Logic:**
- Validate status transition using `nextStatusMap`
- If transitioning to `preparing`: deduct inventory from recipes
- If transitioning to `served` or `delivered`: release reserved inventory
- Broadcast event to realtime: `order:${status}`

**Response:**
```typescript
{
  ok: true,
  order: { id, ref, status, updated_at }
}
```

---

## Staff Presence

### `POST /api/staff/:id/clock-in`
Clock staff in (waiter, chef, cashier, rider).

**Response:**
```typescript
{
  ok: true,
  staff: { id, name, role, is_active: 1, current_load: 0 }
}
```

**Logic:**
- Set `is_active = 1`
- Set `last_ping_at = NOW()`
- Reset `current_load = 0`

---

### `POST /api/staff/:id/clock-out`
Clock staff out.

**Response:**
```typescript
{
  ok: true,
  staff: { id, name, role, is_active: 0 }
}
```

**Logic:**
- Set `is_active = 0`

---

### `POST /api/staff/:id/ping`
Heartbeat for active staff (call every 60s).

**Response:**
```typescript
{
  ok: true,
  staff: { id, name, role, last_ping_at }
}
```

**Logic:**
- Update `last_ping_at = NOW()`
- Used for active staff filtering: `datetime(last_ping_at) >= datetime('now', '-90 seconds')`

---

### `GET /api/staff/active`
List active staff by role.

**Query:**
- `role?` (optional): `waiter`, `chef`, `cashier`, `rider`

**Response:**
```typescript
{
  ok: true,
  staff: [
    {
      id: number,
      name: string,
      role: string,
      current_load: number,
      last_ping_at: string
    }
  ]
}
```

---

## Service Requests (Dine-in)

### `POST /api/service-requests`
Create a request: bill, waiter, soup, water.

**Body:**
```typescript
{
  order_id?: number; // optional, for order-specific requests
  table_id: number; // always required
  type: 'bill' | 'waiter' | 'soup' | 'water';
}
```

**Response:**
```typescript
{
  ok: true,
  request: {
    id: number,
    table_id: number,
    type: string,
    status: 'open',
    created_at: string
  }
}
```

**Logic:**
- Insert service_request
- Broadcast event to realtime: `request:${type}:${tableId}`

---

### `PATCH /api/service-requests/:id/ack`
Staff acknowledges request.

**Body:**
```typescript
{
  staff_id: number;
}
```

**Response:**
```typescript
{
  ok: true,
  request: {
    id: number,
    status: 'acknowledged',
    assigned_staff_id: number
  }
}
```

**Logic:**
- Set `status = 'acknowledged'`
- Set `assigned_staff_id`
- Decrement staff's `current_load` once completed

---

## Payments

### `POST /api/orders/:ref/payment`
Record a payment (cash or mobile money).

**Body:**
```typescript
{
  method: 'cash' | 'mobile_money';
  amount_cents: number;
  reference?: string; // mobile money transaction ID
}
```

**Response:**
```typescript
{
  ok: true,
  payment: {
    id: number,
    order_id: number,
    method: string,
    amount_cents: number,
    status: 'pending' | 'confirmed',
    reference?: string
  }
}
```

**Logic:**
- Create payment record
- If `method = 'mobile_money'` and `reference` provided: set status to `pending`, broadcast event for mobile money verification
- If `method = 'cash'`: set status to `confirmed` immediately
- Update order's `payment_status` accordingly
- Broadcast event: `payment:${status}`

---

### `GET /api/orders/:ref/payment`
Fetch payment status.

**Response:**
```typescript
{
  ok: true,
  payment: {
    id: number,
    method: string,
    amount_cents: number,
    status: string,
    reference?: string
  }
}
```

---

## Tips

### `POST /api/orders/:ref/tip`
Add a tip to an order.

**Body:**
```typescript
{
  staff_name: string; // waiter/rider name
  method: 'cash' | 'mobile_money';
  amount_cents: number;
}
```

**Response:**
```typescript
{
  ok: true,
  tip: {
    id: number,
    staff_name: string,
    amount_cents: number,
    created_at: string
  }
}
```

---

## Inventory

### `GET /api/inventory`
Fetch all inventory items.

**Response:**
```typescript
{
  ok: true,
  items: [
    {
      id: number,
      name: string,
      unit: string,
      qty_on_hand: number,
      reorder_level: number,
      is_low: boolean // qty_on_hand <= reorder_level
    }
  ]
}
```

---

### `POST /api/inventory/:id/adjust`
Manual inventory adjustment (auth required).

**Body:**
```typescript
{
  delta_qty: number; // negative for deduction
  reason: 'waste' | 'spoilage' | 'manual_adjustment' | 'restock';
}
```

**Response:**
```typescript
{
  ok: true,
  item: {
    id: number,
    name: string,
    qty_on_hand: number
  }
}
```

---

## Realtime Events (SSE)

### `GET /api/stream?room=<room>`
Subscribe to realtime events.

**Room formats:**
- `customer:${orderRef}` — customer-facing notifications
- `kitchen` — kitchen board updates
- `waiter:${staffId}` — waiter-specific orders
- `cashier` — payment notifications
- `delivery:${staffId}` — rider notifications
- `admin` — low-stock alerts, etc.

**Event types:**
```typescript
{
  type: 'order:placed' | 'order:received' | 'order:preparing' | 'order:ready' |
         'order:served' | 'order:picked_up' | 'order:delivered',
  data: { orderId, ref, status, ... }
}

{
  type: 'request:bill' | 'request:waiter' | 'request:soup' | 'request:water',
  data: { requestId, tableId, ... }
}

{
  type: 'payment:pending' | 'payment:confirmed' | 'payment:failed',
  data: { paymentId, orderId, ... }
}

{
  type: 'inventory:low_stock',
  data: { itemId, name, qty_on_hand, reorder_level }
}
```

---

## Error Responses

All errors follow this format:

```typescript
{
  ok: false,
  error: string,
  details?: { field: string, message: string }[]
}
```

**Common errors:**
- `400 Bad Request` — invalid payload
- `401 Unauthorized` — missing/invalid auth
- `404 Not Found` — order/staff/item not found
- `409 Conflict` — invalid status transition
- `500 Internal Server Error` — database error
