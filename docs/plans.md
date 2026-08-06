# Project Plan: Bandali Cafe & Lounge Digital Restaurant System

Table of contents

- [Overview](#overview)
- [Vision](#vision)
- [Core Objectives](#core-objectives)
- [User Roles](#user-roles)
- [Customer Journey](#customer-journey)
- [Main Features](#main-features)
- [Inventory Management](#inventory-management)
- [Dashboard](#dashboard)
- [Technology Stack](#technology-stack)
- [Folder Structure](#folder-structure)
- [Database Design](#database-design)
- [Notification Events](#notification-events)
- [PWA Features](#progressive-web-app-features)
- [Security](#security)
- [Deployment](#deployment)
- [Free Tier Infrastructure](#free-tier-infrastructure)
- [Future Roadmap](#future-roadmap)
- [License](#license)

---

# 🍽️ Bandali Cafe & Lounge Digital Restaurant System

> **A modern Progressive Web App (PWA) for digital restaurant operations, QR ordering, kitchen management, waiter assignment, cashier billing, inventory tracking, and customer engagement.**

---

# Overview

Bandali Cafe & Lounge Digital Restaurant System is a lightweight cloud-based restaurant operating platform designed for speed, simplicity, and real-time collaboration between customers, waiters, chefs, cashiers, and managers.

Customers simply scan a QR code placed on their table to browse the digital menu, place orders, request assistance, and pay after dining.

Orders instantly appear on the Kitchen Display System (KDS), while the system intelligently assigns an available waiter, keeps the cashier informed, updates inventory automatically, and sends live notifications throughout the dining experience.

The system is designed as a **Progressive Web Application (PWA)**, meaning it works on phones, tablets, desktops, and can even work offline.

---

# Vision

Create a paperless, efficient, affordable restaurant operating system tailored for restaurants, cafés, lounges, and hotels using modern cloud technologies with minimal operational cost.

---

# Core Objectives

- Eliminate paper order tickets
- Reduce waiter response time
- Improve kitchen workflow
- Digitize customer ordering
- Automate billing
- Track inventory in real-time
- Improve customer experience
- Reduce human errors
- Provide actionable business analytics

---

# User Roles

## Customer

- Scan table QR Code
- Browse digital menu
- Add food to cart
- Place order
- Add special instructions
- Request waiter
- Request water
- Request soup
- Request bill
- Track order progress
- Tip waiter
- Receive notifications

---

## Waiter

- Login
- Set Active/Inactive
- Receive assigned tables
- Receive customer requests
- Receive kitchen notifications
- Serve meals
- Mark order as Served
- View assigned orders

---

## Kitchen (Chef)

- Receive new orders instantly
- View order queue
- View customer notes
- Update order status

Statuses include

- Received
- Preparing
- Ready to Serve

---

## Cashier

- View served meals
- Generate bill
- Receive payment
- Print receipt
- Mobile Money payment
- Card payment
- Cash payment

---

## Manager

- Dashboard
- Revenue reports
- Sales analytics
- Inventory reports
- Staff performance
- Daily summary
- Popular meals
- Low stock alerts

---

# Customer Journey

```
Customer Arrives

↓

Scan QR Code

↓

Digital Menu Opens

↓

Browse Menu

↓

Add to Cart

↓

Optional Notes

↓

Place Order

↓

Kitchen Receives Order

↓

Waiter Assigned

↓

Chef Starts Cooking

↓

Meal Ready

↓

Waiter Serves

↓

Cashier Receives Bill

↓

Customer Pays

↓

Order Completed
```

---

# Main Features

## QR Code Ordering

Each restaurant table contains a unique QR Code.

Example

```
Table 01

↓

https://bandalicafe.app/table/01
```

No app installation required.

---

## Digital Menu

Features include

- Categories
- Food images
- Prices
- Search
- Favorites
- Special offers

---

## Shopping Cart

Customer can

- Add items
- Remove items
- Change quantity
- Add notes
- View total price

---

## Customer Notes

Examples

```
No Garlic

Less Salt

Extra Spicy

No Onions

Allergic to Nuts
```

Notes are visible in the kitchen.

---

## Automatic Waiter Assignment

The system automatically assigns an active waiter using workload balancing.

Example

| Waiter | Status | Active Orders |
|----------|------------|---------------|
| James | Active | 3 |
| Peter | Active | 1 |
| Brian | Active | 2 |

New order

↓

Assigned to Peter.

---

## Waiter Requests

Customer can request

- Water
- Soup
- Spoon
- Fork
- Sauce
- Waiter
- Bill
- Assistance

Notifications are delivered instantly.

---

## Kitchen Display System (KDS)

Displays

- Table Number
- Order Time
- Customer Notes
- Assigned Waiter
- Food Items
- Total Price

Buttons

- Received
- Preparing
- Ready to Serve

---

## Order Status Workflow

```
Placed

↓

Received

↓

Preparing

↓

Ready

↓

Served

↓

Paid
```

---

## Customer Notifications

Examples

### After Ordering

```
❤️ Dear Bandali Guest,

Thank you for choosing Bandali Cafe & Lounge.

Please enjoy your meal.

Payment can be made after dining using Mobile Money or Cash.
```

---

### Meal Ready

```
🍽️

Bandali at Your Service

Your meal is ready.

Enjoy!
```

---

## Waiter Notifications

Examples

```
New Order

Table 5

Chicken

Pilau

Juice
```

---

```
Order Ready

Table 5

Please Serve.
```

---

## Cashier Notifications

Example

```
New Bill

Table 5

Total

UGX 58,000
```

---

## Payment Methods

Supported

- Cash
- MTN Mobile Money
- Airtel Money
- Visa
- Mastercard

---

## Gift Waiter

Customers may reward excellent service.

Choose

- Waiter
- Amount
- Mobile Payment Method

Example

```
Tip James

UGX 10,000

MTN Mobile Money
```

---

# Inventory Management

Every menu item contains recipe ingredients.

Example

Chicken Pilau

| Ingredient | Quantity |
|------------|-----------|
| Rice | 250g |
| Chicken | 300g |
| Oil | 20ml |
| Onion | 40g |

When ordered

Inventory decreases automatically.

---

## Low Stock Alerts

Manager receives alerts.

Example

```
Rice

12%

Remaining
```

---

# Dashboard

Shows

- Daily Revenue
- Weekly Revenue
- Monthly Revenue
- Orders Today
- Average Preparation Time
- Best Selling Foods
- Inventory
- Waiter Performance
- Kitchen Performance
- Customer Count

---

# Technology Stack

## Frontend

- React
- Vite
- TypeScript
- Tailwind CSS
- PWA
- React Router
- React Query

---

## Backend

- Firebase
- Cloud Functions
- Firestore Database

OR

- Supabase
- PostgreSQL
- Edge Functions

---

## Notifications

- Firebase Cloud Messaging

---

## Authentication

- Firebase Authentication

---

## QR Code

- qrcode npm package

---

## Hosting

- Firebase Hosting

OR

- Cloudflare Pages

---

## Charts

- Chart.js

---

## Icons

- Lucide React

---

# Folder Structure

```
bandali-system/

│

├── customer-pwa/

├── waiter-pwa/

├── kitchen-display/

├── cashier/

├── manager-dashboard/

├── shared/

├── firebase/

├── public/

├── docs/

├── README.md

└── package.json
```

---

# Database Design

```
users

waiters

customers

tables

menu

categories

orders

order_items

payments

tips

notifications

inventory

ingredients

recipes

suppliers

reports
```

---

# Notification Events

| Event | Recipient |
|-----------|--------------|
| Order Placed | Kitchen |
| Order Placed | Waiter |
| Order Ready | Waiter |
| Order Ready | Customer |
| Served | Cashier |
| Paid | Manager |
| Low Stock | Manager |

---

# Progressive Web App Features

- Installable
- Offline Mode
- Push Notifications
- Background Sync
- Camera Support
- QR Scanner
- Responsive Design
- Fast Loading
- Home Screen Shortcut

---

# Security

Role-Based Access Control

Roles include

- Customer
- Waiter
- Chef
- Cashier
- Manager
- Administrator

---

# Deployment

Frontend

```
Firebase Hosting
```

Backend

```
Firebase Functions
```

Database

```
Firestore
```

---

# Free Tier Infrastructure

| Service | Cost |
|------------|---------|
| Firebase Hosting | Free |
| Firestore | Free Tier |
| Cloud Functions | Free Tier |
| Firebase Authentication | Free |
| Cloud Messaging | Free |
| GitHub | Free |
| Cloudflare | Free |

Estimated Monthly Cost

```
UGX 0
```

within free tier limits.

---

# Optional Budget Plan (USD 8/month)

| Item | Cost |
|------------|------|
| Domain | $1 |
| Database Buffer | $2 |
| Backup Storage | $1 |
| Monitoring | Free |
| Miscellaneous Usage | $4 |

Total

```
USD 8/month
```

---

# Future Roadmap

- Table Reservations
- Loyalty Program
- Promotions
- Discount Codes
- QR Payments
- AI Sales Forecasting
- Supplier Management
- Waste Tracking
- Multi-Branch Support
- Employee Scheduling
- Customer Reviews
- WhatsApp Notifications
- Receipt PDF Generation
- Barcode Inventory
- Kitchen Analytics
- Sales Forecasting

---

# License

MIT License

---

# Developed For

**Bandali Cafe & Lounge**

Delivering fast, intelligent, and modern digital dining experiences through cloud-native restaurant management technology.

---

## Motto

> **"Bandali at Your Service."**
