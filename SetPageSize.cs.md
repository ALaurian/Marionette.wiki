## SetPageSize Method

Sets the size of the viewport of a page.

### Parameters
- `page` : An `IPage` object representing the page to set the viewport size of.
- `x` : An `int` value representing the width of the viewport.
- `y` : An `int` value representing the height of the viewport.

### Returns
An `IPage` object representing the page with the updated viewport size.

### Remarks
This method sets the size of the viewport of the specified `page` object by calling the `SetViewportSizeAsync` method with the provided `x` and `y` parameters. This method is asynchronous and the `Wait` method is used to block until the viewport size has been set before returning. Finally, the method returns the `page` object with the updated viewport size.

This method depends on the `SetViewportSizeAsync` method, which is an asynchronous method defined in the `Page` class of the `Microsoft.Playwright` namespace. It also depends on the `IPage` object, which is an interface defined in the `Microsoft.Playwright` namespace.

## SetPageSize Method (by index)

Sets the size of the viewport of a page by its index in the browser's list of pages.

### Parameters
- `index` : An `int` value representing the index of the page to set the viewport size of.
- `x` : An `int` value representing the width of the viewport.
- `y` : An `int` value representing the height of the viewport.

### Returns
An `IPage` object representing the page with the updated viewport size.

### Remarks
This method retrieves the page at the specified index using the `GetPageByIndex` method, and then calls the `SetPageSize` method with the retrieved `page` object as a parameter along with the provided `x` and `y` values. Finally, the method returns the `page` object with the updated viewport size.

This method depends on the `GetPageByIndex` method, which retrieves a page by its index, and the `SetPageSize` method, which sets the size of a page's viewport by its `IPage` object.
