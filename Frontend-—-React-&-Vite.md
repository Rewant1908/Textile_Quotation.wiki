# Frontend — React 19, Vite 8 & Cross-Portal Sync

The SPA lives under `frontend/src/` and serves distinct role-gated workspaces from a single React/Vite application.

---

## 1. Navigation & Role Separation (`constants/tabs.js` & `App.jsx`)

- **Admin Portal (`isAdmin` — 11 Tabs):**
  `Operations`, `Dead Stock`, `Analytics`, `Record Sale`, `Retailers`, `Suppliers`, `Bale Intake`, `Quotation Requests`, `Manage Products`, `AI Agents`, `Weaving ERP`.
- **Dealer Portal (5 Views + Cockpit):**
  `Dashboard` (`DealerDashboard` with `Receivables`, `Pending Orders`, `Ageing Stock`, `Dispatch Status`), `Register Customer` (`CustomerForm`), `New Quotation` (`QuotationForm`), `My Quotations` (`QuotationHistory`), `Product Catalogue` (`ProductCatalogue`).
- **Resilience:** Each tab renders inside `TabErrorBoundary` so runtime errors isolate cleanly per tab.

---

## 2. Weaving ERP UI (`frontend/src/components/weaving/`)

| Component | Purpose |
|---|---|
| `WeavingDashboard.jsx` | Fetches `/api/weaving/*` state, enforces internal manufacturing role access, manages 7 sub-tabs |
| `WeavingOverviewPanel.jsx` | Open order WIP KPIs, overdue/shortage/loom-conflict alerts, tenant policy toggles, priority queue |
| `WeavingMastersPanel.jsx` | Yarn Specs, Yarn Lot Receipts + QC toggle, Versioned Fabric Constructions, Looms, Defect Codes |
| `WeavingOrdersPanel.jsx` | Production order creator with `[ESTIMATE]` warp/weft preview, state transitions, loom assignment, mobile-fast Shift Production & Correction form |
| `WeavingBeamsPanel.jsx` | Warp beam preparation, order/loom mounting, lifecycle tracking |
| `WeavingYarnLedgerPanel.jsx` | Yarn Issue / Return / Adjustment forms, bidirectional Lot Traceability viewer, movement ledger |
| `WeavingRollsQcPanel.jsx` | Grey roll receipt, defect/grade/disposition inspection form, immutable inspection history, synced `than_code`/`than_status` visibility |
| `WeavingCostingPanel.jsx` | Planned vs actual variance, yield/waste metrics, recorded labor/overhead entries, explicit missing-cost warnings |

---

## 3. Same-Browser Portal Synchronization (`frontend/src/utils/portalSync.js`)

- Cross-device consistency is enforced by the backend database/API (`FOR UPDATE` row locks, triggers, and post-commit cache invalidation), not server push.
- `frontend/src/api.js` attaches JWT headers, handles `401` session expiration, and calls `broadcastErpSync()` on mutating API responses (`POST`/`PUT`/`PATCH`/`DELETE`) or `409 Conflict`.
- `useLiveSync(refreshFn)` subscribes to same-browser-tab `BroadcastChannel('kt_impex_erp_sync')`, same-window `kt:erp-sync` events, `window.focus`, and `document.visibilitychange` so open tabs in the same browser re-fetch updated server state automatically.
