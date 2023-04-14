## `SendText(simulateType: bool, text: string) : void`

### Parameters
- `simulateType` (bool): A boolean value indicating whether to simulate typing or set the text directly.
- `text` (string): The text to send.

### Returns
- `void`: This method does not return a value.

### Remarks
- This method sends text to the active element. The `simulateType` parameter specifies whether to simulate typing or set the text directly. The `text` parameter specifies the text to send.
- If an exception occurs while sending text, the method retries `retryCount` times, waiting for `RetryTimeSpan` between each retry. The retry policy is defined using the `Policy` class from the `Polly` library.
- If the method is unable to send text after `retryCount` retries, an exception is thrown.
