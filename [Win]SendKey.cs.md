## `SendKey(keyShort: VirtualKeyShort) : void`

### Parameters
- `keyShort` : `VirtualKeyShort` - The virtual key code to be sent to the browser window.

### Returns
- `void`

### Remarks
- Sends a virtual key code to the browser window using FlaUI's `Keyboard.Press()` and `Keyboard.Release()` methods.
- Uses the Polly library for retrying in case of exceptions.
- The number of retries and the time span between retries can be configured externally.
- If an exception occurs after all retries, it will be rethrown to the caller.
