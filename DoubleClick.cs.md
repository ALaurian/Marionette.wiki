## DoubleClick(string selector, bool lockToLastPage = false)

Double clicks an element on a page specified by a CSS selector.

### Parameters
- `selector` : A `string` value representing a CSS selector for the element to double click on.
- `lockToLastPage` : A `bool` value indicating whether to lock to the last page. Default is `false`.

### Returns
An `IElementHandle` object representing the element that was double clicked.

### Remarks
This method first calls the `FindElement` method passing `selector` and `lockToLastPage` parameters to locate the element on the page. It then calls the `DblClickAsync` method of the located `IElementHandle` object, with the `Force` property set to `_force`. The method blocks until the double click has been successfully executed before returning the `IElementHandle` object. The `Log` class is used to write an information message to the log indicating that the element has been double clicked.

---

## DoubleClick(IElementHandle element)

Double clicks an element on a page specified by an `IElementHandle` object.

### Parameters
- `element` : An `IElementHandle` object representing the element to double click on.

### Returns
An `IElementHandle` object representing the element that was double clicked.

### Remarks
This method directly calls the `DblClickAsync` method on the provided `IElementHandle` object. The method blocks until the double click has been successfully executed before returning the `IElementHandle` object. The `Log` class is used to write an information message to the log indicating that the element has been double clicked.
