## `GetDownloadedFilePath(index: int) : string`

### Parameters
- `index` (required): An integer representing the index of the downloaded file.

### Returns
- A string representing the suggested filename of the downloaded file at the specified index.

### Remarks
- This method retrieves the suggested filename of the downloaded file at the specified index from the `_downloadedFiles` list.
- The index parameter must be within the range of the `_downloadedFiles` list, or an `ArgumentOutOfRangeException` will be thrown.
- If the specified index is valid, the method returns the suggested filename of the downloaded file at that index.
- If the specified index is not valid or if there are no downloaded files, the method returns null.
- It's important to note that this method only returns the suggested filename of the downloaded file, and not the file itself. If you need to access the downloaded file, you should use the `GetDownloadedFiles` method instead. 
