
Controller class used by the lightning web component `logger`


**Group** Logger Engine


**See** [Logger](./Logger.md)


**See** [LogEntryEventBuilder](./LogEntryEventBuilder.md)

## Fields

### `private EXCEPTION_TYPE_PREFIX` → `String`

`TESTVISIBLE` 

---
## Methods
### `public static ComponentLoggerSettings getSettings()`

`AURAENABLED`

Provides data to the frontend about `LoggerSettings__c` & server-supported logging details

#### Returns

|Type|Description|
|---|---|
|`ComponentLoggerSettings`|return The instance of `ComponentLoggerSettings` for the current user|

### `public static String saveComponentLogEntries(List<ComponentLogEntry> componentLogEntries, String saveMethodName)`

`AURAENABLED`

saveComponentLogEntries Saves log entries created via lwc or aura components

#### Parameters

|Param|Description|
|---|---|
|`componentLogEntries`|The list of `ComponentLogEntry` objects to save via `Logger`|
|`saveMethodName`|String name of the instance of Logger.SaveMethod to use when saving.                             When null, the value of `Logger.getSaveMethod()` will be used.|

#### Returns

|Type|Description|
|---|---|
|`String`|return The transaction ID (based on `Logger.getTransactionId())`|

### `private static void setComponentErrorDetails(LogEntryEventBuilder logEntryEventBuilder, ComponentError componentError)`
### `private static void setStackTraceDetails(LogEntryEventBuilder logEntryEventBuilder, String stackTraceString)`

`SUPPRESSWARNINGS`
### `private static String truncateFieldValue(Schema field, String value)`
---
## Classes
### ComponentError

A DTO object used to log details about a JavaScript error

#### Properties

##### `public message` → `String`

`AURAENABLED` 

The error's message

##### `public stack` → `String`

`AURAENABLED` 

The error's stack trace

##### `public type` → `String`

`AURAENABLED` 

The type of JavaScript error

---

### ComponentLogEntry

A DTO object used to create log entries for lightning components

#### Properties

##### `public error` → `ComponentError`

`AURAENABLED` 

(Optional) A JavaScript Error to log

##### `public loggingLevel` → `String`

`AURAENABLED` 

The name of the `LoggingLevel` enum value

##### `public message` → `String`

`AURAENABLED` 

The value to use as the log entry's message

##### `public record` → `SObject`

`AURAENABLED` 

(Optional) The record to relate to the log entry - the record's JSON is also stored

##### `public recordId` → `Id`

`AURAENABLED` 

(Optional) The record ID to relate to the log entry

##### `public scenario` → `String`

`AURAENABLED` 

Optionally specify the name to use for the current transaction's scenario

##### `public stack` → `String`

`AURAENABLED` 

The JavaScript stack trace from when the log entry was created

##### `public tags` → `List&lt;String&gt;`

`AURAENABLED` 

(Optional) A list of tags to associate with the log entry

##### `public timestamp` → `Datetime`

`AURAENABLED` 

The datetime that the log entry was created in the lightning component

---

### ComponentLoggerSettings

A DTO object used for passing `LoggerSettings__c` details to lightning components

#### Constructors
##### `private ComponentLoggerSettings()`
---
#### Properties

##### `public defaultSaveMethodName` → `String`

`AURAENABLED` 

Indicates the save method that will be used by default if no other save method is specified, based on `LoggerSettings__c.DefaultSaveMethod__c`

##### `public isConsoleLoggingEnabled` → `Boolean`

`AURAENABLED` 

Indicates if logging via the browser's `console.log()` is enabled for the current user, based on `Logger.IsJavaScriptConsoleLoggingEnabled__c`

##### `public isEnabled` → `Boolean`

`AURAENABLED` 

Indicates if logging is enabled for the current user, based on `LoggerSettings__c.IsEnabled__c`

##### `public supportedLoggingLevels` → `Map&lt;String,Integer&gt;`

`AURAENABLED` 

A map of the supported `LoggingLevel` enum values

##### `public userLoggingLevel` → `ComponentLoggingLevel`

`AURAENABLED` 

The configured `LoggingLevel` for the current user, based on `LoggerSettings__c.LoggingLevel__c`

---
#### Methods
##### `private Map&lt;String,Integer&gt; getSupportedLoggingLevels()`
##### `private ComponentLoggingLevel getUserLoggingLevel()`
---

### ComponentLoggingLevel

A DTO object used for passing `LoggingLevel` details to lightning components

#### Constructors
##### `private ComponentLoggingLevel(LoggingLevel loggingLevel)`
---
#### Properties

##### `public name` → `String`

`AURAENABLED` 

The name of the `LoggingLevel` enum value

##### `public ordinal` → `Integer`

`AURAENABLED` 

The ordinal of the `LoggingLevel` enum value

---

---
