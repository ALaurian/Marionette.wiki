## `Orchestrator(string, string, string, string) : void`

### Parameters
- `server` (type: `string`) - The server name or IP address.
- `databaseName` (type: `string`) - The name of the database to connect to.
- `UID` (type: `string`) - The user ID to use when connecting.
- `password` (type: `string`) - The password to use when connecting.

### Returns
- This method does not return a value.

### Remarks
- Initializes a new instance of the `Orchestrator` class, which represents a connection to a MySQL database.
- The `server`, `databaseName`, `UID`, and `password` parameters must contain valid values for the connection to succeed.
- This method opens the database connection and assigns it to the `Connection` field of the `Orchestrator` class.
