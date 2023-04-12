## `Filter(object sheet, string range, string criteria)`

### Parameters
- `sheet`: An object that represents a worksheet.
- `range`: A string that specifies the range of cells to filter.
- `criteria`: A string that specifies the filter criteria.

### Returns
This method does not return anything.

### Remarks
The `Filter` method applies a filter to a specified range of cells on a worksheet based on a single criterion. The method takes three parameters: `sheet`, `range`, and `criteria`. The `sheet` parameter represents the worksheet on which to apply the filter. The `range` parameter specifies the range of cells to filter. The `criteria` parameter specifies the filter criterion. The method then calls the `AutoFilter` method of the `Range` object, passing the `criteria` parameter as the filter criteria.

After the filter is applied, the method releases the `Range` and `Worksheet` COM objects using the `Marshal.ReleaseComObject` method.


## `Filter(object sheet, string range, params string[] multipleCriteria)`

### Parameters
- `sheet`: An object that represents a worksheet.
- `range`: A string that specifies the range of cells to filter.
- `multipleCriteria`: A variable-length parameter list of strings that specifies the filter criteria.

### Returns
This method does not return anything.

### Remarks
The `Filter` method applies a filter to a specified range of cells on a worksheet based on multiple criteria. The method takes three parameters: `sheet`, `range`, and `multipleCriteria`. The `sheet` parameter represents the worksheet on which to apply the filter. The `range` parameter specifies the range of cells to filter. The `multipleCriteria` parameter is a variable-length parameter list of strings that specifies the filter criteria.

The method then loops through the `multipleCriteria` parameter list, calling the `AutoFilter` method of the `Range` object for each criterion. The method passes the current criterion and its corresponding column index as arguments to the `AutoFilter` method.

After the filter is applied, the method releases the `Range` and `Worksheet` COM objects using the `Marshal.ReleaseComObject` method.
