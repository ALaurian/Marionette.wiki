##  `ReadCellFormula(object sheet, int row, int column)`

### Parameters
- `sheet` : An object representing the worksheet to read from.
- `row` : An integer specifying the row number of the cell to read from.
- `column` : An integer specifying the column number of the cell to read from.

### Returns
- A string representing the formula contained in the specified cell.

### Remarks
- This method reads the formula contained in the specified cell on the specified worksheet.
- The `workbook` object must be set before calling this method.
- The `Marshal.ReleaseComObject` method is called to release resources used by the `cell` and `worksheet` objects.
