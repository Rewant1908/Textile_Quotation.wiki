# Node.js Backend Architecture, Services & REST API Reference

Built on **Node.js ESM** and **Express 5** (`backend/server.js`), following a thin-route / shared-domain-service architecture.

---

## 1. Middleware Pipeline

1. **Security & Parsing:** `helmet`, strict CORS whitelist, `express.json()`, Pino HTTP request logging.
2. **Tenant Context (`backend/middleware/tenantMiddleware.js`):** Extracts `org_id`, `user_id`, `role`, and `username` from verified JWTs and executes downstream handlers inside `runWithTenant(...)` (`AsyncLocalStorage` in `backend/tenantContext.js`).
3. **Authorization (`backend/middleware/checkPermission.js`):** Enforces `PERMISSION_ROLES` across roles (`owner`, `admin`, `staff`, `dealer`, `user`).
4. **Rate Limiting & Quotas:** `tenantRateLimiter` + monthly AI usage metering (`usageMeterService.js`).

---

## 2. Domain Services (`backend/services/`)

| Module | Responsibility |
|---|---|
| `orderToCashService.js` | `assertAndLockThanQuantities`, `createQuotationTransactional`, `transitionQuotationStatus`, `ensureOrderForQuotation`, `createInvoiceForSource`, `recordPaymentOnInvoice`, `checkRetailerCredit`, `getOrgBillingConfig` |
| `weaving/weavingMasterService.js` | Yarn specs, PO/opening yarn lot receipts, lot QC updates, versioned fabric constructions, looms, defect codes, per-org weaving policies |
| `weaving/weavingStockService.js` | Row-locked (`FOR UPDATE`) yarn issue, return, authorized adjustment, idempotency protection, bidirectional lot traceability |
| `weaving/weavingProductionService.js` | Order lifecycle state transitions, loom conflict guards, warp beam single-active-run lock, immutable shift entries + corrections, queue overview |
| `weaving/weavingRollQcService.js` | Grey roll receipts, immutable QC inspection history, policy-gated `thans` sync, `computeOrderCosting` |
| `cacheInvalidation.js` | Post-commit `invalidatePortalCaches(orgId)` flushing tenant `thans`, `dashboard`, and `analytics` keys |
| `auditService.js` | Structured `recordAudit` & `auditFromReq` persistence into `audit_logs` |
| `saasBillingService.js` | SaaS plans, quota checks, billing invoices & Khalti verification |
| `whatsappService.js` | Per-tenant Meta WhatsApp Cloud API notification templates & webhook handling |

---

## 3. REST API Route Map

| Mount Prefix | Router File | Key Endpoints |
|---|---|---|
| `/api/auth` & `/api/saas` | `routes/auth.js`, `routes/saas.js` | Org registration, login, team invitations, org switching, branding/billing settings, audit logs, JSON export, Super-Admin console |
| `/api/products` | `routes/products.js` | Catalogue CRUD with HSN, MOQ, Bale Rate, Cut-Piece Rate |
| `/api/suppliers` | `routes/suppliers.js` | Suppliers, Mill POs, Supplier Ledger & Payments |
| `/api/bales` | `routes/bales.js` | Transactional PO-linked bale intake, breakdown into thans, Mill Bale Return + Debit Note |
| `/api/operations`, `/api/thans`, `/api/inventory` | `routes/operations.js` | Live dashboard, roll search (`status='available'`), rack transfers, adjustments, clearance, cut-piece bundles, speed recalculation |
| `/api/quotations` | `routes/quotations.js` | List/detail, ACID `POST /`, ACID `PATCH /:id/status` |
| `/api/orders` | `routes/orders.js` | Order queue, from-quotation conversion, status updates, partial/full Bilty/LR dispatches |
| `/api/invoices` | `routes/invoices.js` | Tax invoice CRUD, payment collection, sales return Credit Notes |
| `/api/transactions` & `/api/retailers` | `routes/sales.js`, `routes/retailers.js` | Direct sales with `FOR UPDATE` + instant invoicing, retailer ledger & Auto-FIFO lump-sum payments |
| `/api/dealers` | `routes/dealers.js` | Dealer cockpit KPIs, receivables aging, pending orders, ageing stock offers, dispatch status, invoice viewer |
| `/api/weaving` | `routes/weaving.js` | `/overview`, `/config`, `/yarn-specs`, `/yarn-lots`, `/yarn-lots/:id/traceability`, `/constructions`, `/looms`, `/defect-codes`, `/yarn/issue|return|adjust`, `/yarn-movements`, `/orders`, `/orders/:id/transition|assign-loom|costing|cost-entries`, `/beams`, `/beams/:id/assign`, `/shifts`, `/rolls`, `/rolls/:id/inspect`, `/quality/analytics` |
| `/api/analytics` | `routes/analytics.js` | Tax register, festival forecast, top retailers, margins, payment aging, monthly P&L |
| `/api/agents`, `/api/whatsapp` | `routes/agents.js`, `routes/whatsapp.js` | SSE agent streams, session/memory management, WhatsApp Cloud webhook |
