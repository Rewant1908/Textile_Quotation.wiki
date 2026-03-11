# Database Design

The Textile Quotation System database is designed to manage customers, textile products, quotations, and the items included in each quotation. The schema follows a **relational database structure** to ensure data integrity, scalability, and efficient querying.

The database consists of four main tables:

- `customers`
- `products`
- `quotations`
- `quotation_items`

These tables are connected using **primary keys and foreign key relationships** to maintain consistency between related data.

---

# 1. Customers Table

The `customers` table stores information about clients who request textile quotations.

## Structure

| Column | Data Type | Description |
|------|------|------|
| customer_id | INT (Auto Increment, Primary Key) | Unique identifier for each customer |
| customer_name | VARCHAR(150) | Name of the customer or company |
| contact_phone | VARCHAR(20) | Customer contact number |
| email | VARCHAR(100) | Customer email address |

## Design Decisions

### Primary Key (`customer_id`)

- Uses `INT AUTO_INCREMENT` to uniquely identify each customer.
- Auto-increment ensures each customer receives a unique ID without manual assignment.

### `customer_name` (VARCHAR 150)

- Allows storage of long company or individual names.
- `NOT NULL` constraint ensures every record must have a customer name.

### `contact_phone` (VARCHAR 20)

Phone numbers are stored as text rather than integers because they may contain:

- country codes (`+91`)
- spaces or formatting characters.

### `email` (VARCHAR 100)

Allows storing customer email for communication or sending quotations.

## Entity Role

This table acts as the **source entity for quotations**, meaning each quotation is linked to a specific customer.

Relationship:

```
Customers (1) ---- (Many) Quotations
```

One customer can have **multiple quotations**.

---

# 2. Products Table

The `products` table stores information about textile products available for quotation.

## Structure

| Column | Data Type | Description |
|------|------|------|
| product_id | INT (Auto Increment, Primary Key) | Unique identifier for each product |
| product_name | VARCHAR(150) | Name of the textile product |
| category | ENUM ('Suiting','Shirting') | Type of textile category |
| base_price | DECIMAL(10,2) | Default base price of the product |

## Design Decisions

### `product_id`

Auto-incremented primary key used to uniquely identify each textile product.

### `product_name` (VARCHAR 150)

Stores product names such as:

- Cotton Shirting
- Premium Suiting Fabric
- Linen Blend

### `category` (ENUM)

Restricts product categories to predefined values:

- `Suiting`
- `Shirting`

This ensures **data consistency** by preventing invalid categories.

### `base_price` (DECIMAL 10,2)

- Used for storing monetary values.
- `DECIMAL(10,2)` ensures precision for financial calculations.
- Allows values up to **99,999,999.99**.

## Entity Role

This table acts as the **product catalog** for the quotation system.

Relationship:

```
Products (1) ---- (Many) Quotation Items
```

A product can appear in **multiple quotations**.

---

# 3. Quotations Table

The `quotations` table represents a quotation created for a specific customer.

## Structure

| Column | Data Type | Description |
|------|------|------|
| quotation_id | INT (Auto Increment, Primary Key) | Unique quotation identifier |
| customer_id | INT (Foreign Key) | Customer who requested the quotation |
| total_amount | DECIMAL(15,2) | Total price of the quotation |
| created_at | TIMESTAMP | Date and time when quotation was created |

## Design Decisions

### `quotation_id`

- Unique identifier for each quotation.
- Auto-increment simplifies quotation creation.

### `customer_id` (Foreign Key)

- Links the quotation to a record in the `customers` table.
- Enforces **referential integrity** ensuring quotations cannot exist without valid customers.

### `total_amount` (DECIMAL 15,2)

- Stores the final calculated value of the quotation.
- Larger precision `(15,2)` supports large bulk orders.

### `created_at` (TIMESTAMP)

Automatically stores the date and time when the quotation is created using `CURRENT_TIMESTAMP`.

## Entity Role

This table acts as the **central transactional table** of the system.

Relationship:

```
Customers (1) ---- (Many) Quotations
Quotations (1) ---- (Many) Quotation Items
```

One quotation may contain **multiple items/products**.

---

# 4. Quotation Items Table

The `quotation_items` table stores individual product entries inside a quotation.

## Structure

| Column | Data Type | Description |
|------|------|------|
| item_id | INT (Auto Increment, Primary Key) | Unique identifier for each quotation item |
| quotation_id | INT (Foreign Key) | Reference to the quotation |
| product_id | INT (Foreign Key) | Product included in the quotation |
| quantity | DECIMAL(10,2) | Quantity of fabric ordered |
| unit_price_at_time | DECIMAL(10,2) | Price of product at time of quotation |

## Design Decisions

### `item_id`

Unique identifier for each product entry within a quotation.

### `quotation_id` (Foreign Key)

Links the item to a quotation in the `quotations` table.

### `product_id` (Foreign Key)

Links the item to a product in the `products` table.

### `quantity` (DECIMAL 10,2)

Allows fractional quantities if needed (e.g., meters of fabric).

### `unit_price_at_time`

Stores the price of the product **at the time the quotation was created**.

This is important because **product prices may change in the future**.

---

## Indexes

Indexes are created on:

- `quotation_id`
- `product_id`

These indexes improve **query performance**, especially when retrieving items belonging to a quotation or filtering by product.

---

## Entity Role

This table acts as a **junction table** that resolves the many-to-many relationship between quotations and products.

Relationship:

```
Quotations (1) ---- (Many) Quotation Items
Products   (1) ---- (Many) Quotation Items
```

Thus creating an effective **many-to-many relationship between quotations and products**.