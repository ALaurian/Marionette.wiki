## `InvokeVBA(object sheet, string code)`

### Parameters
- `sheet` : The sheet to which the VBA code will be added.
- `code` : The VBA code that needs to be added to the sheet.

### Returns
This method does not return anything.

### Remarks
This method adds the provided VBA code to the specified sheet and then runs it. The method first retrieves the VBE object and then the code module of the specified sheet. It then adds the provided code to the code module and saves the line number for deletion later. Once the code has been added, it is executed using the `Run` method of the Excel application object. Finally, the added code is removed from the code module using the saved line number.

It is important to note that this method requires that the workbook is macro-enabled and that the necessary security settings are in place to allow the execution of macros. Additionally, the code should be written in such a way as to avoid errors or conflicts with other code modules or objects within the workbook.
