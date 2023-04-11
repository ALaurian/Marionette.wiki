## GetDownloadedFiles() Method
Returns a list of downloaded files.

### Parameters
None.

### Returns
- A list of `IDownload` objects representing the downloaded files.

### Remarks
This method waits for the `Playwright` download session to become available, then waits for the download session to finish downloading all files. It then returns a list of `IDownload` objects representing the downloaded files. After it retrieves the list of downloaded files, it clears the internal `_downloadedFiles` list so that future calls to this method only return newly downloaded files.

---

## GetDownloadedFiles(string elementToVanish, int retries, bool lockToLastPage) Method
Returns a list of downloaded files.

### Parameters
- `elementToVanish` : A string representing an element selector. The method waits for the element to vanish before returning the downloaded files list.
- `retries` : An integer value representing the number of times to retry waiting for the specified element to vanish.
- `lockToLastPage` : A boolean value indicating whether to lock to the last page.

### Returns
- A list of `IDownload` objects representing the downloaded files.

### Remarks
This method waits for the specified element to vanish, then waits for the `Playwright` download session to become available, and then waits for the download session to finish downloading all files. It then returns a list of `IDownload` objects representing the downloaded files. After it retrieves the list of downloaded files, it clears the internal `_downloadedFiles` list so that future calls to this method only return newly downloaded files. If an element selector is provided, the method retries waiting for the element to vanish the specified number of times, with a one-second delay between each retry. If the `lockToLastPage` parameter is set to `true`, the method locks to the last page.
