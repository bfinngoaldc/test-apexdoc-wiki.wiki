
Manages setting fields on `LogEntry__c` before insert & before update


**Inheritance**

[LoggerSObjectHandler](./LoggerSObjectHandler.md)
 &gt; 
LogEntryHandler


**Group** Log Management

## Fields

### `private logEntries` → `List<LogEntry__c>`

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
### `private void setCheckboxFields()`
### `private void setApexClassFields()`
### `private void setComponentFields()`
### `private void setFlowDefinitionFields()`
### `private void setFlowVersionFields()`
### `private void setRecordNames()`

`SUPPRESSWARNINGS`
### `private String getDisplayFieldApiName(Schema sobjectType)`
### `private static String getNamespacePrefix()`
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
