## `SortRange(object sheet, string column = null, string range = null, bool ascending = true)`

### Parameters
- `sheet` : An `object` representing the worksheet to sort.
- `column` : An optional `string` parameter specifying the column to sort by. If not specified, `range` parameter must be provided.
- `range` : An optional `string` parameter specifying the range of cells to sort. If not specified, `column` parameter must be provided.
- `ascending` : An optional `bool` parameter indicating whether to sort in ascending or descending order. The default value is `true`.


### Returns
- `void`

### Remarks
- This method sorts the data in the specified range or column of the specified worksheet in either ascending or descending order.
- If `column` parameter is provided, the entire column will be sorted based on the values in the first row of the column.
- If `range` parameter is provided, the specified range of cells will be sorted based on the values in the first column of the range.
- If neither `column` nor `range` parameter is provided, an `ArgumentException` is thrown.
- This method uses Microsoft Excel's built-in sorting functionality and requires Microsoft Office to be installed.
