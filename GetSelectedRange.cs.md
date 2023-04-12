##  `GetSelectedRange()`

### Parameters
This method does not take any parameters.

### Returns
This method returns a `Range` object representing the currently selected range in the active worksheet.

### Remarks
- This method first retrieves the active worksheet and the selected range from the worksheet's `Application.Selection` property.
- If no range is currently selected, an `InvalidOperationException` is thrown.
- The selected range is then returned by the method.
