##  `FindFirstAndLastDataRow(object sheet, dynamic column)`

### Parameters
- `sheet`: an object representing the worksheet containing the data
- `column`: a dynamic parameter representing the column of the worksheet containing the data. This can be either an integer or a string.

### Returns
- A tuple `(firstRow, lastRow)` where `firstRow` is an integer representing the first row containing data in the specified column, and `lastRow` is an integer representing the last row containing data in the specified column.

### Remarks
- This method uses the `Microsoft.Office.Interop.Excel` namespace to find the first and last row containing data in the specified column of the worksheet.
- If the `column` parameter is an integer, the method looks for data in the specified column only.
- If the `column` parameter is a string, the method looks for data in the entire column with that header.
- If no data is found in the specified column, the method returns `(0, 0)`.
- The `Marshal.ReleaseComObject()` method is used to release resources used by the `Range` and `Worksheet` objects.
