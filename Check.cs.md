## `Check(selector: string, lockToLastPage: bool = false)`

### Parameters
- `selector` (string): The CSS selector for the element to check.
- `lockToLastPage` (bool): (Optional) A boolean value indicating whether to lock the browser to the last page. Default is `false`.

### Returns
- `element` (IElementHandle): The element handle of the checked checkbox.

### Remarks
- This method searches for an element using the specified CSS selector, and checks the checkbox if it is not already checked.
- If `lockToLastPage` is `true`, the browser will be locked to the last page, preventing the page from changing until the checkbox is checked.
- The method returns the element handle of the checked checkbox.
