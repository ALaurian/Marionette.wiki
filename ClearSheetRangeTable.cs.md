## `ClearSheetRangeTable(object sheet, string range = "", string tableName = "")`

### Parameters
- `sheet`: The name or index of the worksheet to clear.
- `range`: The range to clear. If this parameter is specified, `tableName` should be left empty.
- `tableName`: The name of the table to clear. If this parameter is specified, `range` should be left empty.

### Returns
This method does not return a value.

### Remarks
This method clears the contents of a specified range or table in a worksheet. If a `tableName` parameter is specified, the method will clear the contents of the data body range of the specified table. If a `range` parameter is specified, the method will clear the contents of the specified range. If neither parameter is specified, the method will clear the entire worksheet. 

Note that this method uses COM objects, so it is important to release them with `Marshal.ReleaseComObject()` when they are no longer needed to avoid memory leaks.
