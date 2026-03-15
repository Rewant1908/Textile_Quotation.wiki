# Frontend — React & Vite

## Overview

The frontend is built using **React** (with JSX) and bundled using **Vite**.
It is a single-page application (SPA) with tab-based navigation —
no page reloads occur when switching between sections.

React runs on `http://localhost:5173` (Vite default).
The backend API runs separately on `http://localhost:5000`.

---

## How React Connects to Express

Every time the user performs an action (load products, submit a form,
create a quotation), React uses the browser's built-in `fetch()` API
to send an HTTP request to the Express backend:

```
User Action
↓
React Component (e.g. ProductCatalogue.jsx)
↓
fetch('http://localhost:5000/api/products')
↓
Express API (server.js)
↓
MariaDB (kt_impex database)
↓
JSON response back to React
↓
React updates the UI (useState)
```

React does **not** directly talk to the database — it always goes
through the Express API. This is the standard 3-tier architecture.

---

## Folder Structure

```
frontend/
├── src/
│   ├── components/
│   │   ├── ProductCatalogue.jsx  ← Products tab
│   │   ├── CustomerForm.jsx      ← Register Customer tab
│   │   ├── QuotationForm.jsx     ← Create Quotation tab
│   │   └── QuotationHistory.jsx  ← Quotation History tab
│   ├── App.jsx         ← Root component, tab switching logic
│   ├── App.css         ← Main dark theme stylesheet
│   ├── main.jsx        ← React entry point (mounts App)
│   └── index.css       ← Global base styles
├── index.html        ← HTML shell (Vite injects JS here)
├── vite.config.js    ← Vite configuration
└── package.json      ← Frontend dependencies (React, Vite)
```

---

## Component Breakdown

### ProductCatalogue.jsx
- On mount, calls `GET /api/products`
- Displays product name, category, and base price in a table
- Uses `useEffect` to fetch on load and `useState` to store results

### CustomerForm.jsx
- Form with fields: Customer Name, Phone, Email
- On submit, calls `POST /api/enquiry` with form data as JSON
- Shows success message with the generated `customer_id`

### QuotationForm.jsx
- Loads customer list and product list on mount
- Allows adding multiple product rows with quantity
- Auto-calculates subtotal and GST (18%) in real time
- On submit, calls `POST /api/create-quotation`

### QuotationHistory.jsx
- On mount, calls `GET /api/quotations`
- Lists all quotations with customer name, total, and grand total
- Clicking a quotation calls `GET /api/quotations/:id` to show line items

---

## Why React + Vite?

| Feature | Benefit |
|---|---|
| React components | Each tab is isolated — easier to maintain |
| useState / useEffect | Clean data fetching and UI updates |
| Vite bundler | Fast hot-reload during development |
| JSX | HTML-like syntax inside JavaScript |