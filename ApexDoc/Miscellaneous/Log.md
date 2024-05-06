### `private CLASSNAME` → `String`


### `private LOG_VIA_EVENTS` → `Boolean`


### `private ORG_NAMESPACE` → `String`


### `private STACK_LINE` → `Pattern`


### `private THIS_CONTEXT` → `String`


### `private currentEvent` → `Log__e`

`TESTVISIBLE` 

---
## Methods
### `public static void debug(String message)`
### `public static void debug(String message, List<Object> values)`
### `public static void debug(String message, Id contextId)`
### `public static void debug(Id contextId)`
### `public static void debug(String message, List<Object> values, Id contextId)`
### `public static void error(String message)`
### `public static void error(String message, List<Object> values)`
### `public static void error(String message, Id contextId)`
### `public static void error(Id contextId)`
### `public static void error(String message, List<Object> values, Id contextId)`
### `public static void debugFlow(List<debugInvocable> values)`

`INVOCABLEMETHOD`
### `private static void emit(String message, List<Object> values, Id contextId, LoggingLevel level)`
### `private static List<String> cast(List<Object> values)`
### `public static String timestamp()`
### `private static void populateLocation(Log__e logEvent)`
### `private static String prettyMethod(String method)`
### `private static Boolean logViaEvents()`
---
## Classes
### debugInvocable
#### Fields

##### `public contextId` → `Id`

`INVOCABLEVARIABLE` 

##### `public message` → `string`

`INVOCABLEVARIABLE` 

---

---
