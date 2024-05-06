## Fields

### `private testMviId` → `String`


---
## Methods
### `private static void makeData()`

`TESTSETUP`
### `public static User getTestUser()`

create a test user for running tests

#### Returns

|Type|Description|
|---|---|
|`User`|A test user|

### `private static void testGetWorkstreamSettings()`

`ISTEST`
### `private static void testRefillRequest()`

`ISTEST`
### `private static void unitNegativetRefillRequestTest()`

`ISTEST`
### `private static void testFetchMedsDataSuccess()`

`ISTEST`
### `private static void testFetchMedsDataMviError()`

`ISTEST`
### `private static void testFetchMedsDataServerError()`

`ISTEST`
### `private static void testCalloutSuccess()`

`ISTEST`
### `private static void testCalloutError()`

`ISTEST`
### `private static void unitGetMedsWithParamsPositiveTest()`

`ISTEST`
### `private static void unitGetMedsWithParamsWithNegativeTest()`

`ISTEST`
### `private static void getRequesterNameTest()`

`ISTEST`
### `private static void getCaseInfoTest()`

`ISTEST`
### `private static void getAccountInfoTest()`

`ISTEST`
### `private static void unitPositivegetProgressNoteInfoTest()`

`ISTEST`
### `private static void unitNegativegetProgressNoteInfoTest()`

`ISTEST`
### `private static void fetchPharmacyLog()`

`SUPPRESSWARNINGS`

`ISTEST`
### `private static void unitGetPatientAsSFRecordPositiveTest()`

`ISTEST`
### `private static void unitGetPatientAsSFRecordNegativeTest()`

`ISTEST`
### `private static void unitfetchDemographicsByVistaPostiveTest()`

`ISTEST`
### `private static void unitfetchDemographicsByVistaNegativeTest()`

`ISTEST`
### `private static void unitgetFacilityIensPositive()`

`ISTEST`
### `private static void unitgetFacilityIensNegative()`

`ISTEST`
### `private static void testReleaseDateFormat()`

`ISTEST`
---
## Classes
### VCC_FacilityIenCalloutMock

HTTP Mock class for getFacilityIen tests


**Implemented types**

[HttpCalloutMock](HttpCalloutMock)

#### Fields

##### `public resCode` → `Integer`


---
#### Methods
##### `public HTTPResponse respond(HTTPRequest req)`

Response method for mock class

###### Parameters

|Param|Description|
|---|---|
|`httprequest`|req|

###### Returns

|Type|Description|
|---|---|
|`HTTPResponse`|result value or error|

---

---
