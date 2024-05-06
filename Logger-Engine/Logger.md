
The core class for logging


**Group** Logger Engine


**See** [LogEntryEventBuilder](./LogEntryEventBuilder.md)


**See** [LogMessage](./LogMessage.md)

## Fields

### `private CURRENT_VERSION_NUMBER` → `String`

`TESTVISIBLE` 

### `private DEFAULT_LOGGING_LEVEL` → `LoggingLevel`


### `private LOG_ENTRIES_BUFFER` → `List<LogEntryEventBuilder>`


### `private SCENARIO_TO_MOCK_SCENARIO_RULE` → `Map<String,LogScenarioRule__mdt>`

`TESTVISIBLE` 

### `private TRANSACTION_ID` → `String`


### `private TRANSACTION_QUIDDITY` → `Quiddity`


### `private currentTransactionEntryNumber` → `Integer`


### `private parentLogTransactionId` → `String`


### `private suspendSaving` → `Boolean`


### `private transactionScenario` → `String`


### `private userSettings` → `LoggerSettings__c`


---
## Properties

### `private transactionSaveMethod` → `SaveMethod`

`TESTVISIBLE` 

### `private userLoggingLevel` → `LoggingLevel`


---
## Methods
### `global static String getTransactionId()`

Returns the unique ID for a particular transaction, stored in Logger__c.TransactionId__c

#### Returns

|Type|Description|
|---|---|
|`String`|String - The value of System.Request.getCurrent().getRequestId()|

### `global static Quiddity getCurrentQuiddity()`

Returns the Quiddity context of the current transaction.

#### Returns

|Type|Description|
|---|---|
|`Quiddity`|Quiddity - The value of System.Request.getCurrent().getQuiddity()|

### `global static void setParentLogTransactionId(String parentTransactionId)`

Relates the current transaction's log to a parent log via the field Logger__c.ParentLogger__c   This is useful for relating multiple asynchronous operations together, such as batch & queueable jobs.

#### Parameters

|Param|Description|
|---|---|
|`parentTransactionId`|- The transaction ID of the original parent transaction|

### `global static String getParentLogTransactionId()`

Returns the transaction ID value that will be used to relate the current transaction's log to a parent log

#### Returns

|Type|Description|
|---|---|
|`String`|String - The parent log's transaction ID. This must be explicitly set by calling setParentLogTransactionId(String)|

### `global static Boolean isEnabled()`

Indicates if logging has been enabled for the current user, based on the custom setting LoggerSettings__c

#### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean|

### `global static Boolean isEnabled(LoggingLevel loggingLevel)`

Indicates if logging for the specified logging level is enabled for the current user, based on the custom setting LoggerSettings__c

#### Parameters

|Param|Description|
|---|---|
|`loggingLevel`|- The logging level to check|

#### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean|

### `global static Boolean isErrorEnabled()`

Indicates if logging level 'ERROR' is enabled for the current user, based on the custom setting LoggerSettings__c

#### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean|

### `global static Boolean isWarnEnabled()`

Indicates if logging level 'WARN' is enabled for the current user, based on the custom setting LoggerSettings__c

#### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean|

### `global static Boolean isInfoEnabled()`

Indicates if logging level 'INFO' is enabled for the current user, based on the custom setting LoggerSettings__c

#### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean|

### `global static Boolean isDebugEnabled()`

Indicates if logging level 'DEBUG' is enabled for the current user, based on the custom setting LoggerSettings__c

#### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean|

### `global static Boolean isFineEnabled()`

Indicates if logging level 'FINE' is enabled for the current user, based on the custom setting LoggerSettings__c

#### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean|

### `global static Boolean isFinerEnabled()`

Indicates if logging level 'FINER' is enabled for the current user, based on the custom setting LoggerSettings__c

#### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean|

### `global static Boolean isFinestEnabled()`

Indicates if logging level 'FINEST' is enabled for the current user, based on the custom setting LoggerSettings__c

#### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean|

### `global static Boolean meetsUserLoggingLevel(LoggingLevel logEntryLoggingLevel)`

Indicates if the specified logging level is enabled for the current user, based on the custom setting LoggerSettings__c

#### Parameters

|Param|Description|
|---|---|
|`logEntryLoggingLevel`|the logging level to check.|

#### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean|

### `global static LoggingLevel getUserLoggingLevel()`

Returns the logging level for the current user, based on the custom setting LoggerSettings__c

#### Returns

|Type|Description|
|---|---|
|`LoggingLevel`|LoggingLevel - The matching instance of LoggingLevel|

### `public static LoggerSettings__c getUserSettings()`

Returns the current user's instance of `LoggerSettings__c`

#### Returns

|Type|Description|
|---|---|
|`LoggerSettings__c`|LoggerSettings__c - The current user's instance of the custom settings|

### `public static LoggerSettings__c getUserSettings(User loggingUser)`

Returns the specified user's instance of `LoggerSettings__c`

#### Parameters

|Param|Description|
|---|---|
|`loggingUser`|The user record - at a minimum, this record should have the user Id and Profile fields populated|

#### Returns

|Type|Description|
|---|---|
|`LoggerSettings__c`|LoggerSettings__c - The specified user's instance of the custom settings|

### `global static Boolean isSavingSuspended()`

Indicates if saving has been temporarily suspended for the current transaction

#### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean|

### `global static void suspendSaving()`

Pauses saving for the current transaction.   Any calls to saveLog() are ignored until saving is resumed.

### `global static void resumeSaving()`

Resumes saving for the current transaction, used to reverse suspendSaving().   Any calls to saveLog() are ignored until saving is resumed.

### `global static Integer getBufferSize()`

Returns the number of entries that have been generated but not yet saved

#### Returns

|Type|Description|
|---|---|
|`Integer`|Integer|

### `global static void flushBuffer()`

Discards any entries that have been generated but not yet saved

### `global static LogEntryEventBuilder error(LogMessage logMessage, Database deleteResult)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`deleteResult`|The instance of `Database.DeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(LogMessage logMessage, Database mergeResult)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`mergeResult`|The instance of `Database.MergeResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(LogMessage logMessage, Database saveResult)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`saveResult`|The instance of `Database.SaveResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(LogMessage logMessage, Database undeleteResult)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`undeleteResult`|The instance of `Database.UndeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(LogMessage logMessage, Database upsertResult)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`upsertResult`|The instance of `Database.UpsertResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(LogMessage logMessage, List<Database.DeleteResult> deleteResults)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`deleteResults`|The instance of `List<Database.DeleteResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(LogMessage logMessage, List<Database.MergeResult> mergeResults)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`mergeResults`|The instance of `List<Database.MergeResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(LogMessage logMessage, List<Database.SaveResult> saveResults)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`saveResults`|The instance of `List<Database.SaveResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(LogMessage logMessage, List<Database.UndeleteResult> undeleteResults)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`undeleteResults`|The instance of `List<Database.UndeleteResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(LogMessage logMessage, List<Database.UpsertResult> upsertResults)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`upsertResults`|The instance of `List<Database.UpsertResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(LogMessage logMessage, Exception apexException)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`apexException`|The instance of `Exception` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(LogMessage logMessage, Id recordId, Exception apexException)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|
|`apexException`|The instance of `Exception` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(LogMessage logMessage, Id recordId)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(LogMessage logMessage, SObject record, Exception apexException)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`record`|The `SObject` record to log|
|`apexException`|The instance of `Exception` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(LogMessage logMessage, SObject record)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`record`|The `SObject` record to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(LogMessage logMessage, List<SObject> records, Exception apexException)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`records`|The list of `SObject` records to log|
|`apexException`|The instance of `Exception` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(LogMessage logMessage, List<SObject> records)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`records`|The list of `SObject` records to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(LogMessage logMessage)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message, Database deleteResult)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`deleteResult`|The instance of `Database.DeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message, Database mergeResult)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`mergeResult`|The instance of `Database.MergeResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message, Database saveResult)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`saveResult`|The instance of `Database.SaveResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message, Database undeleteResult)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`undeleteResult`|The instance of `Database.UndeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message, Database upsertResult)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`upsertResult`|The instance of `Database.UpsertResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message, List<Database.DeleteResult> deleteResults)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`deleteResults`|The list of `Database.DeleteResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message, List<Database.MergeResult> mergeResults)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`mergeResults`|The list of `Database.MergeResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message, List<Database.SaveResult> saveResults)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`saveResults`|The list of `Database.SaveResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message, List<Database.UndeleteResult> undeleteResults)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`undeleteResults`|The list of `Database.UndeleteResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message, List<Database.UpsertResult> upsertResults)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`upsertResults`|The list of `Database.UpsertResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message, Exception apexException)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`apexException`|The instance of `Exception` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message, Id recordId, Exception apexException)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|
|`apexException`|The instance of `Exception` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message, Id recordId)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message, SObject record, Exception apexException)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`record`|The `SObject` record to log|
|`apexException`|The instance of `Exception` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message, SObject record)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`record`|The `SObject` record to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message, List<SObject> records, Exception apexException)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The instance of `LogMessage` to use to set the entry's message field|
|`records`|The list of `SObject` records to log|
|`apexException`|The instance of `Exception` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message, List<SObject> records)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`records`|The list of `SObject` records to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder error(String message)`

Creates a new log entry with logging level == `LoggingLevel.ERROR`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage, Database deleteResult)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`deleteResult`|The instance of `Database.DeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage, Database mergeResult)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`mergeResult`|The instance of `Database.MergeResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage, Database saveResult)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`saveResult`|The instance of `Database.SaveResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage, Database undeleteResult)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`undeleteResult`|The instance of `Database.UndeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage, Database upsertResult)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`upsertResult`|The instance of `Database.UpsertResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage, List<Database.DeleteResult> deleteResults)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`deleteResults`|The instance of `List<Database.DeleteResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage, List<Database.MergeResult> mergeResults)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`mergeResults`|The instance of `List<Database.MergeResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage, List<Database.SaveResult> saveResults)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`saveResults`|The instance of `List<Database.SaveResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage, List<Database.UndeleteResult> undeleteResults)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`undeleteResults`|The instance of `List<Database.UndeleteResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage, List<Database.UpsertResult> upsertResults)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`upsertResults`|The instance of `List<Database.UpsertResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage, Exception apexException)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`apexException`|The instance of `Exception` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage, Id recordId, Exception apexException)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|
|`apexException`|The instance of `Exception` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage, Id recordId)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage, SObject record, Exception apexException)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`record`|The `SObject` record to log|
|`apexException`|The instance of `Exception` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage, SObject record)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`record`|The `SObject` record to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage, List<SObject> records, Exception apexException)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`records`|The list of `SObject` records to log|
|`apexException`|The instance of `Exception` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage, List<SObject> records)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`records`|The list of `SObject` records to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(LogMessage logMessage)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message, Database deleteResult)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`deleteResult`|The instance of `Database.DeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message, Database mergeResult)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`mergeResult`|The instance of `Database.MergeResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message, Database saveResult)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`saveResult`|The instance of `Database.SaveResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message, Database undeleteResult)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`undeleteResult`|The instance of `Database.UndeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message, Database upsertResult)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`upsertResult`|The instance of `Database.UpsertResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message, List<Database.DeleteResult> deleteResults)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`deleteResults`|The list of `Database.DeleteResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message, List<Database.MergeResult> mergeResults)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`mergeResults`|The list of `Database.MergeResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message, List<Database.SaveResult> saveResults)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`saveResults`|The list of `Database.SaveResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message, List<Database.UndeleteResult> undeleteResults)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`undeleteResults`|The list of `Database.UndeleteResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message, List<Database.UpsertResult> upsertResults)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`upsertResults`|The list of `Database.UpsertResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message, Exception apexException)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`apexException`|The instance of `Exception` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message, Id recordId, Exception apexException)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|
|`apexException`|The instance of `Exception` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message, Id recordId)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message, SObject record, Exception apexException)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`record`|The `SObject` record to log|
|`apexException`|The instance of `Exception` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message, SObject record)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`record`|The `SObject` record to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message, List<SObject> records, Exception apexException)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The instance of `LogMessage` to use to set the entry's message field|
|`records`|The list of `SObject` records to log|
|`apexException`|The instance of `Exception` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message, List<SObject> records)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`records`|The list of `SObject` records to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder warn(String message)`

Creates a new log entry with logging level == `LoggingLevel.WARN`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(LogMessage logMessage, Database deleteResult)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`deleteResult`|The instance of `Database.DeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(LogMessage logMessage, Database mergeResult)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`mergeResult`|The instance of `Database.MergeResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(LogMessage logMessage, Database saveResult)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`saveResult`|The instance of `Database.SaveResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(LogMessage logMessage, Database undeleteResult)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`undeleteResult`|The instance of `Database.UndeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(LogMessage logMessage, Database upsertResult)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`upsertResult`|The instance of `Database.UpsertResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(LogMessage logMessage, List<Database.DeleteResult> deleteResults)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`deleteResults`|The instance of `List<Database.DeleteResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(LogMessage logMessage, List<Database.MergeResult> mergeResults)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`mergeResults`|The instance of `List<Database.MergeResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(LogMessage logMessage, List<Database.SaveResult> saveResults)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`saveResults`|The instance of `List<Database.SaveResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(LogMessage logMessage, List<Database.UndeleteResult> undeleteResults)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`undeleteResults`|The instance of `List<Database.UndeleteResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(LogMessage logMessage, List<Database.UpsertResult> upsertResults)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`upsertResults`|The instance of `List<Database.UpsertResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(LogMessage logMessage, Id recordId)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(LogMessage logMessage, SObject record)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`record`|The `SObject` record to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(LogMessage logMessage, List<SObject> records)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`records`|The list of `SObject` records to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(LogMessage logMessage)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(String message, Database deleteResult)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`deleteResult`|The instance of `Database.DeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(String message, Database mergeResult)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`mergeResult`|The instance of `Database.MergeResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(String message, Database saveResult)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`saveResult`|The instance of `Database.SaveResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(String message, Database undeleteResult)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`undeleteResult`|The instance of `Database.UndeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(String message, Database upsertResult)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`upsertResult`|The instance of `Database.UpsertResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(String message, List<Database.DeleteResult> deleteResults)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`deleteResults`|The list of `Database.DeleteResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(String message, List<Database.MergeResult> mergeResults)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`mergeResults`|The list of `Database.MergeResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(String message, List<Database.SaveResult> saveResults)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`saveResults`|The list of `Database.SaveResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(String message, List<Database.UndeleteResult> undeleteResults)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`undeleteResults`|The list of `Database.UndeleteResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(String message, List<Database.UpsertResult> upsertResults)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`upsertResults`|The list of `Database.UpsertResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(String message, Id recordId)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(String message, SObject record)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`record`|The `SObject` record to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(String message, List<SObject> records)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`records`|The list of `SObject` records to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder info(String message)`

Creates a new log entry with logging level == `LoggingLevel.INFO`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(LogMessage logMessage, Database deleteResult)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`deleteResult`|The instance of `Database.DeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(LogMessage logMessage, Database mergeResult)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`mergeResult`|The instance of `Database.MergeResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(LogMessage logMessage, Database saveResult)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`saveResult`|The instance of `Database.SaveResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(LogMessage logMessage, Database undeleteResult)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`undeleteResult`|The instance of `Database.UndeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(LogMessage logMessage, Database upsertResult)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`upsertResult`|The instance of `Database.UpsertResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(LogMessage logMessage, List<Database.DeleteResult> deleteResults)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`deleteResults`|The instance of `List<Database.DeleteResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(LogMessage logMessage, List<Database.MergeResult> mergeResults)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`mergeResults`|The instance of `List<Database.MergeResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(LogMessage logMessage, List<Database.SaveResult> saveResults)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`saveResults`|The instance of `List<Database.SaveResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(LogMessage logMessage, List<Database.UndeleteResult> undeleteResults)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`undeleteResults`|The instance of `List<Database.UndeleteResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(LogMessage logMessage, List<Database.UpsertResult> upsertResults)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`upsertResults`|The instance of `List<Database.UpsertResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(LogMessage logMessage, Id recordId)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(LogMessage logMessage, SObject record)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`record`|The `SObject` record to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(LogMessage logMessage, List<SObject> records)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`records`|The list of `SObject` records to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(LogMessage logMessage)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(String message, Database deleteResult)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`deleteResult`|The instance of `Database.DeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(String message, Database mergeResult)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`mergeResult`|The instance of `Database.MergeResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(String message, Database saveResult)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`saveResult`|The instance of `Database.SaveResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(String message, Database undeleteResult)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`undeleteResult`|The instance of `Database.UndeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(String message, Database upsertResult)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`upsertResult`|The instance of `Database.UpsertResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(String message, List<Database.DeleteResult> deleteResults)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`deleteResults`|The list of `Database.DeleteResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(String message, List<Database.MergeResult> mergeResults)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`mergeResults`|The list of `Database.MergeResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(String message, List<Database.SaveResult> saveResults)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`saveResults`|The list of `Database.SaveResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(String message, List<Database.UndeleteResult> undeleteResults)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`undeleteResults`|The list of `Database.UndeleteResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(String message, List<Database.UpsertResult> upsertResults)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`upsertResults`|The list of `Database.UpsertResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(String message, Id recordId)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(String message, SObject record)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`record`|The `SObject` record to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(String message, List<SObject> records)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`records`|The list of `SObject` records to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder debug(String message)`

Creates a new log entry with logging level == `LoggingLevel.DEBUG`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(LogMessage logMessage, Database deleteResult)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`deleteResult`|The instance of `Database.DeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(LogMessage logMessage, Database mergeResult)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`mergeResult`|The instance of `Database.MergeResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(LogMessage logMessage, Database saveResult)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`saveResult`|The instance of `Database.SaveResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(LogMessage logMessage, Database undeleteResult)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`undeleteResult`|The instance of `Database.UndeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(LogMessage logMessage, Database upsertResult)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`upsertResult`|The instance of `Database.UpsertResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(LogMessage logMessage, List<Database.DeleteResult> deleteResults)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`deleteResults`|The instance of `List<Database.DeleteResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(LogMessage logMessage, List<Database.MergeResult> mergeResults)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`mergeResults`|The instance of `List<Database.MergeResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(LogMessage logMessage, List<Database.SaveResult> saveResults)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`saveResults`|The instance of `List<Database.SaveResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(LogMessage logMessage, List<Database.UndeleteResult> undeleteResults)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`undeleteResults`|The instance of `List<Database.UndeleteResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(LogMessage logMessage, List<Database.UpsertResult> upsertResults)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`upsertResults`|The instance of `List<Database.UpsertResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(LogMessage logMessage, Id recordId)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(LogMessage logMessage, SObject record)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`record`|The `SObject` record to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(LogMessage logMessage, List<SObject> records)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`records`|The list of `SObject` records to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(LogMessage logMessage)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(String message, Database deleteResult)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`deleteResult`|The instance of `Database.DeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(String message, Database mergeResult)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`mergeResult`|The instance of `Database.MergeResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(String message, Database saveResult)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`saveResult`|The instance of `Database.SaveResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(String message, Database undeleteResult)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`undeleteResult`|The instance of `Database.UndeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(String message, Database upsertResult)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`upsertResult`|The instance of `Database.UpsertResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(String message, List<Database.DeleteResult> deleteResults)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`deleteResults`|The list of `Database.DeleteResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(String message, List<Database.MergeResult> mergeResults)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`mergeResults`|The list of `Database.MergeResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(String message, List<Database.SaveResult> saveResults)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`saveResults`|The list of `Database.SaveResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(String message, List<Database.UndeleteResult> undeleteResults)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`undeleteResults`|The list of `Database.UndeleteResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(String message, List<Database.UpsertResult> upsertResults)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`upsertResults`|The list of `Database.UpsertResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(String message, Id recordId)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(String message, SObject record)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`record`|The `SObject` record to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(String message, List<SObject> records)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`records`|The list of `SObject` records to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder fine(String message)`

Creates a new log entry with logging level == `LoggingLevel.FINE`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(LogMessage logMessage, Database deleteResult)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`deleteResult`|The instance of `Database.DeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(LogMessage logMessage, Database mergeResult)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`mergeResult`|The instance of `Database.MergeResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(LogMessage logMessage, Database saveResult)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`saveResult`|The instance of `Database.SaveResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(LogMessage logMessage, Database undeleteResult)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`undeleteResult`|The instance of `Database.UndeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(LogMessage logMessage, Database upsertResult)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`upsertResult`|The instance of `Database.UpsertResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(LogMessage logMessage, List<Database.DeleteResult> deleteResults)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`deleteResults`|The instance of `List<Database.DeleteResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(LogMessage logMessage, List<Database.MergeResult> mergeResults)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`mergeResults`|The instance of `List<Database.MergeResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(LogMessage logMessage, List<Database.SaveResult> saveResults)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`saveResults`|The instance of `List<Database.SaveResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(LogMessage logMessage, List<Database.UndeleteResult> undeleteResults)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`undeleteResults`|The instance of `List<Database.UndeleteResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(LogMessage logMessage, List<Database.UpsertResult> upsertResults)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`upsertResults`|The instance of `List<Database.UpsertResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(LogMessage logMessage, Id recordId)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(LogMessage logMessage, SObject record)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`record`|The `SObject` record to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(LogMessage logMessage, List<SObject> records)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`records`|The list of `SObject` records to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(LogMessage logMessage)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(String message, Database deleteResult)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`deleteResult`|The instance of `Database.DeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(String message, Database mergeResult)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`mergeResult`|The instance of `Database.MergeResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(String message, Database saveResult)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`saveResult`|The instance of `Database.SaveResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(String message, Database undeleteResult)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`undeleteResult`|The instance of `Database.UndeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(String message, Database upsertResult)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`upsertResult`|The instance of `Database.UpsertResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(String message, List<Database.DeleteResult> deleteResults)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`deleteResults`|The list of `Database.DeleteResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(String message, List<Database.MergeResult> mergeResults)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`mergeResults`|The list of `Database.MergeResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(String message, List<Database.SaveResult> saveResults)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`saveResults`|The list of `Database.SaveResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(String message, List<Database.UndeleteResult> undeleteResults)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`undeleteResults`|The list of `Database.UndeleteResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(String message, List<Database.UpsertResult> upsertResults)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`upsertResults`|The list of `Database.UpsertResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(String message, Id recordId)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(String message, SObject record)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`record`|The `SObject` record to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(String message, List<SObject> records)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`records`|The list of `SObject` records to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finer(String message)`

Creates a new log entry with logging level == `LoggingLevel.FINER`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(LogMessage logMessage, Database deleteResult)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`deleteResult`|The instance of `Database.DeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(LogMessage logMessage, Database mergeResult)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`mergeResult`|The instance of `Database.MergeResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(LogMessage logMessage, Database saveResult)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`saveResult`|The instance of `Database.SaveResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(LogMessage logMessage, Database undeleteResult)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`undeleteResult`|The instance of `Database.UndeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(LogMessage logMessage, Database upsertResult)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`upsertResult`|The instance of `Database.UpsertResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(LogMessage logMessage, List<Database.DeleteResult> deleteResults)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`deleteResults`|The instance of `List<Database.DeleteResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(LogMessage logMessage, List<Database.MergeResult> mergeResults)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`mergeResults`|The instance of `List<Database.MergeResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(LogMessage logMessage, List<Database.SaveResult> saveResults)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`saveResults`|The instance of `List<Database.SaveResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(LogMessage logMessage, List<Database.UndeleteResult> undeleteResults)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`undeleteResults`|The instance of `List<Database.UndeleteResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(LogMessage logMessage, List<Database.UpsertResult> upsertResults)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`upsertResults`|The instance of `List<Database.UpsertResult>` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(LogMessage logMessage, Id recordId)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(LogMessage logMessage, SObject record)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`record`|The `SObject` record to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(LogMessage logMessage, List<SObject> records)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|
|`records`|The list of `SObject` records to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(LogMessage logMessage)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The instance of `LogMessage` to use to set the entry's message field|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(String message, Database deleteResult)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`deleteResult`|The instance of `Database.DeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(String message, Database mergeResult)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`mergeResult`|The instance of `Database.MergeResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(String message, Database saveResult)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`saveResult`|The instance of `Database.SaveResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(String message, Database undeleteResult)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`undeleteResult`|The instance of `Database.UndeleteResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(String message, Database upsertResult)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`upsertResult`|The instance of `Database.UpsertResult` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(String message, List<Database.DeleteResult> deleteResults)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`deleteResults`|The list of `Database.DeleteResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(String message, List<Database.MergeResult> mergeResults)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`mergeResults`|The list of `Database.MergeResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(String message, List<Database.SaveResult> saveResults)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`saveResults`|The list of `Database.SaveResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(String message, List<Database.UndeleteResult> undeleteResults)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`undeleteResults`|The list of `Database.UndeleteResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(String message, List<Database.UpsertResult> upsertResults)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`upsertResults`|The list of `Database.UpsertResult` instances to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(String message, Id recordId)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`recordId`|The record ID of an `SObject` to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(String message, SObject record)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`record`|The `SObject` record to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(String message, List<SObject> records)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|
|`records`|The list of `SObject` records to log|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder finest(String message)`

Creates a new log entry with logging level == `LoggingLevel.FINEST`

#### Parameters

|Param|Description|
|---|---|
|`message`|The string to use to set the entry's message field|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of `LogEntryEventBuilder`, useful for chaining methods|

### `global static LogEntryEventBuilder newEntry(LoggingLevel loggingLevel, LogMessage logMessage, Boolean shouldSave)`

Adds a new instance of LogEntryEventBuilder to Logger's buffer, if shouldSave == true

#### Parameters

|Param|Description|
|---|---|
|`loggingLevel`|The logging level enum value for the new entry|
|`logMessage`|The instance of LogMessage to use as the entry's message|
|`shouldSave`|Controls if the new entry will be saved. This can be used to save entries, even if the entry's logging level does not meet the user's logging level|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of LogEntryEventBuilder|

### `global static LogEntryEventBuilder newEntry(LoggingLevel loggingLevel, LogMessage logMessage)`

Adds a new instance of LogEntryEventBuilder to Logger's buffer, if it meets the user's logging level

#### Parameters

|Param|Description|
|---|---|
|`loggingLevel`|The logging level enum value for the new entry|
|`logMessage`|The instance of LogMessage to use as the entry's message|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of LogEntryEventBuilder|

### `global static LogEntryEventBuilder newEntry(LoggingLevel loggingLevel, String message, Boolean shouldSave)`

Adds a new instance of LogEntryEventBuilder to Logger's buffer, if it meets the user's logging level

#### Parameters

|Param|Description|
|---|---|
|`loggingLevel`|The logging level enum value for the new entry|
|`message`|The string to use as the entry's message|
|`shouldSave`|Controls if the new entry will be saved. This can be used to save entries, even if the entry's logging level does not meet the user's logging level|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of LogEntryEventBuilder|

### `global static LogEntryEventBuilder newEntry(LoggingLevel loggingLevel, String message)`

Adds a new instance of LogEntryEventBuilder to Logger's buffer, if it meets the user's logging level

#### Parameters

|Param|Description|
|---|---|
|`loggingLevel`|The logging level enum value for the new entry|
|`message`|The string to use as the entry's message|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|The new entry's instance of LogEntryEventBuilder|

### `global static String getScenario()`

Returns the scenario name for the current transaction - this is stored in `LogEntryEvent__e.Scenario__c`              and `Logger__c.Scenario__c`, and can be used to filter & group logs

#### Returns

|Type|Description|
|---|---|
|`String`|The value currently set as the current transaction's scenario|

### `global static void setScenario(String scenario)`

Sets the scenario name for the current transaction - this is stored in `LogEntryEvent__e.Scenario__c`              and `Logger__c.Scenario__c`, and can be used to filter & group logs

#### Parameters

|Param|Description|
|---|---|
|`scenario`|The name to use for the current transaction's scenario|

### `private static void setMockScenarioRule(LogScenarioRule__mdt scenarioRule)`

`TESTVISIBLE`
### `global static SaveMethod getSaveMethod()`

Returns the default save method used when calling saveLog() - set via LoggerSettings__c or by calling setSaveMethod(SaveMethod saveMethod)

#### Returns

|Type|Description|
|---|---|
|`SaveMethod`|The enum value of Logger.SaveMethod to use for any calls to saveLog() in the current transaction|

### `global static void setSaveMethod(SaveMethod saveMethod)`

Sets the default save method used when calling saveLog() - any subsequent calls to saveLog() will use the specified save method

#### Parameters

|Param|Description|
|---|---|
|`saveMethod`|The enum value of Logger.SaveMethod to use for any other calls to saveLog() in the current transaction|

### `global static void saveLog()`

`INVOCABLEMETHOD`

Saves any entries in Logger's buffer. By default, entries are saved via Apex's EventBus and can be overridden with setSaveMethod(SaveMethod saveMethod)

### `global static void saveLog(SaveMethod saveMethod)`

`SUPPRESSWARNINGS`

Saves any entries in Logger's buffer, using the specified save method for only this call.   All subsequent calls to saveLog() will use the transaction save method.

#### Parameters

|Param|Description|
|---|---|
|`saveMethod`|The enum value of Logger.SaveMethod to use for this specific save action.|

### `global static LoggingLevel getLoggingLevel(String loggingLevelName)`

Converts a String to an instance of LoggingLevel

#### Parameters

|Param|Description|
|---|---|
|`loggingLevelName`|The string name of an Apex logging level|

#### Returns

|Type|Description|
|---|---|
|`LoggingLevel`|The matching instance of LoggingLevel (or a default value if a match is not found)|

### `public static Logger__c getLog(String logId)`

`AURAENABLED`

Returns a Logger__c record from the database, using either the Salesforce ID or transaction ID

#### Parameters

|Param|Description|
|---|---|
|`logId`|The Salesforce ID or TransactionId__c of the Logger__c|

#### Returns

|Type|Description|
|---|---|
|`Logger__c`|The matching record, with all fields that the current user can access|

### `private static LogEntryEventBuilder error()`
### `private static LogEntryEventBuilder warn()`
### `private static LogEntryEventBuilder info()`
### `private static LogEntryEventBuilder debug()`
### `private static LogEntryEventBuilder fine()`
### `private static LogEntryEventBuilder finer()`
### `private static LogEntryEventBuilder finest()`
### `private static LogEntryEventBuilder newEntry(LoggingLevel loggingLevel)`
### `private static LogEntryEventBuilder newEntry(LoggingLevel loggingLevel, Boolean shouldSave)`
### `private static String setTransactionId()`
### `private static Quiddity setTransactionQuiddity()`
### `private static SaveMethod getDefaultSaveMethod()`
### `private static String getSuspendSavingLogSystemMessage()`
### `private static String getSavingLogSystemMessage(SaveMethod saveMethod)`
---
## Enums
### SaveMethod

Enum used to control how LogEntryEvent__e records are inserted


---
## Classes
### QueueableSaver

Inner class for publishing log entries via the Queueable interface.


**Implemented types**

[Queueable](Queueable)

#### Constructors
##### `private QueueableSaver(List&lt;LogEntryEvent__e&gt; logEntryEvents)`
---
#### Fields

##### `private logEntryEvents` → `List&lt;LogEntryEvent__e&gt;`


---
#### Methods
##### `global void execute(System queueableContext)`

Required by the Queueable interface, this method contains the logic executed when the current instance of the queue runs.

###### Parameters

|Param|Description|
|---|---|
|`queueableContext`|The context of the current queue.|

---

### RestApiSaver
#### Fields

##### `private baseURL` → `String`


##### `private compositeEndpoint` → `String`


---
#### Methods
##### `public void insertRecords(List&lt;SObject&gt; records)`

`SUPPRESSWARNINGS`

Inserts records via the REST api.

###### Parameters

|Param|Description|
|---|---|
|`records`|The records to save.|

##### `private void validateResponse(Httpresponse response)`
---

### RestSaveRequest
#### Constructors
##### `private RestSaveRequest(List&lt;SObject&gt; records, Boolean allOrNone)`
---
#### Properties

##### `public allOrNone` → `Boolean`


Boolean used when saving records.  If true, all records must save correctly or an exception is thrown.  If false, partial processing is enabled, and if an indidividual record fails, successful records are still saved without exception.

##### `public records` → `List&lt;SObject&gt;`


List of records to save.

---

### Uuid

`TESTVISIBLE`

This code is based on the Apex UUID project, released under the MIT License.            *
See LICENSE file or go to https://github.com/jongpie/ApexUuid for full license details. *

#### Constructors
##### `public Uuid()`

Default constructor

---
#### Fields

##### `private hexCharacterList` → `List&lt;String&gt;`


##### `private hexCharacters` → `String`


##### `private hexPrefix` → `String`


##### `private uuidV4Length` → `Integer`


##### `private uuidV4Regex` → `String`


##### `private value` → `String`


---
#### Methods
##### `public String getValue()`

Getter returning the uuid value

###### Returns

|Type|Description|
|---|---|
|`String`|A string containing the UUID value.|

##### `private String generateValue()`
##### `private String formatValue(String unformattedValue)`
##### `private String getShiftedHexBits(String hexSubstring, Integer lowerThreshold, Integer upperThreshold)`
##### `private Integer convertHexToInteger(String hexValue)`
##### `private String convertIntegerToHex(Integer integerValue)`
---

---
