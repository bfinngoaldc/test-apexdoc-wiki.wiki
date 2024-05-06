
Manages setting fields on `Logger__c` before insert & before update


**Inheritance**

[LoggerSObjectHandler](./LoggerSObjectHandler.md)
 &gt; 
LogHandler


**Group** Log Management

## Fields

### `private LOG_STATUS_NAME_TO_STATUS` → `Map<String,LogStatus__mdt>`

`TESTVISIBLE` 

### `private SCENARIO_TO_MOCK_SCENARIO_RULE` → `Map<String,LogScenarioRule__mdt>`

`TESTVISIBLE` 

### `private logs` → `List<Logger__c>`

`TESTVISIBLE` 

### `private oldLogsById` → `Map<Id,Logger__c>`

`TESTVISIBLE` 

---
## Methods
### `public override SObjectType getSObjectType()`

Returns SObject Type that the handler is responsible for processing

#### Returns

|Type|Description|
|---|---|
|`SObjectType`|The instance of `SObjectType`|

### `protected override void executeBeforeInsert(List<SObject> triggerNew)`
### `protected override void executeBeforeUpdate(Map<Id,SObject> triggerNewMap, Map<Id,SObject> triggerOldMap)`
### `protected override void executeAfterInsert(Map<Id,SObject> triggerNewMap)`
### `private void setClosedStatusFields()`
### `private void setOwnerId()`
### `private void setLogRetentionDate()`
### `private void setPriority()`
### `private void shareLogsWithLoggingUsers()`
### `private static LoggerSettings__c getLoggingUserSettings(Logger__c log)`
### `private static Map<String,LogStatus__mdt> loadActiveLogStatuses()`
### `private static Map<String,Id> queryQueues(List<String> possibleQueueNames)`
### `private static Map<String,Id> queryUsers(List<String> possibleUsernames)`
### `private static Map<String,LogScenarioRule__mdt> queryScenarioRules(List<Logger__c> logs)`
### `private static void setMockScenarioRule(LogScenarioRule__mdt scenarioRule)`

`TESTVISIBLE`
### `public void execute()`

*Inherited*


Runs the handler class's logic

### `protected virtual void executeBeforeDelete(Map<Id,SObject> triggerNewMap)`

*Inherited*

### `protected virtual void executeAfterUpdate(Map<Id,SObject> triggerNewMap, Map<Id,SObject> triggerOldMap)`

*Inherited*

### `protected virtual void executeAfterDelete(Map<Id,SObject> triggerNewMap)`

*Inherited*

### `protected virtual void executeAfterUndelete(Map<Id,SObject> triggerNewMap)`

*Inherited*

---
