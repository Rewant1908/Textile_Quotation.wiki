# Multi-Agent AI Coordinator & Specialist Tools

KT Impex includes an SSE-streaming AI operations system (`backend/agents/`) capable of multi-step reasoning and transactional execution across wholesale, O2C, dealer self-service, and grey-fabric weaving.

---

## 1. Architecture

- **Registry (`backend/agents/runner/agentRegistry.js`):** Exposes **77 tools** in `ALL_ACTION_TOOLS` mapped across **13 specialist keys** in `AGENT_TOOL_REGISTRY`:
  `inventory`, `sales`, `quotation`, `product`, `retailer`, `warehouse`, `supplier`, `procurement`, `pricing`, `transaction`, `customer`, `user`, `weaving`.
- **Coordinator Runner (`backend/agents/runner/coordinatorRunner.js`):** Uses `ALL_ACTION_TOOLS` plus `invoke_specialist_agent` to delegate domain tasks (`*.agent.md` instructions) and stream step telemetry via Server-Sent Events (`POST /api/agents/chat`).
- **Universal Provider Runner (`backend/agents/runner/toolRunner.js`):** Supports both **Google Gemini** (`@google/generative-ai`, `AGENT_PROVIDER=gemini`) and **OpenAI-compatible providers** such as Groq/Qwen/OpenRouter (`openai` SDK, `AGENT_PROVIDER=openai` + `OPENAI_BASE_URL`) with 429 exponential-backoff retries.
- **Persistent Memory (`backend/agents/runner/agentMemory.js`):** Stores project-, domain-, and user-scoped memories in MariaDB `agent_memories` partitioned strictly by `organization_id`.

---

## 2. Role Isolation & Security Controls

1. **Dealer vs Admin Routing (`backend/routes/agents.js`):**
   - Non-admin users (`dealer`, `user`, `staff`) calling `/api/agents/chat` are restricted to `['dealer', 'inventory', 'retailer', 'quotation-summary']` and use `buildDealerTools(userId, orgId)`, which scopes all reads to the dealer's own quotations/orders/invoices.
   - Internal **`weaving`** tools and **`coordinator`** mutations return `403 Forbidden` for dealers both at the HTTP route boundary and inside `weavingTools.js` (`assertWeavingPerm`).
2. **Shared ACID Execution:**
   - Quotation creation/acceptance/decline tools in `quotationTools.js` and `dealerTools.js` delegate to `createQuotationTransactional` and `transitionQuotationStatus` inside database transactions and flush Redis caches after commit.
3. **Weaving Specialist (`backend/agents/tools/weavingTools.js` + `weaving.agent.md`):**
   - **Read tools (`WEAVING_VIEW`):** `get_weaving_production_status`, `get_weaving_yarn_shortages`, `get_weaving_loom_schedule`, `get_weaving_wip_and_quality_summary`. All responses distinguish **`[ACTUAL]`** recorded quantities/costs from **`[ESTIMATE]`** theoretical formulas.
   - **Low-risk draft tool (`WEAVING_PLAN_ORDER`):** `create_weaving_production_draft`.
   - **Confirmation-gated mutations:** `release_weaving_production_order` (`WEAVING_PLAN_ORDER`) and `issue_yarn_to_weaving_order` (`WEAVING_ISSUE_MATERIAL`) return `confirmation_required: true` unless called with `confirmed: true` after explicit user confirmation.
