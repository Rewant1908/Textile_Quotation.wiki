# KT Impex Textile-Native ERP — Technical Wiki

Welcome to the engineering documentation for **KT Impex ERP**, a multi-tenant **Textile Wholesale & Grey-Fabric Weaving ERP** built with Node.js (Express 5 ESM), MariaDB, Redis/BullMQ, React 19 + Vite 8, WhatsApp Cloud API, and a multi-agent AI coordinator.

---

## Documentation Index

| Page | Coverage |
|---|---|
| **[Grey-Fabric Weaving ERP](Grey-Fabric-Weaving-ERP)** | Yarn specs & lots, versioned constructions, production order queue, warp beams, loom assignments, immutable shifts, grey roll QC, policy-gated `thans` sync, and explainable costing |
| **[ACID & Cross-Portal Sync](ACID-and-Cross-Portal-Sync)** | MariaDB trigger invariants (`013_acid_constraints`), `FOR UPDATE` deterministic locking, pre-tax subtotal consistency, post-commit Redis invalidation, and `BroadcastChannel` live UI revalidation |
| **[Order-to-Cash & Procurement](Order-to-Cash-and-Procurement)** | Purchase orders, factory bale intake -> than breakdown (`shade_lot`, `width_inches`, `shrinkage_pct`, `is_remnant`), mill debit notes, cut-piece bundles, quotations -> orders -> Bilty dispatch -> tax invoices -> Auto-FIFO payments & credit notes |
| **[Database Architecture](Database)** | Full catalog of all **41 MariaDB tables**, versioned migrations (`001`–`013`), composite multi-tenant keys, triggers, and `CHECK` constraints |
| **[Multi-Agent AI Coordinator](Multi-Agent-AI-Coordinator)** | Coordinator Boss, **13 specialist agents**, **77 tenant-scoped action/read tools**, Gemini + OpenAI/Groq tool runner, SSE streaming, confirmation gates, and persistent `agent_memories` |
| **[Node.js API & Services](Node-JS)** | Express 5 middleware stack, domain services (`orderToCashService`, `weaving/*`, `auditService`, `saasBillingService`), and complete REST API endpoint reference |
| **[Frontend — React & Vite](Frontend-%E2%80%94-React-&-Vite)** | Admin Portal (11 modules), Weaving workspace (7 sub-tabs), Dealer Cockpit, `TabErrorBoundary`, and `portalSync` hooks |
| **[Security, RBAC & Multi-Tenancy](Security)** | `organization_id` isolation via `AsyncLocalStorage`, `PERMISSION_ROLES`, IDOR guards, SaaS billing/quota enforcement, and audit trails |
| **[SQL Queries and Joins](SQL-Queries-and-Joins)** | Key analytical, ledger, inventory, and traceability SQL patterns used across the platform |
| **[Installation & Operations](Installation)** | Local setup, environment variables, migrations, Redis/BullMQ worker, backups, tests (`29 suites / 133 tests`), and k6 smoke scripts |

---

## Core System Numbers (Verified Codebase Inventory)

- **Database:** 41 MariaDB tables across 13 applied migrations (`001_baseline` → `013_acid_constraints`)
- **AI Tooling:** 77 registered tools across 13 domain specialists + Coordinator Boss
- **Automated Verification:** 29 backend test suites / 133 passing tests + ESLint + Vite 8 production build

Repository: [https://github.com/Rewant1908/CSE250-TextileQuotation](https://github.com/Rewant1908/CSE250-TextileQuotation)
