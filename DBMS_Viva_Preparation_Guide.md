# 🚚 DBMS Viva Preparation Guide — Logistics & Shipment Tracking System (Group B5)

> **Author:** Nilabh Shejwalkar

> **Goal:** After studying this document (≈ 3.5–4 hours), you should be able to explain every table, every relationship, and every design decision in your project — and confidently answer any viva question your examiner throws at you.

---

## How to Use This Guide

| Time Block | Section | What You'll Learn |
|---|---|---|
| 0:00 – 0:30 | §1–§3 | What a schema is, what entities/tables are, attributes & data types |
| 0:30 – 1:00 | §4–§6 | Keys, relationships, cardinality, ER diagram |
| 1:00 – 1:30 | §7–§9 | Constraints, normalization (1NF → 3NF), M:N bridge tables |
| 1:30 – 2:00 | §10–§12 | Indexing, referential integrity, cascading actions |
| 2:00 – 2:45 | §13–§15 | Full schema walkthrough (all 15 tables), requirements traceability, SQL queries |
| 2:45 – 3:15 | §16 | Design justifications — *why* we did what we did |
| 3:15 – 4:00 | §17 | **30 Viva Questions with Model Answers** — drill these |

---

## §1 — What Is a Database Schema?

A **database schema** is the **blueprint** of your database. It defines:
- Which **tables** exist
- What **columns** (attributes) each table has
- The **data type** of every column (INT, VARCHAR, DATE, etc.)
- The **constraints** on the data (primary keys, foreign keys, NOT NULL, CHECK, UNIQUE)
- The **relationships** between tables

Think of it as the *architectural floor-plan* of a building — the actual data (rows) is like the furniture inside.

### Our Schema at a Glance

Our project — **Logistics & Shipment Tracking System** — models the real-world flow of parcels from a supplier → pickup → warehouses → driver → delivery → customer. We have **15 tables** split across 5 logical layers:

| Layer | Tables |
|---|---|
| **A — CRM & Location** | Address, Customer, Supplier |
| **B — Logistics Infrastructure** | Warehouse, Driver, Shipment_Category |
| **C — Core Operations** | Shipment, Package |
| **D — Routing & Events** | Route, Shipment_Assignment, Shipment_Tracking, Delivery_Attempt |
| **E — Financial & QA** | Payment, Compensation, Feedback |

> **Viva Tip:** If the examiner asks "Explain your schema," start with this layered overview. It shows you understand the *architecture*, not just the tables.

---

## §2 — Entities and Tables

### What Is an Entity?

An **entity** is a *real-world thing* the database keeps track of. In our logistics system:
- A **Customer** who places an order → entity
- A **Shipment** that is being delivered → entity
- A **Warehouse** where parcels are stored → entity
- A **Driver** who delivers them → entity

### What Is a Table?

A **table** is the SQL implementation of an entity. Each table has:
- **Rows** (records / tuples) — one row per instance (e.g., one row per customer)
- **Columns** (attributes / fields) — properties of that entity (e.g., Name, Email)

### Our 15 Entities → Tables

| # | Table Name | Real-World Entity It Represents |
|---|---|---|
| 1 | `Address` | A physical location (used for pickup, delivery, and warehouse addresses) |
| 2 | `Customer` | The person/business receiving the shipment |
| 3 | `Supplier` | The vendor/merchant who ships goods |
| 4 | `Warehouse` | A storage/distribution hub |
| 5 | `Driver` | A delivery person (+ their vehicle) |
| 6 | `Shipment_Category` | Type of shipment (fragile, bulky, standard, etc.) |
| 7 | `Shipment` | A single delivery order from supplier → customer |
| 8 | `Package` | An individual box/parcel within a shipment |
| 9 | `Route` | A path between two warehouses |
| 10 | `Shipment_Assignment` | The assignment of a shipment to a driver on a route (bridge table) |
| 11 | `Shipment_Tracking` | A tracking checkpoint update for a shipment |
| 12 | `Delivery_Attempt` | A single attempt to deliver a shipment |
| 13 | `Payment` | The payment transaction for a shipment |
| 14 | `Compensation` | A refund/claim filed for a damaged/delayed shipment |
| 15 | `Feedback` | Customer review/rating after delivery |



---

## §3 — Attributes and Data Types

Every column in a table has a **data type** that controls what kind of data it can store.

### Data Types Used in Our Project

| Data Type | Meaning | Where We Use It |
|---|---|---|
| `INT` | Whole numbers | Primary keys (Address_id, Customer_id, …), Capacity, Rating |
| `VARCHAR` | Variable-length text | Names, emails, phone numbers, license plates, categories |
| `TEXT` | Long-form text | Feedback comments, Location_Remarks, Reason descriptions |
| `DECIMAL` | Precise numbers with decimals | Weight, dimensions (Length, Width, Height), Amount (money), Distance_km |
| `DATE` | Calendar date (YYYY-MM-DD) | Dispatch_date, Expected_delivery_date, Actual_delivery_date |
| `TIMESTAMP` | Date + time | Assigned_date, Updated_at, Attempt_date, Payment_date |
| `BOOLEAN` | True/False | Fragile_flag (is the package fragile?) |

### Example — Package Table Attributes

```
Package (
    Package_id     INT          -- Primary Key
    Shipment_id    INT          -- Foreign Key → Shipment
    Weight         DECIMAL      -- CHECK Weight > 0
    Length         DECIMAL      -- CHECK Length > 0
    Width          DECIMAL      -- CHECK Width > 0
    Height         DECIMAL      -- CHECK Height > 0
    Declared_value DECIMAL      -- How much the contents are worth
    Fragile_flag   BOOLEAN      -- TRUE if handle-with-care
)
```

> **Viva Tip:** If asked "Why DECIMAL for money and not FLOAT?", answer: "DECIMAL stores exact values. FLOAT uses binary floating-point which causes rounding errors — e.g., 0.1 + 0.2 = 0.30000000000000004 in FLOAT. For financial amounts, we need exact precision."

---

## §4 — Keys — The Backbone of Relational Design

### 4.1 Primary Key (PK)

A **primary key** uniquely identifies every row in a table. Rules:
1. Must be **unique** — no two rows share the same PK value
2. Must be **NOT NULL** — every row must have a PK value
3. A table has **exactly one** primary key

**In our project**, every single table uses a **surrogate primary key** — an auto-incrementing integer (`_id` suffix):
- `Address_id`, `Customer_id`, `Supplier_id`, `Warehouse_id`, `Driver_id`, `Category_id`, `Shipment_id`, `Package_id`, `Route_id`, `Assignment_id`, `Tracking_id`, `Attempt_id`, `Payment_id`, `Compensation_id`, `Feedback_id`

> **Why surrogate keys (not natural keys)?** Because natural keys like Email or Phone can *change* (a customer changes their email), and they're longer strings → slower to JOIN on. Surrogate integer keys are immutable, compact, and fast.

### 4.2 Foreign Key (FK)

A **foreign key** is a column in one table that **references the primary key** of another table. It creates a *link* between two tables.

**Example:** In the `Shipment` table:
```
Customer_id    FK → Customer(Customer_id)
Supplier_id    FK → Supplier(Supplier_id)
Pickup_address_id    FK → Address(Address_id)
Delivery_address_id  FK → Address(Address_id)
Category_id    FK → Shipment_Category(Category_id)
```

This means: "Every shipment must belong to a valid customer, come from a valid supplier, have a valid pickup address, a valid delivery address, and a valid category."

### 4.3 Candidate Key

A **candidate key** is any column (or set of columns) that *could* serve as the primary key because it's unique and not null.

**Example — Customer table:**
- `Customer_id` → chosen as PK (surrogate)
- `Email` → candidate key (marked UNIQUE)
- `Phone_number` → candidate key (marked UNIQUE)

All three could uniquely identify a customer, but we picked `Customer_id` as the primary key.

### 4.4 Super Key

A **super key** is any set of columns that uniquely identifies a row. It's a superset of a candidate key.

- `{Customer_id}` → super key (also a candidate key)
- `{Customer_id, Name}` → super key (but not a candidate key — Name is redundant)
- `{Email, Phone_number}` → super key

### 4.5 Composite Key

A **composite key** is a primary key made of **two or more columns together**. We do **not** use composite keys in our schema — every table has a single-column surrogate PK. However, `Shipment_Assignment` *conceptually* links (Shipment_id, Driver_id, Route_id), but we use a separate `Assignment_id` as PK instead.

> **Viva Tip:** "Why didn't you use composite keys?" — "Single-column surrogate keys simplify foreign key references from other tables and eliminate partial dependencies, keeping us automatically in 2NF."

---

## §5 — Relationships and Cardinality

### What Is Cardinality?

Cardinality describes **how many instances** of one entity relate to another.

### Types of Relationships

| Type | Notation | Meaning | Example in Our Project |
|---|---|---|---|
| One-to-One | 1:1 | One A maps to exactly one B | Shipment → Payment (one shipment has exactly one payment) |
| One-to-Many | 1:N | One A maps to many Bs | Customer → Shipment (one customer can have many shipments) |
| Many-to-Many | M:N | Many As map to many Bs | Shipment ↔ Driver (resolved via Shipment_Assignment) |

### Complete Cardinality Matrix for Our Project

| Entity A | Cardinality | Entity B | How It's Implemented |
|---|---|---|---|
| Customer | 1 : N | Shipment | Shipment.Customer_id FK |
| Supplier | 1 : N | Shipment | Shipment.Supplier_id FK |
| Address (Pickup) | 1 : N | Shipment | Shipment.Pickup_address_id FK |
| Address (Delivery) | 1 : N | Shipment | Shipment.Delivery_address_id FK |
| Address | 1 : N | Warehouse | Warehouse.Address_id FK |
| Shipment_Category | 1 : N | Shipment | Shipment.Category_id FK |
| Shipment | 1 : N | Package | Package.Shipment_id FK |
| Warehouse (Source) | 1 : N | Route | Route.Source_warehouse_id FK |
| Warehouse (Dest.) | 1 : N | Route | Route.Destination_warehouse_id FK |
| Shipment | 1 : N | Shipment_Assignment | Assignment.Shipment_id FK |
| Driver | 1 : N | Shipment_Assignment | Assignment.Driver_id FK |
| Route | 1 : N | Shipment_Assignment | Assignment.Route_id FK |
| Shipment | 1 : N | Shipment_Tracking | Tracking.Shipment_id FK |
| Warehouse | 1 : N | Shipment_Tracking | Tracking.Warehouse_id FK |
| Shipment | 1 : N | Delivery_Attempt | Attempt.Shipment_id FK |
| Driver | 1 : N | Delivery_Attempt | Attempt.Driver_id FK |
| Shipment | **1 : 1** | Payment | Payment.Shipment_id FK (enforced by logic) |
| Shipment | 1 : N | Compensation | Compensation.Shipment_id FK |
| Shipment | **1 : 1** | Feedback | Feedback.Shipment_id FK + **UNIQUE** constraint |

> **Key Insight:** The 1:1 for Feedback is enforced by putting a **UNIQUE** constraint on `Feedback.Shipment_id` — so the same shipment can't have two feedback entries.

---

## §6 — The ER Diagram — Visualising the Design

An **ER (Entity-Relationship) diagram** is a visual map of your schema. It shows:
- **Rectangles** → Entities (tables)
- **Ovals** → Attributes (columns)
- **Diamonds** → Relationships
- **Lines** → Connections with cardinality labels (1, N)

### Our ER Diagram

Your project ER diagram is hosted at:
**[https://www.drawdb.app/editor?shareId=3c5dc6cd15ca4ced542404a9238fc964](https://www.drawdb.app/editor?shareId=3c5dc6cd15ca4ced542404a9238fc964)**

### How to Read It (Simplified View)

```
                    ┌──────────┐
                    │ Address  │
                    └────┬─────┘
            ┌────────────┼────────────────┐
            │            │                │
     (Pickup FK)   (Delivery FK)    (Warehouse FK)
            │            │                │
            ▼            ▼                ▼
   ┌────────────┐              ┌──────────────┐
   │  Shipment  │◄────────────►│  Warehouse   │
   └──────┬─────┘  (via        └──────┬───────┘
          │       Tracking)           │
    ┌─────┼──────┬──────┐       ┌─────┴─────┐
    │     │      │      │       │   Route   │
    ▼     ▼      ▼      ▼       └─────┬─────┘
Package Payment Comp. Feedback        │
                                      │
          ┌───────────────────────┐    │
          │ Shipment_Assignment   │◄───┘
          │  (Bridge Table)       │
          └───────┬───────────────┘
                  │
                  ▼
              ┌────────┐
              │ Driver  │
              └────────┘
```

### How to Explain This in a Viva

> "Our schema has 5 layers. At the foundation is the Address table — a shared location registry used by Shipments (pickup + delivery) and Warehouses. The Shipment table is the core operational engine — it connects Customer, Supplier, Address, and Category. Below it hang Package (contents), Payment (billing), Compensation (claims), and Feedback (reviews). The Shipment_Assignment bridge table resolves the M:N relationship between Shipments, Drivers, and Routes. Shipment_Tracking provides a timeline log of warehouse-to-warehouse movement."

---

## §7 — Constraints — Rules That Guard Your Data

**Constraints** are rules enforced by the database engine to prevent invalid data from being inserted.

### 7.1 NOT NULL

Forces a column to always have a value.

| Table | Column | Why NOT NULL? |
|---|---|---|
| Customer | Name | A customer must have a name |
| Address | City, State, Country, Pincode | An address is meaningless without location info |
| Warehouse | Capacity | Must know how much it can hold |

### 7.2 UNIQUE

Ensures no two rows have the same value in that column.

| Table | Column | Why UNIQUE? |
|---|---|---|
| Customer | Email | Two customers can't register with the same email |
| Customer | Phone_number | One phone = one customer |
| Driver | License_no | Each license is unique nationally |
| Driver | Vehicle_no | Each vehicle plate is unique |
| Feedback | Shipment_id | One feedback per shipment (enforces 1:1) |

### 7.3 CHECK

A boolean condition that every row must satisfy.

| Table | Column | CHECK Condition | Why? |
|---|---|---|---|
| Warehouse | Capacity | `Capacity > 0` | Negative capacity makes no physical sense |
| Shipment | Expected_delivery_date | `Expected_delivery_date >= Dispatch_date` | Can't expect delivery before dispatch |
| Shipment | Status | `IN ('Created', 'Picked Up', 'In Transit', 'At Warehouse', 'Out For Delivery', 'Delivered', 'Delayed', 'Cancelled')` | Only valid statuses allowed |
| Package | Weight, Length, Width, Height | Each `> 0` | Physical dimensions can't be zero or negative |
| Payment | Amount | `Amount >= 0` | No negative payments |
| Payment | Status | `IN ('Pending', 'Success', 'Failed', 'Refunded')` | Only valid payment states |
| Delivery_Attempt | Status | `IN ('Success', 'Failed')` | Attempt either succeeds or fails |
| Feedback | Rating | `BETWEEN 1 AND 5` | 5-star rating system |
| Compensation | Amount | `Amount >= 0` | Compensation can't be negative |

### 7.4 DEFAULT

Assigns an automatic value if none is provided. Example: `Shipment.Status DEFAULT 'Created'` — new shipments start in "Created" state.

### 7.5 FOREIGN KEY (Referential Integrity)

Ensures that a referenced row actually exists. Covered in detail in §11.

---

## §8 — Normalization — Eliminating Redundancy

**Normalization** is the process of organizing tables to:
1. Eliminate **redundant (duplicate) data**
2. Prevent **anomalies** (insertion, update, deletion problems)

### 8.1 First Normal Form (1NF)

**Rule:** Every cell must contain a **single atomic value** — no arrays, no repeating groups, no comma-separated lists.

**Before (Violates 1NF):**
```sql
Shipment (
    Shipment_id,
    Package1_Weight,   -- ❌ Repeating group
    Package2_Weight,   -- ❌ What if there are 10 packages?
    Package3_Weight    -- ❌ Wastes space if only 1 package
)
```

**After (1NF — Our Design):**
```sql
Shipment ( Shipment_id [PK], ... )
Package  ( Package_id [PK], Shipment_id [FK], Weight, Length, Width, Height, ... )
```

Now a shipment can have **any number of packages** — 1, 5, or 100. No wasted columns, no artificial limits.

**Another 1NF example — Address:** We don't store `"Flat 102, MG Road, Andheri West, Mumbai, Maharashtra"` as a single string. Instead, we break it into atomic fields: `Property_no`, `Street_no`, `Area`, `City`, `State`, `Country`, `Pincode`.

> **Viva Tip:** "Give a 1NF example from your project" → Package table extraction or Address decomposition.

### 8.2 Second Normal Form (2NF)

**Rule:** Must satisfy 1NF **AND** every non-key attribute must depend on the **entire** primary key (no partial dependencies).

Partial dependencies only arise with **composite keys**. Since every table in our project uses a **single-column surrogate PK** (like `Shipment_id`, `Package_id`), partial dependencies are **mathematically impossible**.

**Example of what we avoided:**
```sql
-- BAD: Composite PK (Shipment_id, Package_id)
-- Customer_Name depends only on Shipment_id, NOT on Package_id
-- That's a partial dependency → violates 2NF
```

**Our design:** Separate tables with single PKs → 2NF is automatically satisfied.

### 8.3 Third Normal Form (3NF)

**Rule:** Must satisfy 2NF **AND** no non-key attribute depends on another non-key attribute (no transitive dependencies).

**Transitive Dependency Example (What We Avoided):**
```sql
-- BAD: Everything in one table
Shipment (
    Shipment_id,
    Customer_id,
    Customer_Name,      -- ❌ Depends on Customer_id, NOT on Shipment_id
    Customer_Email,     -- ❌ Same problem
    Warehouse_Address   -- ❌ Depends on Warehouse, not Shipment
)
```

The chain: `Shipment_id → Customer_id → Customer_Name` is a **transitive dependency**.

**Our Fix:** Customer data lives in its own `Customer` table. Shipment only stores `Customer_id` (a foreign key). When you need the customer's name, you JOIN.

**Why 3NF matters — the three anomalies it prevents:**

| Anomaly | What Goes Wrong | How Our Design Prevents It |
|---|---|---|
| **Update anomaly** | If you change a customer's email, you'd have to change it in every shipment row | Customer email lives in one place — the Customer table |
| **Insertion anomaly** | Can't add a new warehouse without creating a fake shipment | Warehouse is an independent table |
| **Deletion anomaly** | Deleting the last shipment of a customer deletes the customer's info | Customer data is separate from shipment data |

> **Viva Tip:** "Is your schema in 3NF? Prove it." → "Yes. (1) All values are atomic → 1NF. (2) All PKs are single-column → no partial dependencies → 2NF. (3) No non-key attribute depends on another non-key attribute — for example, we separated Customer, Supplier, and Address into their own tables to eliminate transitive dependencies → 3NF."

---

## §9 — Many-to-Many Relationships and Bridge Tables

### The Problem

A **shipment** can be assigned to **multiple drivers** (e.g., different legs of a journey).
A **driver** can handle **multiple shipments** (they deliver many parcels).

This is a **Many-to-Many (M:N)** relationship. You **cannot** represent M:N directly with foreign keys in relational databases — you need a **bridge table** (also called a junction/intersection/associative table).

### Bridge Tables in Our Project

| M:N Relationship | Entities Involved | Bridge Table |
|---|---|---|
| Shipment ↔ Driver | Shipment, Driver | `Shipment_Assignment` |
| Shipment ↔ Route | Shipment, Route | `Shipment_Assignment` |
| Shipment ↔ Warehouse | Shipment, Warehouse | `Shipment_Tracking` |

### Deep Dive: Shipment_Assignment

```sql
Shipment_Assignment (
    Assignment_id   INT PRIMARY KEY,    -- Own PK
    Shipment_id     INT FK → Shipment,  -- Which shipment
    Driver_id       INT FK → Driver,    -- Which driver
    Route_id        INT FK → Route,     -- Which route
    Assigned_date   TIMESTAMP           -- When assigned
)
```

**How it resolves M:N:**
- Shipment #101 can have 3 rows (3 assignments to different drivers/routes for different legs)
- Driver #5 can appear in 50 rows (50 different shipments they've handled)
- Each row is a unique assignment event

### Deep Dive: Shipment_Tracking

```sql
Shipment_Tracking (
    Tracking_id     INT PRIMARY KEY,
    Shipment_id     INT FK → Shipment,
    Warehouse_id    INT FK → Warehouse,
    Status          VARCHAR,
    Location_Remarks TEXT,
    Updated_at      TIMESTAMP
)
```

This resolves the M:N between Shipments and Warehouses — a shipment passes through many warehouses, and each warehouse handles many shipments. Each row is a *checkpoint* in the shipment's journey.

> **Viva Tip:** "How did you handle M:N relationships?" → "We used bridge tables. Shipment_Assignment resolves Shipment ↔ Driver ↔ Route, and Shipment_Tracking resolves Shipment ↔ Warehouse. Both store individual event records with timestamps."

---

## §10 — Indexing — Making Queries Fast

### What Is an Index?

An **index** is like the index at the back of a textbook. Without it, the database must do a **full table scan** — reading every single row to find what you want. With an index, it can jump directly to the relevant rows.

### How Indexes Work (Simple Analogy)

Imagine you have a phone book with 1 million entries:
- **Without index:** To find "Sharma", you read all 1 million entries. → **O(n)**
- **With index (sorted + B-Tree):** You do a binary search → ~20 lookups. → **O(log n)**

### Indexes in Our Project

| Index Name | On Table(Column) | Query It Speeds Up |
|---|---|---|
| `idx_shipment_status_date` | Shipment(Status, Expected_delivery_date) | SLA breach detection: find shipments not yet delivered past their expected date |
| `idx_tracking_shipment` | Shipment_Tracking(Shipment_id) | Customer tracking: "Where is my parcel?" — fetch all tracking events for a shipment |
| `idx_tracking_warehouse` | Shipment_Tracking(Warehouse_id) | Warehouse dashboards: all parcels currently at warehouse X |
| `idx_attempt_driver` | Delivery_Attempt(Driver_id) | Driver KPI reports: how many deliveries did driver X succeed/fail? |
| `idx_attempt_status_date` | Delivery_Attempt(Status, Attempt_date) | Exception analysis: all failed deliveries in the last 30 days |
| `idx_payment_shipment` | Payment(Shipment_id) | Financial joins: link payments to shipments for revenue reports |
| `idx_shipment_category` | Shipment(Category_id) | Category revenue breakdown: total revenue per shipment type |

### Composite Index Example

```sql
CREATE INDEX idx_shipment_status_date 
ON Shipment(Status, Expected_delivery_date);
```

This is a **composite index** — it indexes on *two* columns. The order matters! The query `WHERE Status <> 'Delivered' AND Expected_delivery_date < CURRENT_DATE` can use this index efficiently because `Status` is the **leftmost column**.

### When NOT to Index

- **Small tables** (like Shipment_Category with maybe 5 rows) — a full scan is faster than an index lookup
- **Columns with low cardinality** (like a boolean) — the index doesn't narrow down results much
- **Heavily written tables** — every INSERT/UPDATE must also update the index, slowing writes

> **Viva Tip:** "Why did you index Shipment_Tracking(Shipment_id)?" → "Because the most common user operation is 'Track my shipment.' That query filters by Shipment_id on a potentially huge tracking table. Without an index, it's a full table scan. With it, we get O(log n) lookup."

---

## §11 — Referential Integrity and Cascading Actions

### What Is Referential Integrity?

**Referential integrity** means: every foreign key value must match an existing primary key in the referenced table, or be NULL (if the FK column is nullable).

**Example:** If `Shipment.Customer_id = 42`, then there **must** exist a row in `Customer` where `Customer_id = 42`. Otherwise, the INSERT is rejected.

### What Happens When You Delete/Update the Referenced Row?

If you try to delete `Customer #42` but there are shipments referencing them, the database must decide what to do. This is controlled by **cascading actions**:

| Action | Behaviour | Use Case |
|---|---|---|
| `RESTRICT` / `NO ACTION` | ❌ Blocks the delete/update | Default. "Don't let me delete a customer who has shipments." |
| `CASCADE` | Deletes/updates all child rows too | "If I delete a customer, delete all their shipments too." |
| `SET NULL` | Sets the FK in child rows to NULL | "If I delete a supplier, set Shipment.Supplier_id to NULL." |
| `SET DEFAULT` | Sets the FK to its default value | Rarely used. |

### In Our Project

For a logistics system, we would typically use:
- **RESTRICT** for most relationships (don't let someone accidentally delete a customer who has active shipments)
- **CASCADE** sparingly — perhaps for `Shipment → Package` (deleting a shipment should delete its packages)

```sql
-- Example DDL
CREATE TABLE Package (
    Package_id INT PRIMARY KEY,
    Shipment_id INT NOT NULL,
    Weight DECIMAL CHECK (Weight > 0),
    ...
    FOREIGN KEY (Shipment_id) REFERENCES Shipment(Shipment_id)
        ON DELETE CASCADE    -- Delete packages when shipment is deleted
        ON UPDATE CASCADE    -- Update FK if shipment ID changes
);
```

> **Viva Tip:** "What is a dangling reference?" → "A foreign key that points to a row that no longer exists. Referential integrity constraints prevent this. Our FKs ensure that you can't insert a Shipment with a non-existent Customer_id, and you can't delete a Customer who still has Shipments (RESTRICT)."

---

## §12 — Our Complete Schema — All 15 Tables (DDL Reference)

Below is the complete DDL (Data Definition Language) for every table. **Read through this once, understand the structure, then use it as a reference.**

### Layer A — CRM & Location

```sql
-- ─────────────────────────────────────────────
-- TABLE 1: Address (Centralized Location Registry)
-- ─────────────────────────────────────────────
CREATE TABLE Address (
    Address_id    INT PRIMARY KEY AUTO_INCREMENT,
    Property_no   VARCHAR(50),
    Street_no     VARCHAR(100),
    Area          VARCHAR(100),
    City          VARCHAR(100) NOT NULL,
    State         VARCHAR(100) NOT NULL,
    Country       VARCHAR(100) NOT NULL,
    Pincode       VARCHAR(20)  NOT NULL
);

-- ─────────────────────────────────────────────
-- TABLE 2: Customer
-- ─────────────────────────────────────────────
CREATE TABLE Customer (
    Customer_id   INT PRIMARY KEY AUTO_INCREMENT,
    Name          VARCHAR(200) NOT NULL,
    Email         VARCHAR(200) UNIQUE,
    Phone_number  VARCHAR(20)  UNIQUE
);

-- ─────────────────────────────────────────────
-- TABLE 3: Supplier
-- ─────────────────────────────────────────────
CREATE TABLE Supplier (
    Supplier_id   INT PRIMARY KEY AUTO_INCREMENT,
    Name          VARCHAR(200) NOT NULL,
    Email         VARCHAR(200) UNIQUE,
    Phone_number  VARCHAR(20)  UNIQUE
);
```

### Layer B — Logistics Infrastructure

```sql
-- ─────────────────────────────────────────────
-- TABLE 4: Warehouse
-- ─────────────────────────────────────────────
CREATE TABLE Warehouse (
    Warehouse_id  INT PRIMARY KEY AUTO_INCREMENT,
    Address_id    INT,
    Capacity      INT CHECK (Capacity > 0),
    Status        VARCHAR(30) CHECK (Status IN ('Active', 'Inactive', 'Under Maintenance')),
    FOREIGN KEY (Address_id) REFERENCES Address(Address_id)
);

-- ─────────────────────────────────────────────
-- TABLE 5: Driver
-- ─────────────────────────────────────────────
CREATE TABLE Driver (
    Driver_id        INT PRIMARY KEY AUTO_INCREMENT,
    Name             VARCHAR(200) NOT NULL,
    Email            VARCHAR(200) UNIQUE,
    Phone_number     VARCHAR(20)  UNIQUE,
    License_no       VARCHAR(50)  UNIQUE,
    Vehicle_no       VARCHAR(50)  UNIQUE,
    Vehicle_category VARCHAR(50)
);

-- ─────────────────────────────────────────────
-- TABLE 6: Shipment_Category
-- ─────────────────────────────────────────────
CREATE TABLE Shipment_Category (
    Category_id    INT PRIMARY KEY AUTO_INCREMENT,
    Category_name  VARCHAR(100)
);
```

### Layer C — Core Operations

```sql
-- ─────────────────────────────────────────────
-- TABLE 7: Shipment (Central Operational Engine)
-- ─────────────────────────────────────────────
CREATE TABLE Shipment (
    Shipment_id            INT PRIMARY KEY AUTO_INCREMENT,
    Customer_id            INT,
    Supplier_id            INT,
    Pickup_address_id      INT,
    Delivery_address_id    INT,
    Category_id            INT,
    Dispatch_date          DATE,
    Expected_delivery_date DATE CHECK (Expected_delivery_date >= Dispatch_date),
    Actual_delivery_date   DATE,           -- Nullable: NULL while in transit
    Status                 VARCHAR(30) CHECK (Status IN (
                               'Created', 'Picked Up', 'In Transit',
                               'At Warehouse', 'Out For Delivery',
                               'Delivered', 'Delayed', 'Cancelled')),
    FOREIGN KEY (Customer_id)         REFERENCES Customer(Customer_id),
    FOREIGN KEY (Supplier_id)         REFERENCES Supplier(Supplier_id),
    FOREIGN KEY (Pickup_address_id)   REFERENCES Address(Address_id),
    FOREIGN KEY (Delivery_address_id) REFERENCES Address(Address_id),
    FOREIGN KEY (Category_id)         REFERENCES Shipment_Category(Category_id)
);

-- ─────────────────────────────────────────────
-- TABLE 8: Package
-- ─────────────────────────────────────────────
CREATE TABLE Package (
    Package_id     INT PRIMARY KEY AUTO_INCREMENT,
    Shipment_id    INT NOT NULL,
    Weight         DECIMAL(10,2) CHECK (Weight > 0),
    Length         DECIMAL(10,2) CHECK (Length > 0),
    Width          DECIMAL(10,2) CHECK (Width > 0),
    Height         DECIMAL(10,2) CHECK (Height > 0),
    Declared_value DECIMAL(12,2),
    Fragile_flag   BOOLEAN,
    FOREIGN KEY (Shipment_id) REFERENCES Shipment(Shipment_id)
);
```

### Layer D — Routing & Events

```sql
-- ─────────────────────────────────────────────
-- TABLE 9: Route
-- ─────────────────────────────────────────────
CREATE TABLE Route (
    Route_id                  INT PRIMARY KEY AUTO_INCREMENT,
    Source_warehouse_id       INT,
    Destination_warehouse_id  INT,
    Distance_km               DECIMAL(10,2) CHECK (Distance_km > 0),
    Estimated_time_hours      DECIMAL(6,2),
    FOREIGN KEY (Source_warehouse_id)      REFERENCES Warehouse(Warehouse_id),
    FOREIGN KEY (Destination_warehouse_id) REFERENCES Warehouse(Warehouse_id)
);

-- ─────────────────────────────────────────────
-- TABLE 10: Shipment_Assignment (Bridge Table)
-- ─────────────────────────────────────────────
CREATE TABLE Shipment_Assignment (
    Assignment_id  INT PRIMARY KEY AUTO_INCREMENT,
    Shipment_id    INT,
    Driver_id      INT,
    Route_id       INT,
    Assigned_date  TIMESTAMP,
    FOREIGN KEY (Shipment_id) REFERENCES Shipment(Shipment_id),
    FOREIGN KEY (Driver_id)   REFERENCES Driver(Driver_id),
    FOREIGN KEY (Route_id)    REFERENCES Route(Route_id)
);

-- ─────────────────────────────────────────────
-- TABLE 11: Shipment_Tracking
-- ─────────────────────────────────────────────
CREATE TABLE Shipment_Tracking (
    Tracking_id      INT PRIMARY KEY AUTO_INCREMENT,
    Shipment_id      INT,
    Warehouse_id     INT,
    Status           VARCHAR(50),
    Location_Remarks TEXT,
    Updated_at       TIMESTAMP,
    FOREIGN KEY (Shipment_id)  REFERENCES Shipment(Shipment_id),
    FOREIGN KEY (Warehouse_id) REFERENCES Warehouse(Warehouse_id)
);

-- ─────────────────────────────────────────────
-- TABLE 12: Delivery_Attempt
-- ─────────────────────────────────────────────
CREATE TABLE Delivery_Attempt (
    Attempt_id   INT PRIMARY KEY AUTO_INCREMENT,
    Shipment_id  INT,
    Driver_id    INT,
    Attempt_date TIMESTAMP,
    Status       VARCHAR(20) CHECK (Status IN ('Success', 'Failed')),
    Reason       TEXT,       -- Nullable: NULL if delivery succeeded
    FOREIGN KEY (Shipment_id) REFERENCES Shipment(Shipment_id),
    FOREIGN KEY (Driver_id)   REFERENCES Driver(Driver_id)
);
```

### Layer E — Financial & Quality Assurance

```sql
-- ─────────────────────────────────────────────
-- TABLE 13: Payment
-- ─────────────────────────────────────────────
CREATE TABLE Payment (
    Payment_id     INT PRIMARY KEY AUTO_INCREMENT,
    Shipment_id    INT,
    Amount         DECIMAL(12,2) CHECK (Amount >= 0),
    Payment_method VARCHAR(50),
    Status         VARCHAR(20) CHECK (Status IN ('Pending', 'Success', 'Failed', 'Refunded')),
    Payment_date   TIMESTAMP,   -- Nullable
    FOREIGN KEY (Shipment_id) REFERENCES Shipment(Shipment_id)
);

-- ─────────────────────────────────────────────
-- TABLE 14: Compensation
-- ─────────────────────────────────────────────
CREATE TABLE Compensation (
    Compensation_id  INT PRIMARY KEY AUTO_INCREMENT,
    Shipment_id      INT,
    Reason_category  VARCHAR(100),
    Description      TEXT,
    Amount           DECIMAL(12,2) CHECK (Amount >= 0),
    Status           VARCHAR(50),
    FOREIGN KEY (Shipment_id) REFERENCES Shipment(Shipment_id)
);

-- ─────────────────────────────────────────────
-- TABLE 15: Feedback
-- ─────────────────────────────────────────────
CREATE TABLE Feedback (
    Feedback_id  INT PRIMARY KEY AUTO_INCREMENT,
    Shipment_id  INT UNIQUE,    -- UNIQUE enforces 1:1 with Shipment
    Rating       INT CHECK (Rating BETWEEN 1 AND 5),
    Feedback     TEXT,
    FOREIGN KEY (Shipment_id) REFERENCES Shipment(Shipment_id)
);
```

### Index Definitions

```sql
CREATE INDEX idx_shipment_status_date  ON Shipment(Status, Expected_delivery_date);
CREATE INDEX idx_tracking_shipment     ON Shipment_Tracking(Shipment_id);
CREATE INDEX idx_tracking_warehouse    ON Shipment_Tracking(Warehouse_id);
CREATE INDEX idx_attempt_driver        ON Delivery_Attempt(Driver_id);
CREATE INDEX idx_attempt_status_date   ON Delivery_Attempt(Status, Attempt_date);
CREATE INDEX idx_payment_shipment      ON Payment(Shipment_id);
CREATE INDEX idx_shipment_category     ON Shipment(Category_id);
```

---

## §13 — Requirements Traceability — Does Our Schema Cover Everything?

This is how examiners verify your design is **complete** — every business requirement maps to actual tables.

| Business Requirement | Tables That Fulfil It | ✅ |
|---|---|---|
| Store customer details, addresses, warehouses | Customer, Address, Warehouse | ✅ |
| Manage shipment creation with package details | Shipment, Package, Shipment_Category | ✅ |
| Assign routes and delivery schedules | Route, Shipment_Assignment | ✅ |
| Track shipment status and warehouse transfers | Shipment_Tracking | ✅ |
| Record delivery attempts and failed deliveries | Delivery_Attempt | ✅ |
| Manage driver and vehicle information | Driver | ✅ |
| Handle payments, refunds, and compensation | Payment, Compensation | ✅ |
| Collect customer feedback | Feedback | ✅ |
| Supplier management | Supplier | ✅ |

> **Viva Tip:** If asked "Is there anything your schema can't handle?", answer honestly: "Our current schema doesn't track real-time GPS coordinates, doesn't manage customer login/authentication, and doesn't handle multi-currency payments. These could be added as future extensions."

---

## §14 — Frequent Queries — SQL Walkthrough

### Query 1: Shipments Breaching SLA (Past Expected Delivery Date)

```sql
SELECT * 
FROM Shipment 
WHERE Status <> 'Delivered' 
  AND Expected_delivery_date < CURRENT_DATE;
```

**Plain English:** "Find all shipments that haven't been delivered yet but were supposed to be delivered by now."

**Index used:** `idx_shipment_status_date` — composite index on (Status, Expected_delivery_date) avoids a full table scan.

---

### Query 2: All Packages at a Specific Warehouse

```sql
SELECT Shipment_id 
FROM Shipment_Tracking 
WHERE Warehouse_id = 10;
```

**Plain English:** "Show me all shipments currently logged at warehouse #10."

**Index used:** `idx_tracking_warehouse`

---

### Query 3: Failed Deliveries in the Last 30 Days

```sql
SELECT * 
FROM Delivery_Attempt 
WHERE Status = 'Failed' 
  AND Attempt_date >= CURRENT_DATE - INTERVAL 30 DAY;
```

**Plain English:** "List every delivery attempt that failed in the past month."

**Index used:** `idx_attempt_status_date`

---

### Query 4: Driver Performance (Success Rate)

```sql
SELECT 
    d.Driver_id,
    d.Name,
    COUNT(*) AS total_attempts,
    SUM(CASE WHEN da.Status = 'Success' THEN 1 ELSE 0 END) AS successful,
    ROUND(
        SUM(CASE WHEN da.Status = 'Success' THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 
        2
    ) AS success_rate_pct
FROM Driver d
JOIN Delivery_Attempt da ON d.Driver_id = da.Driver_id
GROUP BY d.Driver_id, d.Name
ORDER BY success_rate_pct DESC;
```

**Plain English:** "For each driver, what's their delivery success percentage?"

**Concepts used:** JOIN, GROUP BY, aggregate functions (COUNT, SUM), CASE WHEN, ROUND.

---

### Query 5: Revenue by Shipment Category

```sql
SELECT 
    sc.Category_name,
    COUNT(s.Shipment_id) AS total_shipments,
    SUM(p.Amount) AS total_revenue
FROM Shipment_Category sc
JOIN Shipment s ON sc.Category_id = s.Category_id
JOIN Payment p  ON s.Shipment_id = p.Shipment_id
WHERE p.Status = 'Success'
GROUP BY sc.Category_name
ORDER BY total_revenue DESC;
```

**Plain English:** "How much revenue did each shipment category generate (counting only successful payments)?"

**Concepts used:** Two JOINs, WHERE filter, GROUP BY, aggregate functions.

---

### Query 6: Average Transit Time by City Pair

```sql
SELECT 
    a1.City AS pickup_city,
    a2.City AS delivery_city,
    ROUND(AVG(DATEDIFF(s.Actual_delivery_date, s.Dispatch_date)), 1) AS avg_days
FROM Shipment s
JOIN Address a1 ON s.Pickup_address_id = a1.Address_id
JOIN Address a2 ON s.Delivery_address_id = a2.Address_id
WHERE s.Actual_delivery_date IS NOT NULL
GROUP BY a1.City, a2.City
ORDER BY avg_days DESC;
```

**Plain English:** "What's the average number of days it takes to deliver from City A to City B?"

---

### Query 7: Track a Single Shipment's Complete Journey

```sql
SELECT 
    st.Updated_at,
    w.Warehouse_id,
    a.City AS warehouse_city,
    st.Status,
    st.Location_Remarks
FROM Shipment_Tracking st
JOIN Warehouse w ON st.Warehouse_id = w.Warehouse_id
JOIN Address a   ON w.Address_id = a.Address_id
WHERE st.Shipment_id = 101
ORDER BY st.Updated_at ASC;
```

**Plain English:** "Show me the complete tracking timeline for shipment #101 — every warehouse it passed through, in chronological order."

---

## §15 — Design Justifications — Why We Did What We Did

This section is **gold for vivas**. Examiners love asking *"Why did you design it this way?"*

### 15.1 Why a Unified Address Table?

**Decision:** One `Address` table shared by Shipments (pickup + delivery) and Warehouses, instead of separate address columns in each table.

**Why:**
- Eliminates duplication — the same address isn't stored 100 times for 100 shipments
- If a pincode changes, update it in ONE place
- Achieves 3NF — address details don't transitively depend on Shipment_id

**Trade-off:** Requires a JOIN to get full address details. But JOINs on indexed PKs are fast.

### 15.2 Why Driver + Vehicle in One Table?

**Decision:** Vehicle attributes (Vehicle_no, Vehicle_category) are inside the `Driver` table, not in a separate `Vehicle` table.

**Why:**
- Business rule: Each driver permanently operates exactly one vehicle (1:1)
- A separate Vehicle table would add an unnecessary JOIN with zero structural benefit
- If vehicles were shared/swapped between drivers (M:N), we'd need a separate table — but our business model says they're not

> **Viva Tip:** "Isn't combining Driver and Vehicle a violation of normalization?" → "No. In 3NF, Vehicle_no depends directly on Driver_id (the PK), not transitively through another non-key field. Since there's a strict 1:1 mapping dictated by our business rules, it's perfectly normalized."

### 15.3 Why Separate Payment and Compensation Tables?

**Decision:** Payment and Compensation are separate tables, not combined into a single "Financial" table.

**Why:**
- They have different lifecycles — a payment happens at order time; compensation happens after a complaint
- Different cardinalities — one payment per shipment (1:1), but potentially multiple compensations per shipment (1:N)
- Separate tables allow independent financial auditing without locking shipment records

### 15.4 Why Shipment_Tracking as an Event Log?

**Decision:** `Shipment_Tracking` stores one row per checkpoint event, not a single "current_warehouse_id" column on the Shipment table.

**Why:**
- Preserves complete history — we know every warehouse the shipment passed through and when
- Supports customer-facing tracking UIs ("Your parcel was at Mumbai Hub at 2:30 PM, Chennai Hub at 8:00 PM")
- A single column would lose historical data every time the shipment moves

### 15.5 Why Delivery_Attempt is a Separate Table?

**Decision:** Instead of `Attempt1_Status`, `Attempt2_Status`, `Attempt3_Status` columns on Shipment.

**Why:**
- Those fixed columns violate 1NF (repeating groups) and impose an artificial limit
- With a separate table, a shipment can have 1, 5, or 20 delivery attempts
- Each attempt has its own Driver, Timestamp, Status, and Reason — that's a whole entity, not just a column

### 15.6 Why UNIQUE on Feedback.Shipment_id?

**Decision:** The `UNIQUE` constraint on `Shipment_id` in the Feedback table.

**Why:** This enforces the business rule "one feedback per shipment" at the database level. Without it, a customer could submit 100 reviews for the same order, skewing ratings. The UNIQUE constraint makes Feedback ↔ Shipment a strict 1:1 relationship.

---

## §16 — Viva Q&A Bank — 30 Questions with Model Answers

### 🔵 Foundational Concepts (Easy)

---

**Q1. What is a database schema?**

A schema is the structural blueprint of a database — it defines the tables, their columns, data types, constraints, and relationships. It's like the architectural plan; the actual data (rows) is the content.

---

**Q2. What is the difference between a primary key and a foreign key?**

A **primary key** uniquely identifies every row in a table (must be unique + not null). A **foreign key** is a column that references the primary key of another table, creating a link between them. Example: `Shipment.Customer_id` is a FK that references `Customer.Customer_id` (PK).

---

**Q3. What is the difference between a candidate key and a super key?**

A **candidate key** is a *minimal* set of columns that uniquely identify a row — removing any column would lose uniqueness. A **super key** is any set of columns that uniquely identifies a row (may include unnecessary extras). Every candidate key is a super key, but not vice versa. In our Customer table: `{Email}` is a candidate key; `{Email, Name}` is a super key but not a candidate key.

---

**Q4. Why did you choose surrogate keys (auto-increment IDs) instead of natural keys?**

Natural keys like Email or Phone can change (a customer updates their email). They're also longer strings → slower to index and JOIN. Surrogate integer keys are immutable, compact, indexable, and make foreign key references simpler.

---

**Q5. What is referential integrity?**

It means every foreign key value must correspond to an existing primary key in the referenced table (or be NULL if allowed). It prevents "dangling references" — e.g., a Shipment pointing to a Customer_id that doesn't exist.

---

### 🟢 Normalization (Medium)

---

**Q6. What is normalization? Why is it needed?**

Normalization is the process of organizing tables to eliminate data redundancy and prevent anomalies (insertion, update, deletion). Without it, you'd store the same customer name 100 times across 100 shipment rows — and if the name changes, you'd need to update all 100 rows (update anomaly).

---

**Q7. Explain 1NF with an example from your project.**

1NF requires every cell to contain a single atomic value — no repeating groups. **Before 1NF:** We had columns like `Package1_Weight`, `Package2_Weight`, `Package3_Weight` in the Shipment table (repeating group, fixed limit). **After 1NF:** We extracted packages into a separate `Package` table with `Package_id` as PK and `Shipment_id` as FK, allowing unlimited packages per shipment.

---

**Q8. Explain 2NF. Does your project satisfy it?**

2NF requires 1NF + no partial dependencies (non-key attributes must depend on the *entire* primary key). Partial dependencies only occur with composite keys. Since every table in our project has a **single-column surrogate primary key**, partial dependencies are mathematically impossible. Yes, we satisfy 2NF.

---

**Q9. Explain 3NF with a concrete example from your project.**

3NF requires 2NF + no transitive dependencies (no non-key → non-key dependencies). Example: If we stored `Customer_Name` and `Customer_Email` directly in the Shipment table, then `Shipment_id → Customer_id → Customer_Name` would be a transitive dependency. We eliminated this by keeping customer data in a separate Customer table and only storing the FK (`Customer_id`) in Shipment.

---

**Q10. What are the three anomalies that normalization prevents?**

1. **Update anomaly:** Changing a customer's phone number requires updating every row where it's duplicated.
2. **Insertion anomaly:** Can't add a new warehouse without creating a fake shipment.
3. **Deletion anomaly:** Deleting the last shipment of a customer would lose the customer's data.

Our 3NF design prevents all three by isolating entities into separate tables.

---

### 🟡 Schema Design (Medium-Hard)

---

**Q11. How did you resolve the Many-to-Many relationship between Shipment and Driver?**

We created the `Shipment_Assignment` bridge table. It has its own PK (`Assignment_id`) and FKs to `Shipment`, `Driver`, and `Route`. Each row represents one assignment event. A shipment can have multiple assignments (different drivers for different legs), and a driver can be assigned to multiple shipments.

---

**Q12. Why didn't you create a separate Vehicle table?**

Because of our business rule: each driver permanently operates exactly one vehicle (strict 1:1). A separate Vehicle table would require an unnecessary JOIN on every query involving drivers. The vehicle attributes (`Vehicle_no`, `Vehicle_category`) depend directly on `Driver_id` (the PK), so there's no normalization violation.

---

**Q13. Why is Actual_delivery_date nullable in the Shipment table?**

Because when a shipment is first created or still in transit, it hasn't been delivered yet — there's no actual delivery date to record. It only gets filled in when the shipment reaches "Delivered" status. Making it NOT NULL would force us to insert a fake date.

---

**Q14. How does your Address table serve multiple purposes?**

The Address table is a **centralized location registry**. It's referenced by:
- `Shipment.Pickup_address_id` → where the parcel is picked up
- `Shipment.Delivery_address_id` → where it's delivered
- `Warehouse.Address_id` → where the warehouse is located

This avoids storing full address strings (City, State, Pincode, etc.) redundantly across multiple tables. One update to an Address row fixes it everywhere.

---

**Q15. What is the purpose of the Shipment_Tracking table? Why not just a Status column on Shipment?**

The Shipment table has a `Status` column for the *current* state. But `Shipment_Tracking` is an **event log** — it records *every* status change with a timestamp and warehouse location. This preserves complete transit history for customer tracking UIs ("Your parcel was at Mumbai at 2:30 PM, Chennai at 8:00 PM"). A single column would overwrite previous states.

---

**Q16. How do you enforce "one feedback per shipment"?**

By placing a **UNIQUE constraint** on `Feedback.Shipment_id`. This means the database will reject any attempt to insert a second feedback row for the same shipment, enforcing the 1:1 cardinality at the database level.

---

### 🔴 Advanced / Hard Questions

---

**Q17. Explain your indexing strategy. Why these specific indexes?**

We created 7 indexes targeting the most frequent and performance-critical queries:
1. `idx_shipment_status_date` — speeds up SLA breach monitoring (filtering by status + date)
2. `idx_tracking_shipment` — powers customer "Track my order" lookups
3. `idx_tracking_warehouse` — enables warehouse inventory dashboards
4. `idx_attempt_driver` — supports driver KPI analysis
5. `idx_attempt_status_date` — accelerates failed delivery exception reports
6. `idx_payment_shipment` — speeds up financial reconciliation JOINs
7. `idx_shipment_category` — enables fast category-based revenue analysis

Each index was chosen based on a real operational query that would otherwise require a full table scan on potentially millions of rows.

---

**Q18. What is a composite index? Give an example from your project.**

A composite index is built on **two or more columns**. Example: `idx_shipment_status_date ON Shipment(Status, Expected_delivery_date)`. This single index can accelerate queries that filter on `Status` alone, or on both `Status` AND `Expected_delivery_date`. The order matters — the leftmost column (`Status`) must appear in the WHERE clause for the index to be used. It follows the **leftmost prefix rule**.

---

**Q19. What are the trade-offs of adding too many indexes?**

**Benefits:** Faster reads (SELECT queries).
**Costs:**
- Slower writes (every INSERT, UPDATE, DELETE must also update all relevant indexes)
- Extra storage space
- Index maintenance overhead

We balanced this by only indexing columns used in frequent, performance-critical queries — not every column.

---

**Q20. What is the difference between DELETE CASCADE and RESTRICT?**

- **CASCADE:** When a parent row is deleted, all child rows referencing it are automatically deleted too. Example: Deleting a Shipment could cascade-delete its Packages.
- **RESTRICT:** The database blocks the deletion if any child rows exist. Example: Can't delete a Customer who still has Shipments.

In a production logistics system, RESTRICT is safer — it prevents accidental data loss.

---

**Q21. Why did you separate Payment and Compensation into different tables?**

Three reasons:
1. **Different cardinalities:** Payment is 1:1 with Shipment; Compensation is 1:N (a shipment can have multiple compensation claims — damaged goods, delayed delivery, etc.)
2. **Different lifecycles:** Payment happens at order time; compensation happens post-complaint.
3. **Independent auditing:** Financial regulators may need to audit payments and claims separately without locking shipment records.

---

**Q22. Can you write a query to find the top 3 drivers by delivery success rate?**

```sql
SELECT d.Name,
       COUNT(*) AS total,
       SUM(CASE WHEN da.Status = 'Success' THEN 1 ELSE 0 END) AS wins,
       ROUND(SUM(CASE WHEN da.Status = 'Success' THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 2) AS pct
FROM Driver d
JOIN Delivery_Attempt da ON d.Driver_id = da.Driver_id
GROUP BY d.Driver_id, d.Name
ORDER BY pct DESC
LIMIT 3;
```

---

**Q23. What would happen if you didn't normalize the Address into a separate table?**

If Address fields (City, State, Pincode, etc.) were stored directly in Shipment and Warehouse:
- The same address could be duplicated thousands of times (one per shipment)
- Changing a pincode would require updating every row → **update anomaly**
- Inconsistent spellings ("Mumbai" vs "Bombay") would creep in
- Storage waste

Our separate Address table stores each address once and links via FK.

---

**Q24. Explain the concept of functional dependency using your project.**

A **functional dependency** `X → Y` means: if you know the value of X, you can determine Y uniquely.

Examples from our project:
- `Customer_id → Name, Email, Phone_number` (knowing the customer ID determines their name, email, phone)
- `Shipment_id → Customer_id, Supplier_id, Status` (knowing the shipment ID determines who sent it, who receives it, and its current status)
- `Package_id → Weight, Length, Width, Height` (knowing the package ID determines its dimensions)

3NF requires that every non-key attribute depends *only* on the primary key and not transitively through another non-key attribute.

---

**Q25. What is the difference between HAVING and WHERE?**

- **WHERE** filters rows *before* grouping (works on individual rows)
- **HAVING** filters groups *after* GROUP BY (works on aggregated results)

Example: "Find categories with total revenue > ₹1,00,000":
```sql
SELECT sc.Category_name, SUM(p.Amount) AS revenue
FROM Shipment_Category sc
JOIN Shipment s ON sc.Category_id = s.Category_id  
JOIN Payment p ON s.Shipment_id = p.Shipment_id
WHERE p.Status = 'Success'          -- WHERE: filter individual rows
GROUP BY sc.Category_name
HAVING SUM(p.Amount) > 100000;      -- HAVING: filter groups
```

---

**Q26. What is a self-referencing foreign key? Do you use one?**

A self-referencing FK is when a table has a FK that points to its own PK. Example: an `Employee` table with `Manager_id FK → Employee(Employee_id)`.

We don't use self-referencing FKs in our schema. However, the `Route` table has two FKs to the *same* table: `Source_warehouse_id → Warehouse` and `Destination_warehouse_id → Warehouse`. This is a **multiple reference to the same table** (not self-referencing), which is a different concept but similar in that it requires table aliases in JOINs.

---

**Q27. What is a CHECK constraint? Give three examples from your project.**

A CHECK constraint is a boolean rule that every row must satisfy:
1. `Warehouse.Capacity > 0` — can't have zero or negative capacity
2. `Shipment.Expected_delivery_date >= Dispatch_date` — delivery can't be before dispatch
3. `Feedback.Rating BETWEEN 1 AND 5` — 5-star rating system, no invalid values

---

**Q28. How would you add a new feature — "Shipment Insurance" — to your schema?**

I'd create a new table:
```sql
CREATE TABLE Insurance (
    Insurance_id    INT PRIMARY KEY AUTO_INCREMENT,
    Shipment_id     INT,
    Provider        VARCHAR(100),
    Coverage_amount DECIMAL(12,2) CHECK (Coverage_amount > 0),
    Premium         DECIMAL(12,2) CHECK (Premium >= 0),
    Status          VARCHAR(20) CHECK (Status IN ('Active', 'Claimed', 'Expired')),
    FOREIGN KEY (Shipment_id) REFERENCES Shipment(Shipment_id)
);
```

This follows the same design patterns: surrogate PK, FK to Shipment, CHECK constraints, separate table to maintain 3NF.

---

**Q29. What is a transaction in DBMS? How does it apply to your project?**

A **transaction** is a sequence of operations treated as a single atomic unit — either all succeed (COMMIT) or all fail (ROLLBACK). It follows **ACID** properties:
- **Atomicity:** Either all operations complete or none
- **Consistency:** Database moves from one valid state to another
- **Isolation:** Concurrent transactions don't interfere
- **Durability:** Committed changes survive crashes

**Example in our project:** When a delivery is marked successful:
```sql
START TRANSACTION;
    UPDATE Shipment SET Status = 'Delivered', 
                        Actual_delivery_date = CURRENT_DATE 
    WHERE Shipment_id = 101;
    
    UPDATE Payment SET Status = 'Success', 
                       Payment_date = NOW() 
    WHERE Shipment_id = 101;
    
    INSERT INTO Shipment_Tracking(Shipment_id, Status, Updated_at)
    VALUES (101, 'Delivered', NOW());
COMMIT;
```

If any step fails (e.g., payment update crashes), the entire transaction rolls back — the shipment doesn't get marked as delivered with a broken payment.

---

**Q30. What is denormalization? Would you ever denormalize your schema?**

**Denormalization** is intentionally adding controlled redundancy to a normalized schema to improve read performance.

**When we might denormalize:**
- If the `Shipment_Tracking` table has billions of rows and JOINing to Warehouse → Address for the city name is too slow, we could add a `City` column directly to Shipment_Tracking (redundant, but eliminates the JOIN).
- Adding a `total_packages` counter column to Shipment to avoid `COUNT(*)` on the Package table every time.

**Trade-off:** Faster reads, but now you must keep the redundant data in sync on every INSERT/UPDATE/DELETE. Use denormalization only when you've proven (via profiling) that the JOIN is a bottleneck.

---

## Quick-Reference Cheat Sheet (Last-Minute Revision)

| Concept | One-Line Definition |
|---|---|
| **Schema** | Blueprint of tables, columns, types, constraints, relationships |
| **Entity** | Real-world thing modelled as a table |
| **Attribute** | Property of an entity, modelled as a column |
| **Primary Key** | Unique + NOT NULL identifier for each row |
| **Foreign Key** | Column referencing another table's PK |
| **Candidate Key** | Any column(s) that could be the PK |
| **1NF** | Atomic values, no repeating groups |
| **2NF** | 1NF + no partial dependencies (auto if single-column PK) |
| **3NF** | 2NF + no transitive dependencies |
| **Bridge Table** | Resolves M:N relationships (e.g., Shipment_Assignment) |
| **Index** | Data structure for fast lookups (B-Tree) |
| **Composite Index** | Index on 2+ columns |
| **Referential Integrity** | FK must match an existing PK |
| **CASCADE** | Auto-delete/update child rows when parent changes |
| **RESTRICT** | Block parent deletion if children exist |
| **CHECK** | Boolean rule each row must satisfy |
| **UNIQUE** | No duplicates in this column |
| **Transaction** | Atomic unit of work (all-or-nothing) |
| **ACID** | Atomicity, Consistency, Isolation, Durability |
| **Denormalization** | Adding controlled redundancy for speed |

---

> **Final Advice:** Don't memorise answers word-for-word. Understand the *why* behind every design decision. If you can explain the trade-offs (e.g., "We traded a JOIN for storage savings"), you'll impress any examiner. Good luck! 🎯
