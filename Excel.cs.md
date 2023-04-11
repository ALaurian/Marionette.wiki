## GetWorkbook Method ()

Retrieves the workbook object.

### Returns
A `Workbook` object representing the current workbook.

## Excel Constructor (filePath)

Initializes a new instance of the `Excel` class.

### Parameters
- `filePath` : A `string` value representing the path to the Excel file.

### Exceptions
Throws a `Exception` if an error occurs while opening the Excel file.

## GetCellValue Method (sheet, row, column)

Retrieves the value of a cell in the specified sheet.

### Parameters
- `sheet` : An `object` representing the worksheet to retrieve the cell value from.
- `row` : An `int` value representing the row number of the cell.
- `column` : An `int` value representing the column number of the cell.

### Returns
An `object` representing the value of the specified cell.

## GetRangeValue Method (sheet, range)

Retrieves the values of the cells in the specified range.

### Parameters
- `sheet` : An `object` representing the worksheet to retrieve the cell values from.
- `range` : A `string` value representing the range of cells to retrieve values from.

### Returns
An `object` representing the values of the specified range of cells.

## GetRowValue Method (sheet, index)

Retrieves the values of a row in the specified sheet.

### Parameters
- `sheet` : An `object` representing the worksheet to retrieve the row values from.
- `index` : An `int` value representing the index of the row.

### Returns
An `object` representing the values of the specified row.

## GetColumnValue Method (sheet, index)

Retrieves the values of a column in the specified sheet.

### Parameters
- `sheet` : An `object` representing the worksheet to retrieve the column values from.
- `index` : An `int` value representing the index of the column.

### Returns
An `object` representing the values of the specified column.

## SetCellValue Method (sheet, row, column, value)

Sets the value of a cell in the specified sheet.

### Parameters
- `sheet` : An `object` representing the worksheet to set the cell value in.
- `row` : An `int` value representing the row number of the cell.
- `column` : An `int` value representing the column number of the cell.
- `value` : A `string` value representing the value to set in the cell.

### Returns
A `string` message indicating the cell edit action.

## SetRangeValue Method (sheet, range, value)

Sets the values of cells in the specified range.

### Parameters
- `sheet` : An `object` representing the worksheet to set the cell values in.
- `range` : A `string` value representing the range of cells to set values in.
- `value` : A `string` value representing the value to set in the cells.

### Returns
A `string` message indicating the range edit action.

## DeleteCell Method (sheet, row, column, direction)

Deletes the contents of a cell in the specified sheet.

### Parameters
- `sheet` : An `object` representing the worksheet to delete the cell contents from.
- `row` : An `int` value representing the row number of the cell.
- `column` : An `int` value representing the column number of the cell.
- `direction` : An `XlDeleteShiftDirection` value representing the direction to shift the cells after deletion.

### Returns
A `string` message indicating the cell deletion action.

## DeleteRange Method (sheet, range, direction)

Deletes the contents of cells in the specified range.

### Parameters
- `sheet` : An `object` representing the worksheet to delete the cell contents from.
- `range` : A `string` value representing the range of cells to delete the contents from.
- `direction` : An `XlDeleteShiftDirection` value representing the direction to shift the cells after deletion.

### Returns
A `string` message indicating the range deletion action.

## DeleteRow Method (sheet, row, direction)

Deletes the contents of a row in the specified sheet.

### Parameters
- `sheet` : An `object` representing the worksheet to delete the row contents from.
- `row` : An `int` value representing the row number to delete.
- `direction` : An `XlDeleteShiftDirection` value representing the direction to shift the cells after deletion.

### Returns
A `string` message indicating the row deletion action.

## DeleteColumn Method (sheet, column, direction)

Deletes the contents of a column in the specified sheet.

### Parameters
- `sheet` : An `object` representing the worksheet to delete the column contents from.
- `column` : An `int` value representing the column number to delete.
- `direction` : An `XlDeleteShiftDirection` value representing the direction to shift the cells after deletion.

### Returns
A `string` message indicating the column deletion action.

## InsertRow Method (sheet, index)

Inserts a new row in the specified sheet.

### Parameters
- `sheet` : An `object` representing the worksheet to insert the row into.
- `index` : An `int` value representing the index of the row to insert.

### Returns
A `string` message indicating the row insertion action.

## InsertColumn Method (sheet, index)

Inserts a new column in the specified sheet.

### Parameters
- `sheet` : An `object` representing the worksheet to insert the column into.
- `index` : An `int` value representing the index of the column to insert.

### Returns
A `string` message indicating the column insertion action.

## InsertDataTable Method (sheet, row, dataTable, deleteEntireSheet = true, dataTableHeader = true)

Inserts the data from a `DataTable` object into the specified sheet.

### Parameters
- `sheet` : An `object` representing the worksheet to insert the data into.
- `row` : An `int` value representing the row number to start inserting the data from.
- `dataTable` : A `DataTable` object representing the data to insert.
- `deleteEntireSheet` : A `bool` value indicating whether to delete all existing data in the sheet before inserting the new data. Default is `true`.
- `dataTableHeader` : A `bool` value indicating whether to include the header row of the `DataTable` in the insertion. Default is `true`.

### Exceptions
Throws a `ArgumentNullException` if `dataTable` is `null`.

## GetLastRow Method (sheet, row, column)

Retrieves the last row with data in the specified sheet.

### Parameters
- `sheet` : An `object` representing the worksheet to retrieve the last row from.
- `row` : An `int` value representing the starting row number to search from.
- `column` : An `int` value representing the column number to search for the last row.

### Returns
An `int` value representing the last row with data in the specified sheet.

## CopyPaste Method (sheet, range, destinationRange, pasteType)

Copies the data in the specified range to the specified destination range.

### Parameters
- `sheet` : An `object` representing the worksheet to copy data from.
- `range` : A `string` value representing the range of cells to copy.
- `destinationRange` : A `string` value representing the range of cells to paste the copied data.
- `pasteType` : An `XlPasteType` value representing the type of paste operation to perform.

### Returns
A `bool` value indicating whether the copy-paste operation was successful.

## AutoFill Method (sheet, range, lastRow)

Autofills a range of cells in the specified sheet.

### Parameters
- `sheet` : An `object` representing the worksheet to autofill the range in.
- `range` : A `string` value representing the range of cells to autofill.
- `lastRow` : An `int` value representing the last row to include in the autofill.

### Returns
A `bool` value indicating whether the autofill operation was successful.

## GetExcelColumnName Method (columnNumber)

Retrieves the Excel column name of a given column number.

### Parameters
- `columnNumber` : An `int` value representing the column number.

### Returns
A `string` value representing the Excel column name.

## ToDataTableModern Method (sheet, headerAt = 1, headerless = false)

Converts the data in the specified sheet to a `DataTable`.

### Parameters
- `sheet` : An `object` representing the worksheet to convert to a `DataTable`.
- `headerAt` : An `int` value representing the row number containing the header. Default is `1`.
- `headerless` : A `bool` value indicating whether the sheet has no header row. Default is `false`.

### Returns
A `DataTable` object representing the data in the specified sheet.

## ToDataTable Method (sheet, headerAt = 1, headerless = false)

Converts the data in the specified sheet to a `DataTable`.

### Parameters
- `sheet` : An `object` representing the worksheet to convert to a `DataTable`.
- `headerAt` : An `int` value representing the row number containing the header. Default is `1`.
- `headerless` : A `bool` value indicating whether the sheet has no header row. Default is `false`.

### Returns
A `DataTable` object representing the data in the specified sheet.

## Close Method()

Closes the Excel workbook and releases all resources.

### Returns
A `string` message indicating the status of the method.

## SaveAs Method (filePath, format)

Saves the current Excel workbook to the specified file path and format.

### Parameters
- `filePath` : A `string` representing the file path to save the workbook to.
- `format` : A `XlFileFormat` value representing the format to save the workbook as.

### Returns
A `string` message indicating the status of the method.

## Save Method()

Saves the changes made to the current Excel workbook.

### Returns
A `string` message indicating the status of the method. If the save was successful, the message will include the file path where the workbook was saved. If the save was unsuccessful, an exception will be thrown.
