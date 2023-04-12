## `SelectRange(object sheet, string range)`

### Parameters
- `sheet`: An object representing the worksheet to select a range from.
- `range`: A string representing the range of cells to select.

### Returns
- `void`

### Remarks
- This method selects a range of cells on a worksheet.
- The `sheet` parameter is an object representing the worksheet on which the range should be selected.
- The `range` parameter is a string representing the range of cells to select in the format "A1:B2", for example.
- If the specified `range` is invalid, an `ArgumentException` will be thrown.
- The `Select()` method is called on the specified `targetRange` to select the range of cells.
