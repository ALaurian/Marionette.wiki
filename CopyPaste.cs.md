##  `CopyPaste(object sheet, string range, string destinationRange, XlPasteType pasteType)`

### Parameters
- `sheet` (object): The sheet object to copy from.
- `range` (string): The range of cells to copy.
- `destinationRange` (string): The range of cells to paste to.
- `pasteType` (XlPasteType): The type of paste to perform.

### Returns
- (bool): `true` if the operation succeeds, `false` otherwise.

### Remarks
- This method copies the specified range of cells from the specified sheet object and pastes them to the specified destination range using the specified paste type.

##  `CopyPasteModern(object sheet, string range, string destinationRange, XlPasteType pasteType)`

### Parameters
- `sheet` (object): The sheet object to copy from.
- `range` (string): The range of cells to copy.
- `destinationRange` (string): The range of cells to paste to.
- `pasteType` (XlPasteType): The type of paste to perform.

### Returns
- (bool): `true` if the operation succeeds, `false` otherwise.

### Remarks
- This method is a modernized version of the `CopyPaste` method that uses the `Copy` method of the source range object to copy the data to the destination range object. It is preferred over the `CopyPaste` method for its simplicity and efficiency. If the operation fails, it returns `false`.
