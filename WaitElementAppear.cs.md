## WaitElementAppear(string selector, bool lockToLastPage = false, int delayBefore = 1) Method

Waits for the first element in the current page that matches the specified selector to appear, and returns it.

### Parameters
- `selector` : A selector that identifies the element to be found.
- `lockToLastPage` : An optional boolean parameter indicating whether to search only the last page in the `_context.Pages` collection. Default value is `false`.
- `delayBefore` : An optional integer parameter indicating the number of seconds to wait before starting the search. Default value is `1`.

### Returns
- An `IElementHandle` representing the first element that matches the specified selector.

### Exceptions
- `PlaywrightException`: If the Playwright library is unable to find the element.

### Remarks
This method first waits for the specified number of seconds using the `Thread.Sleep()` method. It then calls the `FindElement()` method with the specified selector and `lockToLastPage` parameter, and waits for the element to appear. If the element is found, it logs an information message with the selector, and returns the element. If the element is not found, a `PlaywrightException` is thrown.
