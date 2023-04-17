## `DeleteAllCookies() : void`

### Parameters
- None

### Returns
- void

### Remarks
- This method deletes all cookies associated with the current context. It calls the `_context.ClearCookiesAsync()` method and waits for the operation to complete synchronously using the `Wait()` method.
