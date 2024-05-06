

**Author** Patrick Skamarak

## Fields

### `private CUSTOM_PERM_ACCESS_ALL` → `String`

`TESTVISIBLE` 

### `private CUSTOM_PERM_TEMPLATE` → `String`

`TESTVISIBLE` 

### `private INSUFFICIENT_PERMS_MESSAGE_TEMPLATE` → `String`

`TESTVISIBLE` 

---
## Methods
### `public static Object callMethod(String className, String method, Map<String,Object> params)`

`AURAENABLED`
### `public static System callMethodContinuation(String className, String method, Map<String,Object> params)`

`AURAENABLED`
### `public static Object handleContinuation(List<String> labels, Object state)`

`AURAENABLED`
### `public static Boolean isValidClass(String className)`

`AURAENABLED`

A valid className is: - a non-empty string - one whose className length does not exceed (80 - CUSTOM_PERM_TEMPLATE.length()) - one that returns a non-null from Type.forName - one whose type can be cast as VCC_LightningComponentController

### `private static String formatClassName(String className)`

`TESTVISIBLE`
### `private static Boolean hasBypassPermission()`

`TESTVISIBLE`
### `private static String constructPermissionName(String template, String className)`

`TESTVISIBLE`
### `private static void checkPermission(String apexClass, Boolean iDontCareIfItIsATestRunThisAnyways)`

`TESTVISIBLE`
### `private static void checkPermission(String apexClass)`

`TESTVISIBLE`
### `public static Boolean isFromThisContext(Object obj)`
---
## Classes
### Context

`TESTVISIBLE`
#### Methods
##### `public Type getType()`
---

### Continuation
#### Constructors
##### `public Continuation()`
---
#### Fields

##### `public continuationMethod` → `String`


##### `public httpRequests` → `List&lt;HttpRequest&gt;`


##### `public state` → `Object`


##### `public timeout` → `Integer`


---

### InsufficientAccessException

**Inheritance**

InsufficientAccessException


---
