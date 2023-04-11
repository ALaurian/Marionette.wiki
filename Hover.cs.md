## Hover(string selector, bool lockToLastPage = false)

Performs a hover action on an element on a page specified by a CSS selector.

### Parameters
- `selector` : A `string` value representing a CSS selector for the element.
- `lockToLastPage` : A `bool` value indicating whether to lock to the last page. Default is `false`.

### Returns
An `IElementHandle` object representing the element that was hovered over.

### Remarks
This method first calls the `FindElement` method passing `selector` and `lockToLastPage` parameters to locate the element on the page. It then calls the `HoverAsync` method of the located `IElementHandle` object, with the `Force` property set to `_force`. The method blocks until the hover action has been successfully executed before returning the `IElementHandle` object. The `Log` class is used to write an information message to the log indicating that the element has been hovered over.

---

## Hover(IElementHandle element)

Performs a hover action on an element on a page specified by an `IElementHandle` object.

### Parameters
- `element` : An `IElementHandle` object representing the element to hover over.

### Returns
An `IElementHandle` object representing the element that was hovered over.

### Remarks
This method directly calls the `HoverAsync` method on the provided `IElementHandle` object, with the `Force` property set to `_force`. The method blocks until the hover action has been successfully executed before returning the `IElementHandle` object. The `Log` class is used to write an information message to the log indicating that the element has been hovered over.
