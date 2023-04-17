## `GoBack(page: IPage) : void`

### Parameters
- `page` : An instance of the `IPage` interface.

### Returns
- `void`

### Remarks
This method takes an instance of the `IPage` interface as a parameter and calls the `GoBackAsync` method of the provided `page` object. The `GoBackAsync` method is called synchronously using the `Wait` method. This means that the calling thread will be blocked until the `GoBackAsync` method completes.
