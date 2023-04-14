## `RefreshDesktop() : void`

### Parameters
- None

### Returns
- None

### Remarks
- This method is used to refresh the desktop by retrieving the desktop object and updating the `_desktop` field with all the elements found using the XPath search pattern "*".
- Utilizes the `_automation` object to get the desktop and search for all elements.
- Stores the result in a list, which is assigned to the `_desktop` field.
