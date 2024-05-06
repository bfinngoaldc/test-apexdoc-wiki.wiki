

**Implemented types**

[Database.Batchable&lt;SObject&gt;](Database.Batchable&lt;SObject&gt;)
, 
[Schedulable](Schedulable)


**Author** Booz Allen Hamilton


**Date** 2/12/2024

## Constructors
### `global VCC_LogManager()`
---
## Fields

### `private DEFAULT_DAYS_TO_RETAIN_LOGS` → `Integer`


---
## Methods
### `global Database start(Database batchableContext)`
### `global void execute(SchedulableContext schedulableContext)`
### `global void execute(Database batchableContext, List<VCC_Log__c> logs)`
### `private void deleteLogs(List<VCC_Log__c> logs)`

`TESTVISIBLE`
### `global void finish(Database batchableContext)`
---
