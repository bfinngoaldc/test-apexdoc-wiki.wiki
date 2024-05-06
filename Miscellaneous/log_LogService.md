## Fields

### `public CORRELATION_ID` → `String`


### `private LOG_EVENTS` → `List<log_Log_Event__e>`

`TESTVISIBLE` 

### `private MAX_MSG_SIZE` → `Integer`

`TESTVISIBLE` 

### `private MAX_SIZE_MSG` → `String`

`TESTVISIBLE` 

### `public RECORD_TYPE` → `String`


---
## Methods
### `public void setRecordType(String recordTypeApiName)`
### `public static void log(String name, LogType logType, Object obj)`
#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`obj`|required, Object to serialize into the Log message|

### `public static void log(String name, LogType logType, String recordType, Object obj)`
#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`recordType`|required, Log record RecordType Name|
|`obj`|required, Object to serialize into the Log message|

### `public static void log(String name, LogType logType, List<Object> objs)`
#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`objs`|required, List<Object> to serialize into the Log message|

### `public static void log(String name, LogType logType, String recordType, List<Object> objs)`
#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`recordType`|required, Log record RecordType Name|
|`objs`|required, List<Object> to serialize into the Log message|

### `public static void log(String name, LogType logType, List<Object> objs, String correlationId)`
#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`objs`|required, List<Object> to serialize into the Log message|
|`correlationId`|, optional, String with max length 36 characters|

### `public static void log(String name, LogType logType, String recordType, List<Object> objs, String correlationId)`
#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`recordType`|required, Log record RecordType Name|
|`objs`|required, List<Object> to serialize into the Log message|
|`correlationId`|, optional, String with max length 36 characters|

### `public static void log(String name, LogType logType, Exception ex)`
#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`ex`|required, Exception record to serialize into the Log message|

### `public static void log(String name, LogType logType, String recordType, Exception ex)`
#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`recordType`|required, Log record RecordType Name|
|`ex`|required, Exception record to serialize into the Log message|

### `public static void log(String name, LogType logType, Exception ex, String correlationId)`
#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`ex`|required, Exception record to serialize into the Log message|
|`correlationId`|, optional, String with max length 36 characters|

### `public static void log(String name, LogType logType, String recordType, Exception ex, String correlationId)`
#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`recordType`|required, Log record RecordType Name|
|`ex`|required, Exception record to serialize into the Log message|
|`correlationId`|, optional, String with max length 36 characters|

### `public static void log(String name, LogType logType, String message)`
### `public static void log(String name, LogType logType, String message, String correlationId)`
### `public static void log(String name, LogType logType, String message, String recordType, String correlationId)`
#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`recordType`|required, Log record RecordType Name|
|`message`|required, String with max length 131072 characters, bigger messages are cut off to fit the field size|
|`correlationId`|, optional, String with max length 36 characters|

### `public static void publish()`
### `public static void insertLogs(List<log_Log_Event__e> logEvents)`
#### Parameters

|Param|Description|
|---|---|
|`logEvents`|List<log_Event__e> list of Log Event records which are used to create Log records|

### `public static void insertLogs(List<log_Log__c> logs, fflib_ISObjectUnitOfWork uow)`
#### Parameters

|Param|Description|
|---|---|
|`logs`|List<log_Log__c> list of Log records to insert|
|`uow`|fflib_ISObjectUnitOfWork unit of work|

### `public static void deleteLogs(List<log_Log__c> logs)`
#### Parameters

|Param|Description|
|---|---|
|`logs`|List<log_Log__c> list of Log records to insert|

### `public static void deleteLogs(List<log_Log__c> logs, fflib_ISObjectUnitOfWork uow)`
#### Parameters

|Param|Description|
|---|---|
|`logs`|List<log_Log__c> list of Log records to delete|
|`uow`|fflib_ISObjectUnitOfWork unit of work|

### `private static String messageCheck(String message)`

`TESTVISIBLE`
#### Parameters

|Param|Description|
|---|---|
|`message`|String, Log record message|

### `private static String getGUID()`
---
## Enums
### LogType

---
