## `RightClick(mouseMove: bool) : void`

Performs a right-click action on the `ActiveElement`. If an exception occurs, the method retries the action according to the specified retry policy.

### Parameters
- `mouseMove`: A `bool` indicating whether to move the mouse before right-clicking. Default value is `false`.

### Returns
- This method does not return a value.

### Remarks
- The `RightClick` method is using a retry policy from the Polly library. If an exception occurs during the right-click action, the method will wait for a specified time and retry the action. The waiting time between retries is determined by the `RetryTimeSpan` property. The number of retries is defined by the `retryCount` variable.
- When an exception occurs, the method will log an error message with the exception details and the number of retries left.