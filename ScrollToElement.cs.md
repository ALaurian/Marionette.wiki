## ScrollToElement(string selector, bool lockToLastPage = false)

Scrolls the page to bring an element specified by a CSS selector into view.

### Parameters
- `selector` : A `string` value representing a CSS selector for the element.
- `lockToLastPage` : A `bool` value indicating whether to lock to the last page. Default is `false`.

### Returns
An `IElementHandle` object representing the element that was scrolled to.

### Remarks
This method first calls the `FindElement` method passing `selector` and `lockToLastPage` parameters to locate the element on the page. It then calls the `ScrollIntoViewIfNeededAsync` method of the located `IElementHandle` object to scroll the page so that the element is brought into view if it is not already in view. The method blocks until the scrolling has been successfully executed before returning the `IElementHandle` object. The `Log` class is used to write an information message to the log indicating that the page has been scrolled to bring the element into view.

---

## ScrollToElement(IElementHandle element)

Scrolls the page to bring an `IElementHandle` object into view.

### Parameters
- `element` : An `IElementHandle` object representing the element to scroll to.

### Returns
An `IElementHandle` object representing the element that was scrolled to.

### Remarks
This method directly calls the `ScrollIntoViewIfNeededAsync` method on the provided `IElementHandle` object to scroll the page so that the element is brought into view if it is not already in view. The method blocks until the scrolling has been successfully executed before returning the `IElementHandle` object. The `Log` class is used to write an information message to the log indicating that the page has been scrolled to bring the element into view.
