

**Author** barne


**Version** 1.0.0

## Constructors
### `private LogHandling()`
---
## Fields

### `private entries` → `List<LogEntry>`


### `private m_instance` → `LogHandling`


---
## Properties

### `public Buffer` → `Boolean`


### `public DisableDebug` → `Boolean`


### `public DisableFine` → `Boolean`


### `public DisableInfo` → `Boolean`


### `public Instance` → `LogHandling`


Provides a SINGLETON instance of the LogHandling class

---
## Methods
### `public void Log(System level, String message)`

Creates a log entry for submitted LoggingLevel and Message

#### Parameters

|Param|Description|
|---|---|
|`level`|System.LoggingLevel   The log level to submit|
|`message`|String   The log message to include|

### `public void Error(Exception ex)`

Creates a ERROR log entry

#### Parameters

|Param|Description|
|---|---|
|`ex`|Exception   The log message to include|

### `public void Error(String message)`

Creates a ERROR log entry

#### Parameters

|Param|Description|
|---|---|
|`message`|String   The log message to include|

### `public void Debug(String message)`

Creates a DEBUG log entry

#### Parameters

|Param|Description|
|---|---|
|`message`|String   The log message to include|

### `public void Warning(String message)`

Creates a FINE log entry

#### Parameters

|Param|Description|
|---|---|
|`message`|String   The log message to include|

### `public void Fine(String message)`

Creates a FINE log entry

#### Parameters

|Param|Description|
|---|---|
|`message`|String   The log message to include|

### `public void Info(String message)`

Creates a INFO log entry

#### Parameters

|Param|Description|
|---|---|
|`message`|String   The log message to include|

### `private void addLog(System level, String message)`
### `public void CommitLogs()`

Commits all buffered Log entries

---
## Classes
### LogEntry
#### Constructors
##### `public LogEntry(System severity, String entry)`
---
#### Properties

##### `public level` → `System`


##### `public message` → `String`


---

---
