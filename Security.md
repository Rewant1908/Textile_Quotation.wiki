# Security

## Overview

Although this is a course project, security best practices have been
implemented across the backend to demonstrate real-world awareness.

---

## 1. CORS Restriction

**What is CORS?**
Cross-Origin Resource Sharing (CORS) controls which origins (domains)
are allowed to call the API.

**Before (insecure):**
```js
app.use(cors()); // allowed ALL origins
```

**After (secure):**
```js
app.use(cors({
  origin: ['http://localhost:5000', 'http://127.0.0.1:5500', 'null'],
  methods: ['GET', 'POST']
}));
```

Only the local frontend can call the API. External websites cannot.

---

## 2. Input Validation on `/api/enquiry`

Before inserting a customer into the database, the backend validates:

| Field | Rule |
|---|---|
| `customer_name` | Required, cannot be empty, max 150 characters |
| `email` | Must match valid email format (x@x.x) |
| `contact_phone` | Must be exactly 10 digits |

Invalid input returns HTTP 400 with a clear error message
instead of silently inserting bad data.

---

## 3. Item Sanitization on `/api/create-quotation`

Before creating a quotation, each item is validated:

- `product_id` must be a positive integer
- `quantity` must be greater than 0
- `quantity` cannot exceed 100,000 (prevents absurd entries)

This prevents malicious or accidental data like
`product_id: -99` or `quantity: -500` from reaching the database.

---

## 4. Parameterized Queries — SQL Injection Prevention

All SQL statements use `?` placeholders instead of string concatenation:

```js
// Safe — parameterized
conn.query("SELECT * FROM products WHERE product_id = ?", [id]);

// Unsafe — never done in this project
conn.query("SELECT * FROM products WHERE product_id = " + id);
```

This prevents SQL injection attacks where a malicious user could
manipulate the query by passing values like `1 OR 1=1`.

---

## 5. Transaction Rollback on Failure

When creating a quotation, a database transaction is used.
If any step fails (e.g. invalid product ID mid-way), the entire
operation is rolled back — no partial data is saved.

```js
await conn.beginTransaction();
// ... insert quotation + items ...
await conn.commit();    // only if ALL steps succeed

// On error:
await conn.rollback();  // undo everything
```

This ensures **atomicity** — the database is never left in a
half-written state.