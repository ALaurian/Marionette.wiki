##  `DeleteCell (object sheet, int row, int column, XlDeleteShiftDirection direction)`

### Parameters
- `sheet`: The name or index of the worksheet where the cell is located.
- `row`: The row number of the cell to be deleted.
- `column`: The column number of the cell to be deleted.
- `direction`: An enumeration that specifies the direction in which cells are shifted after the deletion.

### Returns
A string message that indicates the row and column number of the deleted cell.

### Remarks
This method deletes the cell at the specified row and column in the worksheet. The `sheet` parameter can either be the name or index of the worksheet where the cell is located. The `row` parameter specifies the row number of the cell to be deleted, and the `column` parameter specifies the column number of the cell to be deleted. The `direction` parameter is an enumeration that specifies the direction in which cells are shifted after the deletion. 

##  `DeleteCellModern (object sheet, int row, int column, XlDeleteShiftDirection direction)`

### Parameters
- `sheet`: The name or index of the worksheet where the cell is located.
- `row`: The row number of the cell to be deleted.
- `column`: The column number of the cell to be deleted.
- `direction`: An enumeration that specifies the direction in which cells are shifted after the deletion.

### Returns
A string message that indicates the row and column number of the deleted cell.

### Remarks
This method deletes the cell at the specified row and column in the worksheet. The `sheet` parameter can either be the name or index of the worksheet where the cell is located. The `row` parameter specifies the row number of the cell to be deleted, and the `column` parameter specifies the column number of the cell to be deleted. The `direction` parameter is an enumeration that specifies the direction in which cells are shifted after the deletion.

This method uses the `var` keyword to declare the `cell` variable, which stores a reference to the cell to be deleted. After the deletion, the `Marshal.ReleaseComObject` method is called to release the COM object associated with the `cell` variable. This is done to prevent memory leaks, especially when working with large amounts of data.
