## `WriteCell (object sheet, int row, int column, string value)`

### Parameters
- `sheet`: The name or index of the worksheet where the cell is located.
- `row`: The row number of the cell to write to.
- `column`: The column number of the cell to write to.
- `value`: The value to write to the cell.

### Returns
A string indicating that the specified cell has been edited.

### Remarks
- This method uses the `Value2` property of the `Range` object to write a value to the specified cell.
- This method does not release the `Range` and `Worksheet` objects from memory.

## `WriteCellModern (object sheet, int row, int column, string value)`

### Parameters
- `sheet`: The name or index of the worksheet where the cell is located.
- `row`: The row number of the cell to write to.
- `column`: The column number of the cell to write to.
- `value`: The value to write to the cell.

### Returns
A string indicating that the specified cell has been edited.

### Remarks
- This method uses the `Cells` property of the `Worksheet` object to get a `Range` object representing the specified cell, and then uses the `Value2` property of that object to write the value to the cell.
- This method releases the `Range` and `Worksheet` objects from memory using the `Marshal.ReleaseComObject` method.
