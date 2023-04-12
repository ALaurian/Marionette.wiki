##  `RemoveDuplicates (void)`

### Parameters
- `sheet` (object): The sheet where the data is located.
- `range` (string): The range of the data to check for duplicates.
- `columnsToCompare` (int[]): An optional array of column indexes to compare for duplicates. If null, all columns in the data range will be compared.

### Returns
- void

### Remarks
This method removes duplicate rows from the specified range of a worksheet. It works by comparing the values in the specified columns of each row. If two rows have the same values in all the specified columns, one of them is removed. The remaining row is the first row encountered with that combination of values.

If `columnsToCompare` is null, all columns in the data range will be compared. Otherwise, only the columns specified in `columnsToCompare` will be compared.

The `sheet` parameter should be an object representing a worksheet in the Excel workbook. The `range` parameter should be a string in A1-style notation, representing the range of cells to check for duplicates.

This method is part of a larger application and assumes that a `workbook` object has already been created and initialized.
