## `DeleteRange(object sheet, string range, XlDeleteShiftDirection direction)`

### Parameters
- `sheet`: An object representing the sheet from which the range is to be deleted.
- `range`: A string representing the range to be deleted.
- `direction`: An enum value from `Microsoft.Office.Interop.Excel.XlDeleteShiftDirection` indicating which direction to shift the remaining cells after deleting the range.

### Returns
A string message indicating the success of the deletion operation.

### Remarks
This method deletes the specified range from the sheet and shifts the remaining cells in the specified direction. The `Delete` method of the `Range` object is used to delete the range. This method is not suitable for modern Excel versions.

---

## `DeleteRangeModern(object sheet, string range, XlDeleteShiftDirection direction)`

### Parameters
- `sheet`: An object representing the sheet from which the range is to be deleted.
- `range`: A string representing the range to be deleted.
- `direction`: An enum value from `Microsoft.Office.Interop.Excel.XlDeleteShiftDirection` indicating which direction to shift the remaining cells after deleting the range.

### Returns
A string message indicating the success of the deletion operation.

### Remarks
This method deletes the specified range from the sheet and shifts the remaining cells in the specified direction. The `Delete` method of the `Range` object is used to delete the range. However, this method also releases the COM objects associated with the `Range` and `Worksheet` objects using the `Marshal.ReleaseComObject` method, which is required for modern versions of Excel.
