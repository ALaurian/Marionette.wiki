## FindAllDescendants(string selector) Method

Returns a list of all descendant elements matching the specified CSS selector.

### Parameters
- `selector` : A CSS selector that identifies the descendant elements to be returned.

### Returns
- A `List<IElementHandle>` containing all descendant elements that match the specified selector.

### Exceptions
- `PlaywrightException`: If the Playwright library is unable to query the descendant elements.

### Remarks
This method first finds the ancestor element using the `FindElement()` method, and then queries all of its descendants that match the specified selector using the `QuerySelectorAllAsync("*")` method. It then logs the number of descendant elements found and their respective bounding boxes.

## FindAllDescendants(IElementHandle element) Method

Returns a list of all descendant elements of the specified ancestor element.

### Parameters
- `element` : An `IElementHandle` representing the ancestor element whose descendants are to be returned.

### Returns
- A `List<IElementHandle>` containing all descendant elements of the specified ancestor element.

### Exceptions
- `PlaywrightException`: If the Playwright library is unable to query the descendant elements.

### Remarks
This method queries all of the descendants of the specified ancestor element using the `QuerySelectorAllAsync("*")` method. It then logs the number of descendant elements found and their respective bounding boxes.
