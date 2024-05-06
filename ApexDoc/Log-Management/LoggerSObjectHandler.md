
Abstract class used by trigger handlers for shared logic


**Group** Log Management

## Constructors
### `public LoggerSObjectHandler()`

Default constructor

---
## Fields

### `private plugins` → `List<LoggerPlugin__mdt>`


### `private pluginsBySObjectType` → `Map<SObjectType,List<LoggerPlugin__mdt>>`


### `private triggerNew` → `List<SObject>`

`TESTVISIBLE` 

### `private triggerNewMap` → `Map<Id,SObject>`

`TESTVISIBLE` 

### `private triggerOld` → `List<SObject>`

`TESTVISIBLE` 

### `private triggerOldMap` → `Map<Id,SObject>`

`TESTVISIBLE` 

### `private triggerOperationType` → `TriggerOperation`

`TESTVISIBLE` 

---
## Methods
### `private static void setMockPlugin(Schema sobjectType, LoggerPlugin__mdt plugin)`

`TESTVISIBLE`
### `public SObjectType getSObjectType()`

Returns the SObject Type that the handler is responsible for processing

#### Returns

|Type|Description|
|---|---|
|`SObjectType`|The instance of `SObjectType`|

### `public void execute()`

Runs the handler class's logic

### `protected virtual void executeBeforeInsert(List<SObject> triggerNew)`
### `protected virtual void executeBeforeUpdate(Map<Id,SObject> triggerNewMap, Map<Id,SObject> triggerOldMap)`
### `protected virtual void executeBeforeDelete(Map<Id,SObject> triggerNewMap)`
### `protected virtual void executeAfterInsert(List<SObject> triggerNew)`
### `protected virtual void executeAfterInsert(Map<Id,SObject> triggerNewMap)`
### `protected virtual void executeAfterUpdate(Map<Id,SObject> triggerNewMap, Map<Id,SObject> triggerOldMap)`
### `protected virtual void executeAfterDelete(Map<Id,SObject> triggerNewMap)`
### `protected virtual void executeAfterUndelete(Map<Id,SObject> triggerNewMap)`
### `private void executePlugins()`
### `private void executeApexPlugin(String apexClassName)`
### `private void executeFlowPlugin(String flowApiName)`
---
