
**Implemented types**

[Database.Batchable&lt;SObject&gt;](Database.Batchable&lt;SObject&gt;)
, 
[Database.Stateful](Database.Stateful)
, 
[Schedulable](Schedulable)

## Constructors
### `global log_LogManager()`
---
## Fields

### `private DEFAULT_DAYS_TO_RETAIN_LOGS` → `Integer`


### `private totalRecordsDeleted` → `Integer`

`TESTVISIBLE` 

---
## Methods
### `global Database start(Database batchableContext)`
### `global void execute(SchedulableContext schedulableContext)`
### `global void execute(Database batchableContext, List<log_Log__c> logs)`
### `private void deleteLogs(List<log_Log__c> logs)`

`TESTVISIBLE`
### `global void finish(Database batchableContext)`
---
