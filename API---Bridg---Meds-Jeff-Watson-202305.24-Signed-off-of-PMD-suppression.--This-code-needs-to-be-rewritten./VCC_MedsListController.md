
This class performs operations for vccMedicationList and related components


**Author** Booz Allen Hamilton


**Group** API - Bridg - Meds Jeff Watson 2023.05.24 Signed off of PMD suppression.  This code needs to be rewritten.

## Fields

### `private MVI_ID_ERROR` → `String`

`TESTVISIBLE` 

### `private throwException` → `Boolean`

`TESTVISIBLE` 

---
## Methods
### `public static Account getPatientasSFRecord(String icn)`

`AURAENABLED`
### `public static VCC_VISTAModel fetchDemographicsByVista(Map<String,String> params)`

`AURAENABLED`
### `public static string getFacilityIens(Map<String,String> params)`

`AURAENABLED`

Fetches IEN number from MPI for correct fetchDemographicsByVista return.

#### Parameters

|Param|Description|
|---|---|
|`map`|<string, string> (icnNumber, facilityId)|

#### Returns

|Type|Description|
|---|---|
|`string`|String|

### `public static VCC_DivaResponse fetchPharmacyLog(String logType, Map<String,Object> jsObject)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`logType`|which activity log to fetch|
|`jsObject`|javascript object with the request payload|

#### Returns

|Type|Description|
|---|---|
|`VCC_DivaResponse`|`String`|

### `public static String fetchMedsData(String recordId, Boolean isDebugMode)`

`AURAENABLED`

Fetches Medication data.

#### Parameters

|Param|Description|
|---|---|
|`recordId`||
|`isDebugMode`||

#### Returns

|Type|Description|
|---|---|
|`String`|String|

### `private static Map<String,String> doMedsApiCallout(String mviId)`

`TESTVISIBLE`

Takes the MVI/MPI ID of an individual, and performs a callout to the Meds API (Named Credential: VCC_Meds_API).

#### Parameters

|Param|Description|
|---|---|
|`mviId`||

#### Returns

|Type|Description|
|---|---|
|`Map<String,String>`|Map<String, String>|

### `public static MedsWrapper getMedsWithParams(string icn, string startDate)`

`AURAENABLED`

Generates bridge request and callout to get meds list

#### Parameters

|Param|Description|
|---|---|
|`ICN`|string patient ICN Number|
|`startDate`|string Medication StartDate formatted  yyyy-mm-dd|

#### Returns

|Type|Description|
|---|---|
|`MedsWrapper`|MedsWrapper|

### `public static User getRequesterName(Id userId)`

`AURAENABLED`
### `public static Case getCaseInfo(String recordId)`

`AURAENABLED`
### `public static Account getAccountInfo(String caseId)`

`AURAENABLED`
### `public static VCC_Progress_Note__c getProgressNoteInfo(String recordId)`

`AURAENABLED`
### `public static VCC_MedsService handleRefillRequest(ObjectInfo objectInfo, RequestData requestData)`

`AURAENABLED`
### `public static Map<String,VCC_Workstream_Settings__mdt> getWorkstreamSettings()`

`AURAENABLED`
---
## Classes
### FormattedMed
#### Constructors
##### `public FormattedMed(VCC_BridgMedsResponseParser med)`
---
#### Fields

##### `public fullData` → `VCC_BridgMedsResponseParser`

`AURAENABLED` 

---
#### Properties

##### `public dosesDoseDosage` → `String`

`AURAENABLED` 

##### `public drugName` → `String`

`AURAENABLED` 

##### `public expiresValue` → `String`

`AURAENABLED` 

##### `public expriesValueMonth` → `String`

`AURAENABLED` 

##### `public fillsReleaseDate` → `String`

`AURAENABLED` 

##### `public fillsReleaseDateMonth` → `String`

`AURAENABLED` 

##### `public fillsRemainingValue` → `Integer`

`AURAENABLED` 

##### `public id` → `String`

`AURAENABLED` 

##### `public lastFilledValue` → `String`

`AURAENABLED` 

##### `public lastFilledValueMonth` → `String`

`AURAENABLED` 

##### `public orderingProviderName` → `String`

`AURAENABLED` 

##### `public prescriptionValue` → `String`

`AURAENABLED` 

##### `public quantityValue` → `Double`

`AURAENABLED` 

##### `public routingValue` → `String`

`AURAENABLED` 

##### `public sig` → `String`

`AURAENABLED` 

##### `public startValue` → `String`

`AURAENABLED` 

##### `public startValueMonth` → `String`

`AURAENABLED` 

##### `public vaStatusValue` → `String`

`AURAENABLED` 

---

### MedsRetrievalException

**Inheritance**

MedsRetrievalException


### MedsWrapper
#### Constructors
##### `public MedsWrapper(String medsResponse, List&lt;String&gt; errors, VCC_BridgMedsResponseParser v1)`
---
#### Fields

##### `public errors` → `List&lt;String&gt;`

`AURAENABLED` 

##### `public isMaxRecordsError` → `Boolean`

`AURAENABLED` 

##### `public medsResponse` → `String`

`AURAENABLED` 

##### `public v1` → `VCC_BridgMedsResponseParser`

`AURAENABLED` 

---

### ObjectInfo
#### Properties

##### `public id` → `Id`

`AURAENABLED` 

##### `public sObjectType` → `String`

`AURAENABLED` 

---

### RequestData
#### Properties

##### `public requestJSON` → `String`

`AURAENABLED` 

---

### VCC_MedsListCtrlException

**Inheritance**

VCC_MedsListCtrlException


---
