## `ExecuteJavaScript(page: IPage, script: string) : string`

### Parameters
- `page`: An instance of `IPage` interface representing the web page where the JavaScript code will be executed.
- `script`: A string containing the JavaScript code to be executed.

### Returns
- Returns a string containing the result of executing the given JavaScript code on the provided web page.

### Remarks
- This method uses the `EvaluateAsync` method of the `IPage` interface to execute the given JavaScript code on the provided web page.
- The result of executing the JavaScript code is returned as a string.
- The method blocks until the evaluation of the JavaScript code is complete.
