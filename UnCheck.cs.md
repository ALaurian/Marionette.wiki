## `UnCheck(selector: string, lockToLastPage: bool = false) : IElementHandle`

### Parameters
- `selector` : string - The selector of the element to uncheck.
- `lockToLastPage` : bool (optional) - Whether to lock to the last page. Default is `false`.

### Returns
- `element` : `IElementHandle` - A promise that resolves to the `IElementHandle` object representing the unchecked element.

### Remarks
- This method finds the element specified by `selector` and unchecks it if it is currently checked.
- If `lockToLastPage` is set to `true`, then the method will only search for the element on the last page visited. Otherwise, it will search through all pages.
- The method returns an `IElementHandle` object representing the unchecked element.
