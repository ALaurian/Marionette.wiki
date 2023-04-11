## QueueItem Class

The `QueueItem` class represents an item in a queue to be processed by the `Marionette.Orchestrator` system.

### Properties
- `AssignedTo`: A string value representing the user assigned to the queue item.
- `DeferDate`: A `DateTime` value representing the date when the queue item is scheduled to be deferred.
- `DueDate`: A `DateTime` value representing the due date of the queue item.
- `Id`: An integer value representing the unique identifier of the queue item.
- `ItemKey`: A `Guid` value representing the unique key of the queue item.
- `LastProcessingOn`: A string value representing the date and time when the queue item was last processed.
- `Output`: A `Dictionary<string, object>` containing the output of the queue item.
- `Priority`: A `QueueItemPriority` value representing the priority of the queue item.
- `Progress`: A string value representing the progress of the queue item.
- `QueueName`: A string value representing the name of the queue to which the item belongs.
- `Reference`: A string value representing the reference of the queue item.
- `RetryNo`: An integer value representing the number of times the queue item has been retried.
- `ReviewStatus`: A string value representing the review status of the queue item.
- `SpecificContent`: A `Dictionary<string, object>` containing the specific content of the queue item.
- `StartTransactionTime`: A `DateTime` value representing the start time of the transaction for the queue item.
- `Status`: A `QueueItemStatus` value representing the status of the queue item.

### Constructor
- `QueueItem(string assignedTo, DateTime deferDate, DateTime dueDate, int id, Guid itemKey, string lastProcessingOn, Dictionary<string, object> output, QueueItemPriority priority, string progress, string queueName, string reference, int retryNo, string reviewStatus, Dictionary<string, object> specificContent, DateTime startTransactionTime, QueueItemStatus status)`: Initializes a new instance of the `QueueItem` class with the specified parameters.

### Remarks
The `QueueItem` class contains information about a single item in a queue, including its status, priority, due date, and other properties necessary for processing the item. The class is used extensively in the `Marionette.Orchestrator` system.
