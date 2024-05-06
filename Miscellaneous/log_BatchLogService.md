
**Inheritance**

[log_LogService](./log_LogService.md)
 &gt; 
log_BatchLogService

## Fields

### `public CORRELATION_ID` → `String`

*Inherited*

### `public RECORD_TYPE` → `String`

*Inherited*

---
## Methods
### `public void setRecordType(String recordTypeApiName)`

*Inherited*

### `public static void log(String name, LogType logType, Object obj)`

*Inherited*

#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`obj`|required, Object to serialize into the Log message|

### `public static void log(String name, LogType logType, String recordType, Object obj)`

*Inherited*

#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`recordType`|required, Log record RecordType Name|
|`obj`|required, Object to serialize into the Log message|

### `public static void log(String name, LogType logType, List<Object> objs)`

*Inherited*

#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`objs`|required, List<Object> to serialize into the Log message|

### `public static void log(String name, LogType logType, String recordType, List<Object> objs)`

*Inherited*

#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`recordType`|required, Log record RecordType Name|
|`objs`|required, List<Object> to serialize into the Log message|

### `public static void log(String name, LogType logType, List<Object> objs, String correlationId)`

*Inherited*

#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`objs`|required, List<Object> to serialize into the Log message|
|`correlationId`|, optional, String with max length 36 characters|

### `public static void log(String name, LogType logType, String recordType, List<Object> objs, String correlationId)`

*Inherited*

#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`recordType`|required, Log record RecordType Name|
|`objs`|required, List<Object> to serialize into the Log message|
|`correlationId`|, optional, String with max length 36 characters|

### `public static void log(String name, LogType logType, Exception ex)`

*Inherited*

#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`ex`|required, Exception record to serialize into the Log message|

### `public static void log(String name, LogType logType, String recordType, Exception ex)`

*Inherited*

#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`recordType`|required, Log record RecordType Name|
|`ex`|required, Exception record to serialize into the Log message|

### `public static void log(String name, LogType logType, Exception ex, String correlationId)`

*Inherited*

#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`ex`|required, Exception record to serialize into the Log message|
|`correlationId`|, optional, String with max length 36 characters|

### `public static void log(String name, LogType logType, String recordType, Exception ex, String correlationId)`

*Inherited*

#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`recordType`|required, Log record RecordType Name|
|`ex`|required, Exception record to serialize into the Log message|
|`correlationId`|, optional, String with max length 36 characters|

### `public static void log(String name, LogType logType, String message)`

*Inherited*

### `public static void log(String name, LogType logType, String message, String correlationId)`

*Inherited*

### `public static void log(String name, LogType logType, String message, String recordType, String correlationId)`

*Inherited*

#### Parameters

|Param|Description|
|---|---|
|`name`|required, String with max length 80 characters|
|`logType`|required, LogType enum value|
|`recordType`|required, Log record RecordType Name|
|`message`|required, String with max length 131072 characters, bigger messages are cut off to fit the field size|
|`correlationId`|, optional, String with max length 36 characters|

### `public static void publish()`

*Inherited*

### `public static void insertLogs(List<log_Log_Event__e> logEvents)`

*Inherited*

#### Parameters

|Param|Description|
|---|---|
|`logEvents`|List<log_Event__e> list of Log Event records which are used to create Log records|

### `public static void insertLogs(List<log_Log__c> logs, fflib_ISObjectUnitOfWork uow)`

*Inherited*

#### Parameters

|Param|Description|
|---|---|
|`logs`|List<log_Log__c> list of Log records to insert|
|`uow`|fflib_ISObjectUnitOfWork unit of work|

### `public static void deleteLogs(List<log_Log__c> logs)`

*Inherited*

#### Parameters

|Param|Description|
|---|---|
|`logs`|List<log_Log__c> list of Log records to insert|

### `public static void deleteLogs(List<log_Log__c> logs, fflib_ISObjectUnitOfWork uow)`

*Inherited*

#### Parameters

|Param|Description|
|---|---|
|`logs`|List<log_Log__c> list of Log records to delete|
|`uow`|fflib_ISObjectUnitOfWork unit of work|

---
## Classes
### BatchInfoLog
#### Constructors
##### `public BatchInfoLog(AsyncApexJob currentJob)`
###### Parameters

|Param|Description|
|---|---|
|`currentJob`|AsyncApexJob|

---
#### Fields

##### `public batchesProcessed` → `Integer`


##### `public className` → `String`


##### `public completedAt` → `String`


##### `public createdAt` → `String`


##### `public details` → `String`


##### `public failedBatches` → `Integer`


##### `public jobId` → `String`


##### `public status` → `String`


##### `public totalBatches` → `Integer`


##### `public totalMinSpent` → `Decimal`


Total Time Spent on Batch Job in Minutes

---

### DatabaseErrorDetailLog

The class stores the Database.Error record info

#### Constructors
##### `public DatabaseErrorDetailLog(Database error)`
###### Parameters

|Param|Description|
|---|---|
|`error`|Database.Error single record|

---
#### Fields

##### `public fields` → `String`


##### `public message` → `String`


##### `public status` → `String`


---

### DatabaseErrorLog

The class stores the Database.Error records info and failed record details

#### Constructors
##### `public DatabaseErrorLog(Id recordId, List&lt;DatabaseErrorDetailLog&gt; logDetails)`
###### Parameters

|Param|Description|
|---|---|
|`recordId`|SObject record Id|
|`logDetails`|List&lt;OHRS_Service_Log.DatabaseErrorDetailLog&gt;|

---
#### Fields

##### `public logDetails` → `List&lt;DatabaseErrorDetailLog&gt;`


##### `public objectName` → `String`


##### `public recordId` → `String`


---

---
