# ACID & Cross-Portal Synchronization Architecture

To ensure **zero discrepancies** between the **Dealer Portal**, **Admin Portal**, **AI Agents**, and **MariaDB**, KT Impex enforces database-level invariants, pessimistic row locking, transactional O2C/weaving workflows, and post-commit cache/UI synchronization.

---

## 1. Atomic Transactions & Pessimistic Locking

| Flow | File(s) | Locking & Atomicity Guarantees |
|---|---|---|
| **Quotation Creation** | `orderToCashService.createQuotationTransactional`, `routes/quotations.js`, `quotationTools.js`, `dealerTools.js` | Single transaction locks all referenced `thans` rows (`ORDER BY than_id ASC FOR UPDATE`), aggregates split-line quantities per `than_id`, rejects unavailable or under-stocked rolls (`409`), and stores **pre-tax subtotal** consistently in `quotations.total_amount`. |
| **Quotation Acceptance / Decline** | `orderToCashService.transitionQuotationStatus`, `routes/quotations.js`, `quotationTools.js` | Locks `quotations ... FOR UPDATE`, enforces valid status transitions, locks & verifies aggregated `thans` availability `FOR UPDATE`, executes `UPDATE quotations` (triggering atomic stock deduction + transaction + `inventory_movements`), and runs `ensureOrderForQuotation` in the **same transaction**. Re-accepting an accepted quotation is idempotent. |
| **Direct Store Sale** | `routes/sales.js` (`POST /api/transactions`) | Locks `thans ... FOR UPDATE` and `retailers ... FOR UPDATE` (credit check), updates `status = 'sold_out'` BEFORE subtracting `remaining_stock` (avoiding MySQL left-to-right `SET` evaluation drift), records `inventory_movements`, updates movement speed, and optionally creates a Tax Invoice in one commit. |
| **Order Dispatch & Status** | `routes/orders.js` | Locks `orders ... FOR UPDATE`, blocks dispatching `cancelled` orders (`409`), aggregates partial dispatch legs (`partially_dispatched` → `dispatched` → `delivered`). |
| **Invoices, Payments & Credit Notes** | `routes/invoices.js`, `routes/retailers.js`, `orderToCashService.js` | Locks `invoices` & `retailers` `FOR UPDATE`, allocates FIFO lump-sum payments cleanly, restocks returned `thans` with `'return'` ledger movements. |
| **Bale Intake & Yarn/Weaving** | `routes/bales.js`, `weavingStockService.js`, `weavingProductionService.js`, `weavingRollQcService.js` | All multi-table mutations run inside `beginTransaction()` / `withTransaction()`, locking `yarn_lots`, `weaving_production_orders`, `weaving_beams`, and `weaving_grey_rolls` `FOR UPDATE` with idempotency keys on yarn ledger movements. |

---

## 2. Database Trigger & Constraint Enforcement (`013_acid_constraints`)

Application bugs or concurrent external SQL sessions cannot bypass integrity rules because MariaDB enforces:

1. **`trg_quotation_accepted_stock_deduct` (`AFTER UPDATE ON quotations`):**
   - Queries `thans` with `status` & `remaining_stock`.
   - Fires `SIGNAL SQLSTATE '45000'` if `status <> 'available'` or `remaining_stock < v_qty` (replaces legacy silent `GREATEST(..., 0)` clamping).
   - Evaluates `status = CASE WHEN (remaining_stock - v_qty) <= 0 THEN 'sold_out' ELSE status END` **before** updating `remaining_stock = remaining_stock - v_qty`.
   - Computes real `margin = ROUND((v_unit_price - COALESCE(v_cost, 0)) * v_qty, 2)` on generated `transactions`.
2. **`trg_quotation_lifecycle_guard` (`BEFORE UPDATE ON quotations`):**
   - Blocks reverting `'accepted'` back to any other status (`SIGNAL SQLSTATE '45000'`).
   - Blocks transitioning `'declined'` directly to `'accepted'`.
3. **Check & Unique Constraints:** `chk_than_remaining (>= 0)`, `chk_yl_qty (received_qty > 0 AND available_qty >= 0)`, `uq_org_yarn_idem (organization_id, idempotency_key)`, and composite `(organization_id, ...)` uniqueness across every domain.

---

## 3. Consistent Pre-Tax Subtotal vs Tax Invoice Math

- Both UI endpoints (`POST /api/quotations`) and AI tools (`create_quotation`, `create_dealer_quotation`) store **pre-tax subtotal** in `quotations.total_amount`.
- When converting an order/quotation into a formal GST/VAT Tax Invoice (`createInvoiceForSource`), `tax_rate` is applied once to `subtotal_amount`, guaranteeing Dealer quotes, AI quotes, Admin quotes, Orders, Invoices, and Retailer `outstanding_balance` agree to the exact decimal.

---

## 4. Cache & Live UI Synchronization

1. **Post-Commit Redis Invalidation (`backend/services/cacheInvalidation.js`):**
   - `invalidatePortalCaches(orgId)` flushes `t:{orgId}:thans:*`, `thans:*`, `t:{orgId}:dashboard`, `dashboard`, `t:{orgId}:analytics:*`, and `analytics:*` strictly **after `conn.commit()`**, preventing stale reads across portals without ever flushing mid-transaction.
2. **Same-Browser-Tab UI Revalidation (`frontend/src/utils/portalSync.js`):**
   - Cross-device consistency comes from the database & API (row locking, triggers, post-commit cache invalidation, and `409 Conflict` rejections rather than server-initiated WebSocket/SSE live push).
   - For tabs within the same browser, the Axios response interceptor in `frontend/src/api.js` calls `broadcastErpSync()` on every successful mutating request (`POST`/`PUT`/`PATCH`/`DELETE`) or `409 Conflict` via `BroadcastChannel('kt_impex_erp_sync')` + `kt:erp-sync`.
   - `useLiveSync(refreshFn)` re-fetches fresh DB state across open Dealer and Admin tabs in the same browser as well as on window `focus` and `visibilitychange`.
