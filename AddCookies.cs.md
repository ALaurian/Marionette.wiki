## `AddCookies(cookies: IEnumerable<Cookie>) : void`

### Parameters
- `cookies` (IEnumerable<Cookie>): The cookies to be added to the HTTP request.

### Returns
- None.

### Remarks
- This method adds cookies to the HTTP request using the `_context` object.
- The cookies are passed as an `IEnumerable<Cookie>` collection.
- This method is synchronous and blocks until the cookies have been added to the request.
