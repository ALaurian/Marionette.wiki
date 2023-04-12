##  ReadCellValue (sheet, row, column)

### Parameters
- `sheet`: The name or index of the worksheet to read from.
- `row`: The row number of the cell to read, starting from 1.
- `column`: The column number of the cell to read, starting from 1.

### Returns
- `object`: The value of the cell.

### Remarks
- This method reads the value of a cell in the given worksheet using the given row and column numbers.
- The `sheet` parameter can be either a string representing the name of the worksheet, or an integer representing the index of the worksheet in the workbook.
- The returned value is of type `object`, which means it can hold any type of data. The caller should cast it to the appropriate type.
- This method assumes that the `workbook` object is a valid reference to an open Excel workbook, and that the worksheet, row, and column numbers are valid for that workbook.

##  ReadCellValueModern (sheet, row, column)

### Parameters
- `sheet`: The name or index of the worksheet to read from.
- `row`: The row number of the cell to read, starting from 1.
- `column`: The column number of the cell to read, starting from 1.

### Returns
- `object`: The value of the cell.

### Remarks
- This method reads the value of a cell in the given worksheet using the given row and column numbers, and releases the COM objects used to access the cell and worksheet.
- The `sheet` parameter can be either a string representing the name of the worksheet, or an integer representing the index of the worksheet in the workbook.
- The returned value is of type `object`, which means it can hold any type of data. The caller should cast it to the appropriate type.
- This method releases the COM objects used to access the cell and worksheet, which can help prevent memory leaks in certain cases.
- This method assumes that the `workbook` object is a valid reference to an open Excel workbook, and that the worksheet, row, and column numbers are valid for that workbook.
