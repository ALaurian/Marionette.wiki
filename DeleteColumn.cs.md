##  `DeleteColumn (object sheet, int column, XlDeleteShiftDirection direction)`

### Parameters
- `sheet`: An object representing a worksheet in the workbook.
- `column`: An integer representing the column number to delete.
- `direction`: An XlDeleteShiftDirection value that specifies the direction in which to shift the cells to fill the gap created by deleting the column.

### Returns
A string that indicates which column was deleted.

### Remarks
This method deletes the entire column specified by the `column` parameter in the worksheet represented by the `sheet` parameter. The `direction` parameter specifies the direction in which to shift the cells to fill the gap created by deleting the column. This method is implemented using the Microsoft Excel object model.

##  `DeleteColumnModern (object sheet, int column, XlDeleteShiftDirection direction)`

### Parameters
- `sheet`: An object representing a worksheet in the workbook.
- `column`: An integer representing the column number to delete.
- `direction`: An XlDeleteShiftDirection value that specifies the direction in which to shift the cells to fill the gap created by deleting the column.

### Returns
A string that indicates which column was deleted.

### Remarks
This method deletes the entire column specified by the `column` parameter in the worksheet represented by the `sheet` parameter. The `direction` parameter specifies the direction in which to shift the cells to fill the gap created by deleting the column. This method is implemented using the Microsoft Excel object model and is a modern implementation that releases COM objects to avoid memory leaks.
