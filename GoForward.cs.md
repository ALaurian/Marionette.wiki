## `GoForward(page: IPage) : void`

### Parameters
- `page` : `IPage` - An instance of the `IPage` interface representing the page to navigate forward to.

### Returns
- `void`

### Remarks
- This method uses the `GoForwardAsync()` method of the `IPage` interface to navigate forward to the next page in the browser's navigation history. It blocks until the navigation is complete.
- It is important to note that blocking on a task (as is done with `Wait()` in this method) can cause performance issues in certain contexts, and should be used with caution.
