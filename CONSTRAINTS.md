# CONSTRAINTS.md
### Known Limitations, Data Quality Issues & Critical Disclaimers

---

> **This file must be read before drawing any conclusions from system data exports.**
> All limitations documented here are real, active, and affect the accuracy of every report.

---

## 1. Missing Employee IDs (Blank Serial Numbers)

**Severity: Critical**

When a new employee profile is created in Uniform Manager, the operator must manually type in the HR Serial Number (PeopleSoft ID). If this step is skipped — which happens — the employee record exists in the system with no ID.

**Impact:**
- Record cannot be joined to any HR data
- Garments assigned to that employee cannot be traced to an active/inactive status
- The employee appears in Uniform Manager reports but is invisible to the Tableau dashboard
- Any gap analysis that relies on matching records will silently exclude that person

**No automated fix exists.** Each blank record must be found and corrected manually in Uniform Manager.

---

## 2. No Integration Between Uniform Manager and PeopleSoft

**Severity: High**

These are two completely separate systems with no API, no sync, and no shared database. Every employee that exists in PeopleSoft must be manually created again in Uniform Manager.

**What this means in practice:**
- New hires may not be in Uniform Manager yet when they start
- Employees who leave may remain active in Uniform Manager indefinitely
- Name spellings can differ between systems (causing join failures)
- Department assignments may be correct in one system and wrong in the other
- There is no automated way to detect these mismatches

**Current workaround:** Export HR status from RPOS and join to Uniform Manager data on Employee_Serial_Number in Tableau. Employees without a matching ID on both sides are excluded from joined views.

---

## 3. Cross-Resort Garment Assignment Errors

**Severity: Medium**

Some garments in the data show Location or Department values from other Vail Resorts properties — Breckenridge, Afton Alps, Heavenly, Keystone, Northstar, Okemo, and others.

**This is 100% operator/user error — not a system error.**

The software is functioning correctly. An operator selected the wrong resort or department during the garment assignment workflow. The garments are physically at Stowe.

**Impact on reporting:**
- These records appear outside the "Stowe" filter
- They inflate counts at other properties in any cross-resort report
- They disappear from Stowe-filtered views incorrectly

**Current workaround:** Filter by `Organisation = "Stowe"` rather than `Location = "Stowe"` to capture more of the actual Stowe inventory. Use Location as a secondary data quality flag.

**Long-term fix:** Correct the records in Uniform Manager directly. Schedule for Season 26/27 cleanup.

---

## 4. Inconsistent Garment Type Naming

**Severity: Medium**

The same garment type may appear under multiple names in the data depending on how different operators entered it. For example, "PANT" and "Stowe Pant - Winter" may refer to the same garment category.

**Impact:** Bubble charts, pie charts, and count aggregations will show these as separate categories, inflating the apparent variety of inventory and fragmenting counts.

**Current workaround:** Create a calculated field in Tableau that remaps inconsistent names to a standardized value. Do not modify the source CSV — the remap layer sits on top.

**Long-term fix:** Standardize asset type names in Uniform Manager during Season 26/27 cleanup.

---

## 5. Transition of Institutional Knowledge

**Severity: High**

The previous uniform system administrator managed Uniform Manager with significant undocumented knowledge — configurations, naming conventions, workflows, and historical decisions that existed only in that person's memory. That person is no longer with the organization.

**What is unknown:**
- How certain asset types and styles were originally categorized
- Whether par levels were intentionally left unconfigured or are missing
- Which garments were manually retired vs. accidentally removed
- Historical decisions about department structure in the system

**Current state:** The team has invested several dozen hours rebuilding this knowledge through direct system exploration and mapping. This repository is the primary output of that effort. Season 26/27 is the target for a clean baseline.

---

## 6. Legacy / Ghost Inventory

**Severity: High**

A substantial number of garments that are physically worn out, lost, or retired still appear as active inventory in Uniform Manager. They were never formally removed from the system.

**Impact:**
- Total inventory counts are significantly inflated
- Missing garment counts appear much worse than reality
- Replacement analysis includes items that no longer exist physically
- Any report counting "total garments" is unreliable until this is cleaned

**Estimated scale:** Unquantified. Cleanup has not been possible without SQL access or a full physical inventory scan.

**Planned fix:** Full collection and physical re-inventory during Season 26/27. Bulk removal of ghost records — requires either SQL access or manual deletion in Uniform Manager (very time-consuming without SQL).

---

## 7. Apparent Missing Garments — Do Not Treat as Final

**Severity: High (context-dependent)**

Based on current exports, a large number of garments appear to be unaccounted for — the gap between "assigned in system" and "physically present" looks significant.

**This number is not reliable until the following are completed:**
1. Ghost/legacy inventory is removed from the system
2. Cross-resort assignment errors are corrected
3. Profiles without Employee Serial Numbers are audited and resolved
4. A complete physical count is conducted

Until then, any "missing garment" figure should be treated as a maximum upper bound. The real number is likely substantially lower.

---

## 8. Use_Count and Cleaning Cycle Data

**Severity: Low (for current use cases)**

The `Use_Count` field (number of cleaning cycles logged) is 0 for the majority of garments, even those in active circulation.

**Reason:** The cleaning scan workflow — where garments are scanned when they enter and exit the laundry process — is not consistently followed by all operators.

**Impact:** Use-based replacement triggers are unreliable. Duration-based metrics (`Use_Duration_Months`) are more dependable for lifecycle analysis.

---

## 9. Date_Inventory Field (Last Physical Scan)

**Severity: Low**

The `Date_Inventory` field in Employee Master List is blank for most records. It represents the last time a physical RFID scan was conducted to confirm a garment's location.

**Impact:** Cannot rely on this field to determine whether inventory data is current or stale.

---

## 10. Name-Based Joins Are Unreliable

**Severity: Medium**

Some reports (Assignment Par Levels, Incorrect Sizes, Missing Sizes) do not expose Employee_Serial_Number. Any join between these files and others must use Employee_Name, which is unreliable because:
- Spelling may differ between files
- The same name may exist for two different people
- Name format inconsistencies ("Smith, John" vs "John Smith") can prevent matches

**Current approach:** Use name-based joins as approximate lookups only. Validate results manually before acting on them in any operational context.

---

## 11. System Exploration Status

Estimated 20% of Uniform Manager's functionality has been explored and mapped as of Season 25/26. The platform has capabilities (RFID scanning workflows, automated alerts, additional report types, user permission management, par level configuration) that have not yet been activated or fully understood.

SQL-level database access would dramatically expand what is possible — direct queries, bulk updates, and automated data pipelines would replace the current manual export/parse workflow.

---

## Summary Table

| Issue | Severity | Fix Available Now | Season 26/27 Target |
|-------|----------|-------------------|---------------------|
| Blank Employee IDs | Critical | Manual only | Audit + protocol fix |
| No PeopleSoft integration | High | Workaround in Tableau | Ongoing (no native fix) |
| Cross-resort errors | Medium | Tableau filter | Correct in source system |
| Inconsistent garment names | Medium | Tableau calculated field | Standardize in system |
| Institutional knowledge gap | High | This repo | Ongoing documentation |
| Ghost inventory | High | None without SQL | Full physical re-inventory |
| Missing garment count | High | Not reliable yet | Post-reconciliation report |
| Cleaning cycle data | Low | None | Scan compliance training |
| Name-based joins | Medium | Manual validation | Add IDs to all reports |
