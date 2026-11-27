# Treads Algo & MT5 Systems

A full-stack trading platform for MT5 synthetic indices, featuring a live spike terminal, an indicator marketplace, real-time signals, and client license management.

Built with React 18, TypeScript, Vite 5, Tailwind CSS, Radix UI, and an Express.js backend.

---

## Table of Contents

- [Features](#features)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [Available Scripts](#available-scripts)
- [Project Structure](#project-structure)

---

## Features

### Live MT5 Spike Terminal (`/terminal`)

- HTML5 Canvas 2D candlestick charting engine with micro-tick accumulation simulation
- Multi-asset support: `BOOM 1000`, `CRASH 1000`, `BOOM 500`, `CRASH 500`, `VOLATILITY 75`
- Non-repainting pre-spike indicator arrow overlays (`Prime Spike v3.2 AI`)
- Web Audio API synthesizer that plays alert chimes when a spike triggers
- Timeframe selector (`M1`, `M5`, `M15`) and a simulated force-spike test trigger

### Indicator Marketplace (`/indicators`)

- Catalog of precision indicators and Expert Advisors (EAs)
- Live filtering by category: Spike Detectors, Trend Reversals, Weltrade Synthetics, Automated Bots (EA)
- Product imagery, verified win-rate statistics, and test-on-chart shortcuts

### VIP Signals Feed (`/signals`)

- Live algorithmic feed with an automatic incoming-signal simulator
- Status indicators: `ACTIVE ENTRY`, `TP1 HIT`, `TP2 SECURED`
- One-click **Copy MT5 Order** button with clipboard confirmation
- Private VIP Telegram invite integration

### $100 to $100k Prop Trading Challenge (`/challenge`)

- Three-stage compounding roadmap: $100, $1k, $10k, $100k
- Real-time countdown to the next trading round
- Cascading broker and server selection for Deriv (`SVG`, `BVI`, `FX`, `International`, `Demo`) and Weltrade (`Live`, `Demo`)
- Risk allocation selector: Conservative, Balanced, Max Surge

### Boom & Crash Profit Calculator (`/calculator`)

- Lot size, captured points, and stop-loss inputs
- Calculates gross profit, maximum risk, risk-to-reward ratio, and margin requirements in real time

### Client Portal & License Manager (`/account`)

- Manage active MT5 licenses and Hardware ID (HWID) device binding
- One-click HWID reset for VPS migrations
- Live copy-trade telemetry: equity, floating profit, latency
- Interactive four-step MT5 installation checklist with package downloads

### Support Desk (`/contact`)

- Support ticket submission form
- Frequently asked trading questions (FAQ)

### Crypto Checkout

- Payment rails: USDT (TRC-20, BEP-20), Bitcoin, and Binance Pay
- Dynamic QR codes, address copy tool, and simulated blockchain confirmations
- Automatic license key generation (`EGS-XXXX-YYYY`)

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| Frontend | React 18, TypeScript, Vite 5 |
| Routing | React Router DOM v6 |
| Styling | Tailwind CSS (custom trading palette), `next-themes` for dark/light mode |
| UI Components | Radix UI (Dialog, Dropdown Menu, Slot), Class Variance Authority, Lucide Icons |
| Charting | HTML5 Canvas 2D |
| Audio | Web Audio API |
| Visual Effects | Canvas Confetti |
| Backend | Node.js, Express.js |
| Tooling | Concurrently |

---

## Getting Started

### Prerequisites

- Node.js with `node --watch` support (v18.11 or later)
- npm

### Architecture

The repository contains two independent applications:

| App | Path | Default Port | Notes |
| :--- | :--- | :--- | :--- |
| Frontend | `frontend/` | 5174 | React + Vite client. Requests to `/api` are proxied to the backend in development. |
| Backend | `backend/` | 5000 | Express API. Override the port with the `PORT` environment variable. |

### Installation

```bash
npm install            # installs root tooling (concurrently)
npm run install:all    # installs backend and frontend dependencies
```

### Running in Development

```bash
npm run dev
```

This starts both apps together. The frontend is available at http://localhost:5174 and the backend at http://localhost:5000.

---

## Available Scripts

Run these from the repository root.

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the backend and frontend together |
| `npm run dev:frontend` | Starts the frontend only (equivalent to `cd frontend && npm run dev`) |
| `npm run dev:backend` | Starts the backend only, with file watching (equivalent to `cd backend && npm run dev`) |
| `npm run build` | Builds the frontend for production into `frontend/dist` |
| `npm start` | Starts the backend in production mode |
| `npm run install:all` | Installs dependencies for both apps |

---

## Project Structure

```
Trade/
├── package.json              # Root runner scripts
├── README.md
├── backend/
│   ├── package.json
│   └── index.js              # Express API entry point
└── frontend/
    ├── package.json
    ├── index.html
    ├── vite.config.ts
    ├── tailwind.config.js
    ├── postcss.config.js
    ├── tsconfig*.json
    ├── vercel.json
    └── src/
        ├── App.tsx
        ├── main.tsx
        ├── index.css
        ├── components/       # Navbar, footer, checkout modal, UI primitives
        ├── lib/              # Utilities, currency helpers, confetti
        └── pages/            # Home, terminal, indicators, signals, challenge,
                              # calculator, account, contact
```
