## Fields

### `public HEALTHCLOUDFOUNDATION` → `String`


### `private PERMISSION_SET_GROUP_NAMES` → `List<String>`


### `private TEST_CASE_SUBJECT_FAILURE` → `String`


### `private TEST_CASE_SUBJECT_SUCCESS` → `String`


### `public TEST_SEND_EMAIL_ERROR_MESSAGE` → `String`


### `private USERNAME_PREFIX` → `String`


### `public VAVET_BASE_PROFILE` → `String`


---
## Methods
### `private static void setup()`

`TESTSETUP`
### `private static void createAndConfigureTestUsers(List<String> permissionSetGroupNames)`
### `private static List<Id> fetchPermissionSetGroupIds(List<String> psgNames)`
### `private static List<User> createUserList(List<String> permissionSetGroupNames)`
### `private static User createUserWithPermissionsAndConfigurations(List<String> permissionSetGroupNames, Integer i)`
### `private static void applyPermissionsAndConfigurationsToUser(List<String> permissionSetGroupNames, Integer i, User testUser)`
### `private static String generateUsername(Integer i, User testUser)`
### `private static User getTestUser(Integer offset)`
### `private static void testVCC_EmailNotificationService()`

`ISTEST`
### `private static void testVCC_EmailNotificationService_Failure()`

`ISTEST`
---
