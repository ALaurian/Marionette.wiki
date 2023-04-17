## `GetCookies() : List<BrowserContextCookiesResult>`

### Parameters
- None

### Returns
- A List of BrowserContextCookiesResult objects representing the cookies in the browser context.

### Remarks
- This method retrieves all cookies in the current browser context and returns them as a List of BrowserContextCookiesResult objects.
- The method uses the `_context.CookiesAsync()` method to retrieve the cookies asynchronously, and then uses the `Result` property to wait for the task to complete and return the result.
- The `ToList()` method is then called on the result to convert it to a List of BrowserContextCookiesResult objects.
- If there are no cookies in the current context, an empty List is returned.
