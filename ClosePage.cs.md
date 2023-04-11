## ClosePage(int index) Method

Closes a page by its index in the browser's list of pages.

### Parameters
- `index` : An `int` value representing the index of the page to be closed.

### Returns
An instance of the `MarionetteWebBrowser` class.

### Remarks
This method retrieves the page at the specified index using the `GetPageByIndex` method. It then calls the `CloseAsync` method on the `page` object to close the page asynchronously, and the `Wait` method is used to wait for the page to be closed before proceeding. Finally, the `page` object is removed from the `_pages` list and the method returns an instance of the `MarionetteWebBrowser` class.

This method depends on the `_pages` object, which is a list of pages currently open in the browser. It also depends on the `CloseAsync` method, which is an asynchronous method defined in the `Page` class of the `Microsoft.Playwright` namespace.

## ClosePage(string url) Method

Closes all pages that contain a given URL.

### Parameters
- `url` : A `string` value representing the URL that should be contained in the pages to be closed.

### Returns
An instance of the `MarionetteWebBrowser` class.

### Remarks
This method iterates through all pages in the `_pages` list that contain the specified URL using the `Where` extension method. The `CloseAsync` method is called on each page object to close the page asynchronously, and the `Wait` method is used to wait for the page to be closed before proceeding. Finally, the page objects are removed from the `_pages` list and the method returns an instance of the `MarionetteWebBrowser` class.

This method depends on the `_pages` object, which is a list of pages currently open in the browser. It also depends on the `CloseAsync` method, which is an asynchronous method defined in the `Page` class of the `Microsoft.Playwright` namespace.
