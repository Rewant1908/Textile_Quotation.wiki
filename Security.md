# Security, RBAC, Multi-Tenancy & Audit Controls

KT Impex enforces defense-in-depth across JWT authentication, route-level RBAC, AI tool authorization, multi-tenant SQL partitioning, and immutable audit logging.

---

## 1. Multi-Tenant Isolation (`organization_id`)

- **Authenticated Tenant Resolution:** `tenantMiddleware.js` derives `organization_id` from the signed JWT (`org_id`) rather than trusting client-supplied body parameters.
- **IDOR Prevention:** Every `SELECT`, `UPDATE`, `DELETE`, `JOIN`, and `FOR UPDATE` query scopes by `organization_id = ?`. Cross-tenant lookups return `404` or `403` without revealing whether the foreign ID exists.
- **Cache & Memory Partitioning:** Redis keys use `t:{orgId}:...` prefixes (`cacheMiddleware.js`, `cacheInvalidation.js`), and `agent_memories` records partition by `organization_id`.

---

## 2. Role-Based Access Control (`PERMISSION_ROLES`)

Defined in `backend/middleware/checkPermission.js`:

| Permission | Allowed Roles | Scope |
|---|---|---|
| `VIEW_OPERATIONS`, `VIEW_ANALYTICS`, `MANAGE_PRODUCTS`, `MANAGE_ORDERS`, `MANAGE_INVOICES`, `RECORD_PAYMENT`, `MANAGE_SYSTEM`, `USE_AGENTS` | `owner`, `admin` | Wholesale Admin ERP, O2C fulfillment, invoicing, system settings |
| `WEAVING_VIEW`, `WEAVING_PLAN_ORDER`, `WEAVING_ISSUE_MATERIAL`, `WEAVING_REPORT_PRODUCTION`, `WEAVING_RECEIVE_ROLL`, `WEAVING_INSPECT_QUALITY` | `owner`, `admin`, `staff` | Grey-fabric manufacturing operations (blocked for `dealer` & `user`) |
| `WEAVING_MASTER_MANAGE`, `WEAVING_APPROVE_EXCEPTION` | `owner`, `admin` | Yarn/construction/loom masters, stock adjustments, quarantine overrides, shift corrections, cost entries, org weaving policy |
| `VIEW_QUOTATIONS`, `CREATE_QUOTATION`, `USE_DEALER_AGENT` | `owner`, `admin`, `staff`, `dealer`, `user` | Quotation creation/viewing & scoped dealer AI assistant |

---

## 3. Audit Logging & Financial Safeguards

- **`audit_logs` (`auditService.js`):** Captures `organization_id`, `user_id`, `username`, `action`, `resource_type`, `resource_id`, structured JSON `details`, and client IP on consequential events across O2C (`quotation.status.*`, `invoice.credit_note.issue`, `invoice.payment.record`, SaaS team/org mutations) and Weaving (`weaving.yarn.*`, `weaving.order.*`, `weaving.beam.*`, `weaving.shift.*`, `weaving.roll.*`, `weaving.cost_entry.*`, `weaving.config.update`).
- **Immutability:** Posted `yarn_movements`, `weaving_shift_entries`, and `weaving_roll_inspections` are append-only; corrections are recorded as explicit corrective or reinspection entries referencing prior IDs.
- **No Trust in Client Calculations:** Stock balances, margins, GST/VAT totals, planned vs actual yarn costs, and order transitions are always computed and enforced server-side and verified by database constraints/triggers.
