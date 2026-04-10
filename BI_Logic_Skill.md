---
name: bi-logic-extraction
description: Extracts transformation logic embedded in BI tools (Tableau, Qlik, Power BI, Looker) and moves it upstream into the data warehouse layer using Matillion pipelines.
---

# BI Logic Extraction Skill

This skill provides guidance for extracting transformation logic that has accumulated in Business Intelligence tools and moving it upstream into the data warehouse layer using Matillion pipelines.

## Why Extract BI Logic?

| Problem | Solution |
|---------|----------|
| **Performance** | BI tools recalculate logic on every query; warehouse pre-computes it once |
| **Consistency** | Multiple dashboards duplicate logic with drift; single source of truth in warehouse |
| **Maintainability** | BI calculated fields are scattered; centralized pipeline logic is easier to manage |
| **Governance** | Transformation lineage is hidden in BI; pipelines provide clear data lineage |
| **Reusability** | BI logic is tool-specific; warehouse tables work with any BI tool |
| **Scalability** | BI struggles with complex calculations at scale; warehouses handle large data |

## Scope

**Supported BI Tools:**
- Tableau (Desktop/Server/Cloud)
- Qlik Sense / QlikView
- Power BI
- Looker / LookML
- MicroStrategy
- Sisense

**Target Output:**
- Transformation pipelines (.tran.yaml) for calculation logic
- Orchestration pipelines (.orch.yaml) for table creation and scheduling

---

---

## Getting Started

**New to migration? Start here.** This section walks through a simple example before diving into the detailed reference tables below.

### Your First Extraction: A Tableau Calculated Field

Let's extract a common Tableau pattern — a calculated field that categorizes customers by spend — and move it to the data warehouse.

**Tableau Calculated Field:**

```
Field Name: Customer Tier

IF [Total Spend] >= 10000 THEN "Platinum"
ELSEIF [Total Spend] >= 5000 THEN "Gold"
ELSEIF [Total Spend] >= 1000 THEN "Silver"
ELSE "Bronze"
END
```

**Matillion Pipeline (3 components):**

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Table Input │───▶│ Calculator  │───▶│Rewrite Table│
│  customers  │    │ Customer    │    │  customers  │
│             │    │   Tier      │    │  _enhanced  │
└─────────────┘    └─────────────┘    └─────────────┘
```

### Step-by-Step Walkthrough

**Step 1: Identify the Source Data**

Determine which table Tableau is reading that contains `[Total Spend]`.

| Tableau Data Source | Matillion Setting |
|---------------------|-------------------|
| Connection to `customers` table | Table Input: `CUSTOMERS` table |
| Fields used: customer_id, total_spend | Column Names: `CUSTOMER_ID`, `TOTAL_SPEND` |

**Step 2: Convert the Calculated Field to Calculator**

| Tableau Syntax | Matillion SQL Expression |
|----------------|-------------------------|
| `IF [Total Spend] >= 10000 THEN "Platinum"...` | See SQL below |

**Matillion Calculator Expression:**

```sql
CASE 
    WHEN "TOTAL_SPEND" >= 10000 THEN 'Platinum'
    WHEN "TOTAL_SPEND" >= 5000 THEN 'Gold'
    WHEN "TOTAL_SPEND" >= 1000 THEN 'Silver'
    ELSE 'Bronze'
END
```

Calculation Name: `CUSTOMER_TIER`

**Step 3: Output to New Analytics Table**

| Purpose | Matillion Setting |
|---------|-------------------|
| Create enhanced table | Rewrite Table: `CUSTOMERS_ENHANCED` |

Now Tableau can read `CUSTOMER_TIER` directly from the table — no calculation needed!

### Key Differences to Remember

| Concept | Tableau | Matillion/SQL |
|---------|---------|---------------|
| Column references | `[Column Name]` | `"COLUMN_NAME"` (quoted) |
| IF/THEN logic | `IF...ELSEIF...END` | `CASE WHEN...END` |
| String literals | `"text"` (double quotes) | `'text'` (single quotes) |
| Null check | `ISNULL([Field])` | `"FIELD" IS NULL` |
| Null replacement | `ZN([Field])` | `COALESCE("FIELD", 0)` |

### Ready for More?

Once comfortable with this pattern, use the **Tableau Logic Extraction** reference below to convert LOD expressions, table calculations, and more.

---

## Tableau Logic Extraction

### Extracting Calculated Fields

**Location:** Tableau workbook → Data Source → Calculated Fields

**Export Method:**
1. Open workbook in Tableau Desktop
2. Data → [Data Source] → View Calculated Fields
3. Document each calculation's formula
4. Or extract from .twb/.twbx XML files

### Tableau to Matillion Mapping

| Tableau Element | Matillion Component | Notes |
|-----------------|---------------------|-------|
| Calculated Field (row-level) | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Direct expression conversion |
| Calculated Field (aggregate) | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) + [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Pre-aggregate in warehouse |
| Data Source Filter | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) | Move filtering upstream |
| Custom SQL Connection | [Table Input](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-input) or [SQL](https://docs.matillion.com/data-productivity-cloud/designer/docs/sql) | Convert to visual components |
| Data Blending | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Create explicit join in warehouse |
| Table Calculation | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Window functions |
| LOD Expression (FIXED) | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) + [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Pre-aggregate and join back |
| LOD Expression (INCLUDE/EXCLUDE) | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Window functions with PARTITION BY |
| Parameter | Pipeline variable | Parameterize pipeline |
| Set | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) or [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Create set membership flag |
| Group | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | CASE expression for grouping |

### Tableau Function Conversion

| Tableau Function | SQL Equivalent |
|-----------------|----------------|
| `IF condition THEN x ELSE y END` | `CASE WHEN condition THEN x ELSE y END` |
| `IIF(condition, x, y)` | `IFF(condition, x, y)` (Snowflake) |
| `IFNULL(x, y)` | `COALESCE(x, y)` |
| `ZN(x)` | `COALESCE(x, 0)` |
| `CONTAINS(string, substring)` | `CONTAINS(string, substring)` |
| `DATETRUNC('month', date)` | `DATE_TRUNC('month', date)` |
| `DATEDIFF('day', start, end)` | `DATEDIFF('day', start, end)` |
| `DATEADD('day', n, date)` | `DATEADD('day', n, date)` |
| `DATEPART('year', date)` | `EXTRACT(YEAR FROM date)` |
| `ATTR(field)` | Use in aggregate or ensure single value |
| `WINDOW_SUM(expr, -2, 0)` | `SUM(expr) OVER (ORDER BY ... ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)` |
| `RUNNING_SUM(expr)` | `SUM(expr) OVER (ORDER BY ... ROWS UNBOUNDED PRECEDING)` |
| `RANK()` | `RANK() OVER (ORDER BY ...)` |
| `INDEX()` | `ROW_NUMBER() OVER (ORDER BY ...)` |
| `LOOKUP(expr, offset)` | `LAG(expr, -offset)` or `LEAD(expr, offset)` |

### LOD Expressions to SQL

**FIXED LOD:**
```
{ FIXED [Region] : SUM([Sales]) }
```

**Matillion Approach:**
1. [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate): Group by Region, Sum Sales → region_sales
2. [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join): Join back to original data on Region

**INCLUDE LOD:**
```
{ INCLUDE [Category] : AVG([Profit]) }
```

**Matillion Approach:**
- [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) with window function:
```sql
AVG("PROFIT") OVER (PARTITION BY "REGION", "CATEGORY")
```

---

## Qlik Logic Extraction

### Extracting Script Logic

**Location:** Qlik app → Data Load Editor

**Export Method:**
1. Open app in Qlik Sense
2. Data Load Editor → Copy script sections
3. Document LOAD statements and transformations
4. Export .qvf and parse script

### Qlik to Matillion Mapping

| Qlik Element | Matillion Component | Notes |
|--------------|---------------------|-------|
| LOAD statement | [Table Input](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-input) + transformations | Decompose load logic |
| SQL SELECT | [Table Input](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-input) | Source extraction |
| Calculated Field in LOAD | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Expression conversion |
| WHERE clause | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) | Filter component |
| Resident LOAD | Pipeline source | Chain transformations |
| JOIN/KEEP | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Explicit joins |
| CONCATENATE | [Union](https://docs.matillion.com/data-productivity-cloud/designer/docs/union) | Stack tables |
| Mapping LOAD | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Lookup join pattern |
| ApplyMap() | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Left join to mapping table |
| GROUP BY | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Aggregation component |
| STORE statement | [Rewrite Table](https://docs.matillion.com/data-productivity-cloud/designer/docs/rewrite-table) | Output table |

### Qlik Calculated Dimensions & Measures

**Location:** Master Items → Dimensions/Measures

| Qlik Expression Type | Matillion Component | Notes |
|---------------------|---------------------|-------|
| Dimension expression | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Pre-calculate dimension |
| Aggregation measure | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Pre-aggregate metrics |
| Set expression | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) + [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Apply filters before aggregation |

### Qlik Function Conversion

| Qlik Function | SQL Equivalent |
|---------------|----------------|
| `If(condition, x, y)` | `CASE WHEN condition THEN x ELSE y END` |
| `NullCount(field)` | `COUNT(*) - COUNT(field)` |
| `Alt(x, y, z)` | `COALESCE(x, y, z)` |
| `Date(num)` | `TO_DATE(...)` |
| `Num(str)` | `TRY_TO_NUMBER(str)` |
| `Year(date)` | `EXTRACT(YEAR FROM date)` |
| `Month(date)` | `EXTRACT(MONTH FROM date)` |
| `AddMonths(date, n)` | `DATEADD('month', n, date)` |
| `Today()` | `CURRENT_DATE()` |
| `Upper(str)` | `UPPER(str)` |
| `Lower(str)` | `LOWER(str)` |
| `Trim(str)` | `TRIM(str)` |
| `Left(str, n)` | `LEFT(str, n)` |
| `Right(str, n)` | `RIGHT(str, n)` |
| `Mid(str, start, len)` | `SUBSTR(str, start, len)` |
| `Len(str)` | `LENGTH(str)` |
| `SubStringCount(str, sub)` | Custom: `(LENGTH(str) - LENGTH(REPLACE(str, sub, ''))) / LENGTH(sub)` |
| `Aggr(expr, dim)` | Window function or sub-aggregate |

### Set Analysis Conversion

**Qlik Set Expression:**
```
Sum({<Year={2024}, Region={'North'}>} Sales)
```

**Matillion Approach:**
1. [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter): Year = 2024 AND Region = 'North'
2. [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate): Sum(Sales)

---

## Power BI Logic Extraction

### Extracting DAX Measures

**Location:** Power BI Desktop → Model view → Measures

**Export Method:**
1. Open .pbix in Power BI Desktop
2. Use DAX Studio or Tabular Editor to export measures
3. Document each measure's DAX formula

### Power BI to Matillion Mapping

| Power BI Element | Matillion Component | Notes |
|-----------------|---------------------|-------|
| Calculated Column | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Row-level calculations |
| DAX Measure (simple) | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Pre-aggregate metrics |
| DAX Measure (complex) | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) + [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Decompose calculation |
| Power Query M | Transformation pipeline | Convert M to visual components |
| Relationship | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Explicit joins in pipeline |
| Filter context | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) | Pre-filter in pipeline |
| Parameter | Pipeline variable | Parameterize values |

### DAX to SQL Conversion

| DAX Function | SQL Equivalent |
|--------------|----------------|
| `SUM(column)` | `SUM(column)` |
| `AVERAGE(column)` | `AVG(column)` |
| `COUNT(column)` | `COUNT(column)` |
| `DISTINCTCOUNT(column)` | `COUNT(DISTINCT column)` |
| `CALCULATE(expr, filter)` | Apply filter, then aggregate |
| `FILTER(table, condition)` | WHERE clause or Filter component |
| `RELATED(column)` | Join to related table |
| `RELATEDTABLE(table)` | Join and aggregate |
| `IF(condition, x, y)` | `CASE WHEN condition THEN x ELSE y END` |
| `SWITCH(expr, val1, res1, ...)` | `CASE expr WHEN val1 THEN res1 ... END` |
| `ISBLANK(value)` | `value IS NULL` |
| `BLANK()` | `NULL` |
| `FORMAT(value, format)` | `TO_CHAR(value, format)` |
| `YEAR(date)` | `EXTRACT(YEAR FROM date)` |
| `MONTH(date)` | `EXTRACT(MONTH FROM date)` |
| `TODAY()` | `CURRENT_DATE()` |
| `NOW()` | `CURRENT_TIMESTAMP()` |
| `DATEDIFF(start, end, interval)` | `DATEDIFF(interval, start, end)` |

---

## Looker/LookML Extraction

### Extracting LookML Definitions

**Location:** Looker → Develop → LookML files

### LookML to Matillion Mapping

| LookML Element | Matillion Component | Notes |
|---------------|---------------------|-------|
| `dimension` | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Row-level expressions |
| `dimension_group` | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Date dimension columns |
| `measure` | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Pre-aggregate metrics |
| `sql_table_name` | [Table Input](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-input) | Source table |
| `derived_table` | Transformation pipeline | Decompose SQL |
| `join` | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Explicit joins |
| `filter` | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) | Pre-filter data |

---

## Migration Workflow

### Phase 1: Discovery
1. **Inventory BI assets**: List all workbooks, apps, reports with embedded logic
2. **Catalog calculations**: Document all calculated fields, measures, expressions
3. **Identify dependencies**: Map which reports use which calculations
4. **Prioritize by impact**: Focus on most-used, most-complex, or most-problematic logic

### Phase 2: Analysis
1. **Categorize logic types**: Row-level, aggregate, window, complex
2. **Map to components**: Use mapping tables above
3. **Identify patterns**: Group similar calculations for reuse
4. **Design output tables**: Define target schema for pre-calculated data

### Phase 3: Build
1. **Create transformation pipelines**: Build visual component pipelines
2. **Add to orchestration**: Schedule regular refresh
3. **Output to warehouse**: Write results to dedicated analytics tables
4. **Document lineage**: Note source BI assets in pipeline metadata

### Phase 4: Transition
1. **Update BI connections**: Point reports to new warehouse tables
2. **Replace calculated fields**: Use pre-calculated columns
3. **Validate results**: Compare BI output before/after migration
4. **Deprecate BI logic**: Remove redundant calculations from BI tool

---

## Best Practices

### Naming Conventions
- **Tables**: `analytics_<domain>_<entity>` (e.g., `analytics_sales_customer_metrics`)
- **Columns**: Match BI field names where possible for easy transition
- **Pipelines**: `<domain>/<entity>-calculations.tran.yaml`

### Granularity Decisions
| Scenario | Recommendation |
|----------|----------------|
| Simple aggregations | Pre-aggregate at appropriate grain |
| Multiple grain requirements | Create multiple output tables or use window functions |
| Dynamic filtering | Keep filtering in BI; pre-calculate base metrics |
| User-specific calculations | Parameterize with variables |

### What to Extract vs. Leave in BI

**Extract to Warehouse:**
- Complex calculations that slow dashboards
- Logic duplicated across multiple reports
- Calculations used for data quality/auditing
- Business definitions that should be standardized

**Leave in BI Tool:**
- Simple formatting (display only)
- User-interactive filtering
- Layout-specific calculations
- Truly ad-hoc analysis

---

## Customization

To adapt this skill for your organization:

1. **BI tool inventory**: Document which tools are used and where logic resides
2. **Calculation catalog**: Create master list of business calculations
3. **Priority criteria**: Define how to prioritize extraction candidates
4. **Naming standards**: Establish conventions for output tables and columns
5. **Testing requirements**: Define validation approach for migrated logic
6. **Governance process**: Document approval workflow for deprecating BI logic

## Tips for Successful Extraction

- **Start with pain points**: Extract logic that causes performance or consistency issues
- **Engage BI developers**: They understand the logic best; involve them in migration
- **Maintain compatibility**: Use column names that make BI report updates easy
- **Document thoroughly**: Future maintainers need to understand the business logic
- **Test extensively**: Business stakeholders should validate results match expectations
- **Plan deprecation**: Schedule removal of BI logic after warehouse version is proven
- **Monitor performance**: Verify warehouse approach actually improves performance