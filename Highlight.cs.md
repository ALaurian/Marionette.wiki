## Highlight(IElementHandle element, int duration = 3, int borderWidth = 4)

Highlights an element on a page by adding a red border with a specified width.

### Parameters
- `element` : An `IElementHandle` object representing the element to highlight.
- `duration` : An `int` value representing the duration of the highlight in seconds. Default is `3`.
- `borderWidth` : An `int` value representing the width of the border. Default is `4`.

### Returns
A `MarionetteWebBrowser` object.

### Remarks
This method adds a red border with the specified `borderWidth` to the provided `IElementHandle` object by executing JavaScript on the element's `style` attribute. It then sleeps for the specified `duration` of seconds to maintain the highlight, before removing the border by executing more JavaScript to set the `style` attribute back to its original value. The method blocks until the highlight has been successfully executed before returning a `MarionetteWebBrowser` object.
