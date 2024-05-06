### `public CORRELATION_ID` → `String`


### `private LOG_EVENTS` → `List<VCC_Log_Event__e>`


---
## Methods
### `public static void log(String name, VCC_LogService logType, Object obj)`
### `public static void log(String name, VCC_LogService logType, List<Object> objs)`
### `public static void log(String name, VCC_LogService logType, List<Object> objs, String correlationId)`
### `public static void log(String name, VCC_LogService logType, Exception ex)`
### `public static void log(String name, VCC_LogService logType, Exception ex, String correlationId)`
### `public static void log(String name, VCC_LogService logType, String message, String correlationId)`
### `public static void log(String name, VCC_LogService logType, String message)`
### `public static void publish()`
### `public static void insertLogs(List<VCC_Log_Event__e> logEvents)`
### `public static void insertLogs(List<VCC_Log__c> logs, fflib_ISObjectUnitOfWork uow)`
### `public static void deleteLogs(List<VCC_Log__c> logs)`
### `public static void deleteLogs(List<VCC_Log__c> logs, fflib_ISObjectUnitOfWork uow)`
### `private static String getGUID()`
---
## Enums
### VCC_LogType

---
