
Builder class that generates each `LogEntryEvent__e` record


**Group** Logger Engine


**See** [Logger](./Logger.md)

## Constructors
### `public LogEntryEventBuilder(LoggingLevel entryLoggingLevel, Boolean shouldSave)`

`SUPPRESSWARNINGS`

Used by `Logger` to instantiate a new instance of `LogEntryEventBuilder`

#### Parameters

|Param|Description|
|---|---|
|`entryLoggingLevel`|The `LoggingLevel` enum to use for the builder's instance of `LogEntryEvent__e`|
|`shouldSave`|Determines if the builder's instance of `LogEntryEvent__e` should be saved|

---
## Fields

### `private API_VERSION` → `String`


### `private IGNORED_CLASSES` → `List<String>`


### `private NAMESPACE_PREFIX` → `String`


### `private SOBJECT_NAME_TO_CLASSIFICATION` → `Map<String,String>`


### `private SOBJECT_SUFFIX_TO_CLASSIFICATION` → `Map<String,String>`


### `private debugMessage` → `String`

`TESTVISIBLE` 

### `private detailsAreSet` → `Boolean`


### `private entryLoggingLevel` → `LoggingLevel`


### `private logEntryEvent` → `LogEntryEvent__e`


### `private shouldSave` → `Boolean`


### `private tagDetailsAreSet` → `Boolean`


### `private tags` → `Set<String>`


---
## Properties

### `private CACHED_AUTH_SESSION` → `AuthSession`


### `private CACHED_DATA_MASK_RULES` → `List<LogEntryDataMaskRule__mdt>`


### `private CACHED_NETWORK_SITE` → `SObject`


### `public CACHED_ORGANIZATION` → `Organization`


Returns the current org's `Organization` record

### `private CACHED_ORGANIZATION_ENVIRONMENT_TYPE` → `String`


### `public CACHED_USER` → `User`


Returns the current user, including parent fields for profile and user role

---
## Methods
### `global LogEntryEventBuilder setMessage(LogMessage logMessage)`

Sets the log entry event's message field

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global LogEntryEventBuilder setMessage(String message)`

Sets the log entry event's message field

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global LogEntryEventBuilder setExceptionDetails(Exception apexException)`

Sets the log entry event's exception fields

#### Parameters

|Param|Description|
|---|---|
|`apexException`|The instance of an `Exception` to use.|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global LogEntryEventBuilder setDatabaseResult(Database deleteResult)`

Sets the log entry event's database operation result fields

#### Parameters

|Param|Description|
|---|---|
|`deleteResult`|The instance of `Database.DeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global LogEntryEventBuilder setDatabaseResult(Database mergeResult)`

Sets the log entry event's database operation result fields

#### Parameters

|Param|Description|
|---|---|
|`mergeResult`|The instance of `Database.MergeResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global LogEntryEventBuilder setDatabaseResult(Database saveResult)`

Sets the log entry event's database operation result fields

#### Parameters

|Param|Description|
|---|---|
|`saveResult`|The instance of `Database.SaveResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global LogEntryEventBuilder setDatabaseResult(Database upsertResult)`

Sets the log entry event's database operation result fields

#### Parameters

|Param|Description|
|---|---|
|`upsertResult`|The instance of `Database.UpsertResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global LogEntryEventBuilder setDatabaseResult(Database undeleteResult)`

Sets the log entry event's database operation result fields

#### Parameters

|Param|Description|
|---|---|
|`undeleteResult`|The instance of `Database.UndeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global LogEntryEventBuilder setDatabaseResult(List<Database.DeleteResult> deleteResults)`

Sets the log entry event's database operation result fields

#### Parameters

|Param|Description|
|---|---|
|`deleteResults`|The list of `Database.DeleteResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global LogEntryEventBuilder setDatabaseResult(List<Database.MergeResult> mergeResults)`

Sets the log entry event's database operation result fields

#### Parameters

|Param|Description|
|---|---|
|`mergeResults`|The list of `Database.MergeResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global LogEntryEventBuilder setDatabaseResult(List<Database.SaveResult> saveResults)`

Sets the log entry event's database operation result fields

#### Parameters

|Param|Description|
|---|---|
|`saveResults`|The list of `Database.SaveResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global LogEntryEventBuilder setDatabaseResult(List<Database.UpsertResult> upsertResults)`

Sets the log entry event's database operation result fields

#### Parameters

|Param|Description|
|---|---|
|`upsertResults`|The list of `Database.UpsertResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global LogEntryEventBuilder setDatabaseResult(List<Database.UndeleteResult> undeleteResults)`

Sets the log entry event's database operation result fields

#### Parameters

|Param|Description|
|---|---|
|`undeleteResults`|The list of `Database.UndeleteResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global LogEntryEventBuilder setRecordId(Id recordId)`

Deprecated - use `setRecord(Id recordId)` instead

#### Parameters

|Param|Description|
|---|---|
|`recordId`|The id of the record to set.|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|An instance of LogEntryEventBuilder with a record associated wit recordId.|

### `global LogEntryEventBuilder setRecordId(SObject record)`

Deprecated - use `setRecord(SObject record)` instead

#### Parameters

|Param|Description|
|---|---|
|`record`|the record to set.|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|An instance of LogEntryEventBuilder with the given record.|

### `global LogEntryEventBuilder setRecord(Id recordId)`

Sets the log entry event's record fields

#### Parameters

|Param|Description|
|---|---|
|`recordId`|The ID of the SObject record related to the entry|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global LogEntryEventBuilder setRecord(SObject record)`

Sets the log entry event's record fields

#### Parameters

|Param|Description|
|---|---|
|`record`|The `SObject` record related to the entry. The JSON of the record is automatically added to the entry|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global LogEntryEventBuilder setRecord(List<SObject> records)`

Sets the log entry event's record fields

#### Parameters

|Param|Description|
|---|---|
|`records`|The list of `SObject` records related to the entry. The JSON of the list is automatically added to the entry|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global LogEntryEventBuilder addTag(String tag)`

Appends the tag to the existing list of tags

#### Parameters

|Param|Description|
|---|---|
|`tag`|The string to use as a tag for the current entry|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global LogEntryEventBuilder addTags(List<String> tags)`

Appends the tag to the existing list of tags

#### Parameters

|Param|Description|
|---|---|
|`tags`|The list of strings to use as tags for the current entry|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `public LogEntryEventBuilder setTopics(List<String> tags)`

Deprecated - use `addTags(List&lt;String&gt; tags)` instead.              This method will be removed in a future release

#### Parameters

|Param|Description|
|---|---|
|`tags`|A list of tags|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|An instance of LogEntryEventBuilder with the given topics / tags.|

### `global LogEntryEventBuilder parseStackTrace(String stackTraceString)`

`SUPPRESSWARNINGS`

Parses the provided stack trace and sets the log entry's origin & stack trace fields

#### Parameters

|Param|Description|
|---|---|
|`stackTraceString`|The Apex stack trace string to parse|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The same instance of `LogEntryEventBuilder`, useful for chaining methods|

### `public Boolean shouldSave()`

Determines if this instance of `LogEntryEventBuilder` should be saved the next time that `Logger.saveLog()` is called

#### Returns

|Type|Description|
|---|---|
|`Boolean`|A boolean set to true if the log entries should be saved.|

### `public LogEntryEvent__e getLogEntryEvent()`

Returns the `LogEntryEvent__e` record for this instance of LogEntryEventBuilder

#### Returns

|Type|Description|
|---|---|
|`LogEntryEvent__e`|The `LogEntryEvent__e` record|

### `private void logToApexDebug(String message)`

`SUPPRESSWARNINGS`
### `private void setNetworkDetails()`
### `private void setTagsDetails()`
### `private void setTransactionDetails()`
### `private void setUserDetails()`
### `private void setUserSessionDetails()`
### `private static void addMockDataMaskRule(LogEntryDataMaskRule__mdt dataMaskRule)`

`TESTVISIBLE`
### `private static String applyDataMaskRules(String dataInput, Boolean applyToMessage, Boolean applyToRecordJson)`
### `private static String getApiVersion()`
### `private static List<LogEntryDataMaskRule__mdt> loadDataMaskRules()`
### `private static List<String> getIgnoredClasses()`
### `private static String getJson(SObject record)`
### `private static String getJson(List<SObject> records)`
### `private static String getOrganizationEnvironmentType()`
### `private static String getNamespacePrefix()`
### `private static String getSObjectClassification(Schema sobjectType)`
### `private static Map<String,String> getSObjectSuffixToClassification()`
### `private static String getSObjectTypeNamespace(Schema sobjectType)`
### `private static Boolean isValidStackTrace(String stackTraceString)`
### `private static AuthSession queryAuthSession()`
### `private static SObject queryNetwork()`
### `private static Organization queryOrganization()`
### `private static User queryUser()`
### `private static List<SObject> stripInaccessible(List<SObject> records)`
### `private static String truncateFieldValue(Schema field, String value)`
---
