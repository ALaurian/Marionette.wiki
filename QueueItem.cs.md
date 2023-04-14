## `QueueItem(string, string, string, int, Guid, string, Dictionary<string,object>, QueueItemPriority, string, string, string, int, string, Dictionary<string,object>, string, QueueItemStatus, Orchestrator) : void`

### Parameters
- `assignedTo` : string - The assigned user or group of the queue item.
- `deferDate` : string - The date and time when the queue item is scheduled to start processing.
- `dueDate` : string - The date and time by which the queue item must be processed.
- `id` : int - The ID of the queue item.
- `itemkey` : Guid - The unique key of the queue item.
- `lastProcessingOn` : string - The date and time when the queue item was last processed.
- `output` : Dictionary<string,object> - The output of the queue item.
- `priority` : QueueItemPriority - The priority of the queue item.
- `progress` : string - The progress of the queue item.
- `queueName` : string - The name of the queue to which the queue item belongs.
- `reference` : string - The reference of the queue item.
- `retryno` : int - The number of times the queue item has been retried.
- `reviewStatus` : string - The review status of the queue item.
- `specificContent` : Dictionary<string,object> - The specific content of the queue item.
- `startTransactionTime` : string - The date and time when the transaction started.
- `status` : QueueItemStatus - The status of the queue item.
- `orchestrator` : Orchestrator - The orchestrator object associated with the queue item.

### Returns
- None

### Remarks
- This is the constructor for the QueueItem class, which represents a queue item in the Marionette Orchestrator. It takes in various properties of the queue item and sets them as instance variables. It also registers the orchestrator object associated with the queue item.
- The `NotifyPropertyChanged` method is called whenever a property of the queue item is changed. This method then updates the queue item in the orchestrator by calling the `UpdateQueueItem` method.
- The `IsInitialized` method is used to determine if all the required properties of the queue item have been initialized.
