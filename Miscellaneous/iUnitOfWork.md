

**Author** barne


**Version** 1.0.0

## Methods
### `public void OnRegisterType(Schema sObjectType)`
### `public void OnCommitWorkStarting()`
### `public void OnPublishBeforeEventsStarting()`
### `public void OnPublishBeforeEventsFinished()`
### `public void OnDMLStarting()`
### `public void OnDMLFinished()`
### `public void OnDoWorkStarting()`
### `public void OnDoWorkFinished()`
### `public void OnPublishAfterSuccessEventsStarting()`
### `public void OnPublishAfterSuccessEventsFinished()`
### `public void OnPublishAfterFailureEventsStarting()`
### `public void OnPublishAfterFailureEventsFinished()`
### `public void OnCommitWorkFinishing()`
### `public void OnCommitWorkFinished(Boolean wasSuccessful)`
### `public void RegisterWork(iWorker work)`

Register a generic peace of work to be invoked during the commitWork phase

#### Parameters

|Param|Description|
|---|---|
|`work`|iWorker The work class which executes the requested sobject actions|

### `public void RegisterEmail(Messaging email)`

Registers the given email to be sent during the commitWork

#### Parameters

|Param|Description|
|---|---|
|`email`|Messaging.Email|

### `public void RegisterEmptyRecycleBin(SObject record)`

Register an deleted record to be removed from the recycle bin during the commitWork method

#### Parameters

|Param|Description|
|---|---|
|`record`|SObject An deleted record|

### `public void RegisterEmptyRecycleBin(List<SObject> records)`

Register deleted records to be removed from the recycle bin during the commitWork method

#### Parameters

|Param|Description|
|---|---|
|`records`|List<SObject>   Deleted records|

### `public void RegisterNew(SObject record)`

Register a newly created SObject instance to be inserted when commitWork is called

#### Parameters

|Param|Description|
|---|---|
|`record`|SObject A newly created SObject instance to be inserted during commitWork|

### `public void RegisterNew(List<SObject> records)`

Register a list of newly created SObject instances to be inserted when commitWork is called

#### Parameters

|Param|Description|
|---|---|
|`records`|List<SObject>   A list of newly created SObject instances to be inserted during commitWork|

### `public void RegisterNew(SObject record, Schema relatedToParentField, SObject relatedToParentRecord)`

Register a newly created SObject instance to be inserted when commitWork is called, you may also provide a reference to the parent record instance (should also be registered as new separately)

#### Parameters

|Param|Description|
|---|---|
|`record`|SObject             A newly created SObject instance to be inserted during commitWork|
|`relatedToParentField`|Schema.sObjectField A SObjectField reference to the child field that associates the child record with its parent|
|`relatedToParentRecord`|SObject             A SObject instance of the parent record (should also be registered as new separately)|

### `public void RegisterRelationship(SObject record, Schema relatedToField, SObject relatedTo)`

Register a relationship between two records that have yet to be inserted to the database. This information will be used during the commitWork phase to make the references only when related records have been inserted to the database.

#### Parameters

|Param|Description|
|---|---|
|`record`|SObject             An existing or newly created record|
|`relatedToField`|Schema.sObjectField A SObjectField reference to the lookup field that relates the two records together|
|`relatedTo`|SObject             A SObject instance (yet to be committed to the database)|

### `public void RegisterRelationship(Messaging email, SObject relatedTo)`

Registers a relationship between a record and a Messaging.Email where the record has yet to be inserted to the database.  This information will be used during the commitWork phase to make the references only when related records have been inserted to the database.

#### Parameters

|Param|Description|
|---|---|
|`email`|Messaging.SingleEmailMessage    A single email message instance|
|`relatedTo`|SObject                         A SObject instance (yet to be committed to the database)|

### `public void RegisterRelationship(SObject record, Schema relatedToField, Schema externalIdField, Object externalId)`

Registers a relationship between a record and a lookup value using an external ID field and a provided value. This information will be used during the commitWork phase to make the lookup reference requested when inserted to the database.

#### Parameters

|Param|Description|
|---|---|
|`record`|SObject             An existing or newly created record|
|`relatedToField`|Schema.sObjectField A SObjectField reference to the lookup field that relates the two records together|
|`externalIdField`|Schema.sObjectField A SObjectField reference to a field on the target SObject that is marked as isExternalId|
|`externalId`|Object              A Object representing the targetted value of the externalIdField in said lookup Usage Example: uow.registerRelationship(recordSObject, record_sobject__c.relationship_field__c, lookup_sobject__c.external_id__c, 'abc123'); Wraps putSObject, creating a new instance of the lookup sobject using the external id field and value.|

### `public void RegisterDirty(SObject record)`

Register an existing record to be updated during the commitWork method

#### Parameters

|Param|Description|
|---|---|
|`record`|SObject An existing record|

### `public void RegisterDirty(SObject record, List<Schema.SObjectField> dirtyFields)`

Register an existing record to be updated during the commitWork method

#### Parameters

|Param|Description|
|---|---|
|`record`|SObject                     An existing record|
|`dirtyFields`|List<Schema.SObjectField>   List of fields with data changes|

### `public void RegisterDirty(SObject record, Schema relatedToParentField, SObject relatedToParentRecord)`

Register an existing record to be updated when commitWork is called, you may also provide a reference to the parent record instance (should also be registered as new separately)

#### Parameters

|Param|Description|
|---|---|
|`record`|SObject             A newly created SObject instance to be inserted during commitWork|
|`relatedToParentField`|Schema.sObjectField A SObjectField reference to the child field that associates the child record with its parent|
|`relatedToParentRecord`|SObject             A SObject instance of the parent record (should also be registered as new separately)|

### `public void RegisterDirty(List<SObject> records)`

Register a list of existing records to be updated during the commitWork method

#### Parameters

|Param|Description|
|---|---|
|`records`|List<SObject>   A list of existing records|

### `public void RegisterUpsert(SObject record)`

Register a new or existing record to be inserted/updated during the commitWork method

#### Parameters

|Param|Description|
|---|---|
|`record`|SObject A new or existing record|

### `public void RegisterUpsert(List<SObject> records)`

Register a list of mix of new and existing records to be inserted updated during the commitWork method

#### Parameters

|Param|Description|
|---|---|
|`records`|List<SObject>   A list of mix of new and existing records|

### `public void RegisterDeleted(SObject record)`

Register an existing record to be deleted during the commitWork method

#### Parameters

|Param|Description|
|---|---|
|`record`|SObject An existing record|

### `public void RegisterDeleted(List<SObject> records)`

Register a list of existing records to be deleted during the commitWork method

#### Parameters

|Param|Description|
|---|---|
|`records`|List<SObject>   A list of existing records|

### `public void RegisterPermanentlyDeleted(List<SObject> records)`

Register a list of existing records to be deleted and removed from the recycle bin during the commitWork method

#### Parameters

|Param|Description|
|---|---|
|`records`|List<SObject>   A list of existing records|

### `public void RegisterPermanentlyDeleted(SObject record)`

Register a list of existing records to be deleted and removed from the recycle bin during the commitWork method

#### Parameters

|Param|Description|
|---|---|
|`record`|SObject A record to be deleted|

### `public void RegisterPublishBeforeTransaction(SObject record)`

Register a newly created SObject (Platform Event) instance to be published when commitWork is called

#### Parameters

|Param|Description|
|---|---|
|`record`|SObject A newly created SObject (Platform Event) instance to be inserted during commitWork|

### `public void RegisterPublishBeforeTransaction(List<SObject> records)`

Register a list of newly created SObject (Platform Event) instance to be published when commitWork is called

#### Parameters

|Param|Description|
|---|---|
|`records`|List<SObject>   A list of existing records|

### `public void registerPublishAfterSuccessTransaction(SObject record)`

Register a newly created SObject (Platform Event) instance to be published when commitWork is called

#### Parameters

|Param|Description|
|---|---|
|`record`|SObject A newly created SObject (Platform Event) instance to be inserted during commitWork|

### `public void RegisterPublishAfterSuccessTransaction(List<SObject> records)`

Register a list of newly created SObject (Platform Event) instance to be published when commitWork is called

#### Parameters

|Param|Description|
|---|---|
|`records`|List<SObject>   A list of existing records|

### `public void RegisterPublishAfterFailureTransaction(SObject record)`

Register a newly created SObject (Platform Event) instance to be published when commitWork is called

#### Parameters

|Param|Description|
|---|---|
|`record`|SObject A newly created SObject (Platform Event) instance to be inserted during commitWork|

### `public void RegisterPublishAfterFailureTransaction(List<SObject> records)`

Register a list of newly created SObject (Platform Event) instance to be published when commitWork is called

#### Parameters

|Param|Description|
|---|---|
|`records`|List<SObject>   A list of existing records|

### `public void CommitWork()`

Takes all the work that has been registered with the UnitOfWork and commits it to the database

### `public void MockAllIdentities()`

Generates mock Id values for all SObjects in the stack, and handles their relations.

### `public void ClearRegisteredData()`

Clears data that has been registered thus far. Used predominantly in mocking operations.

---
