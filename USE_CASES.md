# USE_CASES.md
### Practical Use Cases — What to Use, When, and Why

---

## Guiding Principle

Management needs to answer three questions from any uniform dashboard:
1. **What do we have?**
2. **What's missing?**
3. **What do we need to do?**

Everything else is noise at the management level. The use cases below are organized by operational need, not by file.

---

## Use Case 1: Core Management Dashboard

**Question:** How many garments are assigned per department? Who has what?

**Primary file:** `employee_garments_raw.csv`
**Joined with:** HR status CSV (RPOS export)
**Join field:** `Employee_Serial_Number`
**Filter:** `Location = "Stowe"` and `Pay_Status = "Active"`

**What you get:** A clean count of active employees and their assigned garments, filterable by department, garment type, and size. This is the live state of the uniform program.

**Tableau chart types:** KPI tiles (total employees, total garments, avg garments per employee), bar chart by department, table view for drill-down.

---

## Use Case 2: Weekly New Hire Uniform Prep

**Question:** Which new employees are starting this week and what do they need?

**Primary file:** `New_employees_Report.csv`
**Cross-reference with:** `assigment_par_levels.csv` (to know what items each role requires)
**Cross-reference with:** `employee_garments_raw.csv` (to check if they already have anything)

**What you get:** A weekly list of new hires by department with job title, allowing the uniform room to pre-pull the correct items for each role before onboarding day.

**Tableau chart type:** Simple table filtered to current week, sorted by department. Optional: timeline bar chart of new hires by week for planning ahead.

**Operational value:** Prevents the scenario where a new employee shows up and nothing is ready for them.

---

## Use Case 3: Gap Analysis (Who Is Under-Uniformed)

**Question:** Which employees don't have everything they're entitled to?

**Primary file:** `assigment_par_levels.csv`
**Key field:** `Gap` (Par_Level minus Assigned — positive = missing items)

**What you get:** A department-by-department view of uniform entitlement vs reality.

**Tableau chart type:** Bar chart of total Gap by department. Table showing individual employees with Gap > 0.

**Critical caveat:** This data is only meaningful if par levels have been configured in Uniform Manager for each role. If Par_Level = 0 for everyone, the Gap will always be 0 regardless of actual assignments. Verify configuration before presenting this view.

---

## Use Case 4: Size Audit

**Question:** Which employees have the wrong size or no size on record?

**File A:** `Incorrect_Sizes_Report.csv` — has the wrong size assigned
**File B:** `Missing_Sizes_Report.csv` — has no size on record at all

**What you get:** Two complementary lists that together form a complete picture of employees who need a fitting or size correction.

**Tableau chart type:** Combined table showing employee + department + garment type + issue type (Incorrect vs Missing). Filter by department for action list.

**Operational value:** Use as a checklist during uniform fitting sessions or collection events.

---

## Use Case 5: Inventory Health Snapshot

**Question:** How much of our inventory is assigned vs sitting in storage?

**Primary file:** `inventory_flash_report.csv`
**Validation file:** `inventory_raw_data.csv`

**What you get:** Pre-aggregated counts of Total, Assigned, Unassigned, and Loaned garments by style and department.

**Tableau chart type:** Stacked bar chart per department showing assigned vs unassigned. Summary KPI tiles for total inventory vs total assigned.

**Note:** This is summary data only — cannot drill to individual serial numbers from the flash report. For individual garment detail, use `garment_report_detailed.csv`.

---

## Use Case 6: Replacement / Aging Analysis

**Question:** Which garments are past their useful life and need to be retired?

**Primary file:** `aging_report_raw.csv`
**Key field:** `Needs_Replacement` (YES/NO)
**Supporting fields:** `Use_Duration_Months`, `Replace_Duration_Months`, `Asset_Type`, `Department`

**What you get:** A count of garments that have exceeded their replacement threshold, broken down by department and garment type.

**Tableau chart type:** Bar chart of Needs_Replacement = YES by garment type. Scatter plot of Use_Duration vs Replace_Duration to visualize the full aging distribution.

**Budget use:** This view is the primary evidence for requesting new garment purchases. "We have X jackets past their replacement threshold across Y departments" is a concrete purchasing justification.

**Note:** `Use_Count` (cleaning cycles) is unreliable — use duration-based fields instead.

---

## Use Case 7: RFID / Physical Scan Reconciliation

**Question:** Can we match every garment in the system to a physical RFID scan?

**Primary file:** `garment_report_detailed.csv`
**Key field:** `RFID_EPC` (the raw RFID chip code)
**Supporting fields:** `Serial_Number`, `Asset_Status`, `Availability`, `Employee_Serial_Number`

**What you get:** A full list of every garment with its RFID code, current assignment, and physical location status.

**Use:** Export this list and run against RFID scanner output during a physical inventory session. Garments in the system but not found by scanner = physically missing. Garments found by scanner but not in the system = phantom assets (data entry missed).

**Note:** This use case requires an RFID scanning session — not a Tableau dashboard view on its own.

---

## Use Case 8: Reconciliation Dashboard (Post-Cleanup — Season 26/27)

**Question:** How many garments are truly unaccounted for after cleaning the data?

**This use case is not reliable until:**
- Ghost/legacy inventory has been removed from Uniform Manager
- Cross-resort assignment errors have been corrected
- Profiles without Employee IDs have been audited

**When those are complete:**
**Left side:** `employee_garments_raw.csv` filtered to Active employees — garments the system says are assigned
**Right side:** Physical inventory count or RFID scan results
**Gap:** The real missing garment number

**This will be the most important report produced by the system.** It cannot be produced accurately until the data quality work is complete.

---

## Use Case 9: Employee Profile Completeness Audit

**Question:** Which employee profiles in Uniform Manager are missing critical data?

**Primary file:** `Employee_Raw_Data.csv`
**Look for:** Blank `Employee_Serial_Number` values

**Cross-reference with:** HR roster from RPOS
**Goal:** Identify profiles with no ID (cannot be joined to any other system) and profiles for employees who are no longer active

**Operational output:** A list of profiles that need to be corrected or deactivated in Uniform Manager.

---

## File Quick Reference

| If you need... | Use this file |
|----------------|---------------|
| Current garment assignments per employee | `employee_garments_raw.csv` |
| Who is new this week | `New_employees_Report.csv` |
| Who is missing uniform items | `assigment_par_levels.csv` |
| Who has wrong/missing sizes | `Incorrect_Sizes_Report.csv` + `Missing_Sizes_Report.csv` |
| Total inventory counts by department | `inventory_flash_report.csv` |
| Individual garment aging/lifecycle | `aging_report_raw.csv` |
| Full garment detail with RFID | `garment_report_detailed.csv` |
| Employee directory with lockers | `Employee_listing_report.csv` |
| Employee job titles and FT/PT status | `Employee_Raw_Data.csv` |
| Employee + their garments + aging in one | `Employee_Master_List.csv` |
| Validate inventory counts | `inventory_raw_data.csv` |
| Garment aging with assignment status | `aging_report.csv` |
