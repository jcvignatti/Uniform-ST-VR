# DECISIONS.md
### Key Technical and Design Decisions — Rationale and Context

---

## D1: Python Scripts as the Parsing Layer (not Excel macros or Power Query)

**Decision:** Write dedicated Python scripts to parse each XML file into CSV.

**Why:**
- Crystal Reports XML is deeply nested in some files (up to 7 levels). Power Query struggles with this level of nesting and becomes unmanageable.
- Python's `xml.etree.ElementTree` handles arbitrary nesting cleanly and explicitly.
- Scripts are reproducible — re-running produces identical output every time, with no manual steps.
- Scripts are documentable, version-controllable, and readable by any future agent or developer.
- One script per report type means failures are isolated and easy to debug.

**Trade-off:** Requires Python to be installed and someone comfortable running scripts from the command line. Not point-and-click.

---

## D2: One Script Per Report Type

**Decision:** Each of the 13 XML report types has its own dedicated parser script.

**Why:**
- Each report has a fundamentally different XML structure (flat vs. nested vs. GroupFooter-only).
- A single universal parser would be extremely complex and fragile.
- Isolated scripts are easier to maintain, debug, and hand off.
- If one report changes format in a future Uniform Manager update, only that script needs updating.

**Naming convention:** Script name matches XML filename exactly, with spaces replaced by underscores.
- `aging report raw.xml` → `parse_aging_report_raw.py` → `aging_report_raw.csv`

---

## D3: CSV as the Intermediate Format (not a database)

**Decision:** Python scripts output flat CSV files. Tableau connects directly to CSVs.

**Why:**
- No database infrastructure required — works with what the team already has.
- CSVs are human-readable, easy to inspect, and compatible with any BI tool.
- The pipeline is fully auditable: you can open any CSV and verify the data before it enters Tableau.
- Reduces dependencies and failure points.

**Trade-off:** Not suitable for real-time or high-frequency updates. Manual refresh required (export XML → run scripts → reload in Tableau). Acceptable for current weekly/seasonal reporting cadence.

**Future path:** If SQL access is obtained, the pipeline could be simplified to direct SQL → Tableau with no intermediate CSVs needed.

---

## D4: Employee Raw Data With Assigned Garments as Primary Dashboard Source

**Decision:** Use the flat "Employee Raw Data With Assigned Garments" export as the core data source for the Tableau dashboard, rather than the more detailed but nested alternatives.

**Why:**
- Flat structure means no parsing complexity — one row per garment per employee.
- Contains all fields needed for the primary dashboard views: department, employee, garment type, status.
- More stable and predictable than the 7-level nested files.
- Joins cleanly to HR status data on Employee_Serial_Number.

**Trade-off:** Does not include RFID codes, acquisition cost, or detailed aging data. Those require joining to other files.

---

## D5: Join to RPOS HR Data in Tableau (not pre-merged in Python)

**Decision:** The HR status CSV is joined to garment data inside Tableau, not pre-merged by a Python script.

**Why:**
- Tableau's join engine handles Many-to-One relationships cleanly with no data loss.
- Keeping the sources separate maintains flexibility — either file can be refreshed independently.
- The join can be inspected, modified, or removed in Tableau without touching any scripts.
- Pre-merging in Python would require re-running scripts every time the HR file updates.

**Join type:** Many-to-One on `Employee_Serial_Number` (garment file) = `ID` (HR file).

---

## D6: Tableau Calculated Fields for Data Quality Fixes (not modifying CSVs)

**Decision:** Inconsistent garment type names, label cleanup, and data quality remapping are handled via Tableau calculated fields — not by modifying the source CSVs or the parser scripts.

**Why:**
- The CSVs are a faithful representation of what the source system contains. Modifying them hides the true data quality issues.
- Calculated fields are transparent — anyone opening the Tableau workbook can see the remap logic.
- When the source system is corrected (Season 26/27 cleanup), the calculated field can simply be removed without any other changes.
- Keeps the data pipeline clean and the reporting layer honest.

**Example:** A field called "Garment Category" remaps inconsistent asset type names (e.g., "PANT" → "Stowe Pant - Winter") for display purposes only.

---

## D7: Tableau Public (not Tableau Cloud or Tableau Server)

**Decision:** Publish the dashboard to Tableau Public rather than Tableau Cloud or an internal Tableau Server.

**Why:**
- No license cost for Tableau Public.
- Sufficient for current reporting needs — management views a shared link.
- Fast to publish and iterate.

**Known limitation:** SharePoint iframe embedding is blocked by Vail IT policy for Tableau Public. Direct link sharing is the current workaround.

**Future path:** Tableau Cloud or Tableau Server would enable SharePoint embedding, Row Level Security, and automated data refresh. This is on the Season 26/27 roadmap if budget and IT approval are obtained.

---

## D8: latin-1 Encoding for CSV Input Files

**Decision:** All Python scripts use `encoding='latin-1'` when reading CSV input files (the RPOS HR export), and `encoding='utf-8'` when writing output CSVs.

**Why:**
- RPOS/PeopleSoft exports use latin-1 encoding by default.
- UTF-8 reading of a latin-1 file causes errors on special characters (accented names, etc.).
- All output CSVs are written in UTF-8 for compatibility with Tableau and modern tools.

---

## D9: Serial Numbers Treated as Strings Throughout

**Decision:** All serial number fields (garment barcodes, employee IDs) are stored and treated as strings in all Python scripts, never cast to integers or floats.

**Why:**
- Garment serial numbers are 8-character zero-padded strings (e.g., `00513559`). Casting to integer drops the leading zeros, making the number unrecognizable and unmatchable to physical barcodes.
- Employee Serial Numbers, while numerically formatted, are identifiers not quantities — arithmetic on them is meaningless.

**Exception handling:** Some files store asset serial numbers as floats in the XML (e.g., `186273.00`). The parsers clean these with `str(int(float(x)))` to produce clean integers without leading-zero loss (these particular serials don't have leading zeros).

---

## D10: Dashboard Design Philosophy — Management-Facing, Not Analyst-Facing

**Decision:** The Tableau dashboard is built for department managers and resort leadership, not for data analysts or uniform room operators.

**Why:**
- Management needs to answer three questions: What do we have? What's missing? What needs action?
- Surfacing raw data quality noise (inconsistent names, ghost inventory, cross-resort errors) in the dashboard erodes trust in the data, even if the underlying numbers are correct.
- Complexity is hidden in the pipeline. The dashboard surface is clean and simple.

**Implication:** Data quality issues that would confuse management are handled upstream (calculated fields, filters, documentation) rather than exposed in the UI.

---

## D11: This Repository as the Knowledge Base

**Decision:** All system knowledge, decisions, constraints, and field definitions are documented in this GitHub repository in plain markdown.

**Why:**
- The previous administrator's institutional knowledge was entirely undocumented and was lost when they left.
- This repository ensures that knowledge survives personnel changes.
- Plain markdown is readable by humans, AI agents, and any future tooling — no proprietary format dependency.
- GitHub provides version history, so the evolution of the system is traceable.

**Intended audience:** Future team members, AI agents continuing this work, and anyone inheriting this system.
