# 🏪 Bandali Cafe & Lounge - PWA Platform

A **production-ready, zero-budget Progressive Web App** for complete cafe management with admin, manager, staff roles, QR-code scanning, ordering, inventory, and payment processing.

## ✨ Features

### 👨‍💼 **Admin Dashboard**
- User & staff management
- System configuration
- Complete analytics & reports
- Backup & restore

### 📊 **Manager Panel**
- Sales tracking & analytics
- Staff performance monitoring
- Inventory overview
- Revenue reports

### 🍽️ **Customer Experience**
- QR code table scanning (dine-in)
- Online menu browsing
- Order placement & tracking
- Payment (Cash/Mobile Money)

### 👥 **Staff Modules**

| Role | PIN | Responsibilities |
|------|-----|------------------|
| Manager | 9999 | Overall operations |
| Waiter | 2222 | Orders, delivery |
| Kitchen/Chef | 3333 | Food preparation |
| Bar | 4444 | Beverages |
| Cashier | 5555 | Payments & receipts |

### 📦 **Inventory Management**
- Stock tracking
- Low-stock alerts
- Usage history
- Supplier management

### 💳 **Payment Methods**
- Cash payments
- Mobile money integration
- Receipt generation
- Transaction history

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React 18 + Vite + Tailwind |
| **Backend** | Node.js/Express |
| **Database** | SQLite |
| **PWA** | Service Workers |
| **Deployment** | Render (Free) |

## 📦 Installation

```bash
# Clone repository
git clone https://github.com/Mudashi2024/bandali-cafe-pwa.git
cd bandali-cafe-pwa

# Install dependencies
npm install

# Setup environment
cp .env.example .env

# Run development server
npm run dev

# Build for production
npm run build
```

## 🚀 Quick Start

### Development
```bash
cd frontend && npm run dev
# In another terminal
cd backend && npm run dev
```

### Production
```bash
# Build frontend
cd frontend && npm run build

# Deploy backend to Render
# Push to GitHub and connect Render
```

## 🔐 Default Credentials

| Role | PIN | Username |
|------|-----|----------|
| Admin | admin | admin |
| Manager | 9999 | manager |
| Waiter | 2222 | waiter |
| Kitchen | 3333 | kitchen |
| Bar | 4444 | bar |
| Cashier | 5555 | cashier |

## 📱 PWA Features

- ✅ Offline support with service workers
- ✅ Add to home screen
- ✅ Fast load times (Vite optimized)
- ✅ Mobile-optimized responsive design
- ✅ Works on all devices
- ✅ Push notifications ready

## 📁 Project Structure

```
bandali-cafe-pwa/
├── frontend/              # React Vite app
│   ├── src/
│   │   ├── components/   # Reusable components
│   │   ├── pages/        # Page components
│   │   ├── modules/      # Feature modules
│   │   ├── services/     # API services
│   │   └── App.jsx       # Main app
│   └── public/           # Static assets
├── backend/              # Node.js Express API
│   ├── src/
│   │   ├── routes/       # API routes
│   │   ├── controllers/  # Business logic
│   │   ├── models/       # Database models
│   │   ├── middleware/   # Auth, validation
│   │   └── db/           # Database
│   └── server.js         # Express server
├── docker-compose.yml    # Local development
└── .env.example          # Environment template
```

## 🔄 API Endpoints

### Authentication
- `POST /api/auth/login` - PIN-based login
- `POST /api/auth/logout` - Logout
- `GET /api/auth/me` - Current user

### Orders
- `GET /api/orders` - List orders
- `POST /api/orders` - Create order
- `PATCH /api/orders/:id` - Update order status
- `DELETE /api/orders/:id` - Cancel order

### Menu
- `GET /api/menu` - Get menu items
- `POST /api/menu` - Add menu item (admin)
- `PATCH /api/menu/:id` - Update item
- `DELETE /api/menu/:id` - Delete item

### Inventory
- `GET /api/inventory` - Stock levels
- `POST /api/inventory` - Add stock
- `PATCH /api/inventory/:id` - Update stock

### Payments
- `POST /api/payments` - Process payment
- `GET /api/payments` - Payment history

### Reports
- `GET /api/reports/sales` - Sales reports
- `GET /api/reports/inventory` - Inventory reports
- `GET /api/reports/staff` - Staff performance

## 💾 Database Schema

SQLite database includes:
- Users (admin, manager, staff)
- Menu items (categories, prices)
- Orders (items, status, timestamps)
- Order items (quantity, modifications)
- Inventory (stock levels, reorder points)
- Payments (method, amount, timestamp)
- Tables (QR codes for dine-in)

## 🔒 Security

- ✅ PIN-based authentication
- ✅ JWT tokens for sessions
- ✅ Role-based access control (RBAC)
- ✅ Password hashing (bcrypt)
- ✅ CORS protection
- ✅ Input validation
- ✅ SQL injection prevention

## 📊 Key Features Explained

### QR Code Scanning
Customers scan table QR codes to:
1. Start a new order
2. View menu
3. Add items to cart
4. Request bill
5. Pay (cash or mobile money)

### Role-Based Access
- **Admin (admin)**: Full system access
- **Manager (9999)**: Business analytics, staff management
- **Waiter (2222)**: Take orders, deliver, collect payment
- **Kitchen (3333)**: See pending orders, mark complete
- **Bar (4444)**: Beverage orders
- **Cashier (5555)**: Process payments

### Inventory Management
- Track stock levels in real-time
- Set minimum reorder quantities
- Track usage per dish
- Supplier management
- Generate low-stock alerts

### Payment Processing
- Cash payments with change calculation
- Mobile money integration (MTN, Airtel, etc.)
- Receipt generation (print or SMS)
- Daily reconciliation

## 🌐 Deployment Guide

### Free Tier Options

#### Option 1: Render (Recommended)
1. Push code to GitHub
2. Connect Render to GitHub repo
3. Create Web Service
4. Deploy automatically on push

#### Option 2: Railway
1. Connect GitHub repository
2. Deploy with one click
3. Free tier includes credits

#### Option 3: Vercel (Frontend only)
1. Deploy React frontend
2. Backend on Render/Railway

## 📞 Support

For issues or feature requests, please create an issue in the repository.

---

**Built with ❤️ for Bandali Cafe & Lounge**
