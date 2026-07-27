# Bandali D1 Database Schema

## Overview
Cloudflare D1 SQLite schema for restaurant POS with dine-in and delivery support.

## Tables

### `tables`
QR table identifiers for dine-in orders.

```sql
CREATE TABLE tables (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL,
  qr_token TEXT NOT NULL UNIQUE,
  is_active INTEGER NOT NULL DEFAULT 1
);
```

**Fields:**
- `id`: unique table identifier
- `name`: display name (e.g., "Table 1", "Patio A3")
- `qr_token`: UUID for QR code generation
- `is_active`: soft delete flag

---

### `staff`
Kitchen, waiter, cashier, and rider presence.

```sql
CREATE TABLE staff (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL,
  role TEXT NOT NULL CHECK(role IN ('waiter','chef','cashier','rider')),
  is_active INTEGER NOT NULL DEFAULT 0,
  current_load INTEGER NOT NULL DEFAULT 0,
  last_ping_at TEXT
);
```

**Fields:**
- `id`: unique staff identifier
- `name`: staff member name
- `role`: one of `waiter`, `chef`, `cashier`, `rider`
- `is_active`: clock in/out state
- `current_load`: running count of assigned orders (for load balancing)
- `last_ping_at`: ISO 8601 timestamp of last heartbeat (used for active staff filtering)

---

### `menu_items`
Restaurant menu with pricing and inventory tracking.

```sql
CREATE TABLE menu_items (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL,
  price_cents INTEGER NOT NULL,
  is_active INTEGER NOT NULL DEFAULT 1,
  track_inventory INTEGER NOT NULL DEFAULT 1,
  category TEXT DEFAULT 'other'
);
```

**Fields:**
- `id`: menu item identifier
- `name`: display name
- `price_cents`: price in currency cents
- `is_active`: menu visibility
- `track_inventory`: whether to reserve stock when order enters `preparing`
- `category`: optional grouping (e.g., "appetizer", "main", "drink")

---

### `orders`
Core order entity. Separates order status from payment status.

```sql
CREATE TABLE orders (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  ref TEXT NOT NULL UNIQUE,
  type TEXT NOT NULL CHECK(type IN ('dine_in','delivery')),
  table_id INTEGER,
  customer_name TEXT,
  customer_phone TEXT,
  delivery_address TEXT,
  landmark TEXT,
  note TEXT,
  waiter_id INTEGER,
  rider_id INTEGER,
  cashier_id INTEGER,
  status TEXT NOT NULL DEFAULT 'placed',
  payment_status TEXT NOT NULL DEFAULT 'unpaid',
  total_cents INTEGER NOT NULL DEFAULT 0,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(table_id) REFERENCES tables(id),
  FOREIGN KEY(waiter_id) REFERENCES staff(id),
  FOREIGN KEY(rider_id) REFERENCES staff(id),
  FOREIGN KEY(cashier_id) REFERENCES staff(id)
);
```

**Fields:**
- `id`: order identifier
- `ref`: human-readable reference (e.g., `TBL-123456` or `DLV-789012`)
- `type`: `dine_in` or `delivery`
- `table_id`: null for delivery, references `tables.id` for dine-in
- `customer_name`: null for dine-in, required for delivery
- `customer_phone`: null for dine-in, required for delivery
- `delivery_address`: null for dine-in, required for delivery
- `landmark`: optional delivery landmark
- `note`: order notes
- `waiter_id`: assigned waiter (dine-in)
- `rider_id`: assigned rider (delivery) or fallback waiter
- `cashier_id`: assigned cashier (optional)
- `status`: see **Order Status** below
- `payment_status`: see **Payment Status** below
- `total_cents`: sum of line totals
- `created_at`, `updated_at`: timestamps

**Order Status:**
- `placed` → order created
- `received` → kitchen acknowledged
- `preparing` → kitchen started cooking
- `ready` → food ready for service
- `served` → customer received (dine-in terminal state)
- `picked_up` → rider collected (delivery intermediate)
- `delivered` → customer received (delivery terminal state)
- `cancelled` → order voided

**Payment Status:**
- `unpaid` → initial state
- `pending_mobile_money` → awaiting payment confirmation
- `paid` → payment confirmed
- `failed` → payment rejected
- `refunded` → payment reversed

---

### `order_items`
Line items in an order.

```sql
CREATE TABLE order_items (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  order_id INTEGER NOT NULL,
  menu_item_id INTEGER NOT NULL,
  name_snapshot TEXT NOT NULL,
  qty INTEGER NOT NULL,
  unit_price_cents INTEGER NOT NULL,
  line_total_cents INTEGER NOT NULL,
  note TEXT,
  FOREIGN KEY(order_id) REFERENCES orders(id),
  FOREIGN KEY(menu_item_id) REFERENCES menu_items(id)
);
```

**Fields:**
- `id`: line item identifier
- `order_id`: parent order
- `menu_item_id`: menu reference (for linking to recipes)
- `name_snapshot`: menu item name at time of order (for historical accuracy)
- `qty`: quantity ordered
- `unit_price_cents`: price per unit at time of order
- `line_total_cents`: qty × unit_price_cents
- `note`: special instructions (e.g., "no garlic", "allergy")

---

### `service_requests`
Dine-in requests: bill, waiter, soup, water.

```sql
CREATE TABLE service_requests (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  order_id INTEGER,
  table_id INTEGER NOT NULL,
  type TEXT NOT NULL CHECK(type IN ('bill','waiter','soup','water')),
  assigned_staff_id INTEGER,
  status TEXT NOT NULL DEFAULT 'open',
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(order_id) REFERENCES orders(id),
  FOREIGN KEY(table_id) REFERENCES tables(id),
  FOREIGN KEY(assigned_staff_id) REFERENCES staff(id)
);
```

**Fields:**
- `id`: request identifier
- `order_id`: parent order (null for standalone table requests)
- `table_id`: which table
- `type`: `bill`, `waiter`, `soup`, `water`
- `assigned_staff_id`: which staff member acknowledged it
- `status`: `open` or `acknowledged`

---

### `inventory_items`
Stock tracking for ingredients.

```sql
CREATE TABLE inventory_items (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name TEXT NOT NULL,
  unit TEXT NOT NULL,
  qty_on_hand REAL NOT NULL DEFAULT 0,
  reorder_level REAL NOT NULL DEFAULT 0
);
```

**Fields:**
- `id`: inventory item identifier
- `name`: ingredient name
- `unit`: unit of measure (e.g., "kg", "liters", "cups")
- `qty_on_hand`: current stock
- `reorder_level`: low-stock alert threshold

---

### `recipes`
Menu item → inventory mapping.

```sql
CREATE TABLE recipes (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  menu_item_id INTEGER NOT NULL,
  inventory_item_id INTEGER NOT NULL,
  qty_required REAL NOT NULL,
  FOREIGN KEY(menu_item_id) REFERENCES menu_items(id),
  FOREIGN KEY(inventory_item_id) REFERENCES inventory_items(id)
);
```

**Fields:**
- `id`: recipe identifier
- `menu_item_id`: which menu item
- `inventory_item_id`: which ingredient
- `qty_required`: amount consumed per order

---

### `stock_movements`
Audit log for inventory changes.

```sql
CREATE TABLE stock_movements (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  inventory_item_id INTEGER NOT NULL,
  order_id INTEGER,
  delta_qty REAL NOT NULL,
  reason TEXT NOT NULL,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(inventory_item_id) REFERENCES inventory_items(id),
  FOREIGN KEY(order_id) REFERENCES orders(id)
);
```

**Fields:**
- `id`: movement identifier
- `inventory_item_id`: which ingredient
- `order_id`: parent order (if applicable)
- `delta_qty`: quantity change (negative for deduction)
- `reason`: `reserved`, `released`, `waste`, `spoilage`, `manual_adjustment`, `restock`
- `created_at`: timestamp

---

### `payments`
Payment records.

```sql
CREATE TABLE payments (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  order_id INTEGER NOT NULL,
  method TEXT NOT NULL CHECK(method IN ('cash','mobile_money')),
  amount_cents INTEGER NOT NULL,
  reference TEXT,
  status TEXT NOT NULL DEFAULT 'pending',
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(order_id) REFERENCES orders(id)
);
```

**Fields:**
- `id`: payment identifier
- `order_id`: parent order
- `method`: `cash` or `mobile_money`
- `amount_cents`: amount in cents
- `reference`: mobile money transaction ID (if applicable)
- `status`: `pending`, `confirmed`, `failed`

---

### `tips`
Tip records (separate from payments for reporting).

```sql
CREATE TABLE tips (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  order_id INTEGER NOT NULL,
  staff_name TEXT NOT NULL,
  method TEXT NOT NULL CHECK(method IN ('cash','mobile_money')),
  amount_cents INTEGER NOT NULL,
  created_at TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY(order_id) REFERENCES orders(id)
);
```

**Fields:**
- `id`: tip identifier
- `order_id`: parent order
- `staff_name`: recipient (may not have a staff.id yet)
- `method`: `cash` or `mobile_money`
- `amount_cents`: tip amount

---

## Indexes

```sql
CREATE INDEX idx_orders_ref ON orders(ref);
CREATE INDEX idx_orders_table_id ON orders(table_id);
CREATE INDEX idx_orders_waiter_id ON orders(waiter_id);
CREATE INDEX idx_orders_rider_id ON orders(rider_id);
CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_payment_status ON orders(payment_status);
CREATE INDEX idx_orders_created_at ON orders(created_at);

CREATE INDEX idx_staff_role_active ON staff(role, is_active);
CREATE INDEX idx_staff_last_ping_at ON staff(last_ping_at);

CREATE INDEX idx_order_items_order_id ON order_items(order_id);
CREATE INDEX idx_order_items_menu_item_id ON order_items(menu_item_id);

CREATE INDEX idx_service_requests_table_id ON service_requests(table_id);
CREATE INDEX idx_service_requests_status ON service_requests(status);

CREATE INDEX idx_recipes_menu_item_id ON recipes(menu_item_id);

CREATE INDEX idx_stock_movements_inventory_item_id ON stock_movements(inventory_item_id);
CREATE INDEX idx_stock_movements_created_at ON stock_movements(created_at);

CREATE INDEX idx_payments_order_id ON payments(order_id);
CREATE INDEX idx_payments_status ON payments(status);
```

---

## Key Design Decisions

1. **Order & Payment Status are separate**
   - Kitchen can finish food before cashier records payment
   - Enables non-linear workflows (e.g., pay later dine-in)

2. **`name_snapshot` in order_items**
   - Preserves historical accuracy even if menu changes

3. **`current_load` on staff**
   - Simple load balancing without external orchestration

4. **`last_ping_at` on staff**
   - Active staff filtering: `datetime(last_ping_at) >= datetime('now', '-90 seconds')`

5. **`recipes` table**
   - Enables auto-deduction of inventory on order state transitions

6. **`stock_movements` audit log**
   - Full traceability for reconciliation and waste analysis

7. **Dine-in `service_requests` separate from orders**
   - Allows bill/waiter/water requests independent of order status
   - Simpler than embedding request state in orders table
