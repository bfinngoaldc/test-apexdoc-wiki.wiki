
Batch class used to delete old logs, based on `Logger__c.LogRetentionDate__c &lt;= :System.today()`


**Implemented types**

[Database.Batchable&lt;SObject&gt;](Database.Batchable&lt;SObject&gt;)
, 
[Database.Stateful](Database.Stateful)


**Group** Log Management


**See** [LogBatchPurgeScheduler](./LogBatchPurgeScheduler.md)

## Constructors
### `global LogBatchPurger()`

Default constructor, sets up instance of LogBatchPurger class.

---
## Fields

### `private NO_DELETE_ACCESS_EXCEPTION_MESSAGE` → `String`

`TESTVISIBLE` 

### `private currentSObjectType` → `SObjectType`


### `private originalTransactionId` → `String`


### `private totalProcessedRecords` → `Integer`


---
## Methods
### `global Database start(Database batchableContext)`

Required by the Database.Batchable interface.  Collects the records / objects passed in to the batch instance and returns a Databae.QueryLocator reference representing the current iteration.

#### Parameters

|Param|Description|
|---|---|
|`batchableContext`|contains the context of the batch job|

#### Returns

|Type|Description|
|---|---|
|`Database`|an instance of the Database.QueryLocator class|

#### Throws

|Exception|Description|
|---|---|
|`NoAccessException`|when there is no delete access to Logs|

### `global void execute(Database batchableContext, List<Logger__c> logRecords)`

Required by the Database.Batchable interface, this method executes the logic for purging log records.

#### Parameters

|Param|Description|
|---|---|
|`batchableContext`|- The context of the current batch job.|
|`logRecords`|- The log records to purge.|

### `global void execute(Database batchableContext, List<SObject> loggerRecords)`

Required by the Database.Batchable interface, this method executes the logic for purging log records.

#### Parameters

|Param|Description|
|---|---|
|`batchableContext`|- The context of the current batch job.|
|`loggerRecords`|- The log records to purge.|

### `global void finish(Database batchableContext)`

Required by the Database.Batchable interface.  This method runs after all batch jobs are complete. This method writes a status to the Logger__c object indicating that the purge has finished.

#### Parameters

|Param|Description|
|---|---|
|`batchableContext`|- The context of the batch jobs|

### `private void hardDelete(List<SObject> records)`
### `private Schema getInitialSObjectType()`
### `private Integer getLogEntryTagCount()`
### `private Integer getLogEntryCount()`
### `private Database getQueryLocator(Schema sobjectType)`

Determines which of the 3 Logger objects (LogEntryTag__c, LogEntry__c or Logger__c) should be deleted next.              Records for each SObject type are deleted in separate instances of the LogBatchPurger job,              starting with the lowest-level object (LogEntryTag__c). This helps to avoid running into DML limits that occurred              when this job tried to delete records in multiple SObject types within 1 job

#### Parameters

|Param|Description|
|---|---|
|`sobjectType`|Takes the sObjectType enum to instanciate a new log related instance.|

#### Returns

|Type|Description|
|---|---|
|`Database`|The instance of Database.QueryLocator for the lowest-level Logger object|

---
