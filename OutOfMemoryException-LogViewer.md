# Bug Report: System.OutOfMemoryException in Log Viewer

## Environment

| Field | Value |
|---|---|
| Application | The Uniform Manager |
| Version | 2.12.33 |
| Vendor | Foundation LogicSystems |
| Customer | Vail Resorts |
| Licensed Users | 300 |
| Licensed Employees | 500,000 |
| Licensed Garments | 1,000,000 |
| Modules | Uniform, Purchasing, RTO (and others) |

---

## Error

```
System.OutOfMemoryException: Exception of type 'System.OutOfMemoryException' was thrown.
   [Startup]
   at System.Collections.Generic.List`1.set_Capacity(Int32 value)
   at System.Collections.Generic.List`1.EnsureCapacity(Int32 min)
   at System.Collections.Generic.List`1.Add(T item)
   at System.Data.Select.GetLinearFilteredRows(Range range)
   at System.Data.Select.SelectRows()
   at System.Data.DataTable.Select(String filterExpression, String sort)
   at Foundation.AssetManager.DataAccess.CompleteDataSet.LogDataTable.Select(Guid logTypeGuid)
   at Foundation.AssetManager.Components.LogDetails.DisplayLog(LogTypeRow logType)
   at Foundation.AssetManager.Components.Log.DisplayLog(LogTypeRow logType)
   at Foundation.AssetManager.Components.Log.listBoxLogType_SelectedIndexChanged(Object sender, EventArgs e)
   at System.Windows.Forms.ListBox.OnSelectedIndexChanged(EventArgs e)
   at System.Windows.Forms.ListBox.WmReflectCommand(Message& m)
   at System.Windows.Forms.ListBox.WndProc(Message& m)
   at System.Windows.Forms.Control.ControlNativeWindow.OnMessage(Message& m)
   at System.Windows.Forms.Control.ControlNativeWindow.WndProc(Message& m)
   at System.Windows.Forms.NativeWindow.Callback(IntPtr hWnd, Int32 msg, IntPtr wparam, IntPtr lparam)
```

---

## Steps to Reproduce

1. Open The Uniform Manager
2. Navigate to the **Log** viewer
3. Select a log type from `listBoxLogType`
4. Application throws `OutOfMemoryException` and crashes

---

## Root Cause Analysis

The call chain is:

```
listBoxLogType_SelectedIndexChanged
  → Log.DisplayLog(LogTypeRow)
    → LogDetails.DisplayLog(LogTypeRow)
      → LogDataTable.Select(Guid logTypeGuid)         ← calls DataTable.Select()
        → DataTable.Select(filterExpression, sort)
          → GetLinearFilteredRows()                   ← exhausts heap here
```

`LogDataTable.Select()` calls `DataTable.Select()` on an in-memory `CompleteDataSet`. With 500k employees and 1M garments, the log table can accumulate tens of millions of rows. Filtering this entirely in memory causes the CLR to exhaust available heap when building the intermediate `List<DataRow>`.

**Architectural root cause:** The `CompleteDataSet` pattern loads all data upfront and filters in memory — this does not scale to Vail Resorts' data volume.

---

## Recommended Fixes

### 1. Immediate — Add try/catch to prevent crash (stopgap)

In `Foundation.AssetManager.Components.Log`:

```csharp
private void DisplayLog(LogTypeRow logType)
{
    try
    {
        // existing logic
    }
    catch (OutOfMemoryException)
    {
        MessageBox.Show(
            "Too many log entries to display. Please apply a date or severity filter first.",
            "Too Many Records",
            MessageBoxButtons.OK,
            MessageBoxIcon.Warning);
    }
}
```

### 2. Short-term — Limit rows returned in `LogDataTable.Select()`

Replace `DataTable.Select()` with a LINQ query that caps results:

```csharp
public DataRow[] Select(Guid logTypeGuid)
{
    return this.AsEnumerable()
               .Where(r => r.Field<Guid>("LogTypeGuid") == logTypeGuid)
               .Take(10_000) // adjust limit as needed
               .ToArray();
}
```

### 3. Short-term — Use `DataView` instead of `DataTable.Select()`

More memory-efficient for repeated filtering on the same table:

```csharp
var view = new DataView(logDataTable);
view.RowFilter = $"LogTypeGuid = '{logTypeGuid}'";
view.Sort = "Timestamp DESC";

// Bind view directly to grid — avoids materializing all rows into a List
```

### 4. Proper fix — Push filtering and pagination to the database layer

Avoid loading the full dataset into `CompleteDataSet`. Query only what's needed:

```csharp
// Replace in-memory filter with a parameterized DB query
var filtered = GetLogRowsFromDb(logTypeGuid, maxRows: 5000, pageOffset: 0);
```

This is the only solution that scales at Vail Resorts' data volume.

---

## Priority

| Priority | Action |
|---|---|
| 🔴 Immediate | Add try/catch to prevent crash |
| 🟡 Short-term | Add `.Take(N)` row limit in `LogDataTable.Select()` |
| 🟢 Proper fix | Move filtering + pagination to the database query layer |

---

## Notes

- Vendor: Foundation LogicSystems — consider raising with their support team, as they control the internal data access layer (`CompleteDataSet`, `LogDataTable`)
- Vendor website: http://www.uniformmanager.com/
- This issue is expected to worsen over time as the log table continues to grow
