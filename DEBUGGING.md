# DEBUGGING.md
### Common Issues, Error Patterns & Fixes

---

## Python Parser Issues

### Issue: `UnicodeDecodeError` when running a parser
**Symptom:** Script crashes with encoding error, usually on a name with an accent or special character.
**Cause:** The XML file is not pure UTF-8 (common with Crystal Reports exports).
**Fix:** In the `ET.parse()` call, open the file with explicit encoding:
```python
with open("filename.xml", encoding="latin-1") as f:
    tree = ET.parse(f)
```
Or use the `encoding` parameter if available in your Python version.

---

### Issue: Script produces 0 rows
**Symptom:** Parser runs without error but CSV is empty or only has headers.
**Cause A:** XML namespace mismatch. Crystal Reports uses `urn:crystal-reports:schemas:report-detail` — if the namespace in the file differs, all `findall()` calls return nothing.
**Fix:** Open the XML file, find the `xmlns=` attribute on the root element, and confirm the namespace string matches what's in the script.

**Cause B:** The XML structure changed (Uniform Manager version update or different report configuration).
**Fix:** Inspect the first 150 lines of the XML manually to re-map the structure. Look for `Group Level=` and `Details Level=` attributes.

---

### Issue: Serial numbers losing leading zeros
**Symptom:** Garment serial number `00513559` appears as `513559` in the CSV.
**Cause:** The value is being cast to integer at some point.
**Fix:** Always read and write serial numbers as strings. Never use `int()` on a barcode field.
```python
serial = field.find(f"{{{NS}}}Value").text.strip()  # Keep as string
```

---

### Issue: Asset serial numbers showing as floats (186273.0)
**Symptom:** Some files store asset serials as `186273.00` in the XML.
**Cause:** Crystal Reports sometimes formats integer fields as floats.
**Fix:** Clean with `str(int(float(value)))`:
```python
serial = str(int(float(raw_value))) if raw_value else ""
```

---

### Issue: Wrong number of rows in output
**Symptom:** CSV has more or fewer rows than expected.
**Cause A (too many):** A nested file is creating multiple rows per record because a Group is appearing more than once in the hierarchy. Check that the parser is not double-counting GroupHeaders.
**Cause B (too few):** Parser is stopping at the wrong level — Detail rows are nested deeper than expected.
**Fix:** Print the tree structure of 5-10 representative records from the XML and trace through the parser logic step by step.

---

### Issue: Fields are blank in output even though data is visible in the XML
**Symptom:** CSV has rows but specific columns are empty.
**Cause:** The `FieldName` attribute used to match the field doesn't match what's in the XML.
**Fix:** Open the XML and find the exact `FieldName` attribute value for that field. Crystal Reports uses formats like `{tblEmployee.DateEmployed}` or `{@EmployeeName}` — the matching logic in the parser must account for the exact string.

---

### Issue: `FileNotFoundError` when running script
**Symptom:** Script exits immediately with file not found.
**Cause:** Script must be run from the same folder as the XML file, OR the path must be specified.
**Fix:** Either `cd` to the folder containing the XML before running, or update `INPUT_FILE` in the script to a full path.
```python
INPUT_FILE = r"C:\Users\[user]\Desktop\VAIL\xml.ddbb-uniforms\aging report raw.xml"
```

---

## Tableau Issues

### Issue: Row count explodes after joining two sources
**Symptom:** After adding a second data source, the row count jumps unexpectedly (e.g., 2,800 rows becomes 50,000).
**Cause:** The join field has duplicate values on the right-hand side, causing a fan-out (each left row matches multiple right rows).
**Fix:** Verify that the HR status file has unique Employee_Serial_Number values. If not, deduplicate it before loading into Tableau (or use a custom SQL / relationship instead of a join).

---

### Issue: Employees with multiple garments being double-counted in KPIs
**Symptom:** Employee count KPI is much higher than expected.
**Cause:** Using COUNT instead of COUNT DISTINCT on the Employee_Serial_Number field.
**Fix:** Always use `COUNTD([Employee_Serial_Number])` for employee counts, not `COUNT()`.

---

### Issue: Garment type bubble chart showing tiny unknown bubbles
**Symptom:** Bubble chart has a cluster of tiny unlabeled or oddly-named bubbles.
**Cause:** Inconsistent garment type naming in the source system (user entry errors).
**Fix:** Identify the values by clicking a bubble in Tableau and reading the tooltip. Add them to the Garment Category calculated field remap. Or apply a minimum count filter to suppress low-count noise from the chart.

---

### Issue: Dashboard filter for Location = "Stowe" not removing cross-resort records
**Symptom:** Records from other resorts still appear after filtering.
**Cause A:** The filter is applied at the sheet level, not the data source level — it may not apply to all sheets.
**Fix:** Apply as a data source filter: Data menu → Edit Data Source Filters → Add.

**Cause B:** Some records have Organisation = "Stowe" but Location = another resort. Filtering on Location alone misses these.
**Fix:** Filter on `Organisation = "Stowe"` as the primary filter. Location is a secondary quality flag.

---

### Issue: New employees not appearing in dashboard after re-export
**Symptom:** New hires processed in Uniform Manager don't show up in Tableau.
**Cause:** Tableau is connected to the old CSV file. The pipeline requires manual refresh.
**Fix:**
1. Export fresh XML from Uniform Manager
2. Run the appropriate Python parser scripts
3. Replace the CSV files that Tableau is connected to
4. In Tableau Desktop: Data menu → Refresh All Extracts (if using extracts) or re-open the data source
5. Republish to Tableau Public

---

### Issue: Join between garment file and HR file producing unexpected nulls
**Symptom:** Many employees show no HR status data even though they exist in the HR export.
**Cause:** Employee_Serial_Number in Uniform Manager is blank for that employee — it was never entered.
**Fix:** This is a data quality issue, not a Tableau issue. The missing ID must be corrected in Uniform Manager. Until then, those employees will not match to HR data. This is documented in `CONSTRAINTS.md`.

---

## Uniform Manager Export Issues

### Issue: XML file is very large and crashes the parser
**Symptom:** Parser runs for a long time or runs out of memory.
**Cause:** Some exports (especially Employee Raw Data With Garments at 9MB) are large.
**Fix:** The parser uses streaming-compatible ElementTree which handles large files. If memory is still an issue, process in chunks or upgrade available RAM. On most modern machines 9MB XML is not a problem.

### Issue: Export from Uniform Manager is empty or truncated
**Symptom:** XML file exists but has very few records.
**Cause:** The report was run with a filter that excluded most records (wrong date range, wrong department selection, etc.).
**Fix:** Re-run the report in Uniform Manager with no filters applied, or verify that the export settings match what was used previously. Check file size against expected size from previous exports.

---

## Data Quality Red Flags

These are not errors — they are expected data quality issues that should be monitored:

| Observation | Meaning | Action |
|-------------|---------|--------|
| Employee_Serial_Number is blank | Profile created without ID | Must be corrected in Uniform Manager manually |
| Location shows non-Stowe resort name | Operator assigned to wrong location | Filter out; correct in source system |
| Par_Level = 0 for all employees | Par levels never configured | Configure in Uniform Manager before using gap analysis |
| Use_Count = 0 for most garments | Cleaning scan not being done | Not an error — just don't use this field for analysis |
| Date_Inventory is blank | No physical scan on record | Expected — RFID scan sessions are not routine yet |
| Same employee appears with two different departments | Department changed in one system but not the other | Verify against HR system; update Uniform Manager |
