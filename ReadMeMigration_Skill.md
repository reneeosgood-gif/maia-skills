# Migration Skills Cookbook

**A collection of reusable skills for migrating legacy data pipelines to Matillion's visual, low-code platform.**

---

## Installation

### Step 1: Download and Extract

Download the `migration-skills-cookbook.zip` file and extract it. You should see a folder structure like this:

```
migration-skills-cookbook/
├── README.md                      ← This file
├── alteryx-migration/
│   └── SKILL.md
├── bi-logic-extraction/
│   └── SKILL.md
├── code-to-visual/
│   └── SKILL.md
├── dbt-migration/
│   └── SKILL.md
└── informatica-migration/
    └── SKILL.md
```

### Step 2: Locate Your Matillion Project

Find your Matillion project folder. This is the Git repository connected to your Matillion project.

### Step 3: Create the Skills Folder

In your project, create the following folder path if it doesn't exist:

```
your-project/
└── .matillion/
    └── maia/
        └── skills/      ← Create this folder
```

### Step 4: Copy the Skill Folders

Copy all the skill folders (NOT the outer `migration-skills-cookbook` folder) into the `skills/` folder:

```
your-project/
└── .matillion/
    └── maia/
        └── skills/
            ├── README.md
            ├── alteryx-migration/
            │   └── SKILL.md
            ├── bi-logic-extraction/
            │   └── SKILL.md
            ├── code-to-visual/
            │   └── SKILL.md
            ├── dbt-migration/
            │   └── SKILL.md
            └── informatica-migration/
                └── SKILL.md
```

### Step 5: Commit and Push

Commit the new files to your Git repository and push. The skills will now be available in your Matillion project.

### Verification

Once installed, you can verify the skills are available by asking Maia:

> "What migration skills are available?"

---

## About This Cookbook

> **A note on Matillion's built-in conversion tools:** Matillion includes built-in migration capabilities that can automatically parse and convert source files — such as Informatica XML exports, Alteryx workflows, dbt models, and SQL scripts — directly into visual pipelines. This cookbook is designed to complement those tools, not replace them. Use it to plan and scope migration projects, understand the logic behind automated conversions, train team members on mapping concepts, handle edge cases that require manual intervention, and share migration knowledge with stakeholders who may not yet have access to Matillion.

---

## How It Works

1. **Export your artifacts** — Start by exporting your source files (XML, .yxmd, SQL, etc.) from the legacy tool
2. **Let Maia convert** — Maia's built-in migration tools will parse your files and generate equivalent visual pipelines
3. **Validate and refine** — Compare outputs between source and target, then iterate until results match
4. **Go deeper with the cookbook** — Use our Migration Skills Cookbook to handle edge cases, train your team, and customize results to your standards

---

## Overview

This cookbook provides standardized guidance for converting pipelines from various legacy tools into Matillion. Each skill contains component mappings, function conversions, and best practices to ensure consistent, high-quality migrations.

**Key Principles:**

- Visual components preferred over SQL-based solutions
- Platform-flexible (Snowflake, Databricks, Redshift)
- Organization-agnostic for easy customization
- Comprehensive documentation for each source platform

---

## Available Skills

| Skill | Source Platform | Description |
|-------|-----------------|-------------|
| `informatica-migration` | Informatica PowerCenter | Extracts business logic from XML exports and rebuilds as visual pipelines |
| `alteryx-migration` | Alteryx Designer | Parses .yxmd workflow files and converts tools to Matillion components |
| `code-to-visual` | SQL / Python / Pandas | Refactors raw scripts into visual, component-based pipelines |
| `dbt-migration` | dbt (data build tool) | Converts SQL models and YAML configs to visual transformations |
| `bi-logic-extraction` | Tableau, Qlik, Power BI | Moves embedded BI logic upstream into the data warehouse layer |

---

## Skill Selection Guide

**Choose your skill based on what you're migrating:**

| If You Have... | Use This Skill |
|----------------|----------------|
| Informatica PowerCenter mappings, sessions, or workflows | `informatica-migration` |
| Alteryx .yxmd, .yxwz, or .yxmc files | `alteryx-migration` |
| Standalone SQL scripts or stored procedures | `code-to-visual` |
| Python scripts using Pandas or PySpark | `code-to-visual` |
| dbt project with models, macros, and tests | `dbt-migration` |
| Tableau workbooks with calculated fields | `bi-logic-extraction` |
| Qlik apps with script logic or expressions | `bi-logic-extraction` |
| Power BI reports with DAX measures | `bi-logic-extraction` |
| Looker projects with LookML definitions | `bi-logic-extraction` |

---

## Quick Start

**Step 1: Identify Your Source**

Determine which platform or tool contains the logic you want to migrate.

**Step 2: Review the Relevant Skill**

Open the skill file and review:

- Component mapping tables
- Function conversion reference
- Migration workflow steps

**Step 3: Analyze Source Logic**

Document the transformations, calculations, and data flows in your source.

**Step 4: Build Matillion Pipelines**

Create visual pipelines using the component mappings as your guide.

**Step 5: Validate Results**

Compare output data between source and Matillion to ensure accuracy.

---

## Skill Contents

Each skill includes the following sections:

| Section | Purpose |
|---------|----------|
| **Scope** | Supported artifacts and target outputs |
| **Component Mapping** | Source concepts → Matillion components with documentation links |
| **Function Conversion** | Platform functions → SQL equivalents for each warehouse |
| **Migration Workflow** | Step-by-step process from extraction to validation |
| **Customization** | Guidance for adapting to organization-specific standards |
| **Tips** | Best practices for successful migration |

---

## Component Reference

**Common Matillion components used across all migrations:**

| Component | Purpose | Documentation |
|-----------|---------|---------------|
| Table Input | Read source data from warehouse tables | docs.matillion.com/...table-input |
| Filter | Apply row-level filtering conditions | docs.matillion.com/...filter |
| Calculator | Create calculated columns and expressions | docs.matillion.com/...calculator |
| Aggregate | Group data and apply aggregation functions | docs.matillion.com/...aggregate |
| Join | Combine datasets using SQL-style joins | docs.matillion.com/...join |
| Union | Stack multiple datasets vertically | docs.matillion.com/...union |
| Distinct | Remove duplicate rows | docs.matillion.com/...distinct |
| Rank | Add row numbers and ranking | docs.matillion.com/...rank |
| Rename | Change column names | docs.matillion.com/...rename |
| Convert Type | Change column data types | docs.matillion.com/...convert-type |
| Rewrite Table | Write output to warehouse (full replace) | docs.matillion.com/...rewrite-table |
| Table Output | Append rows to existing table | docs.matillion.com/...table-output |
| Table Update | Update/upsert existing rows | docs.matillion.com/...table-update |

---

## Why Migrate to Visual Pipelines?

| Benefit | Description |
|---------|-------------|
| **Maintainability** | Visual pipelines are easier to understand, modify, and troubleshoot |
| **Collaboration** | Business analysts can review and contribute to data logic |
| **Documentation** | Self-documenting flow with clear component purposes |
| **Governance** | Built-in lineage tracking and version control |
| **Performance** | Push-down execution leverages warehouse compute power |
| **Reusability** | Components and pipelines can be templated and shared |
| **Testability** | Sample data at any transformation stage |

---

## Customization Guide

To adapt these skills for your organization:

**1. Naming Conventions**

Define standards for:

- Pipeline names (e.g., `<domain>/<entity>-<purpose>.tran.yaml`)
- Component names (e.g., descriptive, action-based names)
- Output table names (e.g., `<layer>_<domain>_<entity>`)

**2. Folder Structure**

Organize migrated pipelines by:

- Source system
- Business domain
- Data layer (staging, intermediate, marts)

**3. Testing Requirements**

Establish validation criteria:

- Row count comparisons
- Sample data spot-checks
- Aggregate value matching
- Data type verification

**4. Documentation Standards**

Require for each migration:

- Pipeline metadata descriptions
- Source-to-target mapping documentation
- Transformation logic explanations

---

## Migration Checklist

Use this checklist for each migration project:

- [ ] Source artifacts exported and documented
- [ ] Component mapping completed
- [ ] Function conversions identified
- [ ] Matillion pipelines created
- [ ] Sample data validated at each stage
- [ ] Full dataset comparison completed
- [ ] Pipeline metadata documented
- [ ] Stakeholder sign-off obtained
- [ ] Source system decommission planned

---

## Support Resources

**Matillion Documentation**

- Designer Guide: docs.matillion.com/data-productivity-cloud/designer
- Component Reference: docs.matillion.com/data-productivity-cloud/designer/docs
- Best Practices: docs.matillion.com/data-productivity-cloud/designer/docs/best-practices

**Getting Help**

- Matillion Community: community.matillion.com
- Matillion Support: support.matillion.com

---

## Version History

| Version | Date | Changes |
|---------|------|----------|
| 1.0 | March 2026 | Initial release with 5 migration skills |

---

## Troubleshooting

**Skills not appearing?**

- Verify the folder path is exactly `.matillion/maia/skills/`
- Check that each skill has a `SKILL.md` file (not `skill.md` — case matters)
- Ensure changes are committed and pushed to Git
- Refresh your Matillion project

**Skill not activating?**

- Reference skills by their folder name (e.g., "Use the alteryx-migration skill")
- Check that the SKILL.md file has valid YAML frontmatter with `name` and `description`

---

## License and Usage

This cookbook is provided as-is for use in Matillion data pipeline projects. You are free to:

- Use these skills in your organization
- Modify and customize for your needs
- Share with colleagues and partners

Attribution appreciated but not required.

---

## Feedback and Contributions

To suggest improvements or report issues:

- Contact the person who shared this cookbook with you
- Or submit feedback through your organization's data team

---

*This cookbook is designed to be shared across organizations. Customize the skills and this guide to match your specific standards and requirements.*