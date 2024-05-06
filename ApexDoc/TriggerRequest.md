

**Author** barne


**Version** 1.0.0

## Constructors
### `public TriggerRequest(SObjectType target)`

TODO: Implement ENUMS for TriggerProcess &lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt; &lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt; Template for Implementing ENUMS for Trigger Processing &lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt; &lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt;&lt;&gt; public TriggerProcess triggerProcess { get { return isBefore ? isInsert ? TriggerProcess.BeforeInsert : isUpdate ? TriggerProcess.BeforeUpdate : isDelete ? TriggerProcess.BeforeDelete : TriggerProcess.Unknown : isInsert ? TriggerProcess.AfterInsert : isUpdate ? TriggerProcess.AfterUpdate : isDelete ? TriggerProcess.AfterDelete : TriggerProcess.Unknown; } }

---
## Properties

### `public action` → `String`


### `public isAfter` → `Boolean`


### `public isBefore` → `Boolean`


### `public isDelete` → `Boolean`


### `public isInsert` → `Boolean`


### `public isUpdate` → `Boolean`


### `public newRecordMap` → `Map<Id,SObject>`


### `public newRecords` → `List<SObject>`


### `public oldRecordMap` → `Map<Id,SObject>`


### `public oldRecords` → `List<SObject>`


### `public process` → `String`


### `public targetSObject` → `SObjectType`


---
## Methods
### `public TriggerRequest SetBefore(Boolean state)`
### `public TriggerRequest SetAfter(Boolean state)`
### `public TriggerRequest SetInsert(Boolean state)`
### `public TriggerRequest SetUpdate(Boolean state)`
### `public TriggerRequest SetDelete(Boolean state)`
### `public TriggerRequest SetNewRecords(List<SObject> data)`
### `public TriggerRequest SetNewRecordMap(Map<Id,SObject> data)`
### `public TriggerRequest SetOldRecords(List<SObject> data)`
### `public TriggerRequest SetOldRecordMap(Map<Id,SObject> data)`
### `public static TriggerRequest FromSvcRequest(ServiceRequest svc)`
---
