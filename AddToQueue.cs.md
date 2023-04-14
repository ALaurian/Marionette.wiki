## `AddToQueue(QueueItem In_QueueItem, string QueueName) : void`

### Parameters
- `In_QueueItem`: A `QueueItem` object containing information to be added to the queue.
- `QueueName`: A string representing the name of the queue.

### Returns
- `void`: This method does not return a value.

### Remarks
- This method adds a new row to the specified queue in the database using the information contained in the `In_QueueItem` parameter.
- The `output` and `specificContent` variables are first serialized to JSON strings using the `JsonConvert.SerializeObject()` method.
- The `insertRowSql` variable is a string that defines an SQL statement to insert a new row into the specified queue table using the values contained in the `In_QueueItem` parameter.
- The `MySqlCommand.ExecuteNonQuery()` method is used to execute the SQL statement and insert the new row into the database.
