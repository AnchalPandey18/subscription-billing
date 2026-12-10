# Subscription Billing & Invoicing System

A full-stack subscription billing and invoicing application built with React, Node.js, Express, and MongoDB, featuring role-based access control (RBAC), an immutable invoice lifecycle with credit notes, bulk invoice generation, Decimal128 financial precision, collaborator management, and overdue receivables tracking.

---

## Table of Contents

1. [Overview](#overview)
2. [Live Demo](#live-demo)
3. [Demo Credentials](#demo-credentials)
4. [Features](#features)
5. [Architecture Diagram](#architecture-diagram)
6. [Tech Stack](#tech-stack)
7. [Database Schema](#database-schema)
8. [Key Design Decisions](#key-design-decisions)
9. [Invoice & Subscription Lifecycle](#invoice--subscription-lifecycle)
10. [Authorization & RBAC](#authorization--rbac)
11. [API Documentation](#api-documentation)
12. [Local Setup](#local-setup)
13. [Project Structure](#project-structure)
14. [Security](#security)
15. [Future Scope](#future-scope)

---

## Overview

This application replaces manual spreadsheet-based billing workflows with a centralized full-stack platform for managing recurring subscriptions, invoicing, payments, and receivables:

- **Subscription Management** supports Monthly and Yearly billing cycles with exact `Decimal128` pricing, start/next billing dates, and non-destructive archiving that excludes archived subscriptions from future billing while preserving invoice history.
- **Invoice Lifecycle** enforces a strict state machine (`Draft → Issued → Paid` or `Void`). Paid invoices are immutable; adjustments are recorded through separate **Credit Notes** capped so total credits never exceed the original invoice amount.
- **Bulk Invoice Generation** allows Billing Admins to find due active subscriptions, prevent duplicate invoices, create new invoices, and advance `nextBillingDate` in one operation.
- **Overdue Alerts & Receivables** automatically flag `Issued` invoices past their due date, surface navigation alert counts, support per-due-date alert dismissal, and provide filtered search, pagination, and CSV export.
- **Role-Based Access Control** separates **Billing Admin** and **Account Manager** capabilities, with JWT authentication and `authorizeRoles` middleware enforced on every protected backend route.

---

## Live Demo

- **Frontend (Vercel):** [https://subscription-billing-jv6a.vercel.app/dashboard](https://subscription-billing-jv6a.vercel.app/dashboard)
- **Backend API (Render):** [https://subscription-billing.onrender.com](https://subscription-billing.onrender.com)

> **Note:** The backend is hosted on Render, so the first request after inactivity may take a few seconds to wake up.

---

## Demo Credentials

Seeded demo accounts (created via `npm run seed` in `server/`) for testing role-based workflows:

| Role | Email | Password |
|---|---|---|
| **Billing Admin** | `billingadmin@test.com` | `Admin@123` |
| **Account Manager** | `manager@test.com` | `Test@12345` |

---

## Features

- **JWT Authentication & Password Hashing** — Email/password registration and login with `bcryptjs` hashing and Bearer token verification
- **Role-Based Access Control (RBAC)** — Distinct `Billing Admin` and `Account Manager` roles enforced via Express middleware
- **Subscription Lifecycle** — Create, view, update, and archive subscriptions with Monthly/Yearly cycles
- **Exact Financial Precision** — Monetary amounts stored as MongoDB `Decimal128` across subscriptions, invoices, and credit notes
- **Invoice State Machine** — Create drafts, edit drafts, issue invoices, mark as paid, or void eligible invoices
- **Immutable Paid Invoices & Credit Notes** — Paid invoices cannot be modified; partial/full adjustments are tracked as separate Credit Note records
- **Bulk Invoice Generation** — Admin-only batch generation for due active subscriptions with duplicate prevention and billing date advancement
- **Overdue Alerts** — Automatic detection of overdue `Issued` invoices with dismissible alerts tied to the due date at dismissal
- **Collaborator Management** — Assign and remove subscription collaborators with compound-unique duplicate prevention
- **Search, Filtering, Pagination & CSV Export** — Filter invoices and export receivables directly to CSV
- **React SPA Dashboard** — Protected routes, context-based auth state, sidebar navigation, and Tailwind CSS v4 styling

---

## Architecture Diagram

```text
┌──────────────────────────────────────────────────────────────────────────────┐
│                     Frontend SPA (React 19 + Vite 8)                         │
│                     Tailwind CSS v4 • React Router v7                        │
│                                                                              │
│  • Dashboard         • Subscriptions      • Invoices (Search/Filter/CSV)     │
│  • Credit Notes      • Collaborators      • Overdue Alerts                   │
└──────────────────────────────────────┬───────────────────────────────────────┘
                                       │ REST API (JSON)
                                       │ Authorization: Bearer <JWT>
                                       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                   Backend API (Node.js + Express 5)                          │
│                                                                              │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │ Middleware Pipeline:                                                   │  │
│  │ CORS → express.json() → authMiddleware (JWT) → authorizeRoles(...)     │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
│                                                                              │
│  • /api/auth            • /api/subscriptions      • /api/invoices            │
│  • /api/credit-notes    • /api/collaborators      • /api/overdue-alerts      │
└──────────────────────────────────────┬───────────────────────────────────────┘
                                       │ Mongoose 9 ODM
                                       ▼
┌──────────────────────────────────────────────────────────────────────────────┐
│                         MongoDB / MongoDB Atlas                              │
│                                                                              │
│  ┌──────────────┐  ┌──────────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │    Users     │  │  Subscriptions   │  │   Invoices   │  │ CreditNotes  │  │
│  └──────────────┘  └──────────────────┘  └──────────────┘  └──────────────┘  │
│  ┌──────────────────┐  ┌──────────────────┐                                  │
│  │  Collaborators   │  │  OverdueAlerts   │                                  │
│  └──────────────────┘  └──────────────────┘                                  │
└──────────────────────────────────────────────────────────────────────────────┘
```

**Communication pattern:**
- **Client → Server:** Synchronous REST calls over HTTP/JSON using `fetch` (`client/src/services/api.js`), attaching `Authorization: Bearer <token>` from `localStorage`.
- **Server → Database:** Mongoose ODM manages schema validation, `Decimal128` serialization, compound indexes, and document references.

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 19, Vite 8, React Router v7, Tailwind CSS v4, Lucide React |
| **Backend** | Node.js, Express 5 (`express`) |
| **Database** | MongoDB / MongoDB Atlas |
| **ODM** | Mongoose 9 (`mongoose`) |
| **Authentication** | JSON Web Tokens (`jsonwebtoken`) |
| **Password Hashing** | `bcryptjs` |
| **Dev Tooling** | Nodemon, ESLint, dotenv, CORS |

---

## Database Schema

Six MongoDB collections modeled with Mongoose (`server/models/`):

```text
┌─────────────────────────────────────┐     ┌─────────────────────────────────────┐
│               Users                 │     │           Subscriptions             │
├─────────────────────────────────────┤     ├─────────────────────────────────────┤
│ _id          ObjectId PK            │     │ _id             ObjectId PK         │
│ name         String                 │◄────│ createdBy       ObjectId FK (User)  │
│ email        String UQ (lowercase)  │     │ customerName    String              │
│ password     String (bcrypt hash)   │     │ customerEmail   String (lowercase)  │
│ role         Enum:                  │     │ planName        String              │
│              ["Billing Admin",      │     │ amount          Decimal128          │
│               "Account Manager"]    │     │ currency        String (def: "INR") │
│ isActive     Boolean (def: true)    │     │ billingCycle    Enum: Monthly|Yearly│
│ timestamps   createdAt, updatedAt   │     │ startDate       Date                │
└──────────┬──────────────────────────┘     │ nextBillingDate Date                │
           │                                │ status          Enum: Active|Archived│
           │                                │ archivedAt      Date (nullable)     │
           │                                │ timestamps      createdAt, updatedAt│
           │                                └──────────┬──────────────┬───────────┘
           │                                           │              │
           │    1:N                                    │ 1:N          │ 1:N
           ▼                                           ▼              ▼
┌─────────────────────────────────────┐     ┌─────────────────────────────────────┐
│           Collaborators             │     │             Invoices                │
├─────────────────────────────────────┤     ├─────────────────────────────────────┤
│ _id            ObjectId PK          │     │ _id            ObjectId PK          │
│ subscriptionId ObjectId FK          │     │ invoiceNumber  String UQ            │
│ userId         ObjectId FK (User)   │     │ subscriptionId ObjectId FK          │
│ addedBy        ObjectId FK (User)   │     │ customerName   String               │
│ timestamps     createdAt, updatedAt │     │ customerEmail  String               │
├─────────────────────────────────────┤     │ amount         Decimal128           │
│ UQ Index: (subscriptionId, userId)  │     │ currency       String (def: "INR")  │
└─────────────────────────────────────┘     │ issueDate      Date                 │
                                            │ dueDate        Date                 │
┌─────────────────────────────────────┐     │ status         Enum:                │
│            CreditNotes              │     │                Draft|Issued|        │
├─────────────────────────────────────┤     │                Paid|Void            │
│ _id              ObjectId PK        │     │ paidAt         Date (nullable)      │
│ creditNoteNumber String UQ          │     │ voidedAt       Date (nullable)      │
│ invoiceId        ObjectId FK        │◄────│ createdBy      ObjectId FK (User)   │
│ amount           Decimal128         │ 1:N │ timestamps     createdAt, updatedAt │
│ reason           String             │     └──────────┬──────────────────────────┘
│ createdBy        ObjectId FK (User) │                │
│ timestamps       createdAt, updatedAt│               │ 1:N
└─────────────────────────────────────┘                ▼
                                            ┌─────────────────────────────────────┐
                                            │           OverdueAlerts             │
                                            ├─────────────────────────────────────┤
                                            │ _id                ObjectId PK      │
                                            │ invoiceId          ObjectId FK      │
                                            │ dismissedBy        ObjectId FK(User)│
                                            │ dismissedAt        Date             │
                                            │ dueDateAtDismissal Date             │
                                            │ timestamps         createdAt,updAt  │
                                            ├─────────────────────────────────────┤
                                            │ UQ Index:                           │
                                            │ (invoiceId, dueDateAtDismissal)     │
                                            └─────────────────────────────────────┘
```

**Key relationships & indexes:**
- `Subscriptions → Invoices` — One-to-many. Each invoice links to its parent subscription (`subscriptionId`) and creator (`createdBy`).
- `Invoices → CreditNotes` — One-to-many. Credit notes reference a `Paid` invoice (`invoiceId`) without mutating the invoice itself.
- `Subscriptions ↔ Users (Collaborators)` — Unique compound index on `{ subscriptionId: 1, userId: 1 }` prevents duplicate collaborator assignments.
- `Invoices → OverdueAlerts` — Unique compound index on `{ invoiceId: 1, dueDateAtDismissal: 1 }` ensures an alert can be dismissed once per due date and re-surfaces if the invoice's due date changes and becomes overdue again.

---

## Key Design Decisions

### Why MongoDB `Decimal128` instead of `Number`?
JavaScript `Number` uses IEEE-754 floating-point arithmetic, which introduces rounding errors in financial calculations (e.g., `0.1 + 0.2 !== 0.3`). Storing monetary values in `Subscription.amount`, `Invoice.amount`, and `CreditNote.amount` as `mongoose.Schema.Types.Decimal128` preserves exact decimal precision in the database.

### Why immutable `Paid` invoices with separate `CreditNotes`?
Once an invoice transitions to `Paid`, editing it in place would corrupt accounting audit trails. Instead, `Paid` invoices remain immutable, and any post-payment refunds or adjustments are recorded as separate `CreditNote` documents linked to `invoiceId`—with validation ensuring cumulative credits never exceed the original invoice amount.

### Why server-side RBAC middleware instead of frontend-only guards?
Hiding buttons in the React UI improves UX, but cannot prevent unauthorized API calls. Every protected Express route enforces `authMiddleware` (JWT signature verification) followed by `authorizeRoles(...allowedRoles)` on the server, returning `401` for missing/invalid tokens and `403` for insufficient role permissions.

### Why compound unique indexes for `Collaborator` and `OverdueAlert`?
Enforcing uniqueness at the database level (`{ subscriptionId: 1, userId: 1 }` and `{ invoiceId: 1, dueDateAtDismissal: 1 }`) prevents race conditions from creating duplicate collaborator rows or duplicate alert dismissal records, while allowing dismissed overdue alerts to re-appear if an invoice is assigned a new due date.

### Why an idempotent upsert seeder?
`server/seed.js` uses `User.findOneAndUpdate(..., { upsert: true, new: true })` keyed by email. Running `npm run seed` multiple times updates or creates the demo `Billing Admin` and `Account Manager` accounts without failing on duplicate email errors.

---

## Invoice & Subscription Lifecycle

```text
                       Subscription Created
                                │
                                ▼
                         ┌────────────┐
                         │   Active   │ ◄── Included in bulk invoice generation
                         └─────┬──────┘
                               │
           ┌───────────────────┼───────────────────┐
           │                   │                   │
           ▼                   │                   ▼
   Admin archives              │          Invoice created
           │                   │                   │
           ▼                   │                   ▼
    ┌────────────┐             │            ┌────────────┐
    │  Archived  │             │            │   Draft    │ (Editable)
    └────────────┘             │            └─────┬──────┘
   (Excluded from              │                  │
    future billing;            │      ┌───────────┴───────────┐
    history kept)              │      │                       │
                               │      ▼                       ▼
                               │  Admin issues           Admin voids
                               │      │                       │
                               │      ▼                       ▼
                               │ ┌──────────┐           ┌──────────┐
                               │ │  Issued  │──────────►│   Void   │
                               │ └────┬─────┘  Admin    └──────────┘
                               │      │        voids
                               │      ├─────────────────────────┐
                               │      │                         │
                               │      ▼                         ▼
                               │  Admin marks             Due date passes
                               │  as Paid                 (Issued + past due)
                               │      │                         │
                               │      ▼                         ▼
                               │ ┌──────────┐           ┌───────────────┐
                               │ │   Paid   │           │ Overdue Alert │
                               │ └────┬─────┘           └───────────────┘
                               │      │                 (Dismissible per
                               │      ▼                  dueDate)
                               │ ┌──────────┐
                               │ │CreditNote│
                               │ │ (≤ Paid  │
                               │ │  amount) │
                               │ └──────────┘
```

**Key rules:**
- **Drafts only for edits:** Only `Draft` invoices can be edited; `Issued`, `Paid`, and `Void` transitions are controlled by dedicated admin endpoints.
- **Immutability:** `Paid` invoices cannot be edited or voided; adjustments use `POST /api/credit-notes`.
- **Overdue detection:** An invoice is overdue when `status === "Issued"` and `dueDate` has passed.

---

## Authorization & RBAC

All protected endpoints pass through a two-stage Express middleware chain:

```text
Request → authMiddleware (verify Bearer JWT) → authorizeRoles(...roles) → Controller
```

1. **`authMiddleware`** (`server/middleware/authMiddleware.js`) — Extracts the token from `Authorization: Bearer <token>`, verifies it with `JWT_SECRET`, and attaches `req.user`.
2. **`authorizeRoles(...allowedRoles)`** (`server/middleware/roleMiddleware.js`) — Verifies `req.user.role` is included in `allowedRoles`; otherwise responds with `403 Access denied`.

### Roles

| Role | Purpose |
|---|---|
| `Billing Admin` | Full system access — archive subscriptions, bulk-generate/issue/pay/void invoices, create credit notes, and perform all manager actions |
| `Account Manager` | Day-to-day billing operations — manage subscriptions, create draft invoices, view/filter/export invoices, manage collaborators, and handle overdue alerts |

### Route Access Matrix

```text
+-------------------------------------------------------------------------+
|                      ROLE-BASED ACCESS CONTROL MATRIX                   |
+-----------------------------------------+--------+-------------+--------+
| Route                                   | PUBLIC | Account Mgr | Admin  |
+-----------------------------------------+--------+-------------+--------+
| AUTH                                                                    |
+-----------------------------------------+--------+-------------+--------+
| POST   /api/auth/register               |   ✓    |             |        |
| POST   /api/auth/login                  |   ✓    |             |        |
| GET    /api/auth/me                     |        |      ✓      |   ✓    |
| GET    /api/auth/admin-test             |        |             |   ✓    |
+-----------------------------------------+--------+-------------+--------+
| SUBSCRIPTIONS                                                           |
+-----------------------------------------+--------+-------------+--------+
| POST   /api/subscriptions               |        |      ✓      |   ✓    |
| GET    /api/subscriptions               |        |      ✓      |   ✓    |
| GET    /api/subscriptions/:id           |        |      ✓      |   ✓    |
| PUT    /api/subscriptions/:id           |        |      ✓      |   ✓    |
| PATCH  /api/subscriptions/:id/archive   |        |             |   ✓    |
+-----------------------------------------+--------+-------------+--------+
| INVOICES                                                                |
+-----------------------------------------+--------+-------------+--------+
| POST   /api/invoices                    |        |      ✓      |   ✓    |
| GET    /api/invoices                    |        |      ✓      |   ✓    |
| GET    /api/invoices/export             |        |      ✓      |   ✓    |
| GET    /api/invoices/overdue            |        |      ✓      |   ✓    |
| POST   /api/invoices/bulk-generate      |        |             |   ✓    |
| PATCH  /api/invoices/:id/issue          |        |             |   ✓    |
| PATCH  /api/invoices/:id/pay            |        |             |   ✓    |
| PATCH  /api/invoices/:id/void           |        |             |   ✓    |
+-----------------------------------------+--------+-------------+--------+
| CREDIT NOTES                                                            |
+-----------------------------------------+--------+-------------+--------+
| POST   /api/credit-notes                |        |             |   ✓    |
+-----------------------------------------+--------+-------------+--------+
| COLLABORATORS                                                           |
+-----------------------------------------+--------+-------------+--------+
| POST   /api/collaborators               |        |      ✓      |   ✓    |
| GET    /api/collaborators/:subscriptionId|       |      ✓      |   ✓    |
| DELETE /api/collaborators/:id           |        |      ✓      |   ✓    |
+-----------------------------------------+--------+-------------+--------+
| OVERDUE ALERTS                                                          |
+-----------------------------------------+--------+-------------+--------+
| GET    /api/overdue-alerts              |        |      ✓      |   ✓    |
| PATCH  /api/overdue-alerts/:invoiceId/dismiss |  |      ✓      |   ✓    |
+-----------------------------------------+--------+-------------+--------+
```

**How middleware chains work in code:**
```javascript
// Public — no middleware
router.post("/login", loginUser);

// Authenticated — any logged-in user
router.get("/me", authMiddleware, (req, res) => { ... });

// Multi-role — Billing Admin or Account Manager
router.post("/", authMiddleware, authorizeRoles("Billing Admin", "Account Manager"), createSubscription);

// Admin-only — Billing Admin
router.patch("/:id/issue", authMiddleware, authorizeRoles("Billing Admin"), issueInvoice);
```

---

## API Documentation

Base URL (local): `http://localhost:5000`

### Authentication (`/api/auth`)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/auth/register` | Register a new user |
| `POST` | `/api/auth/login` | Authenticate user and return JWT |
| `GET` | `/api/auth/me` | Get authenticated user profile |
| `GET` | `/api/auth/admin-test` | Verify `Billing Admin` role access |

### Subscriptions (`/api/subscriptions`)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/subscriptions` | Create a new subscription |
| `GET` | `/api/subscriptions` | List subscriptions |
| `GET` | `/api/subscriptions/:id` | Get subscription details by ID |
| `PUT` | `/api/subscriptions/:id` | Update a subscription |
| `PATCH` | `/api/subscriptions/:id/archive` | Archive a subscription (`Billing Admin`) |

### Invoices (`/api/invoices`)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/invoices` | Create a draft invoice |
| `GET` | `/api/invoices` | List invoices with search, filters, and pagination |
| `GET` | `/api/invoices/export` | Export receivables as CSV |
| `GET` | `/api/invoices/overdue` | List overdue invoices |
| `POST` | `/api/invoices/bulk-generate` | Bulk-generate invoices for due subscriptions (`Billing Admin`) |
| `PATCH` | `/api/invoices/:id/issue` | Issue a draft invoice (`Billing Admin`) |
| `PATCH` | `/api/invoices/:id/pay` | Mark an issued invoice as paid (`Billing Admin`) |
| `PATCH` | `/api/invoices/:id/void` | Void an eligible invoice (`Billing Admin`) |

### Credit Notes (`/api/credit-notes`)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/credit-notes` | Create a credit note against a paid invoice (`Billing Admin`) |

### Collaborators (`/api/collaborators`)

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/collaborators` | Add a collaborator to a subscription |
| `GET` | `/api/collaborators/:subscriptionId` | List collaborators for a subscription |
| `DELETE` | `/api/collaborators/:id` | Remove a collaborator by record ID |

### Overdue Alerts (`/api/overdue-alerts`)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/overdue-alerts` | Get active overdue alerts |
| `PATCH` | `/api/overdue-alerts/:invoiceId/dismiss` | Dismiss an overdue alert for its current due date |

---

## Local Setup

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended)
- npm
- [MongoDB](https://www.mongodb.com/) local instance or [MongoDB Atlas](https://www.mongodb.com/atlas) cluster

### 1. Clone the repository

```bash
git clone https://github.com/AnchalPandey18/subscription-billing.git
cd subscription-billing
```

### 2. Backend Setup (`server/`)

```bash
cd server
npm install
```

Create `server/.env`:

```env
PORT=5000
MONGODB_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Seed the demo users (`Billing Admin` and `Account Manager`):

```bash
npm run seed
```

Start the backend development server:

```bash
npm run dev
```

Verify the API is running:

```bash
curl http://localhost:5000/
# {"message":"Subscription Billing API is running"}
```

### 3. Frontend Setup (`client/`)

Open a second terminal:

```bash
cd client
npm install
```

Create `client/.env`:

```env
VITE_API_URL=http://localhost:5000/api
```

Start the Vite dev server:

```bash
npm run dev
```

The frontend runs on `http://localhost:5173`.

---

## Project Structure

```text
Subscription-Billing/
├── client/
│   ├── public/                   # Static SVG assets
│   ├── src/
│   │   ├── assets/               # Images and icons
│   │   ├── components/           # Layout, Sidebar, ProtectedRoute
│   │   ├── context/              # AuthContext, useAuth, authContextInstance
│   │   ├── pages/                # Dashboard, Subscriptions, Invoices,
│   │   │                         # CreditNotes, Collaborators, OverdueAlerts,
│   │   │                         # Login, Register
│   │   ├── services/             # REST API client (api.js)
│   │   ├── utils/                # Formatting helpers (formatters.js)
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── eslint.config.js
│   ├── vite.config.js
│   └── package.json
│
├── server/
│   ├── config/
│   │   └── db.js                 # MongoDB Atlas / Mongoose connection
│   ├── controllers/              # Route handlers (auth, subscription, invoice,
│   │                             # creditNote, collaborator, overdueAlert)
│   ├── middleware/
│   │   ├── authMiddleware.js     # JWT Bearer token verification
│   │   └── roleMiddleware.js     # RBAC role guard (authorizeRoles)
│   ├── models/                   # Mongoose schemas (User, Subscription, Invoice,
│   │                             # CreditNote, Collaborator, OverdueAlert)
│   ├── routes/                   # Express routers mounted under /api/*
│   ├── seed.js                   # Idempotent demo user seeder
│   ├── server.js                 # Express app entrypoint
│   └── package.json
│
├── .gitignore
└── README.md
```

---

## Security

- Passwords hashed with `bcryptjs` (salt rounds: 10 in seeder) before storage
- Stateless authentication via signed JWTs (`jsonwebtoken`)
- Server-side RBAC (`authMiddleware` + `authorizeRoles`) enforced on all protected routes
- Sensitive credentials (`MONGODB_URL`, `JWT_SECRET`) isolated in `.env` files excluded by `.gitignore`

---

## Future Scope

- Automated cron jobs for recurring bulk invoice generation and overdue notifications
- Email dispatch for issued invoices and overdue reminders
- Complete immutable invoice audit event log
- Granular per-subscription collaborator permissions
- Automated unit and integration test suite (Jest / Supertest)
- Payment gateway integration and customer self-service portal
