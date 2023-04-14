## `TableExists(string tableName) : bool`

### Parameters
- `tableName` : string - The name of the table to check for existence.

### Returns
- `bool` - Returns true if the table exists, otherwise false.

### Remarks
- This method uses the `MySqlConnector` library to check if a table exists in the database connected to by `Connection`. It constructs and executes a SQL query using the `MySqlCommand` class, and returns a boolean indicating whether the table exists or not. The query counts the number of tables with the specified `tableName` in the schema of the connected database, and returns a value greater than zero if the table exists. If the `tableName` is null or empty, the method returns false.
