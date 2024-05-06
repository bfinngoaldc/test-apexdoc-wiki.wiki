

**Inheritance**

[LoggerSObjectHandler](./LoggerSObjectHandler.md)
 &gt; 
LogEntryTagHandler


**Group** Log Management

## Fields

### `private TRANSACTION_ID_TO_LOG` → `Map<String,Logger__c>`


### `private logEntryTags` → `List<LogEntryTag__c>`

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
### `private void setUniqueIdField()`
### `public void execute()`

*Inherited*


Runs the handler class's logic

### `protected virtual void executeBeforeDelete(Map<Id,SObject> triggerNewMap)`

*Inherited*

### `protected virtual void executeAfterInsert(List<SObject> triggerNew)`

*Inherited*

### `protected virtual void executeAfterInsert(Map<Id,SObject> triggerNewMap)`

*Inherited*

### `protected virtual void executeAfterUpdate(Map<Id,SObject> triggerNewMap, Map<Id,SObject> triggerOldMap)`

*Inherited*

### `protected virtual void executeAfterDelete(Map<Id,SObject> triggerNewMap)`

*Inherited*

### `protected virtual void executeAfterUndelete(Map<Id,SObject> triggerNewMap)`

*Inherited*

---
