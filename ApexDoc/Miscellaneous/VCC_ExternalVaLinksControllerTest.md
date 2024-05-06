## Fields

### `public FAIL_MSG` → `String`


### `public HEALTHCLOUDFOUNDATION` → `String`


### `private PERMISSION_SET_GROUP_NAMES` → `List<String>`


### `private RECORD_TYPE_ACCOUNT` → `String`


### `private RECORD_TYPE_CASE` → `String`


### `private RECORD_TYPE_TEST` → `String`


### `public SUCCESS` → `String`


### `private USERNAME_PREFIX` → `String`


### `public VAVET_BASE_PROFILE` → `String`


---
## Methods
### `private static void setupTestData()`

`TESTSETUP`
### `private static void createAndConfigureTestUsers(List<String> permissionSetGroupNames)`
### `private static List<Id> fetchPermissionSetGroupIds(List<String> psgNames)`
### `private static List<User> createUserList(List<String> permissionSetGroupNames)`
### `private static User createUserWithPermissionsAndConfigurations(List<String> permissionSetGroupNames, Integer i)`
### `private static void applyPermissionsAndConfigurationsToUser(List<String> permissionSetGroupNames, Integer i, User testUser)`
### `private static String generateUsername(Integer i, User testUser)`
### `private static User getTestUser(Integer offset)`
### `private static Case getSingleCaseRecord()`
### `private static Account getSingleAccountRecord()`
### `private static Records performTestsAsUser(User testUser, Case caseRecord, Account accountRecord)`
### `private static String createRecordAndAssertSuccessUI(String recordType, String recordId)`
### `private static String createRecordAndAssertSuccessTask(String recordType, String recordId)`
### `private static String createRecordAndAssertExceptionUI(String recordType, String recordId)`
### `private static String createRecordAndAssertExceptionTask(String recordType, String recordId)`
### `private static void assertSuccessCase(Records records)`
### `private static void assertFailCase(Records records)`
### `private static void testGetLinksTrue()`

`ISTEST`
### `private static void testGetLinksFalse()`

`ISTEST`
### `private static void testExternalVALinks()`

`ISTEST`
### `private static void assertAllTestCases(Records records)`
### `private static void getLinksTest_CRMUser()`

`ISTEST`
### `private static void getLinksTest_NonCRMUser()`

`ISTEST`
---
## Classes
### Records
#### Fields

##### `public createdRecordOneTA` → `String`


##### `public createdRecordOneUI` → `String`


##### `public createdRecordTwoTA` → `String`


##### `public createdRecordTwoUI` → `String`


##### `public errorRecordOneNull` → `String`


##### `public errorRecordOneWrong` → `String`


##### `public errorRecordTwoNull` → `String`


##### `public errorRecordTwoWrong` → `String`


---

---
