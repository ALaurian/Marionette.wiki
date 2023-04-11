## SetText(string selector, string value, bool typeInto = false, bool lockToLastPage = false)

Sets the text of an element on a page specified by a CSS selector.

### Parameters
- `selector` : A `string` value representing a CSS selector for the element.
- `value` : A `string` value representing the text to set.
- `typeInto` : A `bool` value indicating whether to type the text into the element or replace its current value. Default is `false`.
- `lockToLastPage` : A `bool` value indicating whether to lock to the last page. Default is `false`.

### Returns
An `IElementHandle` object representing the element that had its text set.

### Remarks
This method first calls the `FindElement` method passing `selector` and `lockToLastPage` parameters to locate the element on the page. It then calls the `FillAsync` method of the located `IElementHandle` object with an empty string and the `Force` property set to `_force`. This clears the current value of the element. Depending on the value of `typeInto` parameter, the method either calls the `TypeAsync` method of the located `IElementHandle` object with `value` or the `FillAsync` method with `value` and the `Force` property set to `_force` to replace the element's current value with `value`. The method blocks until the text has been successfully set before returning the `IElementHandle` object. The `Log` class is used to write an information message to the log indicating that the text of the element has been set.

---

## SetText(IElementHandle element, string value, bool typeInto = false)

Sets the text of an `IElementHandle` object on a page.

### Parameters
- `element` : An `IElementHandle` object representing the element to set the text of.
- `value` : A `string` value representing the text to set.
- `typeInto` : A `bool` value indicating whether to type the text into the element or replace its current value. Default is `false`.

### Returns
An `IElementHandle` object representing the element that had its text set.

### Remarks
This method calls the `FillAsync` method of the provided `IElementHandle` object with an empty string and the `Force` property set to `_force`. This clears the current value of the element. Depending on the value of `typeInto` parameter, the method either calls the `TypeAsync` method of the provided `IElementHandle` object with `value` or the `FillAsync` method with `value` and the `Force` property set to `_force` to replace the element's current value with `value`. The method blocks until the text has been successfully set before returning the `IElementHandle` object. The `Log` class is used to write an information message to the log indicating that the text of the element has been set.
