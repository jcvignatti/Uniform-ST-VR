# Uniform-ST-VR

### Stowe Mountain Resort — Uniform Management Data System

**Vail Resorts | Season 25/26 | Internal Operations**

---

## What This Project Does

This repository documents the complete data pipeline built to extract, parse, and visualize uniform inventory data from **Uniform Manager 2.12.33** (Foundation LogicSystems) — the RFID-based asset tracking platform used at Stowe Mountain Resort.

The system bridges the gap between Uniform Manager's Crystal Reports XML exports and management reporting dashboards used to track uniform distribution, inventory health, and employee garment assignments.

---

## The Problem This Solves

Uniform Manager is a powerful but complex platform. It has no native connection to PeopleSoft (the HR system), requires fully manual data entry, and its reporting output is Crystal Reports XML — not directly usable in Tableau, Power BI, or Excel without transformation.

This project builds the translation layer between raw system exports and actionable management reporting.

---

## System Stack

### Production Pipeline (Python → Tableau)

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

### In Development (Power Query M → Power BI)

```
Uniform Manager 2.12.33
        │
        ▼
Crystal Reports XML Exports → SharePoint (personal drive)
        │
        ▼
Power Query M (inside Power BI Desktop)
        │
        ▼
Power BI Dashboard
```

> The Power BI pipeline is being built in parallel during Season 25/26 close-out. See `POWERBI_MIGRATION.md` for technical details and migration status.

---

## Repository Structure

| File | Purpose |
| --- | --- |
| `README.md` | This file — project overview and navigation |
| `ARCHITECTURE.md` | Full data pipeline, report types, org hierarchy, join map |
| `POWERBI_MIGRATION.md` | Power Query M patterns, migration status, known issues |
| `OPERATIONS_REPORTING.md` | Nightly uniform room reporting workflow, KPIs, email templates |
| `CONSTRAINTS.md` | Known limitations, data quality issues, critical disclaimers |
| `DECISIONS.md` | Why key technical and design decisions were made |
| `ROADMAP.md` | Season 25/26 close-out priorities and Season 26/27 target reset |
| `USE_CASES.md` | What each data file is best used for, Tableau strategy |
| `DEBUGGING.md` | Common parsing issues and how to resolve them |

---

## Current Status

* ✅ All 13 XML report types mapped and documented
* ✅ Python parsers complete for all 13 report types
* ✅ Core Tableau dashboard live on Tableau Public
* ✅ Employee-garment join with HR status data operational
* ✅ Power BI — Employee Raw Data query working
* ✅ Power BI — Garment Report Detailed query rewritten (pending full validation)
* ✅ Active close-out: uniforms returning, nightly reports issued to management
* ⏳ Physical inventory reconciliation — in progress
* ⏳ Power BI — remaining 11 report types
* ⏳ Ghost inventory cleanup — targeted for Season 26/27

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

1. `ARCHITECTURE.md` — understand the full system and both pipelines
2. `CONSTRAINTS.md` — understand the data quality context before touching anything
3. `DECISIONS.md` — understand why things were built the way they were (D1–D15)
4. `ROADMAP.md` — understand what comes next and what is actively in progress
5. `POWERBI_MIGRATION.md` — if working on the Power BI pipeline
6. `OPERATIONS_REPORTING.md` — if working on nightly reporting or management communications
7. `DEBUGGING.md` — common issues and resolutions

Do not make assumptions about data accuracy without reading `CONSTRAINTS.md` first.
Do not decommission the Python pipeline until the Power BI migration is fully validated.
