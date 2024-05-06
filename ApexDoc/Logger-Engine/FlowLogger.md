

**Group** Logger Engine


**See** [FlowLogEntry](./FlowLogEntry.md)


**See** [FlowRecordLogEntry](./FlowRecordLogEntry.md)


**See** [FlowCollectionLogEntry](./FlowCollectionLogEntry.md)


**See** [Logger](./Logger.md)


**See** [LogEntryEventBuilder](./LogEntryEventBuilder.md)

## Methods
### `public static List<String> addEntries(List<LogEntry> flowEntries)`

Adds logging entries

#### Parameters

|Param|Description|
|---|---|
|`flowEntries`|The log entry instances to add.|

#### Returns

|Type|Description|
|---|---|
|`List<String>`|A list of transaction ids.|

---
## Classes
### LogEntry

Inner, wrapper class containing Log Entry information.

#### Fields

##### `private entryLoggingLevel` → `LoggingLevel`


##### `public faultMessage` → `String`


String containing fault message, if applicable

##### `public flowName` → `String`


API name of the flow

##### `private logEntryEvent` → `LogEntryEvent__e`


##### `private logEntryEventBuilder` → `LogEntryEventBuilder`


##### `public loggingLevelName` → `String`


String name of the entry's logging level

##### `public message` → `String`


General message to log

##### `public saveLog` → `Boolean`


Boolean used to determine if logs are saved to Salesforce

##### `public saveMethodName` → `String`


String name of the instance of Logger.SaveMethod to use when 'Save Log' == true

##### `public scenario` → `String`

`OTHER` 

Optionally specify the scenario to use for the current transaction

##### `public tagsString` → `String`


Comma-separated string of tags

##### `public timestamp` → `DateTime`


timestamp of the log

##### `public topics` → `List&lt;String&gt;`


List of tags / topics

---
#### Methods
##### `public LogEntryEventBuilder addToLoggerBuffer()`

Adds the logger to the buffer

###### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|An instance of LogEntryEventBuilder|

---

---
