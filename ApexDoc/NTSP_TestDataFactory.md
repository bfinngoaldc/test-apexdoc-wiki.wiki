
: Class used to as a helper for test data creation


**Author** : George Elias


**Group** : Liberty IT Solutions


**Last** modified on  : 02-16-2022


**Last** modified by  : George Elias Modifications Log Ver   Date         Author                               Modification 1.0   02-16-2022   George Elias                          Initial Version

## Fields

### `public consultTime` → `String`


consult time used in case creation

### `public consultantPersona` → `String`


test time zone used in user creation

### `public facilityId` → `String`


Facility Id used in case creation

### `public inpatient` → `String`


String to be used in any location field on NTSP case

### `public testEmail` → `String`


test email used in user creation

### `public testEncoding` → `String`


test email encoding used in user creation

### `public testLocale` → `String`


test locale used in user creation

### `public testString` → `String`


String to be used in any location where value does not matter to NTSP

### `public testTZ` → `String`


test time zone used in user creation

---
## Methods
### `public static void createTestUsers()`

Method to create users

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 02-16-2022

### `public static void createLocations()`

Method to create locations

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 02-16-2022

### `public static void createCases()`

Method to create NTSP cases

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 02-16-2022

### `public static void createPeerReviews()`

Method to create NTSP Peer Reviews

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 02-16-2022

### `public static void mockCaseCriteriaSharing(List<NTSP_Case__c> caseList, Id userId)`

Method to mimic criteria sharing rules for NTSP Case

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 02-16-2022

### `public static void mockFacilityCriteriaSharing(List<NTSP_Facility__c> facList, Id userId)`

Method to mimic criteria sharing rules for NTSP Facility

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 02-16-2022

### `public static void mockPeerReviewCriteriaSharing(Id prId, Id userId)`

Method to mimic criteria sharing rules for NTSP Peer Review

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 02-16-2022

### `public static void mockPermGroupAssignment(Id userId, Id psgId)`

Method to mimic permission set group assignments

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 04-28-2022

---
