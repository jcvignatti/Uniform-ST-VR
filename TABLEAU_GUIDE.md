# TABLEAU_GUIDE.md
### Tableau Dashboard — Build Guide, Joins, and Calculated Fields

---

## Live Dashboard

URL: `https://public.tableau.com/app/profile/j.vignatti/viz/uniform_project/StoweUniforms`
Workbook name: `uniform_project`
Dashboard name: `Stowe Uniforms`

---

## Data Sources Connected

### Primary Source
**File:** `employee_garments_raw.csv`
**Connection type:** Text file (CSV)
**Grain:** One row per garment per employee

### Secondary Source (HR Status)
**File:** `Employee Active Status.csv` (RPOS/PeopleSoft export)
**Connection type:** Text file (CSV)
**Grain:** One row per employee

### Join
- **Type:** Left join (keep all garment records, match HR where possible)
- **Left field:** `Employee_Serial_Number` (from garment file)
- **Right field:** `ID` (from HR file)
- **Cardinality:** Many-to-One

---

## Core Filters Applied in Dashboard

| Filter | Value | Reason |
|--------|-------|--------|
| Location | "Stowe" | Remove cross-resort user error records |
| Pay_Status | "Active" | Show only currently employed staff |

These filters should be applied as data source filters (not just view filters) so they apply across all sheets automatically.

---

## Calculated Fields

### Garment Category (Data Quality Remap)
Remaps inconsistent garment type names to standardized display values.
Use this field instead of raw `Asset_Type` in all charts.

```
IF [Asset_Type] = "PANT" THEN "Stowe Pant - Winter"
ELSEIF [Asset_Type] = "BR Helmet" THEN "Stowe Helmet"
ELSEIF [Asset_Type] = "Stowe INS" THEN "Stowe Insulator - Winter"
// Add additional remaps as discovered
ELSE [Asset_Type]
END
```

**Note:** When source data is corrected in Uniform Manager (Season 26/27 cleanup), this field can be simplified or removed. The underlying raw field is always preserved in the data source.

### Has Garment (Boolean)
Flags whether an employee row has an actual garment assigned.

```
NOT ISNULL([Asset_Style]) AND [Asset_Style] != ""
```

### Employee Full Name
Combines first and last name for display.

```
[First_Name] + " " + [Last_Name]
```

---

## Dashboard Sheets (Current Build)

### Sheet 1: KPI Row
Summary tiles across the top of the dashboard.
- Total Active Employees (COUNT DISTINCT of Employee_Serial_Number where Pay_Status = Active)
- Total Garments Assigned (COUNT of rows where Has Garment = True)
- Departments Represented (COUNT DISTINCT of Department)
- Average Garments Per Employee

### Sheet 2: Garments by Department (Bar Chart)
- Rows: Department
- Columns: COUNT of garments
- Color: Garment Category (using calculated field)
- Sorted descending by count

### Sheet 3: Garment Type Distribution (Bubble Chart / Packed Circles)
- Size: COUNT of garments
- Color: Garment Category
- Label: Garment Category
- **Use calculated Garment Category field — not raw Asset_Type**

### Sheet 4: Employee Status Breakdown
- Shows Active vs Inactive employees in Uniform Manager
- Cross-referenced with HR Pay_Status
- Highlights employees in Uniform Manager but not in HR export (unmatched = no ID or departed)

### Sheet 5: Department Filter View
Interactive table — select a department, see all employees and their garments.

---

## Adding a New Data Source

When adding any of the other 11 CSV files to Tableau:

1. Go to Data Source tab → Add connection → Text File
2. Drag the new CSV into the join area
3. Create a join relationship:
   - Use `Employee_Serial_Number` if the file has it (preferred)
   - Use `Asset_Style` + `Department` for inventory-level files
   - Use `Serial_Number` for garment-level files
4. Check join type — usually Left join from the primary source
5. Verify row count is as expected after join (unexpected row explosion = join issue)

---

## Planned Future Views

### New Hire Pipeline (Not Yet Built)
- Data source: `New_employees_Report.csv`
- Filter: Hire_Week = current week or rolling 4 weeks
- View: Table by department showing new hires + job title
- Goal: Uniform room prep ahead of onboarding

### Replacement / Aging View (Not Yet Built)
- Data source: `aging_report_raw.csv`
- Key field: `Needs_Replacement` = YES
- View: Bar chart of count by garment type, filtered by department
- Goal: Budget justification for purchasing

### Size Audit View (Not Yet Built)
- Data source A: `Incorrect_Sizes_Report.csv`
- Data source B: `Missing_Sizes_Report.csv`
- View: Combined table with issue type column (Incorrect / Missing)
- Goal: Action list for fitting sessions

### Gap Analysis View (Not Yet Built — requires par level verification first)
- Data source: `assigment_par_levels.csv`
- Key field: `Gap` (filter to Gap > 0)
- View: Bar chart of total gap by department
- Goal: Identify most under-uniformed departments

### Reconciliation View (Not Yet Built — requires Season 26/27 cleanup first)
- Data source: `employee_garments_raw.csv` (active employees only)
- Cross-reference: Physical inventory count
- Goal: True missing garment count after data quality cleanup

---

## Known Tableau Limitations in This Setup

| Limitation | Detail |
|------------|--------|
| SharePoint embedding blocked | Vail IT policy blocks Tableau Public iframes. Share direct link instead. |
| No automated refresh | CSVs must be manually updated and workbook republished |
| No Row Level Security | All users see all departments — Tableau Cloud/Server needed for RLS |
| Name-based joins are approximate | Some files lack Employee_Serial_Number — join on name is unreliable |

---

## Tips for Building on This Dashboard

- Always use the **Garment Category calculated field** instead of raw Asset_Type in any chart — the raw field contains naming inconsistencies that confuse the view.
- Apply **Location = "Stowe"** as a data source filter before building any sheet — not as a per-sheet filter. This ensures it applies everywhere automatically.
- When COUNT DISTINCT of employees looks wrong, check for employees with multiple garment rows being counted once — this is expected behavior in a many-to-one structure.
- The bubble/packed circles chart is visually engaging for management but can surface data quality noise (duplicate names, tiny garment types from entry errors). Use the Garment Category remap field and consider a minimum count threshold to suppress noise.
- If a join produces significantly more rows than expected, check for duplicate Employee_Serial_Number values in the HR file — this would cause a fan-out.
