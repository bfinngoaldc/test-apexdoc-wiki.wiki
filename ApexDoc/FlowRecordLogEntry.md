
Handles adding new log entries in Flow for a particular `SObject` record


**Group** Logger Engine


**See** [FlowLogEntry](./FlowLogEntry.md)


**See** [FlowCollectionLogEntry](./FlowCollectionLogEntry.md)


**See** [FlowLogger](./FlowLogger.md)


**See** [Logger](./Logger.md)


**See** [LogEntryEventBuilder](./LogEntryEventBuilder.md)

## Fields

### `global faultMessage` → `String`

`OTHER` 

Optionally log a Flow fault error message

### `global flowName` → `String`

`INVOCABLEVARIABLE` 

The API name of the Flow creating the log entry.   Due to Salesforce limitations, this cannot be automatically determined

### `global loggingLevelName` → `String`

`OTHER` 

Optionally specify a logging level - the default is 'DEBUG'

### `global message` → `String`

`INVOCABLEVARIABLE` 

The message to log

### `global record` → `SObject`

`INVOCABLEVARIABLE` 

The record to relate to this log entry - the record's JSON is automatically added to the log entry

### `global saveLog` → `Boolean`

`OTHER` 

Optionally choose to save any pending log entries

### `global saveMethodName` → `String`

`OTHER` 

Optionally choose the save method to use when 'Save Log' is true

### `global scenario` → `String`

`OTHER` 

Optionally specify the name to use for the current transaction's scenario

### `global tagsString` → `String`

`OTHER` 

Optionally provide a comma-separated String of tags to dynamically assign to the log entry

### `public timestamp` → `DateTime`


### `public topics` → `List<String>`

`INVOCABLEVARIABLE` 

Optionally provide a comma-separated String of tags to dynamically assign to the log entry

---
## Methods
### `global static List<String> addFlowRecordEntries(List<FlowRecordLogEntry> flowRecordLogEntries)`

`INVOCABLEMETHOD`

Invocable method for adding record entries via flow or process builder

#### Parameters

|Param|Description|
|---|---|
|`flowRecordLogEntries`|The list of FlowRecordLogEntry instances to save|

#### Returns

|Type|Description|
|---|---|
|`List<String>`|The current transaction's ID (based on `Logger.getTransactionId()`)|

---
