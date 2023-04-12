## `FindAndReplaceValue(object sheet, string searchValue, string replaceValue, string range = null)`

### Parameters
- `sheet` : The sheet to search in.
- `searchValue` : The string value to search for in the sheet.
- `replaceValue` : The string value to replace the found search value with.
- `range` : Optional parameter to limit the search range in the sheet. Default value is `null`.

### Returns
Returns an integer value representing the number of replacements made in the sheet.

### Remarks
This method searches for a given string value in a given sheet and replaces it with another string value. The `sheet` parameter represents the sheet to search for the given value. The `searchValue` parameter represents the value to search for in the sheet. The `replaceValue` parameter represents the value to replace the found search value with. The `range` parameter is an optional parameter that can be used to limit the search range in the sheet. If `range` is not specified, the entire sheet will be searched.

If the search value is found in the sheet, it is replaced with the replace value. The method will continue to search for the search value in the sheet until it is no longer found. Each time the search value is replaced, the `replaceCount` variable is incremented by one. The `replaceCount` variable is returned at the end of the method, representing the total number of replacements made in the sheet.

This method uses the Microsoft Office Interop Excel library to interact with Excel worksheets.
