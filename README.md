# Uniform-ST-VR
### Stowe Mountain Resort — Uniform Management Data System
**Vail Resorts | Season 25/26 | Internal Operations**

---

## What This Project Does

This repository documents the complete data pipeline built to extract, parse, and visualize uniform inventory data from **Uniform Manager 2.12.33** (Foundation LogicSystems) — the RFID-based asset tracking platform used at Stowe Mountain Resort.

The system bridges the gap between Uniform Manager's Crystal Reports XML exports and a Tableau dashboard used by resort management to track uniform distribution, inventory health, and employee garment assignments.

---

## The Problem This Solves

Uniform Manager is a powerful but complex platform. It has no native connection to PeopleSoft (the HR system), requires fully manual data entry, and its reporting output is Crystal Reports XML — not directly usable in Tableau or Excel without transformation.

This project builds the translation layer between raw system exports and actionable management reporting.

---

## System Stack

```
Uniform Manager 2.12.33
        │
        ▼
Crystal Reports XML Exports (13 report types)
        │
        ▼
Python Parser Scripts (one per report type)
        │
        ▼
Flat CSV Files
        │
        ▼
Tableau Dashboard (Tableau Public)
```

---

## Repository Structure

| File | Purpose |
|------|---------|
| `README.md` | This file — project overview and navigation |
| `ARCHITECTURE.md` | Full data pipeline, report types, org hierarchy, join map |
| `DATA_DICTIONARY.md` | Field-by-field reference for all 13 report types |
| `CONSTRAINTS.md` | Known limitations, data quality issues, critical disclaimers |
| `DECISIONS.md` | Why key technical and design decisions were made |
| `ROADMAP.md` | Season 25/26 close-out priorities and Season 26/27 target reset |
| `USE_CASES.md` | What each data file is best used for, Tableau strategy |
| `TABLEAU_GUIDE.md` | Dashboard build guide, joins, calculated fields, chart types |
| `DEBUGGING.md` | Common parsing issues and how to resolve them |

---

## Current Status

- ✅ All 13 XML report types mapped and documented
- ✅ Python parsers complete for all 13 report types
- ✅ Core Tableau dashboard live on Tableau Public
- ✅ Employee-garment join with HR status data operational
- ⏳ Physical inventory reconciliation — pending Season 25/26 close
- ⏳ Ghost inventory cleanup — targeted for Season 26/27
- ⏳ SQL-level database access — under evaluation

---

## Tableau Dashboard

Live at: `https://public.tableau.com/app/profile/j.vignatti/viz/uniform_project/StoweUniforms`

> Note: SharePoint iframe embedding is currently blocked by Vail IT policy for Tableau Public.
> Share the direct link as the workaround.

---

## Important Warning

**This data is a work in progress.** Known data quality issues — including missing employee IDs, cross-resort assignment errors, and legacy ghost inventory — mean that raw counts from the system should not be treated as final. See `CONSTRAINTS.md` for the full disclaimer before drawing conclusions from any export.

---

## For AI Agents Reading This Repo

This repository is designed to be readable by AI agents continuing this work. Start here, then read in this order:
1. `ARCHITECTURE.md` — understand the full system
2. `CONSTRAINTS.md` — understand the data quality context before touching anything
3. `DATA_DICTIONARY.md` — understand every field in every file
4. `DECISIONS.md` — understand why things were built the way they were
5. `ROADMAP.md` — understand what comes next
6. `TABLEAU_GUIDE.md` — understand the reporting layer

Do not make assumptions about data accuracy without reading `CONSTRAINTS.md` first.
