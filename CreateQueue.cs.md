## `CreateQueue(QueueName: string) : void`

### Parameters
- `QueueName` : The name of the queue to be created.

### Returns
- `void`

### Remarks
- This method creates a table with the given `QueueName` parameter in the connected MySQL database.
- The table schema consists of columns for various queue properties such as `AssignedTo`, `DeferDate`, `DueDate`, `Id`, `ItemKey`, `LastProcessingOn`, `Output`, `Priority`, `Progress`, `QueueName`, `Reference`, `RetryNo`, `ReviewStatus`, `SpecificContent`, `StartTransactionTime`, and `Status`.
- This method uses the `MySqlCommand` class from the `MySqlConnector` namespace to execute the create table SQL statement.
- The created table will have a default character set and collation based on the MySQL server configuration.
- This method assumes that a connection to the MySQL database has already been established and stored in the `Connection` property of the `Orchestrator` class.
