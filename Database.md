# Database Architecture (MariaDB — 41 Tables, Migrations `001`–`013`)

KT Impex uses a **shared-database, shared-schema multi-tenant MariaDB architecture** managed by an idempotent migration runner (`backend/migrations/runner.js`) with advisory `GET_LOCK` concurrency protection and `schema_migrations` tracking.

---

## 1. Migration History

| Migration | Purpose |
|---|---|
| `001_baseline.sql` | Core tables (`users`, `suppliers`, `customers`, `retailers`, `products`, `bales`, `thans`, `quotations`, `quotation_items`, `transactions`, `inventory_movements`, `orders`, `dispatches`, `invoices`, `payments`, `app_settings`, `password_resets`, `retailer_embeddings`) + triggers |
| `002_agent_memories.sql` | `agent_memories` table for persistent DB-backed AI context |
| `003_import_memory_files.js` | One-time migration of legacy local markdown agent memory files into `agent_memories` |
| `004_multitenancy.js` | `organizations` and `organization_members`, `organization_id` added across all business tables, composite `(organization_id, ...)` unique indexes, multi-tenant triggers |
| `005_erp_order_to_cash.js` | Extends `orders`, `dispatches`, `invoices`, `payments`, `retailers` (`credit_limit`, `credit_days`, `gst_vat_number`, `outstanding_balance`) |
| `006_erp_textile_rolls.js` | Textile roll specs (`shade_lot`, `width_inches`, `shrinkage_pct`, `finish_type`, `is_remnant`) and product pricing tiers (`hsn_code`, `min_order_qty`, `bale_price`, `cut_price`) |
| `007_erp_procurement_analytics.js` | `purchase_orders`, bale short-supply & mill debit-note fields, `original_selling_price`, `is_clearance` |
| `008_erp_batch4_returns_bundles_payables.js` | `credit_notes`, partial dispatch fields on `orders`/`dispatches`, `cut_piece_bundles`, `supplier_payments` |
| `009_saas_layer.js` | SaaS plan limits, `invoice_prefix`, branding `logo_url`, `usage_meters`, `organization_invitations` |
| `010_scale_audit_whatsapp.js` | Immutable `audit_logs` table + per-tenant WhatsApp Cloud API config fields on `organizations` |
| `011_saas_billing.js` | `saas_billing_invoices` and subscription billing support (Khalti / checkout records) |
| `012_weaving_vertical.js` | Grey-fabric weaving schema (12 weaving tables) + `thans.stock_source` & `thans.weaving_roll_id` |
| `013_acid_constraints.js` | Hardens `trg_quotation_accepted_stock_deduct` (strict stock/availability check + margin calculation) and adds `trg_quotation_lifecycle_guard` |

---

## 2. Table Catalog (41 Tables)

### Multi-Tenant SaaS & Security (7 tables)
`organizations`, `organization_members`, `organization_invitations`, `users`, `password_resets`, `usage_meters`, `saas_billing_invoices`, `audit_logs`, `app_settings`, `schema_migrations` *(plus `agent_memories` for AI memory)*

### Wholesale Trading & Order-to-Cash (19 tables)
`suppliers`, `purchase_orders`, `bales`, `products`, `thans`, `cut_piece_bundles`, `inventory_movements`, `customers`, `retailers`, `retailer_embeddings`, `quotations`, `quotation_items`, `orders`, `dispatches`, `transactions`, `invoices`, `payments`, `credit_notes`, `supplier_payments`

### Grey-Fabric Weaving Vertical (12 tables)
`yarn_specs`, `yarn_lots`, `yarn_movements`, `fabric_constructions`, `weaving_looms`, `weaving_defect_codes`, `weaving_production_orders`, `weaving_beams`, `weaving_shift_entries`, `weaving_cost_entries`, `weaving_grey_rolls`, `weaving_roll_inspections`

---

## 3. Key Multi-Tenant & Integrity Patterns

- **Composite Tenant Uniqueness:** Business codes (`uq_org_than_code`, `uq_org_quotation_number`, `uq_org_yarn_spec_code`, `uq_org_yarn_lot_code`, `uq_org_const_ver`, `uq_org_loom_code`, `uq_org_wpo_number`, `uq_org_beam_code`, `uq_org_grey_roll_code`, `uq_org_yarn_idem`) are scoped by `(organization_id, ...)` so independent mills/traders can reuse natural document numbering safely.
- **`thans` Stock Origin Bridge:** `thans.stock_source` (`'trader_bale' | 'weaving_grey'`) and `thans.weaving_roll_id` unify trader bale rolls and QC-accepted mill output in downstream quotations and sales without polluting trader metrics with uninspected grey WIP.
- **Database Triggers (`001`, `004`, `013`):** Compute transaction margins (`trg_transaction_margin_before_insert`), classify dead/slow/medium/fast stock speeds (`trg_update_movement_speed_after_stock_out`), enforce strict stock/availability on quotation acceptance (`trg_quotation_accepted_stock_deduct`), and lock quotation lifecycle invariants (`trg_quotation_lifecycle_guard`).
