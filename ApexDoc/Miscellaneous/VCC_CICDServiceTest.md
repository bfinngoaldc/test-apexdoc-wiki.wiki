
Class Description


**Author** barne


**Version** 1.0.0

## Fields

### `private THIS_SOBJECTS` → `List<SObjectType>`


---
## Methods
### `private static void setup()`

`TESTSETUP`
### `private static void regressionTest()`

`ISTEST`
### `private static void badRequest()`

`ISTEST`
### `private static void team1ImportTest()`

`ISTEST`
### `private static void team2ImportTest()`

`ISTEST`
### `private static void team3ImportTest()`

`ISTEST`
### `private static void team4ImportTest()`

`ISTEST`
### `private static void tedDevTest()`

`ISTEST`
### `private static void uatTest()`

`ISTEST`
### `private static User insertUser(String profileName)`
### `private static void assignPermissionSetByName(User user, String permissionSetName)`
### `private static Boolean hasPermissionSet(User user, String permissionSetName)`
### `private static List<PermissionSet> getPermissionSetsFromGroup(String permSetGroupAPIName)`
### `private static void addPermSetGroupToUser(String permSetGroupAPIName, User u)`

Adds permission sets in a permission set group to the specified user.

#### Parameters

|Param|Description|
|---|---|
|`permSetGroupAPIName`|API name of permission set group.|
|`u`|User to assign group to.|

---
