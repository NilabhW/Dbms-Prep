# 🎯 DBMS Complete Exam Study Guide
## One-Stop Preparation for 25 MCQ + Conceptual Questions

> [!IMPORTANT]
> This guide is structured topic-by-topic matching your syllabus. Every section has **key definitions**, **exam traps to watch**, **comparison tables**, and **MCQ-ready facts**. Read it start to finish for complete coverage.

---

# TABLE OF CONTENTS

1. [Intro to DBMS & Relational Models](#1--intro-to-dbms--relational-models)
2. [SQL Queries Fundamentals](#2--sql-queries-fundamentals)
3. [Joins](#3--joins)
4. [Aggregate Queries](#4--aggregate-queries)
5. [Subqueries & Nested Queries](#5--subqueries--nested-queries)
6. [Window Functions & Views](#6--window-functions--views)
7. [Schema Design I — Entities, Keys, Relationships, ER Diagrams](#7--schema-design-i--fundamentals)
8. [Schema Design II — Functional Dependencies & Normalization](#8--schema-design-ii--functional-dependencies--normalization)
9. [Schema Design III — Production Schema Design](#9--schema-design-iii--production-schema-design)
10. [Indexing Fundamentals](#10--indexing-fundamentals)
11. [Transactions & ACID](#11--transactions--acid)
12. [Isolation Levels](#12--isolation-levels)
13. [Quick-Fire MCQ Traps & Exam Tips](#13--quick-fire-mcq-traps--exam-tips)

---

# 1 — Intro to DBMS & Relational Models

## What is a DBMS?

A **Database Management System (DBMS)** is software that stores, retrieves, and manages data efficiently while providing:
- **Data Independence** (physical storage changes don't affect applications)
- **Concurrent Access** (multiple users simultaneously)
- **Data Integrity** (constraints enforced automatically)
- **Security** (access controls)
- **Recovery** (from failures)

## File System vs DBMS

| Feature | File System | DBMS |
|---------|------------|------|
| Data Redundancy | High | Controlled (via normalization) |
| Data Inconsistency | Common | Prevented (via constraints) |
| Concurrent Access | Difficult | Built-in (locking, MVCC) |
| Data Integrity | Manual | Enforced (CHECK, FK, PK) |
| Recovery | No built-in | Transaction logs, WAL |
| Security | OS-level only | Fine-grained (row/column) |
| Query Language | None (manual code) | SQL |
| Data Independence | None | Logical + Physical |

> [!TIP]
> **MCQ Trap**: "File systems cannot store data" is FALSE. File systems CAN store data — they just lack integrity, concurrency, and recovery features that DBMS provides.

## Three-Level Architecture (ANSI-SPARC)

```
External Level (Views)     ← What users see
         ↓
Conceptual Level (Schema)  ← Logical structure of entire DB  
         ↓
Internal Level (Storage)   ← How data is physically stored
```

- **External Level**: User views, subsets of the database
- **Conceptual Level**: Complete logical structure (tables, constraints, relationships)
- **Internal Level**: Storage details (file organization, indexing, compression)

### Data Independence
- **Logical Data Independence**: Changes to conceptual schema don't affect external views
- **Physical Data Independence**: Changes to storage don't affect conceptual schema

> [!IMPORTANT]
> Physical data independence is **easier to achieve** than logical data independence. This is a common MCQ question.

## The Relational Model

Introduced by **Edgar F. Codd** (1970).

### Key Terminology

| Formal Term | Informal Equivalent |
|-------------|-------------------|
| Relation | Table |
| Tuple | Row / Record |
| Attribute | Column / Field |
| Domain | Set of allowed values for an attribute |
| Degree | Number of attributes (columns) |
| Cardinality | Number of tuples (rows) |
| Relation Schema | Table structure (name + attributes) |
| Relation Instance | Actual data (set of tuples at a given time) |

### Properties of Relations (Tables)

1. **No duplicate tuples** (rows are unique)
2. **Tuples are unordered** (no inherent row order)
3. **Attributes are unordered** (no inherent column order)
4. **All attribute values are atomic** (no multi-valued or composite attributes in 1NF)

> [!WARNING]
> **MCQ Trap**: "Rows in a relation have a defined order" is FALSE. Relations are SETS — there is no ordering. ORDER BY is an SQL operation, not a property of relations.

## Constraints in the Relational Model

| Constraint | Description |
|-----------|------------|
| **Domain Constraint** | Values must belong to the attribute's domain (e.g., age must be integer) |
| **Key Constraint** | Every relation must have a key (no duplicate rows) |
| **Entity Integrity** | Primary key values cannot be NULL |
| **Referential Integrity** | Foreign key values must exist in the referenced table OR be NULL |
| **NOT NULL** | Attribute must always have a value |
| **CHECK** | Custom condition must be satisfied |
| **UNIQUE** | No duplicate values (but NULLs may be allowed depending on DBMS) |

> [!IMPORTANT]
> **Entity Integrity** = PK ≠ NULL. **Referential Integrity** = FK value must exist in parent table. These are two DIFFERENT constraints — don't confuse them.

## Data Definition Language (DDL) vs Data Manipulation Language (DML)

| DDL | DML |
|-----|-----|
| CREATE, ALTER, DROP, TRUNCATE | SELECT, INSERT, UPDATE, DELETE |
| Defines structure | Manipulates data |
| Auto-committed (in most DBMS) | Can be rolled back (within transactions) |

> **TRUNCATE vs DELETE**: TRUNCATE removes ALL rows, cannot be rolled back (DDL), resets auto-increment. DELETE removes specific rows, CAN be rolled back (DML), doesn't reset auto-increment.

---

# 2 — SQL Queries Fundamentals

## SQL Query Execution Order

This is the **logical processing order** (NOT the order you write it):

```
1. FROM        ← Which tables?
2. JOIN        ← Combine tables
3. WHERE       ← Filter rows BEFORE grouping
4. GROUP BY    ← Group rows
5. HAVING      ← Filter groups AFTER grouping
6. SELECT      ← Choose columns
7. DISTINCT    ← Remove duplicates
8. ORDER BY    ← Sort results
9. LIMIT       ← Restrict number of rows
```

> [!IMPORTANT]
> **WHERE vs HAVING**: WHERE filters individual rows BEFORE grouping. HAVING filters groups AFTER GROUP BY. You CANNOT use aggregate functions in WHERE. This is a very common MCQ trap.

## Key SQL Clauses

### SELECT
```sql
SELECT column1, column2 FROM table_name;
SELECT * FROM table_name;              -- All columns
SELECT DISTINCT city FROM customers;   -- Unique values only
```

### WHERE with Operators
```sql
WHERE age > 25                    -- Comparison
WHERE name LIKE 'R%'             -- Pattern matching (% = any chars, _ = one char)
WHERE city IN ('Delhi', 'Mumbai') -- Set membership
WHERE salary BETWEEN 50000 AND 100000  -- Range (INCLUSIVE on both ends)
WHERE phone IS NULL               -- NULL check (NOT = NULL, use IS NULL)
WHERE NOT city = 'Delhi'          -- Negation
```

> [!WARNING]
> **NULL Comparisons**: `salary = NULL` returns UNKNOWN (not TRUE). Always use `IS NULL` or `IS NOT NULL`. NULL ≠ NULL in SQL. Any arithmetic with NULL produces NULL. Any comparison with NULL produces UNKNOWN.

### Three-Valued Logic (TRUE, FALSE, UNKNOWN)

| A | B | A AND B | A OR B | NOT A |
|---|---|---------|--------|-------|
| T | U | U | T | F |
| F | U | F | U | T |
| U | U | U | U | U |

WHERE clause only returns rows where condition is **TRUE** (not UNKNOWN).

## ORDER BY

```sql
ORDER BY salary DESC;             -- Descending
ORDER BY dept ASC, salary DESC;   -- Multi-column sort
ORDER BY 2;                       -- By position (2nd column in SELECT)
```

- Default order is **ASC** (ascending)
- NULLs typically sort at the end (implementation-dependent)

## LIMIT and OFFSET

```sql
SELECT * FROM employees LIMIT 10;           -- First 10 rows
SELECT * FROM employees LIMIT 10 OFFSET 20; -- Skip 20, return next 10
```

---

# 3 — Joins

## What is a Join?

A **join** combines rows from two or more tables based on a related column between them.

## Types of Joins — Complete Reference

### 1. INNER JOIN (or just JOIN)

Returns only rows that have matching values in **both** tables.

```sql
SELECT e.name, d.dept_name
FROM employees e
INNER JOIN departments d ON e.dept_id = d.dept_id;
```

- Rows without a match in EITHER table are **excluded**
- Most commonly used join

### 2. LEFT JOIN (LEFT OUTER JOIN)

Returns **all rows from the left table**, and matching rows from the right table. Non-matching right side fills with NULL.

```sql
SELECT e.name, d.dept_name
FROM employees e
LEFT JOIN departments d ON e.dept_id = d.dept_id;
```

- Every row from `employees` appears
- If no matching department, `dept_name` = NULL

### 3. RIGHT JOIN (RIGHT OUTER JOIN)

Returns **all rows from the right table**, and matching rows from the left table. Non-matching left side fills with NULL.

```sql
SELECT e.name, d.dept_name
FROM employees e
RIGHT JOIN departments d ON e.dept_id = d.dept_id;
```

### 4. FULL OUTER JOIN

Returns all rows from **both** tables. Non-matching sides fill with NULL.

```sql
SELECT e.name, d.dept_name
FROM employees e
FULL OUTER JOIN departments d ON e.dept_id = d.dept_id;
```

> [!TIP]
> MySQL doesn't support FULL OUTER JOIN directly. Use `LEFT JOIN UNION RIGHT JOIN` instead.

### 5. CROSS JOIN (Cartesian Product)

Returns **every combination** of rows from both tables. No ON clause.

```sql
SELECT * FROM colors CROSS JOIN sizes;
```

- If table A has 5 rows and table B has 3 rows → result has **15 rows** (5 × 3)
- Rarely used intentionally

### 6. SELF JOIN

A table joined with **itself**. Uses aliases to distinguish.

```sql
SELECT e.name AS employee, m.name AS manager
FROM employees e
JOIN employees m ON e.manager_id = m.emp_id;
```

### 7. NATURAL JOIN

Automatically joins on **all columns with the same name** in both tables. Dangerous — avoid in production.

```sql
SELECT * FROM employees NATURAL JOIN departments;
```

> [!WARNING]
> **MCQ Trap**: NATURAL JOIN may join on columns you don't intend if tables share column names that aren't related. Always prefer explicit JOIN...ON.

## Join Comparison Table

| Join Type | Unmatched Left | Unmatched Right | Use Case |
|-----------|---------------|----------------|----------|
| INNER | ❌ Excluded | ❌ Excluded | Only matching data |
| LEFT | ✅ Included (NULL-padded) | ❌ Excluded | All from left + matches |
| RIGHT | ❌ Excluded | ✅ Included (NULL-padded) | All from right + matches |
| FULL OUTER | ✅ Included | ✅ Included | Everything from both |
| CROSS | N/A | N/A | Cartesian product |

## ON vs WHERE in Joins

```sql
-- ON: part of the join condition (affects which rows are matched)
LEFT JOIN orders o ON c.id = o.customer_id AND o.status = 'active'

-- WHERE: filters AFTER the join is performed
LEFT JOIN orders o ON c.id = o.customer_id
WHERE o.status = 'active'
```

> [!IMPORTANT]
> For INNER JOIN, ON and WHERE produce the same result. For OUTER JOINs, they behave DIFFERENTLY:
> - Condition in **ON**: NULL-padded rows still appear
> - Condition in **WHERE**: NULL-padded rows get filtered out (effectively converting to INNER JOIN)

---

# 4 — Aggregate Queries

## Aggregate Functions

| Function | Description | NULL Handling |
|----------|------------|---------------|
| `COUNT(*)` | Counts all rows | Counts ALL rows including NULLs |
| `COUNT(column)` | Counts non-NULL values | **Ignores NULLs** |
| `COUNT(DISTINCT col)` | Counts unique non-NULL values | Ignores NULLs |
| `SUM(column)` | Sum of values | Ignores NULLs |
| `AVG(column)` | Average of values | **Ignores NULLs** (divides by non-NULL count) |
| `MIN(column)` | Minimum value | Ignores NULLs |
| `MAX(column)` | Maximum value | Ignores NULLs |

> [!WARNING]
> **Critical MCQ Trap — COUNT(*) vs COUNT(column)**:
> - `COUNT(*)` = 5 rows total
> - `COUNT(salary)` = 3 (if 2 salary values are NULL)
> - `AVG(salary)` divides by 3 (non-NULL count), NOT by 5

### Example: NULL Impact on AVG

```
salaries: 100, 200, NULL, 300, NULL
AVG(salary) = (100 + 200 + 300) / 3 = 200   ← NOT 600/5 = 120
```

## GROUP BY

Groups rows sharing the same values in specified columns, then applies aggregate functions to each group.

```sql
SELECT department, COUNT(*) AS emp_count, AVG(salary) AS avg_sal
FROM employees
GROUP BY department;
```

### GROUP BY Rules
1. Every column in SELECT must either be in GROUP BY or inside an aggregate function
2. You CANNOT use column aliases defined in SELECT inside WHERE (but CAN in ORDER BY)
3. GROUP BY can use expressions: `GROUP BY YEAR(hire_date)`

## HAVING

Filters **groups** after GROUP BY (like WHERE but for groups).

```sql
SELECT department, AVG(salary) AS avg_sal
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;     -- Can use aggregate here
```

> [!IMPORTANT]
> **WHERE vs HAVING summary**:
> | | WHERE | HAVING |
> |---|---|---|
> | Filters | Individual rows | Groups |
> | When | Before GROUP BY | After GROUP BY |
> | Aggregates | ❌ Cannot use | ✅ Can use |
> | Without GROUP BY | Always works | Only with GROUP BY |

---

# 5 — Subqueries & Nested Queries

## What is a Subquery?

A query nested inside another query. The inner query executes first, and its result is used by the outer query.

## Types of Subqueries

### 1. Scalar Subquery (Returns single value)

```sql
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```

### 2. Row Subquery (Returns single row, multiple columns)

```sql
SELECT * FROM employees
WHERE (dept_id, salary) = (SELECT dept_id, MAX(salary) FROM employees WHERE dept_id = 10);
```

### 3. Table Subquery (Returns multiple rows and columns)

```sql
SELECT * FROM employees
WHERE dept_id IN (SELECT dept_id FROM departments WHERE location = 'Delhi');
```

### 4. Correlated Subquery (References outer query)

```sql
SELECT e.name, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.dept_id = e.dept_id  -- References outer query's e.dept_id
);
```

> [!IMPORTANT]
> **Correlated vs Non-correlated**:
> - **Non-correlated**: Inner query runs ONCE, result reused
> - **Correlated**: Inner query runs ONCE PER ROW of outer query (slower!)

## Subquery Operators

### IN / NOT IN
```sql
WHERE dept_id IN (SELECT dept_id FROM departments WHERE budget > 100000)
```

> [!WARNING]
> **NOT IN with NULLs**: If the subquery returns ANY NULL value, `NOT IN` returns EMPTY result set! Use `NOT EXISTS` instead.
>
> Example: `WHERE x NOT IN (1, 2, NULL)` → no rows returned (because x != NULL is UNKNOWN)

### EXISTS / NOT EXISTS
```sql
-- Find customers who have placed at least one order
SELECT c.name FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
```

- EXISTS checks if subquery returns **any rows** (doesn't care about values)
- More efficient than IN for large datasets
- Not affected by NULL problems

### ANY / ALL
```sql
WHERE salary > ANY (SELECT salary FROM employees WHERE dept = 'Sales')
-- salary greater than the MINIMUM salary in Sales

WHERE salary > ALL (SELECT salary FROM employees WHERE dept = 'Sales')
-- salary greater than the MAXIMUM salary in Sales
```

| Operator | Meaning |
|----------|---------|
| `> ANY` | Greater than the minimum |
| `< ANY` | Less than the maximum |
| `= ANY` | Same as IN |
| `> ALL` | Greater than the maximum |
| `< ALL` | Less than the minimum |
| `<> ALL` | Same as NOT IN |

## Subqueries in Different Clauses

```sql
-- In SELECT (scalar)
SELECT name, (SELECT COUNT(*) FROM orders o WHERE o.cust_id = c.id) AS order_count
FROM customers c;

-- In FROM (derived table / inline view)
SELECT dept, avg_sal FROM (
    SELECT department AS dept, AVG(salary) AS avg_sal
    FROM employees GROUP BY department
) AS dept_averages
WHERE avg_sal > 50000;

-- In WHERE
WHERE salary > (SELECT AVG(salary) FROM employees);

-- In HAVING
HAVING COUNT(*) > (SELECT AVG(emp_count) FROM dept_counts);
```

---

# 6 — Window Functions & Views

## Window Functions

Window functions perform calculations across a **set of rows related to the current row** WITHOUT collapsing them into a single output row (unlike GROUP BY).

### Syntax

```sql
function_name(column) OVER (
    [PARTITION BY column_list]
    [ORDER BY column_list]
    [ROWS/RANGE frame_spec]
)
```

### Key Difference from GROUP BY

| | GROUP BY + Aggregate | Window Function |
|---|---|---|
| Rows returned | One per group | ALL original rows |
| Collapse | Yes | No |
| Can access individual row data | No | Yes |

## Ranking Functions

### ROW_NUMBER()
Assigns a **unique sequential** number to each row. No ties — always different numbers.

```sql
SELECT name, salary,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num
FROM employees;
-- Result: 1, 2, 3, 4, 5 (always unique)
```

### RANK()
Assigns rank with **gaps** for ties.

```sql
SELECT name, salary,
    RANK() OVER (ORDER BY salary DESC) AS rnk
FROM employees;
-- If two people tie for 2nd: 1, 2, 2, 4, 5 (skips 3)
```

### DENSE_RANK()
Assigns rank **without gaps** for ties.

```sql
SELECT name, salary,
    DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rnk
FROM employees;
-- If two people tie for 2nd: 1, 2, 2, 3, 4 (no gap)
```

### Ranking Comparison (Critical for MCQ!)

| Salary | ROW_NUMBER | RANK | DENSE_RANK |
|--------|-----------|------|------------|
| 90000 | 1 | 1 | 1 |
| 80000 | 2 | 2 | 2 |
| 80000 | 3 | 2 | 2 |
| 70000 | 4 | **4** | **3** |
| 60000 | 5 | 5 | 4 |

> [!IMPORTANT]
> **RANK vs DENSE_RANK**: After a tie, RANK skips numbers (2,2,**4**), DENSE_RANK doesn't (2,2,**3**). This is the #1 most asked MCQ on window functions.

### NTILE(n)
Divides rows into `n` roughly equal groups.

```sql
SELECT name, salary,
    NTILE(4) OVER (ORDER BY salary DESC) AS quartile
FROM employees;
-- Divides into 4 groups: 1, 1, 2, 2, 3, 3, 4, 4
```

## Aggregate Window Functions

```sql
SELECT name, department, salary,
    SUM(salary) OVER (PARTITION BY department) AS dept_total,
    AVG(salary) OVER (PARTITION BY department) AS dept_avg,
    COUNT(*) OVER (PARTITION BY department) AS dept_count,
    MAX(salary) OVER () AS overall_max  -- empty OVER = entire table
FROM employees;
```

## Value Functions

### LAG() and LEAD()

```sql
SELECT name, salary,
    LAG(salary, 1) OVER (ORDER BY hire_date) AS prev_salary,   -- Previous row's value
    LEAD(salary, 1) OVER (ORDER BY hire_date) AS next_salary   -- Next row's value
FROM employees;
```

- `LAG(col, n, default)` — value from n rows BEFORE
- `LEAD(col, n, default)` — value from n rows AFTER
- default is returned for first/last rows (NULL if not specified)

### FIRST_VALUE() and LAST_VALUE()

```sql
SELECT name, salary,
    FIRST_VALUE(name) OVER (PARTITION BY dept ORDER BY salary DESC) AS highest_paid
FROM employees;
```

## Window Frame (ROWS BETWEEN)

```sql
-- Running total
SUM(salary) OVER (ORDER BY hire_date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)

-- Moving average (3-row window)
AVG(salary) OVER (ORDER BY hire_date ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING)
```

| Frame | Meaning |
|-------|---------|
| `UNBOUNDED PRECEDING` | From the first row of partition |
| `n PRECEDING` | n rows before current |
| `CURRENT ROW` | The current row |
| `n FOLLOWING` | n rows after current |
| `UNBOUNDED FOLLOWING` | To the last row of partition |

> [!TIP]
> Default frame when ORDER BY is specified: `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` (running aggregate). Without ORDER BY: entire partition.

---

## Views

### What is a View?

A **view** is a **virtual table** defined by a stored SELECT query. It does NOT store data — it re-executes the query every time.

```sql
CREATE VIEW high_earners AS
SELECT name, salary, department
FROM employees
WHERE salary > 100000;

-- Use like a regular table
SELECT * FROM high_earners WHERE department = 'Engineering';
```

### View vs Table

| Feature | Table | View |
|---------|-------|------|
| Stores data | ✅ Yes | ❌ No (virtual) |
| Takes disk space | ✅ Yes | ❌ No |
| Can INSERT/UPDATE | ✅ Always | ⚠️ Only simple views |
| Performance | Direct access | Re-executes query |
| Purpose | Store data | Simplify queries, security |

### Updatable Views

A view is updatable if:
- Based on a **single table**
- No **GROUP BY**, **HAVING**, **DISTINCT**, **aggregate functions**
- No **subqueries** in SELECT
- No **UNION**, **INTERSECT**, **EXCEPT**
- Includes all NOT NULL columns without defaults

### Materialized Views

Unlike regular views, **materialized views** store the query result physically. Must be **refreshed** to see new data.

```sql
CREATE MATERIALIZED VIEW monthly_sales AS
SELECT month, SUM(amount) FROM sales GROUP BY month;

-- Refresh
REFRESH MATERIALIZED VIEW monthly_sales;
```

> [!IMPORTANT]
> **Regular View** = virtual, always up-to-date, no storage cost. **Materialized View** = physical copy, faster reads, needs refresh. MCQ will test this distinction.

---

# 7 — Schema Design I — Fundamentals

*Based on your instructor's HackMD Schema Design I lecture notes*

## Why Schema Design Matters

**Schema Design** = organizing data into structured relational models that accurately represent a business system.

Problems of poor schema design:
1. **Data Redundancy** — same info stored repeatedly
2. **Update Inconsistency** — changing one fact requires updating many rows
3. **Scalability Problems** — storage waste, harder maintenance
4. **Maintenance Problems** — simple changes affect millions of records

> **Key Principle**: "Bad schema design eventually destroys applications."

## Entities and Entity Sets

| Concept | Definition | Example |
|---------|-----------|---------|
| **Entity** | A distinguishable real-world object about which information is stored | A specific customer "Rahul" |
| **Entity Set** | A collection of similar entities | All Customers |
| **Strong Entity** | Can be uniquely identified independently | Customer (has customer_id) |
| **Weak Entity** | Depends on another entity for identification | OrderItem (needs order_id + menu_item_id) |

> **How to identify entities**: Entities are usually **nouns** in business requirements. Actions/verbs usually become relationships or processes.

## Attribute Types

| Type | Description | Example |
|------|------------|---------|
| **Simple** | Cannot be divided further | email, rating, price |
| **Composite** | Can be broken into components | address → street, city, state, pincode |
| **Single-Valued** | One value per entity | date_of_birth |
| **Multi-Valued** | Multiple values per entity | cuisines (Indian, Chinese, Italian) |
| **Derived** | Computed from existing data | age (from date_of_birth) |

> **Key Principle**: "Store stable facts. Compute changing values." Don't store `age` — store `date_of_birth`.

### Common Attribute Design Mistakes
- ❌ Storing everything in one column: `full_address` instead of `street, city, state, pincode`
- ❌ Storing multi-valued data as CSV: `"Indian,Chinese,Italian"` → use a separate table
- ❌ Storing derived data: `age`, `total_orders`, `average_rating`
- ❌ Adding attributes without business justification

## Keys

| Key Type | Definition | Example |
|----------|-----------|---------|
| **Super Key** | Any set of attributes that uniquely identifies a record | {customer_id}, {email}, {customer_id, email} |
| **Candidate Key** | A **minimal** super key (no attribute can be removed) | {customer_id}, {email}, {phone} |
| **Primary Key** | The candidate key chosen to identify records | customer_id |
| **Alternate Key** | Candidate keys NOT selected as primary key | email, phone (if PK is customer_id) |
| **Composite Key** | A key formed by multiple attributes | (order_id, menu_item_id) |
| **Foreign Key** | References the primary key of another table | orders.customer_id → customers.customer_id |

> [!IMPORTANT]
> **Super Key vs Candidate Key**: Every candidate key IS a super key, but NOT every super key is a candidate key. Candidate keys are **minimal** — remove any attribute and it stops being unique.
>
> Example: {customer_id, email} is a super key but NOT a candidate key (customer_id alone is sufficient).

### Characteristics of a Good Primary Key
- Unique
- Stable (doesn't change)
- Non-null
- Minimal

### Referential Integrity
Foreign key values must either:
- Exist in the referenced table, OR
- Be NULL (if the FK column allows NULLs)

## Relationships

| Type | Description | Example |
|------|------------|---------|
| **One-to-One (1:1)** | Each instance maps to exactly one of the other | Order ↔ Payment |
| **One-to-Many (1:M)** | One instance maps to many of the other | Customer → Orders |
| **Many-to-Many (M:N)** | Multiple instances on both sides | Orders ↔ MenuItems |

### Cardinality vs Participation

| Concept | Question Answered | Example |
|---------|------------------|---------|
| **Cardinality** | How many? | 1:1, 1:M, M:N |
| **Participation** | Mandatory or optional? | Total or Partial |

- **Total Participation**: Every entity MUST participate (e.g., every Order must belong to a Customer)
- **Partial Participation**: Optional (e.g., a Delivery Partner may have no assigned orders)

### Resolving Many-to-Many: Junction Tables

**Problem**: Can't directly represent M:N in relational model.

**Solution**: Create a junction (bridge/associative) table.

```
Orders ←→ MenuItems (M:N)
       ↓
OrderItems(order_id, menu_item_id, quantity, price_at_purchase)
```

> **Key Principle**: "Relationships are stored as rows, not as repeated columns."

## ER Diagrams

| Component | Representation |
|-----------|---------------|
| Entity | Rectangle |
| Weak Entity | Double-bordered Rectangle |
| Attribute | Oval |
| Key Attribute | Underlined Oval |
| Multi-valued Attribute | Double-bordered Oval |
| Derived Attribute | Dashed Oval |
| Relationship | Diamond |
| Weak Relationship | Double-bordered Diamond |
| Total Participation | Double Line |
| Partial Participation | Single Line |

---

# 8 — Schema Design II — Functional Dependencies & Normalization

*Based on your instructor's HackMD Schema Design II lecture notes*

## Anomalies — Why Normalization Exists

| Anomaly | Problem | Example |
|---------|---------|---------|
| **Update Anomaly** | One logical update requires changes in multiple rows | Restaurant changes phone → update every order row |
| **Insertion Anomaly** | Cannot insert certain info without unrelated info | Can't add new restaurant until it has an order |
| **Deletion Anomaly** | Deleting one piece of info accidentally removes other info | Deleting last order loses restaurant info |

## Functional Dependencies (FDs)

### Definition
A **Functional Dependency** X → Y means: knowing X **uniquely determines** Y.

- **X** = Determinant (left side)
- **Y** = Dependent (right side)

### Types of FDs

| Type | Definition | Example |
|------|-----------|---------|
| **Trivial** | Y is a subset of X | (customer_id, name) → name |
| **Non-trivial** | Y is NOT a subset of X | customer_id → customer_phone |
| **Composite** | Multiple attributes together determine another | (order_id, menu_item_id) → quantity |

> **Key Insight**: Functional Dependencies reveal how information **naturally belongs together**.

## Attribute Closure (X⁺)

The **closure** of attribute set X is the set of ALL attributes that can be functionally determined from X.

### Algorithm

```
Start: X⁺ = {X}
Repeat: For each FD A → B, if A ⊆ X⁺, add B to X⁺
Stop: When no new attributes can be added
```

### Example

Given FDs: A → B, B → C, C → D

```
A⁺ = {A}
     → A → B: {A, B}
     → B → C: {A, B, C}
     → C → D: {A, B, C, D}
```

### Using Closure to Find Keys

- If X⁺ = all attributes of the relation → X is a **Super Key**
- If X is minimal (can't remove any attribute) → X is a **Candidate Key**

## Normal Forms

### 1NF (First Normal Form)

**Rule**: Every attribute must contain **atomic** (indivisible) values. No repeating groups.

| Violation | Fix |
|-----------|-----|
| `ordered_items = "Pizza,Burger,Coke"` | Separate table: OrderItems |
| `item1, item2, item3` columns | Single `item` column with multiple rows |
| JSON arrays as relational data | Separate table |

> **Mantra**: "One cell = one value"

### 2NF (Second Normal Form)

**Rule**: Must be in 1NF + no **partial dependency** (non-prime attribute depends on only PART of composite candidate key).

> 2NF is only relevant when you have **composite candidate keys**.

**Partial Dependency Example**:
```
OrderDetails(order_id, menu_item_id, order_date, menu_item_name, quantity)
Candidate Key: (order_id, menu_item_id)

menu_item_id → menu_item_name    ← PARTIAL dependency (depends on part of key)
(order_id, menu_item_id) → quantity  ← Full dependency (OK)
```

**Fix**: Split into separate tables where each non-key attribute depends on the **whole** key.

### 3NF (Third Normal Form)

**Rule**: Must be in 2NF + no **transitive dependency** (non-prime attribute depends on another non-prime attribute).

**Transitive Dependency Example**:
```
Orders(order_id, customer_id, customer_name, customer_phone)

order_id → customer_id → customer_name
```

`customer_name` depends on `customer_id`, which depends on `order_id`. This is transitive.

**Fix**: Move `customer_name` and `customer_phone` to a separate `Customers` table.

> **The 3NF Mantra**: "Every non-key attribute must depend on **the key**, **the whole key**, and **nothing but the key**, so help me Codd."

### BCNF (Boyce-Codd Normal Form)

**Rule**: For every non-trivial FD X → Y, **X must be a super key**.

> "Every determinant must be a super key."

BCNF is **stricter** than 3NF. A relation can be in 3NF but not BCNF.

**BCNF Violation Example**:
```
RestaurantAssignments(restaurant_id, delivery_zone, delivery_partner)

restaurant_id → delivery_zone
delivery_zone → delivery_partner   ← delivery_zone is NOT a super key!
```

**Fix**: Split into `RestaurantZones(restaurant_id, delivery_zone)` and `ZonePartners(delivery_zone, delivery_partner)`

### Normal Forms Comparison

| NF | Removes | Key Rule |
|----|---------|----------|
| **1NF** | Non-atomic values | All values must be atomic |
| **2NF** | Partial Dependencies | No partial dependency on composite key |
| **3NF** | Transitive Dependencies | Non-key → non-key dependency eliminated |
| **BCNF** | All non-superkey determinants | Every determinant must be a super key |

> [!WARNING]
> **3NF vs BCNF**: 3NF allows non-key determinants IF the dependent attribute is a prime attribute (part of some candidate key). BCNF does NOT allow this exception. In practice, most 3NF schemas are also BCNF.

## Decomposition

### Lossless Decomposition
The original relation can be **reconstructed perfectly** by JOINing the decomposed tables. No information lost, no spurious tuples created.

**Test**: Decomposition of R into R1 and R2 is lossless if:
```
R1 ∩ R2 → R1   OR   R1 ∩ R2 → R2
```
(The common attributes must be a super key of at least one decomposed relation)

### Dependency Preservation
All original FDs can still be **enforced** using only the decomposed tables (without needing to JOIN them back).

> [!IMPORTANT]
> BCNF decomposition is always **lossless** but may NOT preserve all dependencies. 3NF decomposition can always be both lossless AND dependency-preserving.

---

# 9 — Schema Design III — Production Schema Design

*Based on your instructor's HackMD Schema Design III lecture notes (StreamFlix case study)*

## The Engineering Mindset

> "Schema design starts with business understanding, NOT with CREATE TABLE."

### Schema Design Workflow
```
Business Understanding
    ↓
Business Operations / Workflows
    ↓
Data Generation (what data does each operation produce?)
    ↓
Entities
    ↓
Relationships
    ↓
Constraints
    ↓
ER Diagram
    ↓
Relational Schema
```

## Key Concepts from the StreamFlix Case Study

### 1. Templates vs Instances
- **Subscription Plan** = template (offering by company)
- **Subscription** = instance (user's actual purchase)
- Don't confuse the catalog item with the transaction

### 2. Entity vs Attribute Decision
Ask: Does this concept...
- Participate in multiple relationships?
- Have its own attributes?
- Need independent querying?
- Grow independently?

If YES → it's an **entity** (separate table).
If NO → it's an **attribute** (column in another table).

**Example**: Should `Genre` be entity or attribute?
- If stored as `"Action,Drama"` → attribute (violates 1NF)
- If genres need independent tracking, many-to-many with content → **entity**

### 3. Hierarchical Dependencies
```
Series → Season → Episode
```
- Series = strong entity
- Season = weak entity (depends on series)
- Episode = weak entity (depends on season)

### 4. Data Growth Patterns

| Growth | Examples |
|--------|---------|
| **Slow** | SubscriptionPlans, Genres, Languages |
| **Moderate** | Users, Content |
| **Explosive** | StreamingSessions, ViewingHistory, Ratings |

Understanding growth affects indexing, partitioning, and archival decisions.

### 5. Common Beginner Mistakes
1. **Thinking in tables too early** — understand workflows first
2. **Ignoring temporal data** — subscriptions, sessions, payments change over time
3. **Confusing UI with schema** — what the UI shows ≠ how data should be stored
4. **Missing hidden relationships** — many-to-many, weak entities, junction tables

> **Golden Lines from your instructor**:
> - "Databases do not store tables. They store business reality."
> - "If you understand the workflows, the schema starts revealing itself."
> - "Good schema designers think about operations first. Tables come later."

---

# 10 — Indexing Fundamentals

## What is an Index?

An **index** is a data structure that improves the speed of data retrieval operations on a table at the cost of additional storage and slower writes.

**Analogy**: Like a book's index — instead of reading every page, look up the keyword and go directly to the right page.

## Without Index vs With Index

| | Without Index | With Index |
|---|---|---|
| Search | **Full table scan** (O(n)) | **Index lookup** (O(log n) for B-Tree) |
| INSERT | Fast | Slightly slower (must update index) |
| UPDATE | Fast | Slower if indexed column changes |
| DELETE | Fast | Slower (must update index) |
| Storage | Base only | Base + index structure |

## Types of Indexes

### 1. Primary Index (Clustered Index)
- **Physically reorders** the table data based on the indexed column
- Only **ONE** clustered index per table (because data can only be physically sorted one way)
- Usually created automatically on the **primary key**
- Faster for range queries

### 2. Secondary Index (Non-Clustered Index)
- Creates a **separate structure** with pointers to actual data
- **Multiple** secondary indexes per table
- Contains: index key + pointer to row (row ID or PK value)

### 3. Dense vs Sparse Index

| Dense Index | Sparse Index |
|-------------|-------------|
| Entry for **every** record | Entry for **some** records (e.g., per data block) |
| Faster lookups | Less storage, slower lookups |
| More storage | Requires data to be sorted on index key |

### 4. Composite Index (Multi-Column)
```sql
CREATE INDEX idx_name_dept ON employees(last_name, department);
```

> [!IMPORTANT]
> **Leftmost Prefix Rule**: A composite index on (A, B, C) can be used for queries on:
> - (A) ✅
> - (A, B) ✅
> - (A, B, C) ✅
> - (B) ❌ (doesn't start with leftmost column)
> - (B, C) ❌
> - (A, C) ⚠️ (uses A, skips B — partial use)

### 5. Unique Index
- Ensures all values in the indexed column(s) are unique
- Automatically created for PRIMARY KEY and UNIQUE constraints

### 6. Covering Index
An index that contains **all columns** needed to answer a query. The database doesn't need to access the actual table data ("index-only scan").

## B-Tree Index (Most Common)

```
              [50]
            /      \
       [20,35]    [65,80]
      /  |  \    /  |   \
   [10] [25] [40] [55] [70] [90]
```

- **Balanced** — all leaf nodes at same depth
- **O(log n)** search time
- Good for: `=`, `<`, `>`, `<=`, `>=`, `BETWEEN`, `LIKE 'abc%'`
- **NOT good for**: `LIKE '%abc'` (leading wildcard)

## Hash Index

- Uses hash function to map keys to locations
- **O(1)** for exact match lookups
- Good for: `=` (equality only)
- **NOT good for**: range queries, ordering, `<`, `>`, `BETWEEN`

## B-Tree vs Hash Index

| Feature | B-Tree | Hash |
|---------|--------|------|
| Equality (=) | ✅ | ✅ (faster) |
| Range (<, >, BETWEEN) | ✅ | ❌ |
| ORDER BY | ✅ | ❌ |
| LIKE 'abc%' | ✅ | ❌ |
| LIKE '%abc' | ❌ | ❌ |
| Space | More | Less |

## When to Create Indexes

✅ **Create when**:
- Column frequently appears in WHERE clauses
- Column used in JOIN conditions
- Column used in ORDER BY
- Column has high cardinality (many distinct values)
- Table is large and reads dominate writes

❌ **Avoid when**:
- Table is small
- Column has low cardinality (e.g., boolean, gender)
- Table has heavy INSERT/UPDATE/DELETE workload
- Column rarely used in queries

> [!WARNING]
> **MCQ Trap**: "Indexes always improve performance" is FALSE. Indexes speed up reads but slow down writes. Too many indexes = slower INSERT/UPDATE/DELETE operations.

## Index and Query Optimization

```sql
-- Uses index on (last_name)
SELECT * FROM employees WHERE last_name = 'Smith';

-- CANNOT use index (leading wildcard)
SELECT * FROM employees WHERE last_name LIKE '%Smith';

-- CANNOT use index (function on indexed column)
SELECT * FROM employees WHERE UPPER(last_name) = 'SMITH';

-- Fix: functional index or rewrite query
```

---

# 11 — Transactions & ACID

## What is a Transaction?

A **transaction** is a logical unit of work that contains one or more SQL operations. It either **completes entirely** or **has no effect at all**.

```sql
BEGIN TRANSACTION;
    UPDATE accounts SET balance = balance - 500 WHERE id = 1;
    UPDATE accounts SET balance = balance + 500 WHERE id = 2;
COMMIT;
-- If anything fails → ROLLBACK (undo everything)
```

## ACID Properties

### A — Atomicity ("All or Nothing")

Either ALL operations in a transaction complete successfully, or NONE of them take effect.

**Example**: Bank transfer — debit from A AND credit to B must both happen. If credit fails, debit must be rolled back.

**Mechanism**: Transaction log / undo log

### C — Consistency ("Valid State to Valid State")

A transaction brings the database from one **valid state** to another valid state. All integrity constraints, rules, and cascades are satisfied before and after.

**Example**: If a constraint says `balance >= 0`, a transaction that would make balance negative will be rejected.

### I — Isolation ("Concurrent ≈ Sequential")

Concurrent transactions execute as if they were running **sequentially** (serially). One transaction shouldn't see the intermediate, uncommitted changes of another.

**Mechanism**: Locks, MVCC (Multi-Version Concurrency Control)

### D — Durability ("Permanent After Commit")

Once a transaction is **committed**, its changes are permanent — even if the system crashes immediately after.

**Mechanism**: Write-Ahead Logging (WAL) — changes written to log BEFORE being applied to database

> [!IMPORTANT]
> ACID Mnemonics for MCQ:
> - **A**tomicity = All or nothing
> - **C**onsistency = Valid state → Valid state
> - **I**solation = Transactions don't interfere
> - **D**urability = Committed = Permanent

## Transaction States

```
Active → Partially Committed → Committed
  ↓              ↓
Failed ←─────────┘
  ↓
Aborted (Rolled Back)
```

| State | Description |
|-------|------------|
| **Active** | Transaction is executing |
| **Partially Committed** | Final statement executed, but not yet written to disk |
| **Committed** | Changes permanently saved |
| **Failed** | Error detected, cannot proceed |
| **Aborted** | Changes rolled back, DB restored to prior state |

## Transaction Control Commands

| Command | Effect |
|---------|--------|
| `BEGIN` / `START TRANSACTION` | Start a new transaction |
| `COMMIT` | Save all changes permanently |
| `ROLLBACK` | Undo all changes since BEGIN |
| `SAVEPOINT name` | Create a checkpoint within transaction |
| `ROLLBACK TO name` | Undo changes back to savepoint (not entire transaction) |

## Schedule & Serializability

### Schedule
A **schedule** is the chronological order in which operations from multiple concurrent transactions are executed.

### Serial Schedule
Transactions execute one after another — no interleaving. Always correct, but slow.

### Serializable Schedule
A non-serial schedule that produces the **same result** as some serial schedule. This is the gold standard for correctness.

### Conflict Serializability
Two operations **conflict** if they:
1. Belong to **different transactions**
2. Access the **same data item**
3. At least one is a **WRITE**

A schedule is **conflict serializable** if it can be transformed into a serial schedule by swapping **non-conflicting** adjacent operations.

**Test**: Draw a **precedence graph**. If it has **no cycles** → conflict serializable.

> [!IMPORTANT]
> **MCQ Key Points**:
> - Read-Read = NO conflict
> - Read-Write = CONFLICT
> - Write-Read = CONFLICT
> - Write-Write = CONFLICT

---

# 12 — Isolation Levels

## Concurrency Problems (Read Phenomena)

### 1. Dirty Read

Reading data written by a transaction that has **not yet committed** (and might rollback).

```
T1: UPDATE salary SET amount = 5000 WHERE id = 1;  (not committed)
T2: SELECT amount FROM salary WHERE id = 1;         → reads 5000
T1: ROLLBACK;                                       → 5000 never existed!
T2 has a dirty read.
```

### 2. Non-Repeatable Read

Reading the **same row twice** within a transaction produces **different values** because another transaction modified and committed it in between.

```
T1: SELECT salary FROM emp WHERE id = 1;  → 5000
T2: UPDATE emp SET salary = 7000 WHERE id = 1; COMMIT;
T1: SELECT salary FROM emp WHERE id = 1;  → 7000  (different!)
```

### 3. Phantom Read

A query returns **different sets of rows** when executed twice because another transaction inserted/deleted rows that match the query condition.

```
T1: SELECT * FROM emp WHERE dept = 'Sales';  → 5 rows
T2: INSERT INTO emp(dept) VALUES('Sales'); COMMIT;
T1: SELECT * FROM emp WHERE dept = 'Sales';  → 6 rows  (phantom row!)
```

> [!IMPORTANT]
> **Hierarchy of Problems** (from least to most severe protection needed):
> 1. **Dirty Read** — reading uncommitted data
> 2. **Non-Repeatable Read** — same row, different value
> 3. **Phantom Read** — different set of rows

## The Four SQL Isolation Levels

### READ UNCOMMITTED (Lowest)
- Allows dirty reads, non-repeatable reads, and phantoms
- Fastest, least safe
- Used rarely (e.g., approximate analytics where precision doesn't matter)

### READ COMMITTED
- **Prevents dirty reads** ✅
- Still allows non-repeatable reads and phantoms
- Default in PostgreSQL, Oracle, SQL Server
- Each query sees only committed data at the time that query starts

### REPEATABLE READ
- Prevents dirty reads ✅ and non-repeatable reads ✅
- Still allows phantom reads (theoretically)
- Default in MySQL (InnoDB)
- Locks read rows to prevent modification

### SERIALIZABLE (Highest)
- Prevents ALL three phenomena ✅
- Transactions behave as if executing serially
- Slowest, most restrictive
- Uses range locks or predicate locks

## Isolation Level Comparison Table (Critical for MCQ!)

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|----------------|-----------|-------------------|-------------|
| **READ UNCOMMITTED** | ⚠️ Possible | ⚠️ Possible | ⚠️ Possible |
| **READ COMMITTED** | ✅ Prevented | ⚠️ Possible | ⚠️ Possible |
| **REPEATABLE READ** | ✅ Prevented | ✅ Prevented | ⚠️ Possible |
| **SERIALIZABLE** | ✅ Prevented | ✅ Prevented | ✅ Prevented |

> [!WARNING]
> **Common MCQ Trap**: MySQL's InnoDB REPEATABLE READ actually prevents phantoms too (using gap locks/MVCC), but the SQL standard says phantoms ARE possible at REPEATABLE READ. MCQs usually follow the **SQL standard**.

## Setting Isolation Level

```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

## Concurrency Control Mechanisms

### 1. Lock-Based

| Lock Type | Also Called | Allows |
|-----------|-----------|--------|
| **Shared Lock (S)** | Read Lock | Other reads ✅, Writes ❌ |
| **Exclusive Lock (X)** | Write Lock | Other reads ❌, Writes ❌ |

**Lock Compatibility Matrix**:

| | S Lock Held | X Lock Held |
|---|---|---|
| **Request S** | ✅ Compatible | ❌ Wait |
| **Request X** | ❌ Wait | ❌ Wait |

### 2. Two-Phase Locking (2PL)

The transaction goes through two phases:
1. **Growing Phase**: Can acquire locks, cannot release any
2. **Shrinking Phase**: Can release locks, cannot acquire any

> **2PL guarantees conflict serializability** but can cause **deadlocks**.

### 3. MVCC (Multi-Version Concurrency Control)

- Maintains multiple versions of data
- Readers don't block writers, writers don't block readers
- Each transaction sees a **snapshot** of the database
- Used by PostgreSQL, MySQL InnoDB, Oracle

### Deadlock

Two or more transactions waiting for each other's locks.

```
T1: holds lock on A, waiting for lock on B
T2: holds lock on B, waiting for lock on A
→ Neither can proceed = DEADLOCK
```

**Solutions**:
- **Deadlock detection**: Find cycles in wait-for graph → abort one transaction
- **Timeout**: Abort transaction after waiting too long
- **Deadlock prevention**: Ordering of locks, wound-wait, wait-die schemes

---

# 13 — Quick-Fire MCQ Traps & Exam Tips

## Top 25 Facts to Memorize

1. **Relation = Set** → no duplicate tuples, no ordering of rows
2. **Primary Key ≠ NULL** (Entity Integrity)
3. **Foreign Key must exist in parent OR be NULL** (Referential Integrity)
4. **TRUNCATE = DDL** (auto-committed, irreversible). **DELETE = DML** (can rollback)
5. **WHERE filters rows, HAVING filters groups** — never swap them
6. **COUNT(*) counts all rows. COUNT(col) counts non-NULLs**
7. **AVG ignores NULLs** — divides by count of non-NULL values
8. **NULL = NULL → UNKNOWN** (not TRUE). Use IS NULL
9. **NOT IN with NULLs = empty result**. Use NOT EXISTS instead
10. **INNER JOIN ON vs WHERE = same result. OUTER JOIN ON vs WHERE = different!**
11. **RANK skips numbers after ties (1,2,2,4). DENSE_RANK doesn't (1,2,2,3)**
12. **ROW_NUMBER is always unique**, even with ties
13. **Views don't store data. Materialized views do.**
14. **Candidate Key = minimal super key** (can't remove any attribute)
15. **2NF = No partial dependency** (only relevant with composite keys)
16. **3NF = No transitive dependency** (non-key → non-key)
17. **BCNF = Every determinant is a super key** (stricter than 3NF)
18. **BCNF decomposition is always lossless but may NOT preserve dependencies**
19. **3NF decomposition can be BOTH lossless AND dependency-preserving**
20. **B-Tree supports range queries. Hash index does NOT**
21. **Only ONE clustered index per table. Multiple non-clustered indexes allowed**
22. **Composite index uses LEFTMOST PREFIX rule**
23. **Atomicity = all or nothing. Durability = permanent after commit**
24. **READ COMMITTED prevents only dirty reads. REPEATABLE READ also prevents non-repeatable reads**
25. **SERIALIZABLE prevents all three: dirty, non-repeatable, phantom**

## Common "Trick" MCQ Patterns

### Pattern: "Which is TRUE?"
- Watch for absolute words: "always", "never", "cannot" — these are often FALSE
- Exception: "Primary key can NEVER be NULL" is TRUE

### Pattern: "What is the output?"
- Pay attention to NULLs in calculations
- Check if it's COUNT(*) vs COUNT(column)
- Check for GROUP BY errors

### Pattern: "Which normal form?"
- Check for: Is every value atomic? (1NF)
- Any partial dependencies? (2NF violation)
- Any transitive dependencies? (3NF violation)
- Any non-superkey determinants? (BCNF violation)

### Pattern: "Which isolation level prevents X?"
- Memorize the table from Section 12
- Remember: each level ADDS protection to the previous one

### Pattern: "Which index type?"
- Range query? → B-Tree
- Exact match only? → Hash is faster
- Leading wildcard? → Neither helps

## Quick Reference: SQL Execution Order

```
F-J-W-G-H-S-D-O-L
FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT
```

Memory aid: **"Friendly Judges Will Group Hostile Suspects During Oral Litigation"**

## Quick Reference: Normal Forms Progression

```
Unnormalized → 1NF → 2NF → 3NF → BCNF
              atomic  no    no     every
              values  partial transitive  determinant
                      dep    dep    = super key
```

---

> [!TIP]
> **Study Strategy for 5 Hours**:
> - **Hour 1**: Read Sections 1-4 (DBMS basics, SQL, Joins, Aggregates)
> - **Hour 2**: Read Sections 5-6 (Subqueries, Window Functions, Views)
> - **Hour 3**: Read Sections 7-9 (All Schema Design)
> - **Hour 4**: Read Sections 10-12 (Indexing, Transactions, Isolation)
> - **Hour 5**: Review Section 13 (MCQ traps) + re-read any weak areas + practice
>
> Focus heavily on the **comparison tables** — MCQs love testing distinctions.

---

*Good luck on your exam! Remember: if you understand the "WHY" behind each concept, the MCQ answer becomes obvious.* 🎓
