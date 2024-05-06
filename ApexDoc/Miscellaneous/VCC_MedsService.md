

## Methods
### `public static VCC_DivaResponse getPharmacyLog(VCC_Enum logType, VCC_PharmacyLogRQ rq)`

Calls out to DIVA and gets activity logs for an individual Rx/Med

#### Parameters

|Param|Description|
|---|---|
|`logType`|Pharmacy Log Request|
|`rq`|type of activity log to fetch from DIP|

#### Returns

|Type|Description|
|---|---|
|`VCC_DivaResponse`|String Activity Log Response|

### `public static MedRefillResponse refillMedications(Case cse, List<MedRefillRequest> medRefillRequests)`
#### Parameters

|Param|Description|
|---|---|
|`cse`||
|`medRefillRequests`||

#### Returns

|Type|Description|
|---|---|
|`MedRefillResponse`|medRefillResponse|

### `public static MedRefillResponse refillMedications(Case cse, List<MedRefillRequest> medRefillRequests, fflib_ISObjectUnitOfWork uow)`
#### Parameters

|Param|Description|
|---|---|
|`cse`||
|`medRefillRequests`||
|`uow`||

#### Returns

|Type|Description|
|---|---|
|`MedRefillResponse`|MedRefillResponse|

### `public static MedRefillResponse refillMedications(Account account, List<MedRefillRequest> medRefillRequests)`
#### Parameters

|Param|Description|
|---|---|
|`account`||
|`medRefillRequests`||

#### Returns

|Type|Description|
|---|---|
|`MedRefillResponse`|medRefillResponse|

### `public static MedRefillResponse refillMedications(Account account, List<MedRefillRequest> medRefillRequests, fflib_ISObjectUnitOfWork uow)`
#### Parameters

|Param|Description|
|---|---|
|`account`||
|`medRefillRequests`||
|`uow`||

#### Returns

|Type|Description|
|---|---|
|`MedRefillResponse`|MedRefillResponse|

### `public static MedRefillResponse refillMedications(VCC_Progress_Note__c progressNote, List<MedRefillRequest> medRefillRequests)`
#### Parameters

|Param|Description|
|---|---|
|`progressNote`||
|`medRefillRequests`||

#### Returns

|Type|Description|
|---|---|
|`MedRefillResponse`|medRefillResponse|

### `public static MedRefillResponse refillMedications(VCC_Progress_Note__c progressNote, List<MedRefillRequest> medRefillRequests, fflib_ISObjectUnitOfWork uow)`

`SUPPRESSWARNINGS`
#### Parameters

|Param|Description|
|---|---|
|`progressNote`||
|`medRefillRequests`||
|`uow`||

#### Returns

|Type|Description|
|---|---|
|`MedRefillResponse`|MedRefillResponse|

---
## Classes
### MedRefillRequest


#### Constructors
##### `public MedRefillRequest()`

`SUPPRESSWARNINGS`
---
#### Properties

##### `public facilityId` → `String`


##### `public icn` → `String`


##### `public prescriptionId` → `String`


##### `public prescriptionName` → `String`


##### `public requesterId` → `String`


---

### MedRefillResponse


#### Constructors
##### `public MedRefillResponse()`
##### `public MedRefillResponse(Boolean allSuccessful)`
###### Parameters

|Param|Description|
|---|---|
|`allSuccessful`||

##### `public MedRefillResponse(VCC_DivaClient refillMedicationRS, Case cse)`
###### Parameters

|Param|Description|
|---|---|
|`refillMedicationRS`||
|`cse`||

---
#### Properties

##### `public allSuccessful` → `Boolean`

`AURAENABLED` 

##### `public caseObject` → `Case`

`AURAENABLED` 

---

### VCC_MedsServiceException



**Inheritance**

VCC_MedsServiceException


---
