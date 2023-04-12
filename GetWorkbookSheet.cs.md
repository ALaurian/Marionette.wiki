##  `GetWorkbookSheet(int index)`

### Parameters
- `index`: An integer representing the index of the worksheet. 

### Returns
- A string representing the name of the worksheet.

### Remarks
- This method returns the name of a worksheet in the workbook, based on the given index.
- If the index is less than 1 or greater than the number of worksheets in the workbook, an `ArgumentException` is thrown with the message "Invalid worksheet index."
