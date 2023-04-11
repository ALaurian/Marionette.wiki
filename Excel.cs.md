## Excel Class

Represents an Excel application instance for working with Excel files.

### Properties

- `excelApp` : A private `Application` object representing the Excel application instance.
- `workbook` : A private `Workbook` object representing the current workbook in the Excel application.

### Constructor

#### Excel(string filePath)

Initializes a new instance of the `Excel` class and opens the specified Excel file.

##### Parameters
- `filePath` : A `string` representing the path to the Excel file.

##### Exceptions
- `Exception` : Thrown when an error occurs while opening the Excel file.

### Methods

#### GetWorkbook() : Workbook

Retrieves the current workbook in the Excel application instance.

##### Returns
A `Workbook` object representing the current workbook.

### Remarks
The `Excel` class is designed to interact with Excel files using the Microsoft Office Interop.Excel library. The constructor initializes a new Excel application instance and opens the specified Excel file, while the `GetWorkbook` method retrieves the current workbook.
