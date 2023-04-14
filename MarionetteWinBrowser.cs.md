## `MarionetteWinBrowser() : void`

### Parameters
- None

### Properties
- `private UIA3Automation _automation`
- `private Window ActiveWindow`
- `private AutomationElement ActiveElement`
- `private List<AutomationElement> ActiveElements`
- `private List<AutomationElement> _desktop`
- `public int retryCount`
- `public TimeSpan RetryTimeSpan`

### Returns
- None

### Remarks
- The `MarionetteWinBrowser` class is a wrapper for the UIA3Automation library.
- It is designed to work with Windows-based applications and provides methods to interact with UI elements.
- The constructor initializes the `_automation` object, retrieves all elements from the desktop, and stores them in the `_desktop` list.
- The `retryCount` and `RetryTimeSpan` properties are used to control the number of retries and the time between retries for certain methods within the class. These can be adjusted as needed.
