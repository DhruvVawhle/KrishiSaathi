# KrishiSaathi (कृषि साथी) 🌾
> **Empowering Indian Farmers & Agri-Buyers with Real-Time Intelligence, Fair Pricing, and Direct Commerce**

[![React](https://img.shields.io/badge/Frontend-React%2019-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Bundler-Vite%207-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind%20CSS%20v4-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Node.js](https://img.shields.io/badge/Backend-Node.js%20%7C%20Express%205-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Python](https://img.shields.io/badge/ML%2FAnalytics-Python%203.10%2B-3776AB?logo=python&logoColor=white)](https://python.org/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB%208-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Firebase](https://img.shields.io/badge/Auth%20%26%20Cloud-Firebase-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/)
[![Razorpay](https://img.shields.io/badge/Payments-Razorpay-02042B?logo=razorpay&logoColor=3395FF)](https://razorpay.com/)

---

## 📌 Table of Contents

- [Overview](#-overview)
- [System Architecture](#-system-architecture)
- [Microservices & Port Allocation](#-microservices--port-allocation)
- [Key Features](#-key-features)
  - [1. Agricultural Direct Marketplace](#1-agricultural-direct-marketplace)
  - [2. Mandi Price Intelligence & ML Predictor](#2-mandi-price-intelligence--ml-predictor)
  - [3. Farmer Dashboard & Smart Pricing](#3-farmer-dashboard--smart-pricing)
  - [4. Order Lifecycle & Real-Time Tracking](#4-order-lifecycle--real-time-tracking)
  - [5. GST e-Invoicing (INV-01)](#5-gst-e-invoicing-inv-01)
  - [6. Multi-Provider Authentication](#6-multi-provider-authentication)
  - [7. Razorpay Payment Gateway](#7-razorpay-payment-gateway)
- [Project Directory Structure](#-project-directory-structure)
- [Technology Stack](#-technology-stack)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Running the Application](#running-the-application)
- [API Reference](#-api-reference)
- [Contributing & License](#-contributing--license)

---

## 🌾 Overview

**KrishiSaathi** is a full-stack, AI-enhanced agri-tech platform engineered to eliminate exploitative middlemen and bridge the gap between farmers and consumers/retailers. By synthesizing real-time APMC Mandi rates, machine learning forecasting algorithms, transparent grading mechanisms, automated GST-compliant e-invoicing, and seamless digital payments, KrishiSaathi empowers farmers to price their produce profitably and market directly to verified buyers.

---

## 🏗 System Architecture

The KrishiSaathi architecture follows a distributed **microservices design pattern** on the backend coupled with a high-performance **React 19 single-page application (SPA)** on the frontend. The Vite development proxy coordinates incoming requests to their respective backend services seamlessly.

```mermaid
flowchart TD
    subgraph Client ["Client Layer (Port 5173)"]
        UI["React 19 + Tailwind CSS + Framer Motion"]
        State["Contexts: Auth, Cart, Product, Toast, Notification"]
    end

    subgraph Gateway ["Vite Proxy / Reverse Proxy"]
        Proxy["Proxy Router (/api/*)"]
    end

    subgraph Services ["Backend Microservices Layer"]
        MainSrv["Main Service (:3000)\n• Products Catalog\n• Mandi Intelligence\n• Recommendations\n• GST e-Invoice Engine\n• Health Aggregator"]
        OrdersSrv["Orders Service (:5001)\n• Order Processing\n• Stepper Status Lifecycle\n• Delivery History"]
        UsersSrv["Users Service (:5002)\n• User Profiles\n• Farmer/Buyer Role RBAC\n• Token Verification"]
        PaymentSrv["Payment Service (:5000)\n• Razorpay Order Creation\n• Webhook Verification\n• Signature Auth"]
    end

    subgraph ML ["Data & Machine Learning Engine"]
        PythonML["Python Subprocess (mandi_predictor.py)\n• ARIMA Time Series Forecasting\n• Historical Trends (IMC & Agmarknet)\n• Statistical Corridor Models"]
    end

    subgraph DataLayer ["Persistence & External Services"]
        Mongo[("MongoDB\nCollections: Users, Products, Orders, Carts")]
        FB["Firebase\nAuth (OTP/Email) & Firestore Sync"]
        RazorpayGateway["Razorpay Payment Gateway API"]
        IRP["GST IRP / NIC Portal (INV-01 Format)"]
        DataGov["Data.gov.in / Agmarknet Mandi API"]
    end

    UI --> Proxy
    Proxy -->|/api/products, /api/mandi, /api/einvoice| MainSrv
    Proxy -->|/api/orders| OrdersSrv
    Proxy -->|/api/users, /api/profile| UsersSrv
    Proxy -->|/api/payment, /api/razorpay| PaymentSrv

    MainSrv -->|IPC spawn| PythonML
    MainSrv --> Mongo
    MainSrv --> DataGov
    MainSrv --> IRP

    OrdersSrv --> Mongo
    UsersSrv --> Mongo
    UsersSrv --> FB
    PaymentSrv --> RazorpayGateway
```

---

## 🔌 Microservices & Port Allocation

KrishiSaathi decomposes backend duties into four targeted Express microservices:

| Service Name | Port | Base Path | Core Responsibilities |
| :--- | :--- | :--- | :--- |
| **Vite Frontend** | `5173` | `/` | Client UI, route guards, dynamic rendering, cart state. |
| **Main API Server** | `3000` | `/api` | Product listings, Mandi price analysis, ML invocation, GST invoices, recommendations, `/api/health`. |
| **Orders Server** | `5001` | `/api/orders` | Cart checkouts, order persistence, status transitions, buyer history. |
| **Users Server** | `5002` | `/api/users` | Profile CRUD, user role management, Firebase token verification. |
| **Payment Server** | `5000` | `/api/payment` | Razorpay checkout initiation, payment capture, webhook listeners. |

---

## ✨ Key Features

### 1. Agricultural Direct Marketplace
- **Direct Farm-to-Consumer/Buyer Trading**: Farmers list produce directly, setting their own minimum and target rates.
- **Produce Quality Grading**: Automatic and custom grading tiers (`Local`, `B Grade`, `A Grade`, `Farm Fresh`, `Premium`, `Organic`, `Export Quality`) with pricing elasticity calculators.
- **Dynamic Search & Filtering**: Multi-attribute filtering across category, price brackets, grade, and farmer origin.
- **Interactive Cart & Quick View**: Flyout cart sidebar, quick product previews, and instant quantity updates.

### 2. Mandi Price Intelligence & ML Predictor
- **Historical & Live Mandi Trends**: Direct integration with agricultural price datasets (`IMC_topcrops_trend.csv`, `mandi_rates.csv`, and Data.gov.in APIs).
- **Python ARIMA Time-Series Predictor**: An intelligent prediction model (`src/Python/mandi_predictor.py`) executed via child process spawning to forecast price trends 7–30 days in advance.
- **Price Intelligence Service**: Prevents farmers from underpricing or overpricing produce by comparing real-time mandi prices against calculated grade multipliers.

### 3. Farmer Dashboard & Smart Pricing
- **Inventory Management**: Easy product upload flow with image previews, category selection, and stock counters.
- **Smart Price Guidance**: Instant badge advisories recommending whether to hold or sell based on predictive trends.
- **Sales Analytics**: Revenue metrics, active orders, and historical delivery summaries.

### 4. Order Lifecycle & Real-Time Tracking
- **Multi-Step Order Tracker**: Visual tracking stepper displaying order progression (`Received` ➔ `Confirmed` ➔ `Packed` ➔ `Dispatched` ➔ `Delivered`).
- **Dynamic PDF Invoice Generation**: In-browser client generation of official invoices with itemized tables, GST breakdowns, and buyer/seller details via `jspdf` and `jspdf-autotable`.

### 5. GST e-Invoicing (INV-01)
- **Standardized Payload Builder**: Automatically constructs compliant JSON payloads following the official Indian GST e-Invoice standard (INV-01).
- **Validation Engine**: Pre-validates GSTIN formats, HSN codes, state codes, and CGST/SGST/IGST tax splits.
- **IRP Ready**: Prepared for direct IRP (Invoice Registration Portal) generation of Invoice Reference Numbers (IRN) and signed QR codes.

### 6. Multi-Provider Authentication
- **Role-Based Access Control**: Separate workflows and route guards for **Farmers** and **Buyers**.
- **Firebase Auth + MongoDB Synchronization**: Supports email/password and mobile OTP authentication, backed by Firebase Admin SDK token verification and local MongoDB persistence.

### 7. Razorpay Payment Gateway
- **Checkout Integration**: Supports Cards, UPI, Netbanking, and Wallets.
- **Signature Verification**: Validates `razorpay_order_id`, `razorpay_payment_id`, and `razorpay_signature` cryptographically with HMAC SHA-256 before marking orders as paid.

---

## 📂 Project Directory Structure

```plaintext
KrishiSaathi/
├── public/                     # Static assets, favicon, manifest, branding logos
├── scripts/                    # Automation and utility scripts
├── src/
│   ├── assets/                 # Icons, badges, and testimonial avatars
│   ├── backend/                # Node.js Express Microservices
│   │   ├── data/               # Historical Mandi CSV datasets & Agmarknet records
│   │   ├── middleware/         # Auth verification and request guards
│   │   ├── models/             # Mongoose schemas (User, Product, Order, Cart)
│   │   ├── Python/             # Crop classification and ML artifacts
│   │   ├── routes/             # Express API routes (products, orders, users, mandi, etc.)
│   │   ├── services/           # Price intelligence and calculation services
│   │   ├── utils/              # GST crypto, IRP client, payload builder, env helpers
│   │   ├── ordersServer.js     # Orders microservice (Port 5001)
│   │   ├── payment.js          # Payment microservice (Port 5000)
│   │   ├── server.js           # Main API microservice (Port 3000)
│   │   ├── startAll.js         # Unified programmatic service runner
│   │   └── userserver.js       # Users & Auth microservice (Port 5002)
│   ├── frontend/               # Core React application source
│   │   ├── components/         # Reusable UI components (Navbar, Cart, Checkout, Modals)
│   │   ├── config/             # Client Firebase configuration
│   │   ├── contexts/           # React Context providers (Cart, Toast, Product, Auth)
│   │   ├── layouts/            # Page layouts (Farmer, Buyer, Dashboard)
│   │   ├── pages/              # Views (Marketplace, Dashboards, About, EInvoice, Login)
│   │   ├── services/           # Firestore and hybrid API service wrappers
│   │   └── utils/              # Formatting, API caching, PDF invoice generator
│   ├── hooks/                  # Custom React hooks (useOrderStatus, useRecommendations)
│   ├── Python/                 # Python Mandi predictor script (mandi_predictor.py)
│   ├── App.jsx                 # Route definitions and application shell
│   ├── index.css               # Global styling and Tailwind directives
│   └── main.jsx                # React DOM entry point
├── start-backend.bat           # Windows 1-click startup launcher for all services
├── start-backend.sh            # Unix/macOS startup shell script
├── package.json                # Project dependencies and concurrent execution scripts
├── vite.config.js              # Vite bundler configuration and microservice reverse proxy
└── README.md                   # Comprehensive project documentation
```

---

## 💻 Technology Stack

### Frontend
- **Framework**: [React 19](https://react.dev/) with [Vite](https://vitejs.dev/)
- **Routing**: [React Router v7](https://reactrouter.com/)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com/) with `@tailwindcss/vite`
- **Animations**: [Framer Motion](https://motion.dev/)
- **Icons & UI Components**: [Lucide React](https://lucide.dev/), [React Icons](https://react-icons.github.io/react-icons/), [Headless UI](https://headlessui.com/), [Ant Design](https://ant.design/), [Mantine](https://mantine.dev/)
- **Notifications**: [React-Toastify](https://fkhadra.github.io/react-toastify/)
- **PDF Generation**: [jsPDF](https://github.com/parallax/jsPDF) & `jspdf-autotable`

### Backend & Microservices
- **Runtime**: [Node.js](https://nodejs.org/) (ES Modules)
- **Framework**: [Express 5](https://expressjs.com/)
- **Databases**: [MongoDB](https://www.mongodb.com/) (via [Mongoose 8](https://mongoosejs.com/)), [Firebase](https://firebase.google.com/) (Auth & Cloud Firestore)
- **Security & Utilities**: `helmet`, `cors`, `express-rate-limit`, `morgan`, `lru-cache`, `dotenv`
- **Orchestration**: `concurrently`

### Data Science & Machine Learning
- **Environment**: Python 3.10+
- **Libraries**: `pandas`, `numpy`, `statsmodels` (ARIMA), `scikit-learn`, `joblib`
- **Integration**: Spawning dedicated child process routines from Express with stdin/stdout JSON streaming.

---

## 🚀 Getting Started

### Prerequisites

Ensure the following runtimes and services are installed on your system:
- **Node.js**: v18.0.0 or higher ([Download](https://nodejs.org/))
- **Python**: v3.10 or higher ([Download](https://www.python.org/))
- **MongoDB**: Local Community Server running on `mongodb://127.0.0.1:27017` or a MongoDB Atlas URI ([Download](https://www.mongodb.com/try/download/community))
- **Git**: Installed and configured

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/DhruvVawhle/KrishiSaathi.git
   cd KrishiSaathi
   ```

2. **Install Root and Frontend Dependencies**:
   ```bash
   npm install
   ```

3. **Install Backend Dependencies**:
   ```bash
   cd src/backend
   npm install
   cd ../..
   ```

4. **Install Python ML Dependencies**:
   ```bash
   pip install pandas numpy statsmodels scikit-learn joblib
   ```

---

### Environment Variables

#### 1. Root `.env` (Frontend & Shared Configurations)
Create a `.env` file in the root directory:

```env
# Firebase Client SDK
VITE_FIREBASE_API_KEY=your_firebase_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
VITE_FIREBASE_MEASUREMENT_ID=your_measurement_id

# Razorpay Test Key (Client)
VITE_RAZORPAY_KEY_ID=rzp_test_your_key_id

# MongoDB
MONGODB_URI=mongodb://127.0.0.1:27017/krishisaathi

# Agricultural Mandi Data API (Optional / Fallback)
DATA_GOV_API_KEY=your_data_gov_api_key
DATA_GOV_RESOURCE_ID=9ef84268-d588-465a-a308-a864a43d0070
DATA_GOV_BASE_URL=https://api.data.gov.in/resource
```

#### 2. Backend `src/backend/.env` (Microservice Ports & Secrets)
Create or review `src/backend/.env`:

```env
# MongoDB Connection
MONGO_URI=mongodb://127.0.0.1:27017/krishisaathi
MONGODB_URI=mongodb://127.0.0.1:27017/krishisaathi

# Microservice Ports
PORT_MAIN=3000
ORDERS_PORT=5001
USER_PORT=5002
PAYMENT_PORT=5000

# Security & Tokens
INTERNAL_SECRET=your_internal_secret_key
DEV_NO_AUTH=true

# Razorpay Secret (Server)
RAZORPAY_KEY_ID=rzp_test_your_key_id
RAZORPAY_KEY_SECRET=your_razorpay_secret
```

---

### Running the Application

You can spin up the full stack using one of several methods:

#### Option A: Unified NPM Script (Recommended)
This runs the Vite development server and all 4 microservices simultaneously via `concurrently`:
```bash
npm run start
```

#### Option B: Windows 1-Click Batch File
Double-click `start-backend.bat` or run:
```cmd
start-backend.bat
```
*(Automatically verifies MongoDB status, kills hanging ports, launches all 4 services, and boots Vite).*

#### Option C: Individual Services
If you prefer running components in isolated terminal windows:
```bash
# Terminal 1: Main Server (Products, Mandi, GST)
npm run server:main

# Terminal 2: Orders Server
npm run server:orders

# Terminal 3: Users Server
npm run server:users

# Terminal 4: Payment Server
npm run server:payment

# Terminal 5: Vite Frontend
npm run dev
```

Once running, access the web platform at: **`http://localhost:5173`**

---

## 📡 API Reference

### Main Server (`http://localhost:3000`)
- `GET  /api/health` — Multi-server health checker (pings ports 3000, 5000, 5001, 5002).
- `GET  /api/products` — Retrieve products with filters (`category`, `farmerId`, `search`, `grade`, `priceMin`, `priceMax`).
- `POST /api/products` — Create a new produce listing with automatic price intelligence scoring.
- `GET  /api/mandi/rates` — Retrieve current APMC Mandi rates for commodities.
- `GET  /api/mandi/forecast` — Trigger Python ARIMA forecasting for designated crops.
- `GET  /api/recommendations/:uid` — Tailored product recommendations based on past purchase history.
- `GET  /api/einvoice/constants` — GST HSN, state codes, and document type constants.
- `POST /api/einvoice/build` — Validate and build an official INV-01 JSON payload.

### Orders Server (`http://localhost:5001`)
- `POST /api/orders` — Create a new order with line items, delivery details, and customer info.
- `GET  /api/orders/user/:uid` — Fetch full order history for a specific buyer.
- `GET  /api/orders/:orderId` — Retrieve single order status and line items for the stepper tracker.
- `PATCH /api/orders/:orderId/status` — Transition order status (`received`, `confirmed`, `packed`, `dispatched`, `delivered`).

### Users Server (`http://localhost:5002`)
- `POST /api/users/sync` — Synchronize Firebase authenticated users into MongoDB.
- `GET  /api/users/:uid` — Retrieve profile data, role attributes, and addresses.
- `PUT  /api/users/:uid` — Update profile information or switch user context.

### Payment Server (`http://localhost:5000`)
- `POST /api/payment/create-order` — Create a Razorpay payment order.
- `POST /api/payment/verify` — Cryptographically verify Razorpay signature and capture payment.

---

## 🛡 Security & Best Practices

- **Zero Middleware Credentials in Version Control**: All API keys, Firebase service accounts, and Razorpay secrets are excluded via `.gitignore`.
- **Stateless Verification**: Protected endpoints utilize Firebase Admin authentication tokens for request validation.
- **Fail-Safe Fallbacks**: If external Data.gov.in APIs or Python ARIMA libraries are temporarily unreachable, the price intelligence engine gracefully falls back to local high-density CSV datasets.

---

## 📄 License

This project is licensed under the **ISC License**.

---

<div align="center">
  <b>Built with ❤️ to empower the Indian Agricultural Community</b>
</div>
