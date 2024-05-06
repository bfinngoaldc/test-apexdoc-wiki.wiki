

**Author** Booz Allen Hamilton

## Fields

### `public VCC_DAS_LOGGER_TAG` → `String`


---
## Methods
### `public String getTransactionId()`

Calls the Nebula Logger method of the same name.

#### Returns

|Type|Description|
|---|---|
|`String`|The `String` transaction Id|

### `public LogEntryEventBuilder debug(String message)`

Calls the Nebula Logger method of the same name. Also adds a log tag.

#### Parameters

|Param|Description|
|---|---|
|`message`|The `String` log message.|

#### Returns

|Type|Description|
|---|---|
|`LogEntryEventBuilder`|a `LogEntryEventBuilder`|

### `public LogEntryEventBuilder error(String logMessage, Object apexException)`

Calls the Nebula Logger method of the same name. Also adds a log tag. For some reason there was an error when stubbing this method when it had 'Exception' as it's second parameter type.

#### Parameters

|Param|Description|
|---|---|
|`logMessage`|The `String` message to log.|
|`apexException`|The `Exception` to log.|

### `public void saveLog()`

Calls the Nebula Logger method of the same name.

---
