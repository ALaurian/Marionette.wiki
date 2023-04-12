## `FillRange(object sheet, string range, string value)`

### Parameters
- `sheet`: An object representing the worksheet to be edited.
- `range`: A string indicating the range to be edited in A1 notation.
- `value`: A string representing the value to fill the range with.

### Returns
- A string indicating the edited range and the value it was filled with.

### Remarks
This method fills a given range in the specified worksheet with the given value. The `sheet` parameter must be a valid object representing a worksheet in the workbook. The `range` parameter must be a valid string representing a range in A1 notation (e.g., "A1:B2"). The `value` parameter must be a string representing the value to fill the range with.

## `FillRangeModern(object sheet, string range, string value)`

### Parameters
- `sheet`: An object representing the worksheet to be edited.
- `range`: A string indicating the range to be edited in A1 notation.
- `value`: A string representing the value to fill the range with.

### Returns
- A string indicating the edited range and the value it was filled with.

### Remarks
This method fills a given range in the specified worksheet with the given value. The `sheet` parameter must be a valid object representing a worksheet in the workbook. The `range` parameter must be a valid string representing a range in A1 notation (e.g., "A1:B2"). The `value` parameter must be a string representing the value to fill the range with. This method uses modern .NET memory management techniques to release the COM objects after use, which helps to avoid memory leaks.
