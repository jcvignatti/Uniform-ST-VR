# OPERATIONS_REPORTING.md

### Nightly Uniform Room Reporting — Workflow, KPIs, and Communication Templates

---

## Overview

The uniform room produces nightly status reports during active return periods (end-of-season close-out and mid-season audit windows). These reports serve two purposes:

1. **Internal tracking** — data-driven accountability for inventory status
2. **Management communication** — keeping leadership informed and driving action on outstanding items

Excel data files are attached to each nightly communication to allow managers to drill into their department-level numbers.

---

## Key Metrics — What Gets Tracked Each Night

### Core Inventory Count

| Metric | Description | Why It Matters |
| --- | --- | --- |
| Total Unassigned Uniforms | Garments currently in the uniform room not linked to an active employee | Baseline inventory health indicator |
| Prior Employee Returns | Returned garments still assigned to a departed employee's profile in Uniform Manager | Data quality flag — these need reassignment or deactivation |
| No RFID Returns | Items physically returned but with no RFID tag readable or recorded | Financial and traceability risk — cannot be tracked in system |

### Financial Exposure

Financial exposure represents the estimated value of inventory that is untracked, unassigned, or at risk of being lost. It is not a precise figure until physical reconciliation is complete, but the directional trend matters.

**What drives exposure up:**
- Garments returned with no RFID (cannot be re-tagged or verified without manual work)
- Garments assigned to departed employees who haven't returned them
- Large unassigned counts with no clear departmental owner

**What drives exposure down:**
- Successful returns with RFID intact
- Reassignment or deactivation of prior employee profiles
- Physical reconciliation matching system counts

---

## Nightly Report Structure

Each nightly report should include:

```
1. Total Unassigned Count
   └─ Of which: Prior Employee Returns (count)
   └─ Of which: No RFID Returns (count)

2. Trend note (improving / holding / worsening vs prior nights)

3. Financial Exposure status (qualitative — improving, stable, at risk)

4. Attached Excel file with department-level breakdown
```

---

## Flag: No RFID Returns — Why This Category Gets Separate Treatment

Items that come back without a readable RFID tag are a distinct problem from other unassigned inventory:

- They **cannot be assigned** to any employee because the system has no tag to link
- They **cannot be tracked** through normal RFID scanning workflows
- They represent **unquantified financial exposure** — the item exists but the system doesn't know what it is
- Accumulation of no-RFID items over a season can indicate tag degradation, improper handling, or items that were never correctly enrolled

**Action required on no-RFID items:**
1. Physical inspection to identify item type, size, department
2. Manual lookup in Uniform Manager to find the most likely match
3. Re-tag with a new RFID if item is in acceptable condition
4. Document as lost/retired if item cannot be identified or is damaged

This category should always be called out separately in management communications. Do not fold it into the general unassigned count — it obscures a real process and financial gap.

---

## Flag: Prior Employee Returns — Why This Category Gets Separate Treatment

When a garment is returned by or for a departed employee, the system still shows it as "assigned" to that person until a manual reassignment or deactivation step is taken. These items need to be:

1. Physically verified as returned and in the uniform room
2. Unassigned from the departed employee's profile in Uniform Manager
3. Inspected for condition
4. Returned to available inventory

A high count here indicates an offboarding process gap — employees are departing without their garment returns being processed in the system. This is worth flagging to HR and department managers as a systemic issue, not just a data entry backlog.

---

## Communication Templates

Two tone options for nightly management updates. Choose based on urgency and audience.

---

### Option A: Professional & Direct

**Subject:** Uniform Room Update – Nightly Report

```
Team,

Another night in the uniform room — here's where things stand:

📊 Current Numbers
• Total Unassigned Uniforms: [X]
  – [X] returned with a prior employee assignment
  – [X] items returned with no RFID tag

💰 Financial Exposure
Overall, uniforms are beginning to return to the office, which is a positive 
trend. More detailed reporting will follow as capacity allows.

An Excel file is attached for your review. Please take a close look at the 
data — managers are expected to follow up on their respective areas.

Have a great night,
[Your Name]
```

**Use when:** Numbers are trending in the right direction, tone should be informational rather than urgent.

---

### Option B: Firm & Accountability-Focused

**Subject:** Uniform Room Report – Action Required

```
Team,

Nightly uniform room report is in. Numbers below require your attention.

📊 Unassigned Uniforms: [X]
• [X] units returned linked to a prior employee
• [X] units returned with no RFID — these need to be investigated

💰 Financial Exposure
Uniforms are trending back toward the office. However, outstanding unassigned 
inventory and missing RFID tags represent real financial risk that needs to 
be addressed.

The Excel file is attached. Managers: please review your numbers and be 
prepared to account for discrepancies.

More refined reporting is coming. In the meantime, the data speaks for itself.

[Your Name]
```

**Use when:** Numbers are not improving, follow-through has been lacking, or specific managers need to be put on notice.

---

## Sample Nightly Log Entry

Use this format when logging nightly data for trend tracking (in Excel or wherever records are maintained):

| Date | Total Unassigned | Prior Employee Returns | No RFID Returns | Notes |
| --- | --- | --- | --- | --- |
| 2026-04-19 | 303 | 76 | 30 | Season close-out underway. Positive return trend. |

---

## Improvement Notes (Season 26/27)

When more time is available, the nightly report should be upgraded to include:

- **Department breakdown** — which departments have the most outstanding items
- **Night-over-night trend** — simple delta vs prior report
- **RFID vs No-RFID return rate** — percentage of returns with intact RFID
- **Prior employee backlog aging** — how long these profiles have been flagged without resolution
- **Automated email generation** — triggered from Excel or Power BI when threshold values are hit

These improvements are documented here for future seasons. The current manual workflow is sufficient for Season 25/26 close-out under time constraints.
