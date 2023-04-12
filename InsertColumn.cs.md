## `InsertColumn (sheet: object, index: int)`

### Parameters
- `sheet` (object): The sheet in which to insert the new column.
- `index` (int): The index of the column to insert.

### Returns
- (string): A message indicating that a new column has been inserted at the specified index.

### Remarks
- This method inserts a new column at the specified index in the sheet.
- The `sheet` parameter should be an object representing a worksheet in the workbook.
- The `index` parameter should be a valid index for a column in the worksheet.
- The method returns a message indicating the success of the operation.

---

## `InsertColumnModern (sheet: object, index: int)`

### Parameters
- `sheet` (object): The sheet in which to insert the new column.
- `index` (int): The index of the column to insert.

### Returns
- (string): A message indicating that a new column has been inserted at the specified index.

### Remarks
- This method inserts a new column at the specified index in the sheet.
- The `sheet` parameter should be an object representing a worksheet in the workbook.
- The `index` parameter should be a valid index for a column in the worksheet.
- This method uses a modern approach to insert a column in the worksheet by using the `Insert` method with the `xlShiftToRight` parameter.
- The method releases the COM objects used by the `column` and `worksheet` variables using `Marshal.ReleaseComObject()` to avoid memory leaks.
- The method returns a message indicating the success of the operation.
