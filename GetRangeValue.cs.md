##  `GetRangeValue(object sheet, string range)`

### Parameters
- `sheet`: The name or index of the worksheet that contains the range.
- `range`: The range to retrieve the value from.

### Returns
- An `object` containing the value of the specified range.

### Remarks
- This method retrieves the value of the specified range in the worksheet.
- The `sheet` parameter can be either the name or index of the worksheet.
- The `range` parameter must be in the format "A1:B2" or "Sheet1!A1:B2", where "Sheet1" is the name of the worksheet.
- This method uses the Value2 property of the Range object to retrieve the value. 

---

## `GetRangeValueModern(object sheet, string range)`

### Parameters
- `sheet`: The name or index of the worksheet that contains the range.
- `range`: The range to retrieve the value from.

### Returns
- An `object` containing the value of the specified range.

### Remarks
- This method retrieves the value of the specified range in the worksheet.
- The `sheet` parameter can be either the name or index of the worksheet.
- The `range` parameter must be in the format "A1:B2" or "Sheet1!A1:B2", where "Sheet1" is the name of the worksheet.
- This method uses the Value2 property of the Range object to retrieve the value.
- This method releases the COM object for the worksheet after retrieving the range value to prevent memory leaks.
