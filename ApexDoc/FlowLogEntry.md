
Handles adding new log entries in Flow


**Group** Logger Engine


**See** [FlowRecordLogEntry](./FlowRecordLogEntry.md)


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

The API name of the Flow creating the log entry.   Due to Salesforce limitations, this cannot be automatically determined.

### `global loggingLevelName` → `String`

`OTHER` 

Optionally specify a logging level - the default is 'DEBUG'

### `global message` → `String`

`INVOCABLEVARIABLE` 

The message to log

### `global recordId` → `Id`

`OTHER` 

Optionally relate the log entry to a particular record ID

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


Current system timestamp.

### `public topics` → `List<String>`

`INVOCABLEVARIABLE` 

Optionally provide a comma-separated String of tags to dynamically assign to the log entry

---
## Methods
### `global static List<String> addFlowEntries(List<FlowLogEntry> flowLogEntries)`

`INVOCABLEMETHOD`

Invocable method, that can be called via flow.

#### Parameters

|Param|Description|
|---|---|
|`flowLogEntries`|The list of FlowLogEntry instances to save|

#### Returns

|Type|Description|
|---|---|
|`List<String>`|The current transaction's ID (based on `Logger.getTransactionId()`)|

---
