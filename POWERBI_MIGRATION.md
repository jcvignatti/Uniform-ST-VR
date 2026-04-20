# POWERBI_MIGRATION.md

### Power Query M — XML Migration Reference

---

## Overview

This document covers the active migration of Crystal Reports XML exports from the original Python → CSV → Tableau pipeline into a Power BI pipeline using **Power Query M**. This work began during Season 25/26 close-out and represents the next-generation reporting layer for this system.

The goal is to eliminate the Python parsing step by handling XML transformation directly inside Power BI via Power Query M, reducing the number of moving parts and making the pipeline more accessible to non-developers.

---

## Current Migration Status

| Report | Status | Notes |
| --- | --- | --- |
| Employee Raw Data (with Assigned Garments) | ✅ Working | Table.Pivot rewrite confirmed stable |
| Garment Report Detailed | ✅ Rewritten | Same patterns applied; awaiting full validation |
| Other 11 report types | ⏳ Pending | Apply same patterns when ready |

---

## The Core Problem: Timeout Errors on Large Files

Crystal Reports XML files for this system can be large and deeply nested. The original Power Query approach used multiple `Table.SelectRows` calls per row to look up parent group values — one scan of the entire table per row, per lookup. On a large file, this creates **exponential table scans** and causes Power BI to time out or run out of memory.

### Root Cause

```
// DANGEROUS PATTERN — creates one full table scan per row
let
    parentValue = Table.SelectRows(allRows, each [GroupLevel] = "Group1"){0}[FieldName]
in
    parentValue
```

When this is called inside a transformation applied to every row of a large table, Power Query re-evaluates the entire upstream table for each row. On a 10,000-row file, that is 10,000 full table scans.

### The Fix: Table.Pivot Single-Pass Rewrite

Replace all `Table.SelectRows`-per-row lookups with a **`Table.Pivot` single-pass pattern** that reshapes the data in one operation:

```powerquery
// CORRECT PATTERN — single pass across entire table
let
    Source = /* your XML rows table */,
    Pivoted = Table.Pivot(
        Source,
        List.Distinct(Source[FieldKey]),
        "FieldKey",
        "FieldValue"
    )
in
    Pivoted
```

This reads the table once and creates columns from the key-value pairs in a single transformation, regardless of table size.

**Result:** Query runtime reduced from timeout/crash to under 30 seconds on production-sized files.

---

## The GetText Helper: Handling Empty XML Tags

Crystal Reports XML sometimes emits **self-closing or empty tags** for fields with no value:

```xml
<Field name="SomeField"/>          <!-- self-closing, no text node -->
<Field name="OtherField"></Field>  <!-- empty, no text node -->
```

In both cases, there is no `Element:Text` child record. Power Query's default record accessor throws:

```
Expression.Error: The field 'Element:Text' of the record wasn't found.
```

### The Fix: try...otherwise null Wrapper

Wrap all text extraction calls in a defensive `try...otherwise null`:

```powerquery
GetText = (node as nullable record) as nullable text =>
    try node[Element:Text] otherwise null,
```

Apply this helper consistently everywhere a field value is extracted from an XML node. Any missing field returns `null` instead of crashing the query.

---

## XML Source: SharePoint Personal Drive

XML files exported from Uniform Manager are stored on **SharePoint (personal drive)**. When connecting Power BI to SharePoint-hosted XML files:

- Use the SharePoint connector (not the File connector) to avoid path issues when the file is refreshed from different machines
- File paths on a local `C:\` drive will break when published to Power BI Service — always use the SharePoint URL
- Personal SharePoint drives are accessible to Power BI Desktop but may require additional permissions for Power BI Service scheduled refresh

---

## Deduplication Policy

Deduplication steps have been **intentionally omitted** from the current Power Query scripts. This is by design.

**Reason:** Raw XML exports from Uniform Manager may contain duplicate-looking records that are actually valid (same employee, same garment type, different assignment date). Deduplicating before inspecting the data would hide these patterns and make root cause analysis impossible.

**Rule:** Inspect the raw data first. Make cleaning decisions deliberately. Apply deduplication only after understanding why duplicates exist in each specific case.

---

## Key Patterns Reference

### Pattern 1: Load XML from SharePoint

```powerquery
let
    Source = Xml.Tables(Web.Contents("https://[your-sharepoint-url]/[file].xml")),
    // continue transformation...
in
    Source
```

### Pattern 2: GetText Helper (always use this)

```powerquery
GetText = (node as nullable record) as nullable text =>
    try node[Element:Text] otherwise null,
```

### Pattern 3: Table.Pivot for Field Expansion (use instead of SelectRows per row)

```powerquery
Pivoted = Table.Pivot(
    ExpandedFields,
    List.Distinct(ExpandedFields[FieldName]),
    "FieldName",
    "FieldValue"
)
```

### Pattern 4: Carrying Parent Group Values Down

For nested XML where a parent group contains identifiers that child rows need:

```powerquery
// Expand parent group, then join or expand into child records
// Do NOT use Table.SelectRows inside a row-by-row transformation
// Instead, expand the nested table columns directly via Table.ExpandTableColumn
ExpandedChildren = Table.ExpandTableColumn(ParentTable, "ChildRecords", {"Field1", "Field2"})
```

---

## Comparison: Python Pipeline vs Power Query Pipeline

| Aspect | Python → CSV → Tableau | Power Query M → Power BI |
| --- | --- | --- |
| Parsing step | Separate Python script per report | Embedded in Power BI query |
| Setup required | Python install + command line | Power BI Desktop only |
| Performance on large files | Fast (Python parses XML natively) | Requires careful M pattern use (Table.Pivot) |
| Maintainability | Scripts in version control | Queries embedded in .pbix file |
| Refresh automation | Manual (run scripts, reload) | Power BI Service scheduled refresh (if licensed) |
| Intermediate files | CSV files on disk | None — transforms in memory |
| Debugging | Inspect CSV output | Power BI query editor step-by-step |

Both pipelines remain valid. The Python pipeline is the current production reporting layer. Power BI is the emerging layer being built in parallel.

---

## Known Issues and Watch Points

- **Large nested files (7-level):** The Garment Report Detailed is the most complex. Even with Table.Pivot, memory usage can be high. Monitor Power BI Desktop memory when developing against this file.
- **Empty tags:** The `try...otherwise null` fix is required on **every** field extraction, not just ones you know are empty. New XML exports may have different fields null than test exports.
- **SharePoint throttling:** If Power BI hits the SharePoint file too frequently during development, the connection may be rate-limited. Cache locally during development and switch to SharePoint URL before publishing.
- **Column name collisions after pivot:** If two XML nodes share the same field key name at different nesting levels, Table.Pivot will error or silently overwrite. Always inspect column names after pivoting.
