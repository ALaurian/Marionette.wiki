## GetText(string selector, bool expectBlank = false, bool lockToLastPage = false)

Gets the text content of an element on a page specified by a CSS selector.

### Parameters
- `selector` : A `string` value representing a CSS selector for the element.
- `expectBlank` : A `bool` value indicating whether to expect a blank text content. Default is `false`.
- `lockToLastPage` : A `bool` value indicating whether to lock to the last page. Default is `false`.

### Returns
A `string` value representing the text content of the element.

### Remarks
This method first calls the `FindElement` method passing `selector` and `lockToLastPage` parameters to locate the element on the page. It then checks the text content of the element by calling `TextContentAsync`, `GetAttributeAsync("value")` and `InnerTextAsync` methods, in that order. If the text content of the element is not blank, the method logs an information message to the log indicating that the text content has been retrieved and returns the `string` value. If the `expectBlank` parameter is `true` and the text content of the element is blank, the method still logs the message and returns an empty string. If the text content of the element is blank and `expectBlank` parameter is `false`, the method proceeds to check the `value` attribute and `InnerTextAsync` of the element. If the text content of the element is still blank after all these checks, the method logs an information message to the log indicating that the text content is blank and returns an empty string.

---

## GetText(IElementHandle element)

Gets the text content of an element on a page specified by an `IElementHandle` object.

### Parameters
- `element` : An `IElementHandle` object representing the element.

### Returns
A `string` value representing the text content of the element.

### Remarks
This method checks the text content of the provided `IElementHandle` object by calling `TextContentAsync`, `GetAttributeAsync("value")` and `InnerTextAsync` methods, in that order. If the text content of the element is not blank, the method logs an information message to the log indicating that the text content has been retrieved and returns the `string` value. If the text content of the element is blank after all these checks, the method logs an information message to the log indicating that the text content is blank and returns an empty string.
