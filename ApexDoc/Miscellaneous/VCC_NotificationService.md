Currently, this is only implemented for the MPI integration VetRetrieve callout

## Fields

### `public HOURS_SINCE_LAST_EMAIL_LIMIT` → `Integer`


### `public NEBULA_EXCEPTION_TYPE_MPI_DOWN` → `String`


---
## Methods
### `public static void notifyOnRemoteSystemDown(String message)`

notifyOnRemoteSystemDown Primary method called by other code to kickoff the automated Remote System Down emails

#### Parameters

|Param|Description|
|---|---|
|`message`|the message returned from the external system|

### `public static Long getHoursSinceLastEmail(List<LogEntry__c> logEntriesToday)`

getHoursSinceLastEmail gets the hours since the last external service down email has been sent.

#### Parameters

|Param|Description|
|---|---|
|`logEntriesToday`|is the log entries that have been created today for downed External Services|

#### Returns

|Type|Description|
|---|---|
|`Long`|the hours since the last external service down email has been sent|

### `public static void createLogEntry(LogEntry__c logEntry)`

createLogEntry creates the LogEntry

#### Parameters

|Param|Description|
|---|---|
|`logEntry`|The LogEntry to create that will kick off the automated email|

---
