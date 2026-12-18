# Grey-Fabric Weaving ERP (First Manufacturing Vertical)

The **Grey-Fabric Weaving** vertical extends KT Impex from wholesale trading into in-house fabric manufacturing while preserving complete separation and compatibility with existing `bale -> than` trader workflows.

---

## 1. End-to-End Production Path

```text
Yarn Specs & Yarn Lots (PO receipt / opening stock) -> yarn_movements ('receipt')
   └─► Fabric Construction / Sort (versioned recipe, effective_date, warp/weft specs)
          └─► Weaving Production Order (WPO-YYYY-XXXXXX)
                 ├─► Warp Beam Preparation & Assignment (weaving_beams)
                 ├─► Loom Assignment & Conflict Guard (weaving_looms)
                 ├─► Transactional Yarn Issues / Returns / Adjustments (yarn_movements)
                 ├─► Shift Production & Corrections (weaving_shift_entries)
                 └─► Grey Roll Receipt & Quality Inspection (weaving_grey_rolls + weaving_roll_inspections)
                        ├─► accepted ──► Synced to `thans` (stock_source='weaving_grey', status='available')
                        ├─► hold / rework ──► Non-sellable (`thans.status='reserved'`)
                        ├─► rejected ──► Non-sellable (`thans.status='damaged'`, increments order `rejected_qty`)
                        └─► uninspected ──► WIP only (unless `weaving_sell_uninspected = '1'`)
```

---

## 2. Weaving Master Data

| Master | Service Module | Key Validations & Constraints |
|---|---|---|
| **Yarn Specifications** (`yarn_specs`) | `weavingMasterService.js` | Tenant-unique `spec_code`, `yarn_count`, `unit` (`kg`, `cone`, `bag`, `lb`), `composition`, `ply`, `twist`, optional `standard_cost_per_unit`, active flag |
| **Yarn Lots** (`yarn_lots`) | `weavingMasterService.js` | Tenant-unique `lot_code`, supplier/PO link, `received_qty > 0`, `available_qty >= 0`, `quality_status` (`approved`, `quarantine`, `rejected`); receiving automatically posts an initial `'receipt'` ledger movement |
| **Fabric Constructions** (`fabric_constructions`) | `weavingMasterService.js` | Auto-incremented `version` per `(organization_id, construction_code)`, `effective_date`, `warp_yarn_spec_id`, `weft_yarn_spec_id`, `epi`, `ppi`, `target_width_inches`, `target_gsm`, `warp_qty_per_output`, `weft_qty_per_output`, `shrinkage_allowance_pct`, `output_unit` (`meter`, `yard`), optional `product_id` |
| **Looms / Work Centers** (`weaving_looms`) | `weavingMasterService.js` | Tenant-unique `loom_code`, `loom_type` (`rapier`, `airjet`, `waterjet`, `projectile`, `shuttle`, `powerloom`), `reed_space_inches`, `rpm`, `daily_capacity_m`, `status` (`active`, `maintenance`, `inactive`) |
| **Defect Codes** (`weaving_defect_codes`) | `weavingMasterService.js` | Tenant-unique `defect_code`, `severity` (`minor`, `major`, `critical`), `default_points`, plus `seedDefaultDefectCodes` (`BRK_END`, `MISS_PICK`, `SLUB`, `HOLE`, `OIL_STAIN`, `REED_MARK`) |

---

## 3. Production Order Lifecycle & Queue (`weavingProductionService.js`)

### Allowed State Transitions
```text
draft              ──► planned | released | cancelled
planned            ──► released | in_progress | cancelled
released           ──► in_progress | partially_produced | completed | cancelled
in_progress        ──► partially_produced | completed | cancelled
partially_produced ──► in_progress | completed | cancelled
completed / cancelled ──► (terminal states)
```

### Guardrails
- **Loom Assignment:** Rejects assigning to `maintenance` or `inactive` looms (`409 LOOM_NOT_ACTIVE`) and rejects assigning a second active order (`planned`, `released`, `in_progress`, `partially_produced`) to an already-occupied loom (`409 LOOM_CONFLICT`).
- **Warp Beams:** Single-active-run lock prevents assigning an `assigned` or `in_use` beam concurrently to another order/loom (`409 BEAM_ALREADY_ACTIVE`) unless tenant policy `weaving_allow_concurrent_beam = '1'` explicitly permits it.
- **Queue Dashboard (`GET /api/weaving/overview`):** Computes overdue orders (`due_date < CURDATE()`), material shortages (comparing `[ESTIMATE]` remaining planned warp/weft against `[ACTUAL]` store `approved` lot `available_qty`), and loom conflicts without fabricating fake finite-capacity scheduling.

---

## 4. Transactional Yarn Ledger & Traceability (`weavingStockService.js`)

- **Row Locking & Idempotency:** All issues, returns, and adjustments execute inside `withTransaction` using `SELECT ... FOR UPDATE` on `yarn_lots` and check `uq_org_yarn_idem (organization_id, idempotency_key)` to prevent double-posting on retries.
- **Unit & Quality Safety:** Requires `requestedUnit === lot.unit` (implicit unit conversions are intentionally blocked). `rejected` lots cannot be issued; `quarantine` lots require `allow_quarantine_override` + `WEAVING_APPROVE_EXCEPTION`.
- **Negative-Stock Guard:** Rejects issues exceeding `available_qty` (`409 INSUFFICIENT_YARN_STOCK`) and returns exceeding net issued qty (`409 RETURN_EXCEEDS_ISSUED`).
- **Bidirectional Traceability (`GET /api/weaving/yarn-lots/:id/traceability`):** Links supplier/PO → yarn lot → movements → beams & production orders → downstream grey rolls & `thans`.

---

## 5. Immutable Shift Reporting (`weavingProductionService.js`)

- Prevents duplicate `'production'` shift entries on `(organization_id, production_order_id, loom_id, report_date, shift_name)` (`409 DUPLICATE_SHIFT_ENTRY`).
- Corrections never edit or delete historical shift entries: authorized users (`WEAVING_APPROVE_EXCEPTION`) post `entry_type = 'correction'` referencing `corrects_entry_id` with full audit history.
- Automatically increments order `produced_qty`, advances order state (`released -> partially_produced`), and increments beam `actual_length`.

---

## 6. Grey-Roll Output, Inspection History & Stock Sync (`weavingRollQcService.js`)

- **Multiple & Partial Rolls:** `POST /api/weaving/rolls` receives measured grey rolls (`measured_length`, optional `weight_kg`) with cost snapshot and genealogy (`production_order_id`, `construction_id`, `loom_id`, `beam_id`, `shift_entry_id`).
- **Immutable Inspection History:** Every inspection inserts a new row into `weaving_roll_inspections` (never overwriting prior inspections), recalculates order `rejected_qty`, and syncs `thans`:
  - `accepted` → `thans.status = 'available'` (`stock_in` into `inventory_movements`, `stock_source = 'weaving_grey'`)
  - `hold` / `rework` → `thans.status = 'reserved'`
  - `rejected` → `thans.status = 'damaged'`
  - `uninspected` → withheld from `thans` unless tenant policy `weaving_sell_uninspected = '1'`.

---

## 7. Explainable Costing & Variance (`computeOrderCosting`)

- **Yarn Cost:** Uses actual `(issued - returned) * unit_cost` per lot (`yarn_movements`). Any lot missing `unit_cost` is explicitly reported in `yarn.lots_missing_cost` instead of substituting synthetic costs.
- **Conversion Costs:** Aggregates recorded `weaving_cost_entries` (`labor`, `overhead`, `power`, `sizing`, `other`). Missing categories (e.g., `labor`, `overhead`) are explicitly listed in `totals.missing_cost_components`.
- **Actual vs Estimate Clarity:** Labels `planned_warp_qty` / `planned_weft_qty` (derived via `(planned_qty * qty_per_output) * (1 + shrinkage_allowance_pct/100)`) as **`[ESTIMATE]`**, while issued yarn, yield (`received_roll_qty / net_yarn_consumed`), waste %, and recorded costs are reported as **`[ACTUAL]`**.
