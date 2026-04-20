# ROADMAP.md

### Season 25/26 Close-Out & Season 26/27 Reset Plan

---

## Current Status (Season 25/26 — Active Close-Out)

The foundational data pipeline is complete. All 13 XML report types have been mapped, documented, and have working Python parsers. The core Tableau dashboard is live. The system is functional but operating on imperfect data inherited from a period of incomplete data entry and knowledge transition.

**Active now:** The uniform room is in active close-out mode. Uniforms are returning. Nightly reports are being issued to management. The Power BI migration pipeline is being built in parallel.

The primary challenge for this season's close is not technical — it is operational: collecting uniforms, auditing physical inventory, and beginning the data cleanup that will make Season 26/27 the clean starting point.

### Nightly Reporting (Active)

During close-out, nightly status reports are issued to management tracking:
- Total unassigned uniforms
- Prior employee returns (garments still assigned to departed employee profiles)
- No-RFID returns (items returned with no readable tag — highest financial risk category)
- Excel attachments for department-level accountability

See `OPERATIONS_REPORTING.md` for full workflow, KPI definitions, and communication templates.

---

## Phase 1: Season 25/26 Close-Out

### Uniform Collection

* ✅ Initiated — uniforms actively returning to the office
* Prioritize departments with highest apparent gap in system data
* Document which employees did not return items (becomes the real missing list)

### Physical Re-Inventory

* Conduct physical count of all garments in the uniform room
* Compare physical count to system "In Slot / In Garment Room" records
* Flag discrepancies for follow-up

### Employee Profile Audit

* Identify all profiles in Uniform Manager with no Employee\_Serial\_Number
* Cross-reference with current HR roster to determine if still employed
* Deactivate or correct records as appropriate

### Departed Employee Cleanup

* Pull active employees from RPOS HR export
* Compare to Uniform Manager active employee list
* Flag Uniform Manager profiles for employees who are no longer with the resort

### Missing Equipment Report

* After physical re-inventory is complete, generate a formal missing garments report
* This report is only meaningful after ghost inventory and departure cleanup are done
* Document by department and garment type

### Power BI Migration (In Progress)

* ✅ Employee Raw Data query — confirmed working in Power BI
* ✅ Garment Report Detailed query — rewritten with Table.Pivot and try...otherwise null patterns
* ⏳ Full validation of Garment Report query against production data
* ⏳ Remaining 11 report types — apply same patterns when time allows
* See `POWERBI_MIGRATION.md` for full technical status

---

## Phase 2: Season 26/27 Reset (Target: Pre-Season Onboarding)

### Data Foundation

* Remove all ghost/legacy inventory from Uniform Manager (retired, lost, or aged-out garments)
* Correct cross-resort assignment errors (garments showing wrong Location values)
* Standardize asset type and style naming conventions across all departments
* Configure par levels for all active employee roles
* Establish and document data entry protocols for new employee profile creation (mandatory ID entry)

### System Access

* Pursue SQL-level access to the Uniform Manager database
  + Would enable: bulk data cleanup, direct Tableau/Power BI connection, automated exports, complex queries
  + Current limitation: all data access is via Crystal Reports XML exports only
* Evaluate Tableau Cloud or Tableau Server
  + Would enable: SharePoint embedding, automated data refresh, Row Level Security
  + Currently blocked by Vail IT policy for Tableau Public embedding
* Complete Power BI migration for all 13 report types
  + Eliminates Python dependency for non-developer team members
  + Enables Power BI Service scheduled refresh (with SharePoint XML as source)

### Dashboard Expansion

* New hire pipeline dashboard — weekly view of incoming employees by department for proactive uniform prep
* Replacement/aging dashboard — garments past replacement threshold by type, budget justification tool
* Reconciliation dashboard — system-assigned vs physically confirmed, post-cleanup missing garment view
* Size audit dashboard — Incorrect Sizes + Missing Sizes combined in one actionable view
* Inventory health scorecard — assigned vs unassigned vs loaned by department with color coding
* **Nightly operations dashboard** — automated version of current manual nightly report, including RFID return rate, prior employee backlog aging, and night-over-night trend

### Automation (If Power Automate Approved)

* Weekly new hire alert — triggered from New Employees Report, notify uniform room to prep packages
* Replacement threshold alert — notify when a department's aging garments cross a defined threshold
* **Nightly report automation** — generate and distribute nightly operations email automatically from Power BI or Excel trigger

---

## Phase 3: Long-Term Vision (Season 27/28+)

* Direct SQL connection from Tableau/Power BI to Uniform Manager database (no manual exports)
* Automated nightly or weekly data refresh
* RFID scanning sessions as part of regular operations (not just onboarding)
* Row Level Security so department managers only see their own data
* Full par level configuration across all departments and roles
* Integration workflow proposal to Vail Resorts IT for PeopleSoft → Uniform Manager employee sync

---

## Known Blockers

| Blocker | Impact | Owner |
| --- | --- | --- |
| No SQL database access | Bulk cleanup requires manual work in UI | IT / Software vendor |
| Vail IT blocks Tableau Public embedding | No SharePoint dashboard | Vail IT policy |
| No PeopleSoft integration | All employee profiles created manually | Systemic — no easy fix |
| Personnel — one person overseeing this system | Bandwidth constraint on all phases | Staffing |
| Ghost inventory volume unknown | Can't produce accurate missing count | Requires physical audit |
| No-RFID returned items | Untrackable without manual re-tagging | Uniform room operations |

---

## Notes for Incoming Team Members or AI Agents

* Do not generate a "missing garment" count until Phase 1 cleanup is complete. The current number is inflated and will mislead.
* Season 26/27 is the real fresh start. Season 25/26 is the foundation-building and knowledge-recovery phase.
* Every decision made so far is documented in `DECISIONS.md`. Read it before changing anything.
* The Tableau dashboard is intentionally simplified for management. More detailed views exist in the underlying CSVs.
* The Power BI migration is a parallel effort — do not decommission the Python pipeline until Power BI queries are validated against production data for all 13 report types.
* No-RFID returns are the highest-risk inventory category and should always be tracked and communicated separately from general unassigned inventory. See `OPERATIONS_REPORTING.md`.
* This project has significant potential once the data quality baseline is established. The software is capable. The data just needs cleaning.
