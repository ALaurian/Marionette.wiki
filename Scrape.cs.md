## `Scrape(page: IPage, selector: string) : DataTable`

### Parameters
- `page` : An interface representing a web page in a browser.
- `selector` : A selector string used to find the table element to scrape.

### Returns
- A `DataTable` object containing the data extracted from the HTML table element.

### Remarks
- The `Scrape` method uses the provided `IPage` object and selector to locate an HTML table element on the page.
- The method checks whether the element found is actually a table element.
- The method then extracts the header row cells to create the columns of the `DataTable`.
- Finally, the method extracts each row of data from the table and adds it to the `DataTable`.
- If any errors occur during the process, such as the provided selector not finding any element or not finding a table element, the method will throw an exception.
