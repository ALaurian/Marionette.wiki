## `ReceiveData(tableName: string) : DataTable`

### Parameters
- `tableName` (string): The name of the table from which to receive data.

### Returns
- `DataTable`: The data received from the specified table.

### Remarks
- This method creates a SQL query to select all data from the specified table.
- It then creates a new `MySqlCommand` object with the SQL query and the `Connection` property of the `Orchestrator` instance.
- It creates a new `MySqlDataAdapter` object with the `MySqlCommand` object and fills a new `DataTable` object with the data.
- The `DataTable` object is returned.
