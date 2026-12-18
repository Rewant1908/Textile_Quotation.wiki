# Order-to-Cash, Procurement & Roll Mechanics

This page documents KT Impex's textile wholesale trading lifecycle from **Mill Procurement** through **Order Fulfillment, Dispatches, Tax Invoicing, Collections, and Sales Returns**.

---

## 1. Mill Procurement & Bale-to-Than Breakdown

1. **Suppliers & Purchase Orders (`/api/suppliers`, `/api/suppliers/purchase-orders`):**
   - Tracks supplier/factory profiles, `expected_meters`, ordered costs, and status (`draft -> ordered -> partial -> received | cancelled`).
   - `GET /api/suppliers/:id/ledger` and `POST /api/suppliers/:id/payments` maintain the **Supplier Payables Ledger** (`purchases - debit_notes - supplier_payments`).
2. **Bale Intake & Multi-Than Breakdown (`/api/bales`):**
   - `POST /api/bales` links incoming factory bales to a PO atomically, updating PO fulfillment state inside a transaction.
   - `POST /api/bales/:id/thans` splits a bale into physical fabric rolls (`thans`) with `than_code`, `shade_lot`, `width_inches`, `shrinkage_pct`, `finish_type`, `meter_length`, and automatic remnant tagging (`is_remnant = 1` when `< 3m`).
   - **Mill Bale Returns & Debit Notes (`POST /api/bales/:id/return`):** Marks damaged/short rolls `returned` (`remaining_stock = 0`) and records a mill debit note in supplier payables.
3. **Cut-Piece Lot Bundling (`/api/operations/bundles`):**
   - Aggregates multiple short/remnant `thans` into discounted liquidation bundles sold together cleanly with row locking (`FOR UPDATE`).

---

## 2. Wholesale Inventory & Dead-Stock Intelligence

- **Roll Transfers & Adjustments (`/api/operations/thans/:id/transfer`, `/adjust`):** Warehouse rack relocations and shrinkage/damage write-offs record `'transfer'`, `'adjustment'`, or `'damage'` rows in `inventory_movements`.
- **Sellability Filtering:** `GET /api/inventory/search` and `GET /api/dealers/cockpit/ageing-stock` enforce `t.remaining_stock > 0 AND t.status = 'available'`, preventing uninspected grey rolls, quality-held rolls, rejected rolls, and sold-out thans from entering quotations.
- **Velocity Classification:** `movement_speed` (`new`, `fast`, `medium`, `slow`, `dead`) drives clearance discount tiers (`10%` on slow, `15%`–`25%` on dead stock idle > 60 days).

---

## 3. Order-to-Cash (O2C) Lifecycle

```text
Quotation (draft -> sent -> accepted | declined)
   │  [accepted inside FOR UPDATE transaction]
   ├─► Deducts roll meters + creates `transactions` + logs `stock_out` (`inventory_movements`)
   └─► Auto-creates Order (`KTO-YYYY-XXXXXX`, status: 'confirmed')
          ├─► Partial / Full Dispatch Legs (`POST /api/orders/:id/dispatch`)
          │     Transporter, LR/Bilty #, Vehicle #, Bale Count, Freight, Meters
          │     order.status: confirmed -> packed -> partially_dispatched -> dispatched -> delivered
          ├─► GST/VAT Tax Invoice (`POST /api/invoices`)
          │     Org invoice_prefix (e.g. KTI-2026-000001), tax_rate, due_date, updates retailer outstanding_balance
          ├─► Collections (`POST /api/invoices/:id/payments` & `POST /api/retailers/:id/payments`)
          │     Direct invoice settlement OR Auto-FIFO allocation across oldest open invoices
          └─► Sales Return Credit Notes (`POST /api/invoices/:id/credit-notes`)
                Credits invoice & retailer balance + optionally restocks `than` with `'return'` movement
```
