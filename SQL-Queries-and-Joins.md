# SQL Queries and Joins

Course: CSE250 – Database Management Systems

This page documents every SQL query used in the Textile Quotation System, with a focus on JOIN operations — the core DBMS requirement of this project.

---

## What is a JOIN?

A JOIN is a SQL operation that combines rows from two or more tables based on a related column between them.

In a relational database, data is intentionally split across multiple tables to avoid redundancy (normalization). JOINs are how you bring that data back together when you need it.

Without JOINs, to get a customer's name alongside their quotation, you would need two separate queries. With a JOIN, it is done in a single query — efficiently and correctly.

---

## Type of JOIN Used — INNER JOIN

All queries in this project use an **INNER JOIN**.

| JOIN Type | What it returns |
|---|---|
| INNER JOIN | Only rows where the condition matches in BOTH tables |
| LEFT JOIN | All rows from the left table, even if no match on the right |
| RIGHT JOIN | All rows from the right table, even if no match on the left |

We use INNER JOIN because:
- Every quotation must have a customer (enforced by FOREIGN KEY)
- Every quotation item must have a product (enforced by FOREIGN KEY)
- We only ever want to display complete, valid data

---

## JOIN 1 — Quotations with Customer Details

### Used in: `GET /api/quotations` and `GET /api/quotations/:id`

### Why is a JOIN needed here?

Customer information (`customer_name`, `contact_phone`, `email`) is stored in the `customers` table.
Quotation information (`quotation_id`, `total_amount`, `created_at`) is stored in the `quotations` table.

The two tables are linked by `customer_id` — a FOREIGN KEY in `quotations` that references the PRIMARY KEY of `customers`.

To display a quotation with the customer's name, we must JOIN both tables on this shared key.

### The Query

```sql
SELECT
  q.quotation_id,
  c.customer_name,
  c.contact_phone,
  c.email,
  q.total_amount,
  ROUND(q.total_amount * 0.18, 2) AS gst_18,
  ROUND(q.total_amount * 1.18, 2) AS grand_total,
  q.created_at
FROM quotations q
JOIN customers c ON q.customer_id = c.customer_id
WHERE q.quotation_id = ?;
```

### Breaking it Down

| Part | Explanation |
|---|---|
| `FROM quotations q` | Start with the quotations table, alias it as `q` |
| `JOIN customers c` | Bring in the customers table, alias it as `c` |
| `ON q.customer_id = c.customer_id` | Match rows where the customer_id is the same in both tables |
| `q.quotation_id`, `q.total_amount` | Columns pulled from quotations |
| `c.customer_name`, `c.email` | Columns pulled from customers |
| `ROUND(q.total_amount * 1.18, 2)` | GST calculation done in SQL — no need for JavaScript arithmetic |

### Sample Output

| quotation_id | customer_name | contact_phone | email | total_amount | gst_18 | grand_total | created_at |
|---|---|---|---|---|---|---|---|
| 1 | Rajesh Textiles | 9876543210 | raj@example.com | 32500.00 | 5850.00 | 38350.00 | 2026-03-11 11:00:00 |

---

## JOIN 2 — Quotation Line Items with Product Details

### Used in: `GET /api/quotations/:id`

### Why is a JOIN needed here?

Product information (`product_name`, `category`) is stored in the `products` table.
Line item information (`quantity`, `unit_price_at_time`) is stored in the `quotation_items` table.

The two tables are linked by `product_id` — a FOREIGN KEY in `quotation_items` that references the PRIMARY KEY of `products`.

To display what products are in a quotation and at what price, we must JOIN both tables.

### The Query

```sql
SELECT
  p.product_name,
  p.category,
  qi.quantity,
  qi.unit_price_at_time,
  ROUND(qi.quantity * qi.unit_price_at_time, 2) AS line_total
FROM quotation_items qi
JOIN products p ON qi.product_id = p.product_id
WHERE qi.quotation_id = ?;
```

### Breaking it Down

| Part | Explanation |
|---|---|
| `FROM quotation_items qi` | Start with the line items table, alias it as `qi` |
| `JOIN products p` | Bring in the products table, alias it as `p` |
| `ON qi.product_id = p.product_id` | Match rows where the product_id is the same in both tables |
| `p.product_name`, `p.category` | Product details pulled from the products table |
| `qi.quantity`, `qi.unit_price_at_time` | Line item details pulled from quotation_items |
| `ROUND(qi.quantity * qi.unit_price_at_time, 2)` | Line total calculated in SQL using the snapshotted price |

### Sample Output

| product_name | category | quantity | unit_price_at_time | line_total |
|---|---|---|---|---|
| Premium Cotton Suiting | Suiting | 50 | 650.00 | 32500.00 |

---

## JOIN 3 — All Quotations List with Customer Info

### Used in: `GET /api/quotations`

This is the same JOIN as JOIN 1 but fetches all quotations instead of one. No `WHERE` clause — returns every quotation row joined with its customer.

```sql
SELECT
  q.quotation_id,
  c.customer_name,
  c.contact_phone,
  c.email,
  q.total_amount,
  ROUND(q.total_amount * 1.18, 2) AS grand_total,
  q.created_at
FROM quotations q
JOIN customers c ON q.customer_id = c.customer_id
ORDER BY q.created_at DESC;
```

`ORDER BY q.created_at DESC` ensures the most recent quotations appear first.

---

## How the JOINs Relate to the Database Schema

```
customers          quotations              quotation_items       products
-----------        ---------------         -----------------     -----------
customer_id  <---- customer_id (FK)        quotation_id (FK) --> quotation_id
customer_name      quotation_id            product_id (FK)   --> product_id
contact_phone      total_amount            quantity              product_name
email              created_at              unit_price_at_time    category
                                                                 base_price
```

- JOIN 1 links `quotations` → `customers` via `customer_id`
- JOIN 2 links `quotation_items` → `products` via `product_id`
- In `GET /api/quotations/:id`, both JOINs are used in two separate queries to build the complete response

---

## Why Not Use a Single Query for Everything?

For `GET /api/quotations/:id`, the quotation header and its line items are fetched in two separate queries rather than one large JOIN. This is intentional:

- A single query joining all four tables would return **one row per line item**, repeating the quotation header data (customer name, total, GST) on every row — redundant and harder to parse
- Two queries return clean, structured data: one object for the header, one array for the items
- This maps directly to how the frontend needs the data (a quotation object with a nested items array)

---

## Summary of All JOINs

| Query | Tables Joined | Join Condition | Purpose |
|---|---|---|---|
| GET /api/quotations | quotations + customers | customer_id | List all quotations with customer names |
| GET /api/quotations/:id (header) | quotations + customers | customer_id | Single quotation with full customer details + GST |
| GET /api/quotations/:id (items) | quotation_items + products | product_id | Line items with product name, category, price snapshot |