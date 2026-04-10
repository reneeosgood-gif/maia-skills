---
name: code-to-visual
description: Converts raw SQL scripts and Python/Pandas code into visual component-based Matillion pipelines for refactoring legacy scripts.
---

# Code to Visual Migration Skill

This skill provides guidance for converting raw SQL scripts and Python/Pandas code into Matillion's visual, component-based pipelines. Use this when refactoring legacy scripts, improving maintainability, or enabling collaboration with less technical team members.

## Scope

**Supported Source Code:**
- SQL scripts (SELECT, CREATE TABLE AS SELECT, INSERT, MERGE)
- Python scripts with Pandas DataFrames
- PySpark DataFrame operations
- Stored procedures (with decomposition)

**Target Output:**
- Transformation pipelines (.tran.yaml) for data transformation logic
- Orchestration pipelines (.orch.yaml) for DDL and control flow

## Philosophy: Why Visual?

| Benefit | Description |
|---------|-------------|
| **Maintainability** | Visual pipelines are easier to understand, modify, and troubleshoot |
| **Collaboration** | Business analysts can review and contribute to logic |
| **Documentation** | Self-documenting flow with clear component purposes |
| **Reusability** | Components can be copied, templated, and shared |
| **Testability** | Sample data at any stage; isolate issues faster |
| **Governance** | Lineage tracking and change history built-in |

---

## Getting Started

**New to migration? Start here.** This section walks through a simple example before diving into the detailed reference tables below.

### Your First Conversion: A SQL Query to Visual Pipeline

Let's convert a common SQL pattern — selecting data, filtering, calculating, and creating a new table.

**Original SQL Script:**

```sql
CREATE OR REPLACE TABLE order_summary AS
SELECT 
    customer_id,
    COUNT(*) AS order_count,
    SUM(amount) AS total_spent
FROM orders
WHERE status = 'completed'
GROUP BY customer_id;
```

**Matillion Pipeline (4 components):**

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Table Input │───▶│   Filter    │───▶│  Aggregate  │───▶│Rewrite Table│
│   orders    │    │ status =    │    │  GROUP BY   │    │order_summary│
│             │    │ 'completed' │    │ customer_id │    │             │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

### Step-by-Step Walkthrough

**Step 1: `FROM orders` → Table Input**

| SQL Element | Matillion Setting |
|-------------|-------------------|
| `FROM orders` | Target Table: `ORDERS` |
| Selected columns | Column Names: `CUSTOMER_ID`, `AMOUNT`, `STATUS` |

**Step 2: `WHERE status = 'completed'` → Filter**

| SQL Element | Matillion Setting |
|-------------|-------------------|
| `WHERE status = 'completed'` | Column: `STATUS`, Comparator: `Is`, Value: `completed` |

**Step 3: `GROUP BY` + Aggregations → Aggregate**

| SQL Element | Matillion Setting |
|-------------|-------------------|
| `GROUP BY customer_id` | Groupings: `CUSTOMER_ID` |
| `COUNT(*)` | Aggregation: Column `CUSTOMER_ID`, Type: `Count` → outputs `count_CUSTOMER_ID` |
| `SUM(amount)` | Aggregation: Column `AMOUNT`, Type: `Sum` → outputs `sum_AMOUNT` |

Note: Matillion auto-names aggregated columns. Use a Rename component afterward if needed.

**Step 4: `CREATE OR REPLACE TABLE` → Rewrite Table**

| SQL Element | Matillion Setting |
|-------------|-------------------|
| `CREATE OR REPLACE TABLE order_summary` | Target Table: `ORDER_SUMMARY` |

### Key Differences to Remember

| Concept | Raw SQL | Matillion Visual |
|---------|---------|------------------|
| Source tables | `FROM table` | Table Input component |
| Filtering | `WHERE` clause | Filter component |
| Calculations | Inline in SELECT | Calculator component |
| Aggregations | `GROUP BY` clause | Aggregate component |
| Output | `CREATE TABLE AS` | Rewrite Table component |

### Ready for More?

Once comfortable with this pattern, use the **SQL to Visual Conversion** reference below for more complex queries.

---

## SQL to Visual Conversion

### Basic Query Patterns

| SQL Pattern | Matillion Component | Notes |
|-------------|---------------------|-------|
| `SELECT cols FROM table` | [Table Input](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-input) | Explicitly list columns (no `*`) |
| `SELECT * FROM table` | [Table Input](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-input) | List all columns explicitly |
| `WHERE condition` | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) | Extract WHERE clause to separate component |
| `SELECT DISTINCT` | [Distinct](https://docs.matillion.com/data-productivity-cloud/designer/docs/distinct) | Deduplicate after other transformations |
| `ORDER BY` | [Rank](https://docs.matillion.com/data-productivity-cloud/designer/docs/rank) | Add row numbers if ordering is needed in output |
| `LIMIT n` | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) + [Rank](https://docs.matillion.com/data-productivity-cloud/designer/docs/rank) | Rank rows, then filter WHERE rank <= n |

### Expression & Calculation Patterns

| SQL Pattern | Matillion Component | Notes |
|-------------|---------------------|-------|
| Column aliases (`col AS alias`) | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) or [Rename](https://docs.matillion.com/data-productivity-cloud/designer/docs/rename) | Calculator for expressions; Rename for simple aliases |
| `CASE WHEN ... END` | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Keep CASE expression in calculation |
| Arithmetic (`col1 + col2`) | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | One calculation per derived column |
| String functions | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | CONCAT, SUBSTR, TRIM, etc. |
| Date functions | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | DATEADD, DATEDIFF, DATE_TRUNC, etc. |
| `CAST(col AS type)` | [Convert Type](https://docs.matillion.com/data-productivity-cloud/designer/docs/convert-type) | Explicit type conversions |
| `COALESCE(col1, col2)` | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Null handling |
| Window functions | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | ROW_NUMBER, RANK, LAG, LEAD, etc. |

### Aggregation Patterns

| SQL Pattern | Matillion Component | Notes |
|-------------|---------------------|-------|
| `GROUP BY` | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Specify grouping columns |
| `SUM(col)` | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Sum aggregation type |
| `COUNT(*)` | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Count aggregation type |
| `AVG(col)` | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Average aggregation type |
| `MAX/MIN(col)` | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Max/Min aggregation type |
| `COUNT(DISTINCT col)` | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Count Distinct aggregation type |
| `HAVING condition` | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) | Filter after Aggregate component |

### Join Patterns

| SQL Pattern | Matillion Component | Notes |
|-------------|---------------------|-------|
| `INNER JOIN` | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Inner join type |
| `LEFT JOIN` | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Left join type |
| `RIGHT JOIN` | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Right join type |
| `FULL OUTER JOIN` | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Full join type |
| `CROSS JOIN` | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Cross join type |
| `UNION ALL` | [Union](https://docs.matillion.com/data-productivity-cloud/designer/docs/union) | Stack datasets vertically |
| `UNION` (distinct) | [Union](https://docs.matillion.com/data-productivity-cloud/designer/docs/union) + [Distinct](https://docs.matillion.com/data-productivity-cloud/designer/docs/distinct) | Union then deduplicate |

### DDL & Output Patterns

| SQL Pattern | Matillion Component | Notes |
|-------------|---------------------|-------|
| `CREATE TABLE AS SELECT` | [Rewrite Table](https://docs.matillion.com/data-productivity-cloud/designer/docs/rewrite-table) | Full table replacement |
| `CREATE OR REPLACE TABLE` | [Rewrite Table](https://docs.matillion.com/data-productivity-cloud/designer/docs/rewrite-table) | Full table replacement |
| `INSERT INTO table` | [Table Output](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-output) | Append rows |
| `MERGE INTO` | [Table Update](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-update) | Upsert pattern |
| `CREATE TABLE (DDL)` | [Create Table](https://docs.matillion.com/data-productivity-cloud/designer/docs/create-table-v2) (Orchestration) | Table structure only |
| `DELETE FROM` | [SQL Script](https://docs.matillion.com/data-productivity-cloud/designer/docs/sql-script) (Orchestration) | Keep as SQL for delete operations |
| `TRUNCATE TABLE` | [Truncate Table](https://docs.matillion.com/data-productivity-cloud/designer/docs/truncate-table) (Orchestration) | Clear table contents |

---

## Example: SQL to Visual Decomposition

### Original SQL
```sql
CREATE OR REPLACE TABLE analytics.customer_summary AS
SELECT 
    c.customer_id,
    c.customer_name,
    COALESCE(SUM(o.amount), 0) AS total_spend,
    COUNT(DISTINCT o.order_id) AS order_count,
    CASE 
        WHEN SUM(o.amount) > 10000 THEN 'High'
        WHEN SUM(o.amount) > 1000 THEN 'Medium'
        ELSE 'Low'
    END AS spend_tier
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_date >= DATEADD('year', -1, CURRENT_DATE())
   OR o.order_id IS NULL
GROUP BY c.customer_id, c.customer_name
HAVING COUNT(DISTINCT o.order_id) >= 0;
```

### Visual Pipeline Decomposition

```
[Table Input: Customers] ──┐
                            ├──► [Join: Left Join] ──► [Filter: Date/Null] ──► [Aggregate: Group By] ──► [Calculator: Spend Tier] ──► [Rewrite Table]
[Table Input: Orders] ─────┘
```

**Components:**
1. **Table Input: Customers** - Load customer_id, customer_name from customers table
2. **Table Input: Orders** - Load customer_id, order_id, amount, order_date from orders table
3. **Join: Left Join** - Left join on customer_id
4. **Filter: Date/Null** - Filter where order_date >= 1 year ago OR order_id IS NULL
5. **Aggregate: Group By** - Group by customer_id, customer_name; Sum amount, Count Distinct order_id
6. **Calculator: Spend Tier** - Add COALESCE for total_spend and CASE for spend_tier
7. **Rewrite Table** - Output to analytics.customer_summary

---

## Python/Pandas to Visual Conversion

### DataFrame Operations

| Pandas Pattern | Matillion Component | Notes |
|----------------|---------------------|-------|
| `pd.read_sql()` | [Table Input](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-input) | Source table extraction |
| `pd.read_csv()` | Orchestration load | Load file to staging table first |
| `df[['col1', 'col2']]` | [Table Input](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-input) | Column selection |
| `df.query('condition')` | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) | Row filtering |
| `df[df['col'] > value]` | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) | Row filtering |
| `df.rename(columns={...})` | [Rename](https://docs.matillion.com/data-productivity-cloud/designer/docs/rename) | Column renaming |
| `df.assign(new_col=expr)` | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | New calculated column |
| `df['new'] = expression` | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | New calculated column |
| `df.astype({'col': 'int'})` | [Convert Type](https://docs.matillion.com/data-productivity-cloud/designer/docs/convert-type) | Type conversion |
| `df.fillna(value)` | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | COALESCE expression |
| `df.dropna()` | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) | Filter where col IS NOT NULL |
| `df.drop_duplicates()` | [Distinct](https://docs.matillion.com/data-productivity-cloud/designer/docs/distinct) | Deduplicate |
| `df.drop(columns=[...])` | [Table Input](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-input) | Exclude columns from selection |
| `df.sort_values()` | [Rank](https://docs.matillion.com/data-productivity-cloud/designer/docs/rank) | Add ordering |
| `df.head(n)` | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) + [Rank](https://docs.matillion.com/data-productivity-cloud/designer/docs/rank) | Rank then filter top N |

### Aggregation Operations

| Pandas Pattern | Matillion Component | Notes |
|----------------|---------------------|-------|
| `df.groupby(['col']).agg({...})` | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Grouping with aggregations |
| `df.groupby(['col']).sum()` | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Sum aggregation |
| `df.groupby(['col']).count()` | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Count aggregation |
| `df.groupby(['col']).mean()` | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Average aggregation |
| `df['col'].value_counts()` | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Group by col, count |

### Join/Merge Operations

| Pandas Pattern | Matillion Component | Notes |
|----------------|---------------------|-------|
| `pd.merge(df1, df2, on='key')` | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Inner join |
| `pd.merge(df1, df2, how='left')` | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Left join |
| `pd.merge(df1, df2, how='outer')` | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Full outer join |
| `pd.concat([df1, df2])` | [Union](https://docs.matillion.com/data-productivity-cloud/designer/docs/union) | Stack vertically |
| `df1.join(df2)` | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Index-based join |

### Window Operations

| Pandas Pattern | Matillion Component | SQL Equivalent |
|----------------|---------------------|----------------|
| `df.groupby('col')['val'].cumsum()` | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | SUM(val) OVER (PARTITION BY col ORDER BY ...) |
| `df.groupby('col')['val'].rank()` | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | RANK() OVER (PARTITION BY col ORDER BY val) |
| `df['val'].shift(1)` | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | LAG(val, 1) OVER (ORDER BY ...) |
| `df['val'].rolling(7).mean()` | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | AVG(val) OVER (ORDER BY ... ROWS 6 PRECEDING) |

### Output Operations

| Pandas Pattern | Matillion Component | Notes |
|----------------|---------------------|-------|
| `df.to_sql('table', engine, if_exists='replace')` | [Rewrite Table](https://docs.matillion.com/data-productivity-cloud/designer/docs/rewrite-table) | Replace table |
| `df.to_sql('table', engine, if_exists='append')` | [Table Output](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-output) | Append rows |
| `df.to_csv('file.csv')` | [S3 Unload](https://docs.matillion.com/data-productivity-cloud/designer/docs/s3-unload) | Export to cloud storage |

---

## PySpark to Visual Conversion

| PySpark Pattern | Matillion Component |
|-----------------|---------------------|
| `spark.read.table()` | Table Input |
| `df.select('col1', 'col2')` | Table Input (column list) |
| `df.filter(condition)` | Filter |
| `df.where(condition)` | Filter |
| `df.withColumn('new', expr)` | Calculator |
| `df.groupBy('col').agg(...)` | Aggregate |
| `df.join(df2, 'key', 'inner')` | Join |
| `df.union(df2)` | Union |
| `df.distinct()` | Distinct |
| `df.orderBy('col')` | Rank |
| `df.write.saveAsTable()` | Rewrite Table |

---

## Stored Procedure Decomposition

Stored procedures often contain:
1. **Variable declarations** → Pipeline variables
2. **Control flow (IF/LOOP)** → Orchestration with [If](https://docs.matillion.com/data-productivity-cloud/designer/docs/if), [While Loop](https://docs.matillion.com/data-productivity-cloud/designer/docs/while-loop)
3. **DML statements** → Individual orchestration components
4. **SELECT logic** → Transformation pipelines

### Strategy
1. Identify distinct data transformations within the procedure
2. Extract each transformation to a separate transformation pipeline
3. Create orchestration pipeline to coordinate execution order
4. Replace procedure variables with pipeline variables
5. Convert control flow to orchestration transitions

---

## Customization

To adapt this skill for your organization:

1. **Code patterns inventory**: Document common SQL/Python patterns used in your codebase
2. **Function mapping**: Create lookup for organization-specific UDFs
3. **Naming conventions**: Define standards for naming converted pipelines and components
4. **Complexity thresholds**: Establish criteria for when SQL is acceptable vs. visual components
5. **Testing requirements**: Define validation approach for refactored code

## Tips for Successful Conversion

- **Decompose aggressively**: Break complex queries into multiple simple components
- **One transformation per component**: Each component should do one thing well
- **Preserve readability**: Name components descriptively (not "Calculator 1")
- **Add pipeline metadata**: Document the original source code location
- **Test incrementally**: Sample output at each stage to verify transformations
- **Consider performance**: Push-down execution is efficient; don't over-optimize
- **Use SQL sparingly**: Only use SQL component when no visual alternative exists