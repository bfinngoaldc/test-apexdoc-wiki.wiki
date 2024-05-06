
VCC_AccountModuleTest


**Author** Frederick Mackmiller


**Since** Jan 10 2023

## Fields

### `public accountModule` → `VCC_AccountModule`


### `private username` → `String`


---
## Methods
### `public static void makeData()`

`TESTSETUP`

Creates test data for unit tests. This method generates a user with a specified profile and assigns a permission set. It modifies the username to include a unique identifier and sets a custom field 'MVIICN__c'. This setup is crucial for testing scenarios involving a standard VAHC VCC user.

### `public static User getTestUser()`

Retrieves a test user record from the database. It performs a SOQL query to find a user whose username starts with the specified 'username' variable. This method is typically used in unit tests to obtain a user record for testing purposes.

#### Returns

|Type|Description|
|---|---|
|`User`|User - The first User record that matches the username criteria.|

### `private static void getIcnTestHappy()`

`ISTEST`
### `private static void getIcnTestHappy2()`

`ISTEST`
### `private static void getIcnTestHappy3()`

`ISTEST`
### `private static void getIcnTestSad()`

`ISTEST`
### `private static void isRunningUsersAccountTestHappyNegative()`

`ISTEST`
### `private static void isRunningUsersAccountTestHappyPositive()`

`ISTEST`
### `private static void isRunningUsersAccountTestSadBadId()`

`ISTEST`
### `private static void isRunningUsersAccountTestSadNoAccount()`

`ISTEST`
### `private static void validateAccountIdNull()`

`ISTEST`
---
