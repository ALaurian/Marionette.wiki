## `DragAndDrop(fromSelector: string, toSelector: string, page: IPage) : void`

### Parameters
- `fromSelector` : `string` - Selector of the element to be dragged.
- `toSelector` : `string` - Selector of the element to drop the dragged element onto.
- `page` : `IPage` - The page object containing the elements to drag and drop.

### Returns
- `void` - This method does not return anything.

### Remarks
- This method is used to perform a drag and drop operation on a web page.
- The `fromSelector` parameter specifies the CSS selector of the element to be dragged.
- The `toSelector` parameter specifies the CSS selector of the element to drop the dragged element onto.
- The `page` parameter specifies the page object containing the elements to drag and drop.
- The method first brings the page to the front by calling `BringToFrontAsync()` method of the `page` object.
- Then, it performs the drag and drop operation by calling the `DragAndDropAsync()` method of the `page` object with the specified selectors and default options.
- The method waits for the drag and drop operation to complete before returning.
