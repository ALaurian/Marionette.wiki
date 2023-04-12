## `TextToColumns(object, string, string)`

### Parameters
- `sheet` (object): The sheet object in which the text should be split.
- `range` (string): The cell range containing the text to be split.
- `delimiter` (string): The delimiter to use to split the text.

### Returns
- `void`

### Remarks
- This method splits text in the specified range into separate columns using the specified delimiter.
- It uses the `TextToColumns` method of the Excel `Range` object to split the text.
- The `workbook` variable used in the method is assumed to be an instance of the Excel `Workbook` object.
- The `targetRange` and `worksheet` objects are released from memory using the `Marshal.ReleaseComObject` method to avoid memory leaks.
