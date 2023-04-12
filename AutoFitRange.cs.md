##  `AutoFitRange (object sheet, string range)`

### Parameters
- `sheet`: The name or index of the worksheet to apply the auto-fit operation on.
- `range`: The range of cells to apply the auto-fit operation on.

### Returns
This method does not return a value.

### Remarks
This method is used to automatically adjust the width and height of the specified range of cells to fit the content. It takes two parameters: `sheet` and `range`. `sheet` is the name or index of the worksheet on which the auto-fit operation will be performed. `range` is the range of cells to which the auto-fit operation will be applied. 

The method first gets a reference to the worksheet object using the `sheet` parameter, and then gets a reference to the target range of cells using the `range` parameter. It then calls the `AutoFit` method on both the entire column and entire row of the target range to adjust their widths and heights to fit the content. Finally, it releases the COM objects used by the target range and worksheet objects to free up system resources.

Note that this method requires a reference to the Microsoft Office Interop Excel library to work.
