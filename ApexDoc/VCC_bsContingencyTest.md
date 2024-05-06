
Test class for VCC_bsContingency


**See** [VCC_bsContingency](./VCC_bsContingency.md)

## Fields

### `private DIVISION` → `String`


### `private USERNAMEPREFIX` → `String`


---
## Methods
### `private static void testBSDataSetup()`

`TESTSETUP`

TestSetup for VCC_bsContingencyTest. Creates a Sys Admin Test User and two Bucher+Suter servers (VA Health Connect's telephony solution) then assigns the running user to the first server. The following tests will ensure that the user can be switched from being assigned to either server.

### `public static User getTestUser()`

Method to get the running user for the test

#### Returns

|Type|Description|
|---|---|
|`User`|`User`|

### `private static void testBucherSuterServerBasedOnOldProdServer()`

`ISTEST`

Test method that ensures that the running user can be switched from one server to the other based on their assignment to the old server Id

### `private static void testBucherSuterServerBasedOnDivision()`

`ISTEST`

Test Method that ensures that the user can be switched back to the original server. Processes the change based on the Division field on the user by including Division in the Inputs

### `private static void testBucherSuterServerException()`

`ISTEST`

Test Method that ensures that an exception is thrown when a server Id is excluded.

---
