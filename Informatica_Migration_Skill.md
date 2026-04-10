---
name: informatica-migration
description: Extracts business logic from Informatica PowerCenter XML exports and rebuilds them as visual Matillion pipelines.
---

# Informatica to Matillion Migration Skill

This skill provides guidance for migrating Informatica PowerCenter mappings, workflows, and sessions into Matillion's visual, low-code pipelines.

## Scope

**Supported Informatica Artifacts:**
- PowerCenter mapping XML exports (.xml)
- Workflow definitions
- Session configurations
- Mapplet definitions
- Reusable transformations

**Target Output:**
- Transformation pipelines (.tran.yaml) for data transformation logic
- Orchestration pipelines (.orch.yaml) for workflow/session logic

## Prerequisites

Before starting migration:
1. Export Informatica mappings as XML from PowerCenter Repository Manager
2. Document source/target connection details
3. Identify reusable mapplets and shared transformations
4. Catalog any custom Java/SQL transformations
5. Note any Informatica-specific functions requiring conversion

---

## Getting Started

**New to migration? Start here.** This section walks through a simple example before diving into the detailed reference tables below.

### Your First Migration: A Customer Data Mapping

Let's convert a common Informatica pattern — reading from a source, filtering records, transforming data, and loading to a target.

**Informatica Mapping (4 transformations):**

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Source    │───▶│   Filter    │───▶│ Expression  │───▶│   Target    │
│  Qualifier  │    │ Active='Y'  │    │ FullName =  │    │ Definition  │
│             │    │             │    │ First||Last │    │             │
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

**Step 1: Replace Source Qualifier with Table Input**

| Informatica Setting | Matillion Setting |
|---------------------|-------------------|
| Source Table: `CUSTOMERS` | Target Table: `CUSTOMERS` |
| Connected Ports: CUST_ID, FIRST_NAME, LAST_NAME, ACTIVE | Column Names: `CUST_ID`, `FIRST_NAME`, `LAST_NAME`, `ACTIVE` |

**Step 2: Convert the Filter Transformation**

| Informatica Filter | Matillion Filter |
|--------------------|------------------|
| `ACTIVE = 'Y'` | Column: `ACTIVE`, Comparator: `Is`, Value: `Y` |

**Step 3: Convert the Expression to Calculator**

| Informatica Expression | Matillion Calculation |
|------------------------|----------------------|
| `FIRST_NAME \|\| ' ' \|\| LAST_NAME` | Expression: `CONCAT("FIRST_NAME", ' ', "LAST_NAME")`, Name: `FULL_NAME` |

Note: Informatica uses `||` for concatenation; Snowflake supports both `||` and `CONCAT()`.

**Step 4: Replace Target Definition with Rewrite Table**

| Informatica Setting | Matillion Setting |
|---------------------|-------------------|
| Target Table: `CUSTOMER_DIM` | Target Table: `CUSTOMER_DIM` |

### Key Differences to Remember

| Concept | Informatica | Matillion |
|---------|-------------|-----------|
| Column references | Port names (unquoted) | `"COLUMN_NAME"` (quoted for Snowflake) |
| Expressions | Informatica functions | SQL functions for your warehouse |
| Data flow | Transformations with ports | Components connected via `sources` |
| Execution | PowerCenter Server | Push-down in cloud data warehouse |
| Null handling | ISNULL() function | COALESCE() or IS NULL |

### Ready for More?

Once comfortable with this pattern, use the **Component Mapping Reference** below to convert more complex mappings.

---

## Component Mapping Reference

### Source & Target Transformations

| Informatica | Matillion Component | Migration Notes |
|-------------|---------------------|----------------|
| Source Qualifier | [Table Input](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-input) | Map source table/columns; convert any embedded filter to separate Filter component |
| Target Definition | [Rewrite Table](https://docs.matillion.com/data-productivity-cloud/designer/docs/rewrite-table) | For full refresh targets |
| Target Definition | [Table Output](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-output) | For append/upsert targets |
| Target Definition | [Table Update](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-update) | For update-only targets |

### Data Transformation Components

| Informatica | Matillion Component | Migration Notes |
|-------------|---------------------|----------------|
| Filter | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) | Convert filter condition syntax to warehouse dialect |
| Expression | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Port expressions; map Informatica functions to SQL equivalents |
| Aggregator | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) | Map group-by ports and aggregation functions |
| Joiner | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Preserve join type (Inner, Left, Right, Full); convert join condition |
| Lookup | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) | Convert to Left Join; handle connected vs. unconnected lookup patterns |
| Router | Multiple [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) components | Create one Filter per router group condition |
| Union | [Union](https://docs.matillion.com/data-productivity-cloud/designer/docs/union) | Direct mapping; ensure column alignment |
| Rank | [Rank](https://docs.matillion.com/data-productivity-cloud/designer/docs/rank) | Convert rank ports and group-by configuration |
| Sorter | [Rank](https://docs.matillion.com/data-productivity-cloud/designer/docs/rank) or [SQL](https://docs.matillion.com/data-productivity-cloud/designer/docs/sql) | Use ORDER BY in downstream component or add Rank for row numbering |
| Normalizer | [Flatten Variant](https://docs.matillion.com/data-productivity-cloud/designer/docs/flatten-variant) | For denormalizing nested data |
| Sequence Generator | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) | Use ROW_NUMBER() or warehouse sequence functions |

### Advanced Transformations

| Informatica | Matillion Approach | Migration Notes |
|-------------|-------------------|----------------|
| Stored Procedure | [SQL Script](https://docs.matillion.com/data-productivity-cloud/designer/docs/sql-script) (Orchestration) | Call existing procedures or refactor to visual components |
| Java Transformation | [SQL](https://docs.matillion.com/data-productivity-cloud/designer/docs/sql) or Python Pushdown | Rewrite logic in SQL or Python |
| SQL Transformation | [SQL](https://docs.matillion.com/data-productivity-cloud/designer/docs/sql) | Direct SQL passthrough; prefer visual components where possible |
| HTTP Transformation | [API Query](https://docs.matillion.com/data-productivity-cloud/designer/docs/api-query) (Orchestration) | Convert to API-based extraction |
| Update Strategy | Conditional logic with [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) | Split rows by DD_INSERT, DD_UPDATE, DD_DELETE flags |

### Slowly Changing Dimension (SCD) Patterns

| Informatica SCD Type | Matillion Approach |
|---------------------|-------------------|
| Type 1 (Overwrite) | [Table Update](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-update) with UPDATE strategy |
| Type 2 (History) | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) for effective dates + [Table Output](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-output) for inserts |
| Type 3 (Previous) | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) to track previous values + [Table Update](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-update) |

## Informatica Function Mapping

Convert Informatica expressions to SQL equivalents for your target warehouse:

| Informatica Function | Snowflake | Databricks | Redshift |
|---------------------|-----------|------------|----------|
| `IIF(cond, true, false)` | `IFF(cond, true, false)` | `IF(cond, true, false)` | `CASE WHEN cond THEN true ELSE false END` |
| `DECODE(col, val1, res1, ...)` | `DECODE(col, val1, res1, ...)` | `CASE col WHEN val1 THEN res1 ... END` | `DECODE(col, val1, res1, ...)` |
| `ISNULL(col, default)` | `COALESCE(col, default)` | `COALESCE(col, default)` | `COALESCE(col, default)` |
| `LTRIM/RTRIM/TRIM` | `LTRIM/RTRIM/TRIM` | `LTRIM/RTRIM/TRIM` | `LTRIM/RTRIM/TRIM` |
| `TO_DATE(str, fmt)` | `TO_DATE(str, fmt)` | `TO_DATE(str, fmt)` | `TO_DATE(str, fmt)` |
| `TO_CHAR(date, fmt)` | `TO_CHAR(date, fmt)` | `DATE_FORMAT(date, fmt)` | `TO_CHAR(date, fmt)` |
| `SYSTIMESTAMP` | `CURRENT_TIMESTAMP()` | `CURRENT_TIMESTAMP()` | `GETDATE()` |
| `ADD_TO_DATE(date, 'DD', n)` | `DATEADD('day', n, date)` | `DATE_ADD(date, n)` | `DATEADD(day, n, date)` |
| `LPAD/RPAD` | `LPAD/RPAD` | `LPAD/RPAD` | `LPAD/RPAD` |
| `INSTR(str, substr)` | `POSITION(substr IN str)` | `INSTR(str, substr)` | `POSITION(substr IN str)` |
| `SUBSTR(str, start, len)` | `SUBSTR(str, start, len)` | `SUBSTRING(str, start, len)` | `SUBSTRING(str, start, len)` |

## Workflow Migration

### Session → Run Transformation
Convert Informatica sessions to [Run Transformation](https://docs.matillion.com/data-productivity-cloud/designer/docs/run-transformation) components in an orchestration pipeline.

### Workflow → Orchestration Pipeline
Convert workflow task dependencies to orchestration transitions:
- **Success link** → `success` transition
- **Failure link** → `failure` transition
- **Decision task** → Use [If](https://docs.matillion.com/data-productivity-cloud/designer/docs/if) component with variable conditions

### Worklets & Mapplets
Convert reusable Informatica components to:
- **Transformation pipeline** for reusable transformation logic
- Call via [Run Transformation](https://docs.matillion.com/data-productivity-cloud/designer/docs/run-transformation) with parameter overrides

## Migration Workflow

1. **Extract** - Export XML from Informatica Repository
2. **Analyze** - Document mappings, data flows, and transformations
3. **Map** - Create component mapping spreadsheet using tables above
4. **Build** - Create Matillion pipelines using visual components
5. **Test** - Compare output data between Informatica and Matillion
6. **Validate** - Verify row counts, data types, and business logic
7. **Document** - Update pipeline metadata with source mapping references

## Customization

To adapt this skill for your organization:

1. **Naming conventions**: Add your standard naming patterns for pipelines and components
2. **Connection mappings**: Document your source-to-target connection equivalents
3. **Custom functions**: Extend the function mapping table with organization-specific UDFs
4. **Testing standards**: Add your validation and QA requirements
5. **Folder structure**: Define your project organization for migrated pipelines

## Tips for Successful Migration

- **Prefer visual components**: Even complex Informatica logic can often be decomposed into multiple simple visual components
- **Document assumptions**: Record any interpretation decisions in pipeline metadata
- **Preserve lineage**: Use consistent naming to trace Matillion components back to Informatica sources
- **Test incrementally**: Validate each transformation before building the full pipeline
- **Handle nulls explicitly**: Informatica and warehouse null handling may differ