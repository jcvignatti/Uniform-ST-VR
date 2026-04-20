# DATA_DICTIONARY.md
### Field-by-Field Reference — All 13 Uniform Manager Report Types

---

> Before using this reference, read `CONSTRAINTS.md`. Many fields contain incomplete, inconsistent,
> or erroneous data due to known system limitations. Field definitions describe intended meaning,
> not guaranteed accuracy.

---

## Shared Fields (Appear in Most Reports)

| Field | Description | Notes |
|-------|-------------|-------|
| `Organisation` | Top-level org unit | Always "Stowe" for our records |
| `Division` | Operational division | e.g., Resort Operations, Skier Services |
| `Department` | Team-level group | Primary filter for all reporting |
| `Location` | Physical resort location | Should be "Stowe" — other values = user error |
| `Employee_Serial_Number` | HR/PeopleSoft employee ID | Key join field. Blank = data dead end. |
| `Employee_Name` | Last, First format | Spelling may vary across files |
| `Asset_Type` | Garment category | e.g., Jacket, Pant, Helmet |
| `Asset_Style` | Specific garment style name | e.g., "Stowe Jacket - Winter" |

---

## Report 1: Aging Report Raw

**Structure:** Flat — one row per garment
**Parser output:** `aging_report_raw.csv`

| Field | Type | Description |
|-------|------|-------------|
| `Serial_Number` | String | Garment barcode — 8 chars, zero-padded |
| `Size` | String | Garment size (XS, S, M, L, XL, 2XL, etc.) |
| `Date_Acquired` | Date | When garment entered inventory |
| `Acquisition_Cost` | Decimal | Purchase price USD — often blank for older items |
| `Use_Count` | Integer | Cleaning/use cycles logged — often 0, unreliable |
| `Replace_Count` | Integer | Max cleaning cycles before replacement |
| `Use_Duration_Months` | Integer | Months garment has been in active use |
| `Replace_Duration_Months` | Integer | Max months before replacement required |
| `Replace_Type` | String | What triggers replacement: "Months in Use", "Cleaned", or both |
| `Availability` | String | In Slot / With Employee / In Garment Room |
| `Organisation` | String | See shared fields |
| `Division` | String | See shared fields |
| `Department` | String | See shared fields |
| `Asset_Type` | String | See shared fields |
| `Asset_Style` | String | See shared fields |
| `Needs_Replacement` | String | Calculated: YES if Use_Duration >= Replace_Duration |

**Best used for:** Identifying garments past replacement threshold. Budget justification for new purchases.

---

## Report 2: Aging Report

**Structure:** 6-level nested
**Parser output:** `aging_report.csv`

Same fields as Aging Report Raw, plus:

| Field | Type | Description |
|-------|------|-------------|
| `Asset_Status` | String | Assigned / Unassigned — direct assignment flag per garment |

**Best used for:** Aging metrics broken down by assignment status. Understanding how wear is distributed between assigned and unassigned stock.

---

## Report 3: Assignment Par Levels

**Structure:** 4-level nested — one row per employee per garment type
**Parser output:** `assigment_par_levels.csv`

> Note: filename preserves original typo ("assigment") from Uniform Manager export.

| Field | Type | Description |
|-------|------|-------------|
| `Organisation` | String | See shared fields |
| `Division` | String | See shared fields |
| `Department` | String | See shared fields |
| `Employee_Name` | String | Last, First — no Serial Number in this file |
| `Asset_Style` | String | Specific garment style |
| `Asset_Type` | String | Garment category |
| `Size` | String | Garment size |
| `Par_Level` | Integer | How many of this item the employee SHOULD have |
| `Assigned` | Integer | How many they ACTUALLY have currently |
| `Gap` | Integer | Par_Level minus Assigned — positive = missing items |

**Best used for:** Gap analysis. Identifying under-uniformed employees and departments.

**Critical caveat:** If par levels were never configured in Uniform Manager, all records will show Par_Level = 0 and Gap = 0. Verify par level configuration is complete before relying on this data.

---

## Report 4: Employee Listing Report

**Structure:** 5-level nested — one row per employee
**Parser output:** `Employee_listing_report.csv`

| Field | Type | Description |
|-------|------|-------------|
| `Organisation` | String | See shared fields |
| `Division` | String | See shared fields |
| `Department` | String | See shared fields |
| `Location` | String | See shared fields |
| `Employee_Name` | String | Last, First |
| `Employee_Serial_Number` | String | HR/PeopleSoft ID |
| `Storage_Position` | String | Locker number (e.g., Stowe-143) — blank if no locker assigned |
| `Storage_Type` | String | Locker, Cubby, etc. |
| `Job_Title` | String | Role within department |

**Best used for:** Locker assignment audits. Identifying employees without assigned lockers.
**Note:** No garment data in this file — employee directory only.

---

## Report 5: Employee Master List

**Structure:** 5-level nested — one row per garment per employee
**Parser output:** `Employee_Master_List.csv`

| Field | Type | Description |
|-------|------|-------------|
| `Organisation` | String | See shared fields |
| `Division` | String | See shared fields |
| `Department` | String | See shared fields |
| `Location` | String | See shared fields |
| `Employee_Name` | String | Last, First |
| `Employee_Serial_Number` | String | HR/PeopleSoft ID |
| `Storage_Position` | String | Locker number |
| `Asset_Serial_Number` | String | Individual garment barcode (cleaned from float to integer) |
| `Asset_Type` | String | Garment category |
| `Asset_Style` | String | Specific style name |
| `Asset_Size` | String | Garment size |
| `Months_In_Use` | Integer | How long this garment has been with this employee |
| `Cleaner_Return_Count` | Integer | Times returned to laundry — often blank |
| `Date_Inventory` | Date | Last physical scan date — very often blank |

**Best used for:** Richest combined view of employees + their garments + per-item aging.
**Note:** Employees with zero garments appear as one row with blank garment fields.

---

## Report 6: Employee Raw Data With Assigned Garments

**Structure:** Flat — one row per garment per employee
**Parser output:** `employee_garments_raw.csv`
**⭐ PRIMARY DASHBOARD DATA SOURCE**

| Field | Type | Description |
|-------|------|-------------|
| `Organisation` | String | See shared fields |
| `Division` | String | See shared fields |
| `Department` | String | See shared fields |
| `Location` | String | See shared fields — filter to "Stowe" |
| `Last_Name` | String | Employee last name |
| `First_Name` | String | Employee first name |
| `Employee_Serial_Number` | String | HR/PeopleSoft ID — primary join key |
| `Employee_Status` | String | Active / Inactive |
| `Asset_Type` | String | Garment category |
| `Asset_Style` | String | Specific style name |
| `Asset_Size` | String | Garment size |

**Best used for:** Core Tableau dashboard. Joined Many-to-One with HR status CSV on Employee_Serial_Number.
**Note:** One row per garment. Employees with multiple garments appear multiple times. Cross-resort records appear — filter by Location = "Stowe".

---

## Report 7: Employee Raw Data

**Structure:** Flat — one row per employee
**Parser output:** `Employee_Raw_Data.csv`

| Field | Type | Description |
|-------|------|-------------|
| `Organisation` | String | See shared fields |
| `Division` | String | See shared fields |
| `Department` | String | See shared fields |
| `Job_Title` | String | Role (Lift Attendant, Cook 1, etc.) |
| `Location` | String | See shared fields |
| `First_Name` | String | Employee first name |
| `Last_Name` | String | Employee last name |
| `Employee_Serial_Number` | String | HR/PeopleSoft ID — use this for all joins |
| `Uniform_Manager_ID` | String | Internal Uniform Manager record ID — NOT the same as Employee_Serial_Number |
| `Employment_Basis` | String | Full Time / Part Time |

**Critical:** Do not confuse `Employee_Serial_Number` and `Uniform_Manager_ID`. They are different numbers. Only `Employee_Serial_Number` connects to any other system.

---

## Report 8: Garment Report Detailed

**Structure:** 7-level nested — one row per garment (most complex XML structure)
**Parser output:** `garment_report_detailed.csv`

| Field | Type | Description |
|-------|------|-------------|
| `Organisation` | String | See shared fields |
| `Division` | String | See shared fields |
| `Department` | String | See shared fields |
| `Location` | String | See shared fields |
| `Asset_Style` | String | Specific style name |
| `Asset_Type` | String | Garment category |
| `Serial_Number` | String | 8-digit barcode, zero-padded |
| `RFID_EPC` | String | Full RFID Electronic Product Code — for scanner matching |
| `Purchase_Order_ID` | String | PO reference — often blank |
| `Manufacturer` | String | e.g., Helly Hansen |
| `Acquisition_Cost` | Decimal | Purchase price — often blank for older items |
| `Current_Value` | Decimal | Depreciated value — often blank |
| `Employee_Serial_Number` | String | Who currently has this garment |
| `Storage_Position` | String | Locker number if in a locker |
| `Size` | String | Garment size |
| `Asset_Status` | String | Assigned / Unassigned / Lost |
| `Availability` | String | In Slot / With Employee / In Garment Room |

**Best used for:** Full garment profile including RFID. Scanner reconciliation sessions. Financial reporting when cost data is populated.

---

## Report 9: Incorrect Sizes Report

**Structure:** 5-level nested — one row per incorrectly sized garment
**Parser output:** `Incorrect_Sizes_Report.csv`

| Field | Type | Description |
|-------|------|-------------|
| `Organisation` | String | See shared fields |
| `Division` | String | See shared fields |
| `Department` | String | See shared fields |
| `Employee_Name` | String | Who has the wrong-sized garment |
| `Asset_Type` | String | Garment category |
| `Incorrect_Size` | String | The size currently assigned and flagged as wrong |
| `Serial_Number` | String | The specific garment barcode |

**Best used for:** Prioritizing size exchanges during collection and re-distribution events.

---

## Report 10: Inventory Flash Report

**Structure:** 6-level nested — data in GroupFooters only (pre-aggregated, no Detail rows)
**Parser output:** `inventory_flash_report.csv`

| Field | Type | Description |
|-------|------|-------------|
| `Organisation` | String | See shared fields |
| `Division` | String | See shared fields |
| `Department` | String | See shared fields |
| `Location` | String | See shared fields |
| `Asset_Type` | String | Garment category |
| `Asset_Style` | String | Specific style name |
| `Count_Total` | Integer | Total garments of this style in this dept |
| `Count_Assigned` | Integer | Currently assigned to employees |
| `Count_Unassigned` | Integer | Available in storage |
| `Count_Loaned` | Integer | On temporary loan |
| `Count_One_For_One` | Integer | Exchange/replacement count |

**Best used for:** Quick summary bar chart — total vs assigned vs available per department.
**Note:** Cannot drill to individual serial numbers from this file. It is a summary only.

---

## Report 11: Inventory Raw Data

**Structure:** Flat — one row per garment type/size/dept/status combination
**Parser output:** `inventory_raw_data.csv`

| Field | Type | Description |
|-------|------|-------------|
| `Organisation` | String | See shared fields |
| `Division` | String | See shared fields |
| `Department` | String | See shared fields |
| `Location` | String | See shared fields |
| `Asset_Type` | String | Garment category |
| `Asset_Style` | String | Specific style name |
| `Size` | String | Garment size |
| `Availability` | String | In Slot / With Employee / In Garment Room |
| `Asset_Status` | String | Assigned / Unassigned |
| `Count` | Integer | Number of garments in this combination |
| `Cost` | Decimal | Cost per unit — often blank |

**Best used for:** Cross-validating counts from Inventory Flash Report. Current availability snapshot by type/size/status.

---

## Report 12: Missing Sizes Report

**Structure:** 4-level nested — one row per employee per garment type with missing size
**Parser output:** `Missing_Sizes_Report.csv`

| Field | Type | Description |
|-------|------|-------------|
| `Organisation` | String | See shared fields |
| `Division` | String | See shared fields |
| `Department` | String | See shared fields |
| `Employee_Name` | String | Who is missing a size record |
| `Asset_Type` | String | Which garment category has no size on file |

**Best used for:** Prioritizing size data collection at uniform fitting sessions.
**Note:** No serial numbers or style data. Simplest structure of all 13 reports.

---

## Report 13: New Employees Report

**Structure:** 6-level nested — one row per employee, grouped by hire week
**Parser output:** `New_employees_Report.csv`

| Field | Type | Description |
|-------|------|-------------|
| `Hire_Week` | Date | Start date of the hire week (weekly grouping) |
| `Organisation` | String | See shared fields |
| `Division` | String | See shared fields |
| `Department` | String | See shared fields |
| `Location` | String | See shared fields |
| `Employee_Name` | String | Last, First |
| `Employee_Serial_Number` | String | HR/PeopleSoft ID — blank if not entered at creation |
| `Storage_Position` | String | Locker — blank for most new hires |
| `Storage_Type` | String | Locker, Cubby, etc. |
| `Job_Title` | String | Role for determining uniform entitlement |

**Best used for:** Weekly uniform prep workflow. Forecasting issuance demand. Verifying new hires have received garments by cross-referencing with Employee Raw Data With Garments.

---

## HR Status File (RPOS Export)

**Source:** PeopleSoft / RPOS payroll system — not Uniform Manager
**File:** Employee Active Status CSV

| Field | Description |
|-------|-------------|
| `ID` | Employee HR ID — maps to `Employee_Serial_Number` in all Uniform Manager files |
| `Pay_Status` | Active / Terminated / Leave of Absence |
| `First_Name` | Employee first name |
| `Last_Name` | Employee last name |
| `Empl_Class` | Employment classification |
| `Full_Part` | Full Time / Part Time |

**Note:** This file is the authoritative source for employment status. Uniform Manager's own Employee_Status field may be out of date if departed employees were never deactivated in the system.
