## `InsertRow(object sheet, int index)`

### Parameters
- `sheet`: The name or index of the worksheet where the row will be inserted.
- `index`: The index of the row where the new row will be inserted.

### Returns
- A string indicating that a new row has been inserted at the specified index.

### Remarks
- This method inserts a new row at the specified index on the given worksheet using the Insert method of the Rows collection.
- The workbook property should be set prior to calling this method to ensure that the correct workbook is being modified.

---

## `InsertRowModern(object sheet, int index)`

### Parameters
- `sheet`: The name or index of the worksheet where the row will be inserted.
- `index`: The index of the row where the new row will be inserted.

### Returns
- A string indicating that a new row has been inserted at the specified index.

### Remarks
- This method inserts a new row at the specified index on the given worksheet using the Insert method of the Rows collection with the `xlShiftDown` parameter.
- This method uses the `Marshal.ReleaseComObject` method to release the memory used by the worksheet and row objects after they are used.
- The workbook property should be set prior to calling this method to ensure that the correct workbook is being modified.
