# ARCHITECTURE.md

### Uniform Management Data System — Full Architecture Reference

---

## Overview

The system connects three layers:

1. **Source** — Uniform Manager 2.12.33 (Crystal Reports XML exports)
2. **Transform** — Python parser scripts (one per report type) — *production pipeline*
3. **Reporting** — Tableau dashboard (CSV inputs, joined with HR data) — *production*

A second pipeline is actively being built in parallel:

2b. **Transform (v2)** — Power Query M directly inside Power BI
3b. **Reporting (v2)** — Power BI dashboard — *in development, Season 25/26*

No direct database connection exists. All data flows through manual XML exports.

---

## Organizational Hierarchy

Every record in Uniform Manager follows a 4-level organizational structure. This hierarchy appears in all 13 report types and is the primary grouping/filtering structure throughout the system.

```
Level 1: Organisation    → "Stowe" (always — for our records)
Level 2: Division        → e.g., "Resort Operations", "Skier Services", "Mountain Dining"
Level 3: Department      → e.g., "Lift Operations", "Ski Patrol", "Food & Beverage"
Level 4: Location        → Should always be "Stowe" — non-Stowe values = user error
```

> **Critical:** If Location shows other resort names (e.g., Breckenridge, Afton Alps, Heavenly), this is operator data entry error — not a physical transfer. Filter by Organisation = "Stowe" as the primary safeguard.

---

## The Key Join Field

**`Employee_Serial_Number`** is the single field that connects all data sources.

* In Uniform Manager: entered manually at employee profile creation
* In PeopleSoft / RPOS: auto-assigned by the HR system
* In Tableau / Power BI: used as the join key between all data sources

> If this field is blank on an employee record, that record cannot be joined to any other system. This is the most common and most impactful data quality issue in the entire pipeline.

---

## Data Pipeline — Production (Python → Tableau)

```
STEP 1: Export from Uniform Manager
─────────────────────────────────────
Uniform Manager → Reports → Crystal Reports XML
13 different report types exported manually
Saved to local folder: C:\Users\[user]\Desktop\VAIL\xml.ddbb-uniforms\

STEP 2: Parse with Python
─────────────────────────────────────
Run each parser script in the same folder as the XML files
Each script produces one CSV with the same base name as the XML

Input:  [report name].xml
Script: parse_[report name].py  (spaces replaced with underscores)
Output: [report name].csv       (spaces replaced with underscores)

STEP 3: Load into Tableau
─────────────────────────────────────
Primary source:     employee_garments_raw.csv
Secondary source:   HR status CSV (from RPOS/PeopleSoft export)
Join type:          Many-to-One on Employee_Serial_Number
Additional sources: any of the other 11 CSVs as needed per dashboard view
```

---

## Data Pipeline — In Development (Power Query M → Power BI)

```
STEP 1: Export from Uniform Manager (same as above)
─────────────────────────────────────
XML files saved to SharePoint (personal drive) for Power BI connectivity

STEP 2: Transform with Power Query M (inside Power BI Desktop)
─────────────────────────────────────
XML loaded directly via SharePoint connector
Power Query M scripts handle nested XML flattening
Key patterns:
  - Table.Pivot for single-pass field expansion (avoids timeout on large files)
  - GetText helper with try...otherwise null for empty/self-closing XML tags
  - Table.ExpandTableColumn for nested child record expansion
  - No intermediate CSV files

STEP 3: Report in Power BI
─────────────────────────────────────
Data transformed in-memory by Power Query
HR status data joined inside Power BI data model
Dashboard published to Power BI Service (pending)
```

> See `POWERBI_MIGRATION.md` for full technical reference including patterns, known issues, and migration status per report type.

---

## All 13 Report Types

| # | Report Name | Structure | Primary Use |
| --- | --- | --- | --- |
| 1 | Aging Report Raw | Flat | Lifecycle data — replacement flags |
| 2 | Aging Report | 6-level nested | Lifecycle + assignment status |
| 3 | Assignment Par Levels | 4-level nested | Gap analysis (par vs actual) |
| 4 | Employee Listing Report | 5-level nested | Employee directory + lockers |
| 5 | Employee Master List | 5-level nested | Employee + garments + aging |
| 6 | Employee Raw Data With Assigned Garments | Flat | **PRIMARY DASHBOARD SOURCE** |
| 7 | Employee Raw Data | Flat | Employee directory + job + FT/PT |
| 8 | Garment Report Detailed | 7-level nested | Full garment record + RFID |
| 9 | Incorrect Sizes Report | 5-level nested | Wrong size flags |
| 10 | Inventory Flash Report | 6-level / GroupFooter | Aggregated counts by style/dept |
| 11 | Inventory Raw Data | Flat | Current availability snapshot |
| 12 | Missing Sizes Report | 4-level nested | Missing size data audit |
| 13 | New Employees Report | 6-level nested | New hires by week |

---

## XML Structure Types

Crystal Reports exports one of three structural patterns:

### Flat (Details Level="1")

All data in Detail rows. One row = one record. Easiest to parse.
Reports: Aging Report Raw, Employee Raw Data With Assigned Garments, Employee Raw Data, Inventory Raw Data

### Nested (Group hierarchy)

Data inherited from parent Group elements down to Detail rows.
Parser must walk the tree and carry parent values into each child row.
Reports: Aging Report, Assignment Par Levels, Employee Listing, Employee Master List, Garment Report Detailed, Incorrect Sizes, Missing Sizes, New Employees

### GroupFooter-only

No Detail rows. Pre-aggregated counts live in GroupFooter XML nodes.
Reports: Inventory Flash Report (only one of the 13)

---

## Join Map

All supported joins between the CSV outputs:

| Left File | Right File | Join Field | Cardinality | Use Case |
| --- | --- | --- | --- | --- |
| Employee Raw Data With Garments | HR Status (RPOS) | Employee\_Serial\_Number | Many:One | Core dashboard |
| Employee Raw Data With Garments | Employee Raw Data | Employee\_Serial\_Number | Many:One | Add job title + FT/PT |
| Employee Master List | Aging Report Raw | Asset\_Serial\_Number | One:One | Garment aging per employee |
| Garment Report Detailed | Aging Report | Serial\_Number | One:One | RFID + lifecycle combined |
| New Employees Report | Employee Raw Data With Garments | Employee\_Serial\_Number | One:Many | Check if new hires have garments |
| Assignment Par Levels | Employee Raw Data With Garments | Employee\_Name (approx) | One:Many | Gap vs actual — imprecise |
| Incorrect Sizes Report | Employee Raw Data With Garments | Employee\_Name (approx) | One:Many | Flag wrong sizes |
| Missing Sizes Report | Employee Listing Report | Employee\_Name (approx) | One:One | Add IDs to missing size records |
| Inventory Flash Report | Inventory Raw Data | Type + Style + Dept | One:Many | Validate summary vs raw |

> **Warning:** Name-based joins are unreliable. Spelling inconsistencies, duplicate names, and cross-resort records all cause false matches. Use serial number joins wherever possible.

---

## HR Data Source (RPOS)

A separate CSV exported from RPOS (the PeopleSoft-connected payroll system) provides current employment status. This file is not from Uniform Manager.

Key fields used from RPOS:

* Employee ID (maps to Employee\_Serial\_Number)
* Pay\_Status — Active / Terminated / Leave
* Empl\_Class — employment classification
* Full\_Part — Full Time / Part Time

This file is joined Many-to-One to the primary garment file in Tableau (and Power BI in development) to filter for currently active employees.

---

## Python Parser Technical Notes

* Encoding: `latin-1` for CSV input files, `utf-8` for all output CSVs
* XML namespace: `urn:crystal-reports:schemas:report-detail`
* Serial numbers treated as strings throughout (never cast to int/float) to preserve leading zeros
* Asset serial numbers in some files are stored as floats (e.g., `186273.00`) — parser cleans to integer
* File paths with spaces: use raw strings (`r"..."`) in Python
* 100–150 lines of XML is sufficient to map any new report's structure before writing a parser
* All parsers follow the same pattern: walk the XML tree, carry parent group values into child rows, write to CSV

---

## Power Query M Technical Notes

* XML files loaded via SharePoint connector (not local file path — breaks when published to Power BI Service)
* All text extraction uses the `GetText` helper with `try...otherwise null` to handle self-closing/empty tags
* Field expansion uses `Table.Pivot` (single-pass) — never `Table.SelectRows` per row on large tables
* Deduplication is intentionally omitted pending raw data inspection (see DECISIONS.md D15)
* Full patterns and known issues documented in `POWERBI_MIGRATION.md`

---

## Software Context

**Uniform Manager 2.12.33** by Foundation LogicSystems

* Hospitality/resort RFID asset tracking platform
* Licensed for 300 users, 500,000 employees, 1,000,000 garments
* No native API or database export — all data access via Crystal Reports XML
* No integration with PeopleSoft or any Vail Resorts HR system
* Website: http://www.uniformmanager.com

Estimated 80% of platform functionality remains unexplored as of Season 25/26.
SQL-level database access would significantly expand capabilities — currently under evaluation.
