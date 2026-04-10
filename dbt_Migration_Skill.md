---
name: dbt-migration
description: Converts dbt projects (SQL models + YAML configurations) into visual Matillion transformation pipelines.
---

# dbt to Matillion Migration Skill

This skill provides guidance for converting dbt (data build tool) projects into Matillion's visual transformation pipelines while preserving business logic, documentation, and testing patterns.

## Scope

**Supported dbt Artifacts:**
- SQL model files (`models/*.sql`)
- Schema definitions (`schema.yml`)
- Source configurations (`sources.yml`)
- Macros (`macros/*.sql`)
- Test definitions
- Seed files (`seeds/*.csv`)
- dbt project configuration (`dbt_project.yml`)

**Target Output:**
- Transformation pipelines (.tran.yaml) for model logic
- Orchestration pipelines (.orch.yaml) for execution coordination

## dbt Project Structure Mapping

| dbt Artifact | Matillion Equivalent | Purpose |
|--------------|---------------------|----------|
| `models/staging/*.sql` | Transformation pipeline per model | Staging layer transformations |
| `models/intermediate/*.sql` | Transformation pipeline per model | Intermediate transformations |
| `models/marts/*.sql` | Transformation pipeline per model | Final business layer |
| `sources.yml` | Table Input components | Source table references |
| `schema.yml` | Pipeline metadata + descriptions | Documentation |
| `macros/*.sql` | Reusable transformation patterns | Shared logic |
| `seeds/*.csv` | Create/load reference tables | Static reference data |
| `dbt_project.yml` | Project folder structure | Organization |
| `tests/*.sql` | Validation components/queries | Data quality checks |

---

## Getting Started

**New to migration? Start here.** This section walks through a simple example before diving into the detailed reference tables below.

### Your First Migration: A Staging Model

Let's convert a common dbt pattern — a staging model that reads from a source, renames columns, and filters data.

**dbt Model (`models/staging/stg_customers.sql`):**

```sql
{{ config(materialized='table') }}

SELECT 
    id AS customer_id,
    first_name,
    last_name,
    email,
    created_at
FROM {{ source('raw', 'customers') }}
WHERE is_deleted = false
```

**Matillion Pipeline (3 components):**

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Table Input │───▶│   Filter    │───▶│Rewrite Table│
│ raw.customers│    │ is_deleted  │    │stg_customers│
│             │    │  = false    │    │             │
└─────────────┘    └─────────────┘    └─────────────┘
```

### Step-by-Step Walkthrough

**Step 1: `{{ source('raw', 'customers') }}` → Table Input**

| dbt Element | Matillion Setting |
|-------------|-------------------|
| `{{ source('raw', 'customers') }}` | Database: (your db), Schema: `RAW`, Table: `CUSTOMERS` |
| Selected columns | Column Names: `ID`, `FIRST_NAME`, `LAST_NAME`, `EMAIL`, `CREATED_AT`, `IS_DELETED` |
| `id AS customer_id` | Handled by Rename component or column alias in output |

Note: For simple column renames, you can use a Rename component after Table Input, or handle in Rewrite Table's column mapping.

**Step 2: `WHERE is_deleted = false` → Filter**

| dbt Element | Matillion Setting |
|-------------|-------------------|
| `WHERE is_deleted = false` | Column: `IS_DELETED`, Comparator: `Is`, Value: `false` |

**Step 3: `{{ config(materialized='table') }}` → Rewrite Table**

| dbt Element | Matillion Setting |
|-------------|-------------------|
| `materialized='table'` | Rewrite Table component (creates/replaces table) |
| Model name: `stg_customers` | Target Table: `STG_CUSTOMERS` |

### Key Differences to Remember

| Concept | dbt | Matillion |
|---------|-----|-----------|
| Source references | `{{ source('schema', 'table') }}` | Table Input with explicit database/schema/table |
| Model references | `{{ ref('model_name') }}` | Table Input pointing to model's output table, or pipeline sources |
| Materialization | `{{ config(materialized='table') }}` | Rewrite Table component |
| Jinja variables | `{{ var('name') }}` | Pipeline variables: `${variable_name}` |
| Project structure | `models/` folders | Project folders in Matillion |

### Ready for More?

Once comfortable with this pattern, use the **Core Concept Mapping** below to convert more complex models with CTEs, joins, and incremental logic.

---

## Core Concept Mapping

### ref() Function → Pipeline Sources

dbt's `{{ ref('model_name') }}` references become pipeline source connections:

**dbt Pattern:**
```sql
SELECT * FROM {{ ref('stg_customers') }}
```

**Matillion Equivalent:**
- Option 1: Chain transformations via `sources` in the same pipeline
- Option 2: Use [Table Input](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-input) referencing the table created by the upstream model
- Option 3: Run pipelines in sequence via orchestration

### source() Function → Table Input

dbt's `{{ source('schema', 'table') }}` becomes a Table Input component:

**dbt Pattern:**
```sql
SELECT * FROM {{ source('raw_data', 'customers') }}
```

**Matillion Equivalent:**
- [Table Input](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-input) with explicit database/schema/table
- Store connection details in pipeline variables for flexibility

### Materializations

| dbt Materialization | Matillion Component | Notes |
|--------------------|---------------------|-------|
| `table` | [Rewrite Table](https://docs.matillion.com/data-productivity-cloud/designer/docs/rewrite-table) | Full table replacement |
| `view` | [Create View](https://docs.matillion.com/data-productivity-cloud/designer/docs/create-view) (Orchestration) | Create or replace view |
| `incremental` | [Table Update](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-update) or pattern | See incremental section |
| `ephemeral` | Inline transformation | Chain components without output |

### config() Block → Pipeline Configuration

| dbt config | Matillion Equivalent |
|------------|---------------------|
| `schema` | Output component schema parameter |
| `alias` | Output table name parameter |
| `tags` | Pipeline metadata/folder organization |
| `pre_hook` | Orchestration components before Run Transformation |
| `post_hook` | Orchestration components after Run Transformation |
| `persist_docs` | Pipeline metadata description |
| `unique_key` | Key columns in Table Update |

---

## Converting dbt Models

### Step 1: Analyze Model Structure

Identify the components of the dbt model:
1. **Source tables**: `{{ source() }}` or `{{ ref() }}` calls
2. **CTEs**: Common Table Expressions (WITH clauses)
3. **Transformations**: SELECT logic, joins, aggregations
4. **Filters**: WHERE clauses
5. **Output**: Materialization type and target

### Step 2: Decompose CTEs to Components

Each CTE typically becomes one or more visual components:

**dbt Model with CTEs:**
```sql
WITH source_data AS (
    SELECT * FROM {{ source('raw', 'orders') }}
    WHERE status = 'completed'
),

enriched AS (
    SELECT 
        order_id,
        customer_id,
        amount,
        amount * 0.1 AS tax_amount
    FROM source_data
),

aggregated AS (
    SELECT 
        customer_id,
        SUM(amount) AS total_amount,
        COUNT(*) AS order_count
    FROM enriched
    GROUP BY customer_id
)

SELECT * FROM aggregated
```

**Matillion Pipeline:**
```
[Table Input: raw.orders] ─► [Filter: status=completed] ─► [Calculator: tax_amount] ─► [Aggregate: by customer_id] ─► [Rewrite Table]
```

### Step 3: Map Transformations

Use the component mapping reference:

| Model Element | Matillion Component |
|---------------|---------------------|
| SELECT columns | [Table Input](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-input) column selection |
| WHERE clause | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) |
| Calculated columns | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) |
| CASE expressions | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) |
| GROUP BY + aggregations | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) |
| JOINs | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) |
| UNION | [Union](https://docs.matillion.com/data-productivity-cloud/designer/docs/union) |
| Window functions | [Calculator](https://docs.matillion.com/data-productivity-cloud/designer/docs/calculator) or [Rank](https://docs.matillion.com/data-productivity-cloud/designer/docs/rank) |
| DISTINCT | [Distinct](https://docs.matillion.com/data-productivity-cloud/designer/docs/distinct) |

---

## Handling Incremental Models

dbt incremental models require special patterns in Matillion:

### Simple Incremental (Append New)

**dbt Pattern:**
```sql
{{ config(materialized='incremental') }}

SELECT * FROM {{ source('raw', 'events') }}
{% if is_incremental() %}
    WHERE event_time > (SELECT MAX(event_time) FROM {{ this }})
{% endif %}
```

**Matillion Pattern:**
1. Create orchestration pipeline with:
   - [Query Result to Scalar](https://docs.matillion.com/data-productivity-cloud/designer/docs/query-result-to-scalar) to get max(event_time)
   - Store result in pipeline variable
2. Transformation pipeline with:
   - [Table Input](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-input) from source
   - [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) where event_time > ${max_event_time}
   - [Table Output](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-output) to append rows

### Incremental with Unique Key (Upsert)

**dbt Pattern:**
```sql
{{ config(
    materialized='incremental',
    unique_key='order_id'
) }}
```

**Matillion Pattern:**
- Use [Table Update](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-update) with:
  - Key column(s) for matching
  - Update type: Update and Insert

### Incremental with merge_update_columns

**dbt Pattern:**
```sql
{{ config(
    materialized='incremental',
    unique_key='id',
    merge_update_columns=['updated_at', 'status']
) }}
```

**Matillion Pattern:**
- [Table Update](https://docs.matillion.com/data-productivity-cloud/designer/docs/table-update) with:
  - Specific column mappings for update
  - Key columns for matching

---

## Converting Jinja Templates

### Variables → Pipeline Variables

**dbt:**
```sql
{{ var('start_date') }}
```

**Matillion:**
- Create pipeline variable `start_date`
- Reference as `${start_date}` in parameters

### Environment Variables

**dbt:**
```sql
{{ env_var('WAREHOUSE') }}
```

**Matillion:**
- Use environment defaults or pipeline variables
- Reference as `[Environment Default]` or `${variable_name}`

### Conditional Logic

**dbt:**
```sql
{% if target.name == 'prod' %}
    schema_name
{% else %}
    dev_schema_name
{% endif %}
```

**Matillion:**
- Use environment-level configuration
- Or conditional orchestration with [If](https://docs.matillion.com/data-productivity-cloud/designer/docs/if) component

---

## Converting dbt Macros

Macros can be converted to:

### Option 1: Reusable Transformation Pipeline
For macros that produce result sets:
- Create transformation pipeline
- Call via [Run Transformation](https://docs.matillion.com/data-productivity-cloud/designer/docs/run-transformation) with parameter overrides

### Option 2: SQL Snippet Library
For expression-level macros:
- Document SQL equivalents
- Reuse in Calculator components

### Option 3: Pipeline Variables
For configuration macros:
- Store values in variables
- Reference throughout pipeline

### Common dbt Utility Macros

| dbt Macro | Matillion Equivalent |
|-----------|---------------------|
| `{{ dbt_utils.star() }}` | List all columns in Table Input |
| `{{ dbt_utils.surrogate_key() }}` | Calculator with MD5/SHA hash |
| `{{ dbt_utils.pivot() }}` | [Pivot](https://docs.matillion.com/data-productivity-cloud/designer/docs/pivot) component |
| `{{ dbt_utils.unpivot() }}` | [Flatten Variant](https://docs.matillion.com/data-productivity-cloud/designer/docs/flatten-variant) |
| `{{ dbt_utils.date_spine() }}` | [SQL](https://docs.matillion.com/data-productivity-cloud/designer/docs/sql) with GENERATOR |
| `{{ dbt_utils.group_by() }}` | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) component |

---

## Converting dbt Tests

### Generic Tests

| dbt Test | Matillion Approach |
|----------|-------------------|
| `unique` | [Aggregate](https://docs.matillion.com/data-productivity-cloud/designer/docs/aggregate) COUNT vs COUNT DISTINCT; assert equal |
| `not_null` | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) IS NULL; assert count = 0 |
| `accepted_values` | [Filter](https://docs.matillion.com/data-productivity-cloud/designer/docs/filter) NOT IN values; assert count = 0 |
| `relationships` | [Join](https://docs.matillion.com/data-productivity-cloud/designer/docs/join) and check for orphans |

### Custom Tests
Convert custom test SQL to validation orchestration pipelines that:
1. Run test query
2. Check result against expected outcome
3. Fail pipeline on assertion failure

---

## Converting Seeds

dbt seeds (CSV files) can be loaded via:

1. **One-time load**: Load CSV to cloud storage, use load component to create table
2. **Create Table + Insert**: Use [Create Table](https://docs.matillion.com/data-productivity-cloud/designer/docs/create-table-v2) with data from pipeline variable
3. **Direct SQL**: For small datasets, use [SQL Script](https://docs.matillion.com/data-productivity-cloud/designer/docs/sql-script) with INSERT statements

---

## Project Organization

### Recommended Folder Structure

```
project/
├── staging/                    # ← models/staging
│   ├── stg_customers.tran.yaml
│   └── stg_orders.tran.yaml
├── intermediate/               # ← models/intermediate
│   └── int_customer_orders.tran.yaml
├── marts/                      # ← models/marts
│   ├── core/
│   │   └── customers.tran.yaml
│   └── finance/
│       └── revenue.tran.yaml
└── orchestration/              # ← dbt run coordination
    ├── run_staging.orch.yaml
    ├── run_marts.orch.yaml
    └── daily_build.orch.yaml
```

### Execution Orchestration

Replace `dbt run` with orchestration pipeline that:
1. Runs staging transformations (parallel where independent)
2. Runs intermediate transformations
3. Runs mart transformations
4. Runs validation/tests

Use [Run Transformation](https://docs.matillion.com/data-productivity-cloud/designer/docs/run-transformation) components with:
- Parallel execution for independent models
- Sequential execution for dependent models
- Error handling via failure transitions

---

## Customization

To adapt this skill for your organization:

1. **Macro library**: Document your custom macros and their Matillion equivalents
2. **Naming conventions**: Map dbt naming patterns to Matillion standards
3. **Environment mapping**: Define how dbt targets map to Matillion environments
4. **Testing standards**: Establish test migration and validation requirements
5. **Documentation**: Define how to preserve dbt docs in pipeline metadata

## Tips for Successful Migration

- **Preserve lineage**: Use consistent naming to trace back to dbt sources
- **Document dependencies**: Note which pipelines depend on others
- **Start with staging**: Migrate staging models first, then build up layers
- **Test each layer**: Validate transformations before building dependent models
- **Maintain documentation**: Transfer dbt descriptions to pipeline metadata
- **Consider hybrid approach**: Complex Jinja logic may remain as SQL temporarily
- **Use visual components**: Even complex dbt SQL can usually decompose to visual components