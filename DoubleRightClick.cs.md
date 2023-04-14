## `DoubleRightClick(mouseMove: bool) : void`

### Parameters
- `mouseMove` (bool): Optional parameter, indicating whether to move the mouse cursor to the target element before performing the double right-click action. Default is `false`.

### Returns
- This method does not return any value.

### Remarks
- The `DoubleRightClick` method performs a double right-click action on the currently active element.
- The method implements a retry policy, which catches exceptions and retries the action up to a specified number of times with a specified time interval between retries. If an error occurs during the double right-click action, it prints the error message and the number of retries left.
- If all retries fail, the last caught exception will be thrown.
