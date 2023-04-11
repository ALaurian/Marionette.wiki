## FindAllChildren(string selector) Method

Returns a list of all child elements matching the specified CSS selector.

### Parameters
- `selector` : A CSS selector that identifies the child elements to be returned.

### Returns
- A `List<IElementHandle>` containing all child elements that match the specified selector.

### Exceptions
- `PlaywrightException`: If the Playwright library is unable to query the child elements.

### Remarks
This method first finds the parent element using the `FindElement()` method, and then queries all of its children that match the specified selector using the `QuerySelectorAllAsync()` method. It then logs the number of child elements found and their respective bounding boxes.

## FindAllChildren(IElementHandle element) Method

Returns a list of all child elements of the specified parent element.

### Parameters
- `element` : An `IElementHandle` representing the parent element whose children are to be returned.

### Returns
- A `List<IElementHandle>` containing all child elements of the specified parent element.

### Exceptions
- `PlaywrightException`: If the Playwright library is unable to query the child elements.

### Remarks
This method queries all of the children of the specified parent element using the `QuerySelectorAllAsync()` method. It then logs the number of child elements found and their respective bounding boxes.
