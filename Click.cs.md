## Click Method

Clicks an element on a page.

### Parameters
- `elementBoundingBox` : An `ElementHandleBoundingBoxResult` object representing the bounding box of the element to click on.
- `page` : An `IPage` object representing the page to click the element on.

### Returns
A `bool` value indicating whether the click was successful.

### Remarks
This method clicks on the element at the coordinates specified by the `X` and `Y` properties of the provided `ElementHandleBoundingBoxResult` object. It does so by calling the `ClickAsync` method of the `Mouse` property of the provided `IPage` object. The method blocks until the click has been successfully executed before returning a `true` value. The `Log` class is used to write an information message to the log indicating that the element has been clicked.

## Click Method (by selector)

Clicks an element on a page by its selector.

### Parameters
- `selector` : A `string` value representing the selector of the element to click on.
- `lockToLastPage` : A `bool` value indicating whether to lock the click operation to the last page in the browser's list of pages. Default is `false`.

### Returns
An `IElementHandle` object representing the clicked element.

### Remarks
This method finds the element on the page with the specified CSS `selector` by calling the `FindElement` method with the provided `selector` and `lockToLastPage` parameters. It then clicks on the element by calling the `ClickAsync` method of the `IElementHandle` object returned by the `FindElement` method. The `ElementHandleClickOptions` object is used to specify the `Force` property as `_force`. The method blocks until the click has been successfully executed before returning the `IElementHandle` object of the clicked element. The `Log` class is used to write an information message to the log indicating that the element has been clicked.

## Click Method (by element)

Clicks a specified element on a page.

### Parameters
- `element` : An `IElementHandle` object representing the element to click on.

### Returns
An `IElementHandle` object representing the clicked element.

### Remarks
This method clicks on the provided `IElementHandle` object by calling the `ClickAsync` method with the `ElementHandleClickOptions` object specifying the `Force` property as `_force`. The method blocks until the click has been successfully executed before returning the `IElementHandle` object of the clicked element. The `Log` class is used to write an information message to the log indicating that the element has been clicked.
