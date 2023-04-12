##  `VLookup(object, object, string, int, bool)`

### Parameters
- `sheet` (object): The sheet name or index to perform the lookup in.
- `lookupValue` (object): The value to search for.
- `lookupRange` (string): The range of cells to search within.
- `returnColumnIndex` (int): The index of the column from which to return the result.
- `exactMatch` (bool): Optional boolean value indicating whether to perform an exact match (default true).

### Returns
- (object): The value found in the specified range.

### Remarks
- This method performs a VLOOKUP search in the specified `lookupRange` and returns the value from the column specified by `returnColumnIndex`. If `exactMatch` is true, an exact match is performed, otherwise a partial match is performed.
- If no matching value is found, null is returned.
- `sheet` can be either the name or the index of the worksheet to search within.
- `lookupRange` must be in the format "A1:B5", for example.
- This method assumes that the workbook object has already been created and assigned to a variable named `workbook`.
