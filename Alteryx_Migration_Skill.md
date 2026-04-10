---
name: alteryx-migration
description: Parses Alteryx workflows (.yxmd files) and converts them into visual Matillion pipelines.
---

# Alteryx to Matillion Migration Skill

This skill provides guidance for converting Alteryx Designer workflows into Matillion's visual, low-code pipelines by parsing .yxmd files and mapping Alteryx tools to equivalent Matillion components.

## Scope

**Supported Alteryx Artifacts:**
- Workflow files (.yxmd)
- Analytic apps (.yxwz)
- Macro files (.yxmc)
- Package files (.yxzp)

**Target Output:**
- Transformation pipelines (.tran.yaml) for in-database data transformations
- Orchestration pipelines (.orch.yaml) for data loading and workflow control

---

## Getting Started

**New to migration? Start here.** This section walks through a simple example before diving into the detailed reference tables below.

### Your First Migration: A Sales Data Workflow

Let's convert a common Alteryx pattern — loading data, filtering it, adding a calculation, and saving results.

**Alteryx Workflow (4 tools):**

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Input Data  │───▶│   Filter    │───▶│   Formula   │───▶│ Output Data │
│ (Database)  │    │ Status='A'  │    │ Tax = Amt   │    │ (Database)  │
│             │    │             │    │      * 0.1  │    │             │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

**Matillion Pipeline (4 components):**

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Table Input │───▶│   Filter    │───▶│ Calculator  │───▶│Rewrite Table│
│             │    │             │    │             │    │             │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

### Step-by-Step Walkthrough

**Step 1: Replace Input Data with Table Input**

| Alteryx Setting | Matillion Setting |
|-----------------|-------------------|
| Connection: SQL Server | Database: Your warehouse database |
| Table: `sales_orders` | Target Table: `SALES_ORDERS` |
| Fields: order_id, amount, status | Column Names: `ORDER_ID`, `AMOUNT`, `STATUS` |

**Step 2: Convert the Filter**

| Alteryx Expression | Matillion Filter |
|--------------------|------------------|
| `[Status] = "A"` | Column: `STATUS`, Comparator: `Is`, Value: `A` |

**Step 3: Convert the Formula to Calculator**

| Alteryx Formula | Matillion Calculation |
|-----------------|----------------------|
| `[Amount] * 0.1` | Expression: `"AMOUNT" * 0.1`, Name: `TAX` |

Note: Matillion uses SQL syntax — double quotes for column names in Snowflake.

**Step 4: Replace Output Data with Rewrite Table**

| Alteryx Setting | Matillion Setting |
|-----------------|-------------------|
| Output: Database table | Target Table: `SALES_ORDERS_PROCESSED` |

### Key Differences to Remember

| Concept | Alteryx | Matillion |
|---------|---------|-----------|
| Column references | `[ColumnName]` | `"COLUMN_NAME"` (quoted) |
| Expressions | Alteryx functions | SQL functions for your warehouse |
| Data flow | Tools connected by wires | Components connected via `sources` |
| Execution | In-memory on Alteryx Server | Push-down in cloud data warehouse |

### Ready for More?

Once comfortable with this pattern, use the **Tool Mapping Reference** below to convert more complex workflows.

---

## Understanding .yxmd Structure

Alteryx workflow files are XML-based with the following key elements:

```xml
<AlteryxDocument>
  <Nodes>
    <Node ToolID="1">
      <GuiSettings Plugin="ToolName">...</GuiSettings>
      <Properties>...</Properties>
    </Node>
  </Nodes>
  <Connections>
    <Connection>
      <Origin ToolID="1" Connection="Output"/>
      <Destination ToolID="2" Connection="Input"/>
    </Connection>
  </Connections>
</AlteryxDocument>
```

- **Nodes**: Each tool in the workflow
- **GuiSettings/@Plugin**: The tool type identifier
- **Properties**: Tool configuration
- **Connections**: Data flow between tools

## Tool Mapping Reference

### Input/Output Tools

| Alteryx Tool | Matillion Component | Migration Notes |
|--------------|---------------------|----------------|
| Input Data (Database) | [Table Input](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-input) | Map connection string to warehouse; extract table/columns |
| Input Data (File) | Orchestration load component | Load file to staging table first, then transform |
| Text Input | [Table Input](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-input) | Load static data to reference table |
| Output Data (Database) | [Rewrite Table](https://docs.matillion.com/data-productivity-cloud/designer/docs/rewrite-table) | Full table replacement |
| Output Data (File) | [S3 Unload](https://docs.matillion.com/data-productivity-cloud/designer/docs/s3-unload) | Export to cloud storage |
| Browse | *Remove* | Development tool; no production equivalent needed |

### Preparation Tools

| Alteryx Tool | Matillion Component | Migration Notes |
|--------------|---------------------|----------------|
| Select | [Rename](https://docs.matillion.com/data-productivity-cloud/designer/docs/rename) | Column selection, renaming, type changes |
| Formula | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Convert Alteryx expressions to SQL |
| Filter | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) | Convert filter expression syntax |
| Sort | [Rank](https://docs.matillion.com/data-productivity-cloud/designer/docs/rank) | Add row numbers for ordering |
| Sample | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) + [Rank](https://docs.matillion.com/data-productivity-cloud/designer/docs/rank) | Use Rank for Top N, Filter for random |
| Unique | [Distinct](https://docs.matillion.com/data-productivity-cloud/designer/docs/distinct) | Select columns for uniqueness |
| Auto Field | *Remove* | Warehouse handles types; use [Convert Type](https://docs.matillion.com/data-productivity-cloud/designer/docs/convert-type) if explicit conversion needed |
| Data Cleansing | [Data Cleanse](https://docs.matillion.com/data-productivity-cloud/designer/docs/data-cleanse) | Null handling, trimming, case conversion |
| Imputation | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | COALESCE or CASE expressions for missing values |
| Multi-Row Formula | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Window functions (LAG, LEAD, running totals) |
| Multi-Field Formula | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Apply same calculation to multiple columns |
| Generate Rows | [SQL](https://docs.matillion.com/data-productivity-cloud/designer/docs/sql) | Use GENERATOR or recursive CTE |
| Record ID | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | ROW_NUMBER() window function |
| Tile | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | NTILE() window function |

### Join Tools

| Alteryx Tool | Matillion Component | Migration Notes |
|--------------|---------------------|----------------|
| Join | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Inner join; handle Left/Right unmatched with separate flows |
| Join Multiple | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Chain multiple joins or use multi-input join |
| Union | [Union](https://docs.matillion.com/data-productivity-cloud/designer/docs/union) | Stack rows; align columns by name or position |
| Find Replace | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Left join to lookup table |
| Append Fields | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Cross join pattern |
| Make Group | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Array aggregation or string concatenation |

### Parse Tools

| Alteryx Tool | Matillion Component | Migration Notes |
|--------------|---------------------|----------------|
| Text To Columns | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | SPLIT_PART, REGEXP_SUBSTR functions |
| Column To Rows | [Flatten Variant](https://docs.matillion.com/data-productivity-cloud/designer/docs/flatten-variant) | Unpivot/normalize data |
| Rows To Columns | [Pivot](https://docs.matillion.com/data-productivity-cloud/designer/docs/pivot) | Pivot rows to columns |
| JSON Parse | [Extract Nested Data](https://docs.matillion.com/data-productivity-cloud/designer/docs/extract-nested-data) | Parse JSON to columns |
| XML Parse | [Extract Nested Data](https://docs.matillion.com/data-productivity-cloud/designer/docs/extract-nested-data) | Parse XML structures |
| RegEx | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | REGEXP_REPLACE, REGEXP_SUBSTR, REGEXP_LIKE |
| DateTime | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | TO_DATE, TO_TIMESTAMP, DATE_TRUNC |

### Transform Tools

| Alteryx Tool | Matillion Component | Migration Notes |
|--------------|---------------------|----------------|
| Summarize | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Map grouping and aggregation types |
| Cross Tab | [Pivot](https://docs.matillion.com/data-productivity-cloud/designer/docs/pivot) | Pivot data with aggregation |
| Transpose | [Flatten Variant](https://docs.matillion.com/data-productivity-cloud/designer/docs/flatten-variant) | Unpivot columns to rows |
| Running Total | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | SUM() OVER (ORDER BY ...) window function |
| Weighted Average | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) + [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | SUM(value * weight) / SUM(weight) |
| Count Records | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | COUNT(*) aggregation |

## Alteryx Expression Conversion

| Alteryx Expression | SQL Equivalent (Snowflake) |
|-------------------|---------------------------|
| `[Field]` | `"FIELD"` (quoted column reference) |
| `IF [Cond] THEN x ELSE y ENDIF` | `CASE WHEN cond THEN x ELSE y END` |
| `IIF([Cond], x, y)` | `IFF(cond, x, y)` |
| `IsNull([Field])` | `"FIELD" IS NULL` |
| `IsEmpty([Field])` | `"FIELD" IS NULL OR "FIELD" = ''` |
| `NULL()` | `NULL` |
| `ToString([Num])` | `TO_VARCHAR(num)` |
| `ToNumber([Str])` | `TRY_TO_NUMBER(str)` |
| `DateTimeAdd([Date], 1, "days")` | `DATEADD('day', 1, date)` |
| `DateTimeDiff([D1], [D2], "days")` | `DATEDIFF('day', d2, d1)` |
| `DateTimeTrim([Date], "month")` | `DATE_TRUNC('month', date)` |
| `DateTimeFormat([Date], "%Y-%m-%d")` | `TO_CHAR(date, 'YYYY-MM-DD')` |
| `Contains([Str], "text")` | `CONTAINS(str, 'text')` |
| `StartsWith([Str], "text")` | `STARTSWITH(str, 'text')` |
| `EndsWith([Str], "text")` | `ENDSWITH(str, 'text')` |
| `Left([Str], n)` | `LEFT(str, n)` |
| `Right([Str], n)` | `RIGHT(str, n)` |
| `Substring([Str], start, len)` | `SUBSTR(str, start, len)` |
| `Length([Str])` | `LENGTH(str)` |
| `UpperCase([Str])` | `UPPER(str)` |
| `LowerCase([Str])` | `LOWER(str)` |
| `TitleCase([Str])` | `INITCAP(str)` |
| `Trim([Str])` | `TRIM(str)` |
| `PadLeft([Str], n, "0")` | `LPAD(str, n, '0')` |
| `PadRight([Str], n, " ")` | `RPAD(str, n, ' ')` |
| `REGEX_Match([Str], "pattern")` | `REGEXP_LIKE(str, 'pattern')` |
| `REGEX_Replace([Str], "p", "r")` | `REGEXP_REPLACE(str, 'p', 'r')` |
| `Ceil([Num])` | `CEIL(num)` |
| `Floor([Num])` | `FLOOR(num)` |
| `Round([Num], d)` | `ROUND(num, d)` |
| `Abs([Num])` | `ABS(num)` |
| `Mod([Num], d)` | `MOD(num, d)` |
| `Pow([Num], e)` | `POWER(num, e)` |
| `Log10([Num])` | `LOG(10, num)` |
| `RandInt(min, max)` | `UNIFORM(min, max, RANDOM())` |

## Macro Conversion

Alteryx macros (.yxmc) should be converted to:

1. **Standard macros** → Transformation pipeline called via [Run Transformation](https://docs.matillion.com/data-productivity-cloud/designer/docs/run-transformation)
2. **Batch macros** → Iterating orchestration with [For Loop](https://docs.matillion.com/data-productivity-cloud/designer/docs/grid-iterator) or [Grid Iterator](https://docs.matillion.com/data-productivity-cloud/designer/docs/grid-iterator)
3. **Iterative macros** → While loop pattern with variables

### Macro Interface → Pipeline Variables
| Alteryx Interface | Matillion Equivalent |
|-------------------|---------------------|
| Macro Input | Input component + variable parameter |
| Macro Output | Output component |
| Interface tools (Text Box, Drop Down) | Pipeline variables with PUBLIC visibility |
| Control Parameter | Variable override in Run Transformation |

## Unsupported Tools & Workarounds

| Alteryx Tool Category | Workaround |
|----------------------|------------|
| **Predictive** (Linear Regression, etc.) | Use warehouse ML functions (Snowflake ML, Databricks MLflow) or Python Pushdown |
| **Spatial** (Distance, Trade Area, etc.) | Snowflake Geography functions or specialized spatial DB |
| **Demographic** (Allocate, etc.) | Load demographic reference data and join |
| **In-Database** tools | Direct equivalent—Matillion is already in-database |
| **Developer** (Run Command, etc.) | [Python Pushdown](https://docs.matillion.com/data-productivity-cloud/designer/docs/python-pushdown) or [SQL Script](https://docs.matillion.com/data-productivity-cloud/designer/docs/sql-script) |
| **Calgary** tools | Load to warehouse staging tables instead |
| **Reporting** (Render, Report) | Export data and use BI tool for visualization |

## Migration Workflow

1. **Export** - Save Alteryx workflow as .yxmd or export from Server
2. **Parse** - Analyze XML structure to identify tools and connections
3. **Inventory** - Create tool-to-component mapping document
4. **Sequence** - Determine pipeline flow based on Connections section
5. **Build** - Create Matillion pipelines following data flow
6. **Convert expressions** - Translate Alteryx functions to SQL
7. **Test** - Compare sample outputs between Alteryx and Matillion
8. **Validate** - Verify full dataset results match

## Customization

To adapt this skill for your organization:

1. **Expression library**: Build a lookup table of frequently used Alteryx expressions and their SQL equivalents
2. **Macro catalog**: Document organization-specific macros and their Matillion equivalents
3. **Tool preferences**: Note which Alteryx tools your team uses most frequently
4. **Naming standards**: Define naming conventions for converted pipelines
5. **Testing requirements**: Establish validation criteria for migrated workflows

## Tips for Successful Migration

- **Simplify first**: Alteryx workflows often have redundant tools (Auto Field, Browse); remove these before mapping
- **Leverage push-down**: Matillion executes in-database; take advantage of this for performance
- **Break up complex workflows**: Large Alteryx workflows may map to multiple modular Matillion pipelines
- **Handle multiple outputs**: Alteryx Join has L/J/R outputs; use multiple Filter components in Matillion
- **Consider caching patterns**: Alteryx Cache tool is unnecessary in Matillion's transformation model
- **Watch for data types**: Alteryx auto-detects types; be explicit in Matillion when needed