## NewPage Method

Creates a new page in the browser.

### Returns
An `IPage` object representing the newly created page.

### Remarks
This method creates a new page in the browser by calling the `NewPageAsync` method on the `_browser` object. This method is asynchronous and the `Result` property is used to wait for the new page to be created before returning. The `Download` and `Dialog` events of the new page are subscribed to with the `DownloadHandler` and `DialogHandler` methods, respectively. Finally, the new page is added to the `_pages` list and returned.

This method depends on the `NewPageAsync` method, which is an asynchronous method defined in the `Browser` class of the `Microsoft.Playwright` namespace. It also depends on the `IPage` object, which is an interface defined in the `Microsoft.Playwright` namespace.
