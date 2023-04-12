## `WriteDataTableFromExcel(object sheet, int headerAt = 1, bool headerless = false)`

### Parameters
- `sheet` : `object` : The sheet name or index where the data is to be read from.
- `headerAt` : `int` : The row index where the header row is located. Default value is 1.
- `headerless` : `bool` : Indicates whether the sheet has headers or not. Default value is false.

### Returns
- `DataTable` : A DataTable object that contains the data from the Excel sheet.

### Remarks
- This method reads data from an Excel sheet and returns it as a DataTable object.
- The `sheet` parameter can be either the sheet name or the sheet index.
- The `headerAt` parameter specifies the row index where the header row is located. The default value is 1, which means the first row of the sheet.
- The `headerless` parameter indicates whether the sheet has headers or not. If it is set to true, the method will use column letters as column names.
- The returned DataTable object contains the data from the Excel sheet. The column names are taken from the header row if it exists, or generated from column letters if `headerless` is set to true.
- If a cell in the sheet contains a null value, it will be represented as an empty string in the returned DataTable object.
