
Processes `LogEntryEvent__e` platform events and normalizes the data into `Logger__c` and `LogEntry__c` records


**Inheritance**

[LoggerSObjectHandler](./LoggerSObjectHandler.md)
 &gt; 
LogEntryEventHandler


**Group** Log Management

## Fields

### `private DML_OPTIONS` → `Database`


### `private TAG_ASSIGNMENT_RULES` → `List<LogEntryTagRule__mdt>`

`TESTVISIBLE` 

### `private TRANSACTION_ID_TO_LOG` → `Map<String,Logger__c>`


### `private logEntries` → `List<LogEntry__c>`


### `private logEntryEventUuidToTagNames` → `Map<String,List<String>>`


### `private logEntryEvents` → `List<LogEntryEvent__e>`

`TESTVISIBLE` 

### `private tagNames` → `Set<String>`


---
## Methods
### `public override SObjectType getSObjectType()`

Returns SObject Type that the handler is responsible for processing

#### Returns

|Type|Description|
|---|---|
|`SObjectType`|The instance of `SObjectType`|

### `public override void executeBeforeInsert(List<SObject> triggerNew)`

method so it can be called from Logger - this is unique to LogEntryEventHandler

#### Parameters

|Param|Description|
|---|---|
|`triggerNew`|list of new LogEntryEvent events|

### `public override void executeAfterInsert(List<SObject> triggerNew)`

Public method so it can be called from Logger - this is unique to LogEntryEventHandler

#### Parameters

|Param|Description|
|---|---|
|`triggerNew`|list of new LogEntryEvent events|

### `private List<LogEntryEvent__e> filterLogEntryEventsToSave(List<LogEntryEvent__e> newLogEntryEvents)`
### `private void upsertLogs()`
### `private void insertLogEntries()`
### `private void appendRuleBasedTags()`
### `private void insertLogEntryTags()`
### `private Map<String,Id> getTagNameToId(Schema tagSObjectType)`
### `private Map<String,Id> insertMissingTags(Schema tagSObjectType, Map<String,Id> existingTagNameToId)`
### `private static Database createDmlOptions()`
### `private static List<String> getTagNames(String tagsString)`
### `private static List<LogEntryTagRule__mdt> getTagAssignmentRules()`
### `private static Boolean ruleCriteriaMet(LogEntry__c logEntry, LogEntryTagRule__mdt rule)`
### `private static Logger__c getRecentLogWithApiReleaseDetails()`
### `private static Integer getCountOfOpenJobs()`
### `private static void setStatusApiDetails()`

`FUTURE`
### `public void execute()`

*Inherited*


Runs the handler class's logic

### `protected virtual void executeBeforeUpdate(Map<Id,SObject> triggerNewMap, Map<Id,SObject> triggerOldMap)`

*Inherited*

### `protected virtual void executeBeforeDelete(Map<Id,SObject> triggerNewMap)`

*Inherited*

### `protected virtual void executeAfterUpdate(Map<Id,SObject> triggerNewMap, Map<Id,SObject> triggerOldMap)`

*Inherited*

### `protected virtual void executeAfterDelete(Map<Id,SObject> triggerNewMap)`

*Inherited*

### `protected virtual void executeAfterUndelete(Map<Id,SObject> triggerNewMap)`

*Inherited*

---
## Classes
### StatusApiResponse

`TESTVISIBLE`
#### Properties

##### `public releaseNumber` → `String`


String containing the release number.

##### `public releaseVersion` → `String`


String containing the release version.

---

---
