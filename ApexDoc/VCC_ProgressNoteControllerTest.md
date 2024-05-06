
`ISTEST`



**Author** 


**Since** 


**Group** Test Classes


**See** [VCC_ProgressNoteController](../Object---VCC_Progress_Note__c/VCC_ProgressNoteController.md)

## Fields

### `public CASEDESCRIBE` → `Schema`


### `public USERNAMEPREFIX` → `String`


---
## Methods
### `private static void makeData()`

`TESTSETUP`
### `public static User getTestUser()`

Method to get the running user for the test

#### Returns

|Type|Description|
|---|---|
|`User`|`User`|

### `private static void mockSSOTestRN()`

`SUPPRESSWARNINGS`

`ISTEST`
### `private static void mockSSOTestBaseProfile()`

`SUPPRESSWARNINGS`

`ISTEST`
### `private static void preventProgressNoteDeleteDirectTest()`

`SUPPRESSWARNINGS`

`ISTEST`
### `private static void preventProgressNoteDeleteTest()`

`SUPPRESSWARNINGS`

`ISTEST`
### `private static void unsignedProgressNotesOnCaseTest()`

`SUPPRESSWARNINGS`

`ISTEST`
### `public static void generateEncounterStringTest()`

`SUPPRESSWARNINGS`

`ISTEST`
### `public static void signNoteHappyPathTest()`

`ISTEST`

This test method is used to execute each of the actions an RN user performs when writing/signing a progress note. Expected outcome is a successful signing of a progress note.

### `public static void addSignersTest()`

`SUPPRESSWARNINGS`

`ISTEST`
### `public static void mockSSOTest()`

`SUPPRESSWARNINGS`

`ISTEST`
### `public static void getRecordTypeIdTest()`

`SUPPRESSWARNINGS`

`ISTEST`
### `public static void getCallTrackingListTest()`

`SUPPRESSWARNINGS`

`ISTEST`
### `private static void createSignersTest()`

`SUPPRESSWARNINGS`

`ISTEST`
### `private static void unitBadActionNameTest()`

`ISTEST`

This test method tests the else condition of the switch statment in the VCC_ProgressNoteController.progressNoteAction method. The expected result is an exception stating that the actionName provided does not exist.

---
