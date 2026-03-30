# Database Design

This page explains every decision made in the database design of the Textile Quotation System.

---

## Why MariaDB?

MariaDB is a relational database — meaning data is stored in structured tables with defined relationships between them. It was chosen because:

- It is open source and free
- It is fully compatible with MySQL syntax
- It works well with Node.js via the `mariadb` npm package
- It supports transactions which are critical for quotation generation

---

## Database Name
```
kt_impex
```


Named after the business — KT Impex (textile import and export).

---

## Tables

### 1. `users`

Stores all registered users of the system — both admin and regular business users.

| Column | Data Type | Constraint | Why |
|---|---|---|---|
| `user_id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier for each user |
| `username` | VARCHAR(50) | NOT NULL, UNIQUE | Login identifier — must be unique |
| `password` | VARCHAR(100) | NOT NULL | User's password |
| `email` | VARCHAR(150) | NULL allowed | Email is optional |
| `role` | ENUM('admin','user') | NOT NULL, DEFAULT 'user' | Controls what the user can access |
| `created_at` | TIMESTAMP | DEFAULT NOW() | Automatically records when account was created |

> `ENUM('admin','user')` ensures only valid roles can be assigned — prevents privilege escalation through invalid role values.

> The admin account is seeded directly into the database with role `admin`. All signups through the application are assigned role `user` by default.

---

### 2. `customers`

Stores every customer who submits an enquiry.

| Column | Data Type | Constraint | Why |
|---|---|---|---|
| `customer_id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier for each customer |
| `customer_name` | VARCHAR(150) | NOT NULL | Every customer must have a name |
| `contact_phone` | VARCHAR(20) | NULL allowed | Phone is optional |
| `email` | VARCHAR(100) | NULL allowed | Email is optional |

> `contact_phone` is VARCHAR not INT because phone numbers can start with 0 and may contain country codes like +91.

---

### 3. `products`

Stores the textile product catalogue.

| Column | Data Type | Constraint | Why |
|---|---|---|---|
| `product_id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier for each product |
| `product_name` | VARCHAR(150) | NOT NULL | Every product must have a name |
| `category` | VARCHAR(50) | NOT NULL | Fabric category — Suiting, Shirting, Furnishing, Denim, Knitwear etc. |
| `base_price` | DECIMAL(10,2) | NOT NULL | Price per metre, cannot be null |

> `DECIMAL(10,2)` is used instead of FLOAT because FLOAT has rounding errors with money. DECIMAL stores exact values — critical for financial data.

---

### 4. `quotations`

Stores the quotation header — one row per quotation.

| Column | Data Type | Constraint | Why |
|---|---|---|---|
| `quotation_id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier for each quotation |
| `customer_id` | INT | FOREIGN KEY → customers | Links quotation to a customer |
| `user_id` | INT | FOREIGN KEY → users, NULL allowed | Links quotation to the logged-in user who raised it |
| `total_amount` | DECIMAL(15,2) | DEFAULT 0.00 | Sum of all line items |
| `status` | ENUM('pending','accepted','declined') | NOT NULL, DEFAULT 'pending' | Tracks admin decision on the quotation |
| `decline_reason` | VARCHAR(500) | NULL allowed | Admin's explanation when a quotation is declined |
| `created_at` | TIMESTAMP | DEFAULT NOW() | Automatically records when quotation was created |

> `FOREIGN KEY` on `customer_id` ensures you cannot create a quotation for a customer that does not exist — enforces referential integrity.

> `user_id` links each quotation to the user who raised it. This is what enables scoped history — users only see quotations where `user_id` matches their own.

> `status` defaults to `pending` on creation. Admin can update it to `accepted` or `declined`. This drives the approval workflow.

> `decline_reason` is only populated when status is set to `declined`. It is shown to the user in their quotation history so they understand why the request was rejected.

---

### 5. `quotation_items`

Junction table that links quotations to products. One quotation can have many products.

| Column | Data Type | Constraint | Why |
|---|---|---|---|
| `item_id` | INT | PRIMARY KEY, AUTO_INCREMENT | Unique identifier for each line item |
| `quotation_id` | INT | FOREIGN KEY → quotations | Links item to its quotation |
| `product_id` | INT | FOREIGN KEY → products | Links item to its product |
| `quantity` | DECIMAL(10,2) | NULL allowed | Quantity in metres — decimal because fabric is measured in fractions |
| `unit_price_at_time` | DECIMAL(10,2) | NULL allowed | Price snapshot at time of quote |

> `unit_price_at_time` is the most important design decision. It copies the product's base price at the time the quotation is created. This means if a product price changes in the future, old quotations are not affected — which is critical for billing accuracy.

---

## Relationships
```
users (1) ──── (many) quotations
customers (1) ──── (many) quotations (1) ──── (many) quotation_items (many) ──── (1) products

```


- One user can raise many quotations
- One customer can have many quotations
- One quotation can have many quotation items
- Each quotation item belongs to one product
- `quotation_items` is a junction table resolving the many-to-many relationship between quotations and products

---

## Indexes

```sql
INDEX customer_id ON quotations
INDEX user_id ON quotations
INDEX quotation_id ON quotation_items
INDEX product_id ON quotation_items
```

Indexes are added on all foreign key columns to speed up JOIN queries when fetching quotation details.

---

## ERD

![ERD](https://raw.githubusercontent.com/Rewant1908/CSE250-TextileQuotation/main/database/erd.png)
