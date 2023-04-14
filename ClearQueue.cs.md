## `ClearQueue(QueueName:string) : void`

### Parameters
- QueueName: The name of the queue to clear.

### Returns
- void: This method does not return a value.

### Remarks
- This method clears all rows from the specified queue by executing a SQL DELETE statement. The `QueueName` parameter specifies the name of the table to clear. The table must exist in the database, and the connection must be established before calling this method. If the connection is not established, an exception will be thrown.
