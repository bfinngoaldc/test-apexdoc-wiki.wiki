
: Class used to test the NTSP_CaseController Apex class


**Author** : George Elias


**Group** : Liberty IT Solutions


**Last** modified on  : 02-16-2022


**Last** modified by  : George Elias Modifications Log Ver   Date         Author                               Modification 1.0   02-16-2022   George Elias                          Initial Version

## Fields

### `private consultantId` → `String`


Consultant map key

### `private creatorId` → `String`


Creator map key

### `private dateString` → `String`


Date map key

### `private errorMessage` → `String`


Message to display on failed assert

### `private facilityId` → `String`


Facility map key

---
## Methods
### `private static void makeData()`

`TESTSETUP`

Method to create test data for unit tests

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 02-16-2022

### `private static void fetchComboboxOptionsTest()`

`ISTEST`

Unit test for the fetchComboboxOptions method in the NTSP_CaseController class

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 02-16-2022

### `private static void searchCasesNurseTest()`

`ISTEST`

Unit test for the searchCases method in the NTSP_CaseController class run as the nurse persona

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 02-16-2022

### `private static void searchCasesNursePRTest()`

`ISTEST`

Unit test for the searchCases method in the NTSP_CaseController class run as the nurse peer reviewer persona

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 02-16-2022

### `private static void searchCasesConsultantTest()`

`ISTEST`

Unit test for the searchCases method in the NTSP_CaseController class run as the consultant persona

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 02-16-2022

### `private static void searchCasesConsultantPRTest()`

`ISTEST`

Unit test for the searchCases method in the NTSP_CaseController class run as the consultant peer reviewer persona

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 02-16-2022

### `private static String formatDate(Date dateField)`
---
