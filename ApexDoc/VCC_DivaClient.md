

## Constructors
### `public VCC_DivaClient()`

`SUPPRESSWARNINGS`
---
## Fields

### `private NAMED_CREDENTIAL` → `String`

`TESTVISIBLE` 

### `private bypassCallout` → `Boolean`

`TESTVISIBLE` 

### `public rqBody` → `refillMedicationsRQ`


---
## Methods
### `private ResponseJSON refillMedication(RefillRequest refillRequest)`
### `public RefillMedicationsRS refillMedications(RefillMedicationsRQ refillMedicationsRQ)`
#### Parameters

|Param|Description|
|---|---|
|`refillMedicationsRQ`||

#### Returns

|Type|Description|
|---|---|
|`RefillMedicationsRS`|RefillMedicationsRS|

### `public VCC_ActivityLogRS getActivityLog(VCC_PharmacyLogRQ rq)`

Gets the Activity Log of a med

#### Parameters

|Param|Description|
|---|---|
|`rq`|Activity Log Request|

#### Returns

|Type|Description|
|---|---|
|`VCC_ActivityLogRS`|VCC_ActivityLogRS|

### `public VCC_RefillLogRS getRefillLog(VCC_PharmacyLogRQ rq)`

Gets the Activity Log of a med

#### Parameters

|Param|Description|
|---|---|
|`rq`|Activity Log Request|

#### Returns

|Type|Description|
|---|---|
|`VCC_RefillLogRS`|VCC_RefillLogRS|

### `public VCC_LabelLogRS getLabelLog(VCC_PharmacyLogRQ rq)`
#### Parameters

|Param|Description|
|---|---|
|`rq`||

#### Returns

|Type|Description|
|---|---|
|`VCC_LabelLogRS`|VCC_LabelLogRS|

### `public VCC_ErxLogRS getERXLog(VCC_PharmacyLogRQ rq)`
#### Parameters

|Param|Description|
|---|---|
|`rq`||

#### Returns

|Type|Description|
|---|---|
|`VCC_ErxLogRS`|VCC_ErxLogRS|

### `public VCC_CmopLogRS getCMOPLog(VCC_PharmacyLogRQ rq)`
#### Parameters

|Param|Description|
|---|---|
|`rq`||

#### Returns

|Type|Description|
|---|---|
|`VCC_CmopLogRS`|VCC_CmopLogRS|

### `public VCC_CopayLogRS getCopayLog(VCC_PharmacyLogRQ rq)`
#### Parameters

|Param|Description|
|---|---|
|`rq`||

#### Returns

|Type|Description|
|---|---|
|`VCC_CopayLogRS`|VCC_CopayLogRS|

### `public VCC_EcmeLogRS getECMELog(VCC_PharmacyLogRQ rq)`
#### Parameters

|Param|Description|
|---|---|
|`rq`||

#### Returns

|Type|Description|
|---|---|
|`VCC_EcmeLogRS`|VCC_EcmeLogRS|

### `public VCC_PartialsLogRS getPartialsLog(VCC_PharmacyLogRQ rq)`
#### Parameters

|Param|Description|
|---|---|
|`rq`||

#### Returns

|Type|Description|
|---|---|
|`VCC_PartialsLogRS`|VCC_PartialsLogRS|

### `public VCC_CmopLotExpLogRS getCMOPLotExpLog(VCC_PharmacyLogRQ rq)`
#### Parameters

|Param|Description|
|---|---|
|`rq`||

#### Returns

|Type|Description|
|---|---|
|`VCC_CmopLotExpLogRS`|VCC_CmopLotExpLogRS|

### `public static HttpResponse callDiva(VCC_DivaRequest rq, String serviceName)`

`TESTVISIBLE`

Callout to DIVA remote service

#### Parameters

|Param|Description|
|---|---|
|`rq`|Request|
|`serviceName`|Name of vccEndpoint Custom MD record for endpoint utility|

#### Returns

|Type|Description|
|---|---|
|`HttpResponse`|`HTTP` Response|

#### Throws

|Exception|Description|
|---|---|
|`'`|VCC_DivaClientException'|

### `private static VCC_Enum handleStatusCode(Integer statusCode)`
---
## Classes
### Metadata
#### Fields

##### `public timezone` → `String`


---

### RefillMedicationsRQ


#### Constructors
##### `public RefillMedicationsRQ()`
##### `public RefillMedicationsRQ(List&lt;RefillRequest&gt; refillRequests)`
###### Parameters

|Param|Description|
|---|---|
|`refillRequests`||

##### `public RefillMedicationsRQ(List&lt;VCC_MedsService.MedRefillRequest&gt; medRefillRequests)`
###### Parameters

|Param|Description|
|---|---|
|`medRefillRequests`||

---
#### Properties

##### `public refillRequests` → `List&lt;RefillRequest&gt;`


---

### RefillMedicationsRS


#### Constructors
##### `public RefillMedicationsRS()`
---
#### Properties

##### `public allSuccessful` → `Boolean`


##### `public responseJSON` → `List&lt;ResponseJSON&gt;`


---

### RefillRequest

`SUPPRESSWARNINGS`
#### Constructors
##### `public RefillRequest(String facilityId, String prescriptionId, String icn, String requesterId)`

`SUPPRESSWARNINGS`
##### `public RefillRequest(VCC_MedsService medRefillRequest)`
---
#### Properties

##### `public facilityId` → `String`


##### `public icn` → `String`


##### `public prescriptionId` → `String`


##### `public requesterId` → `String`


---

### Response
#### Fields

##### `public bodies` → `List&lt;String&gt;`


##### `public header` → `String`


---

### ResponseJSON


#### Constructors
##### `public ResponseJSON()`
---
#### Fields

##### `public results` → `List&lt;Result&gt;`


##### `public status` → `String`


---
#### Properties

##### `public message` → `String`


##### `public prescriptionId` → `String`


##### `public success` → `Boolean`


---

### Result
#### Fields

##### `public error` → `String`


##### `public metadata` → `Metadata`


##### `public response` → `Response`


##### `public vista` → `String`


---

### VCC_DivaBadRequestException



**Inheritance**

VCC_DivaBadRequestException


### VCC_DivaClientException



**Inheritance**

VCC_DivaClientException


### VCC_DivaRemoteInternalException



**Inheritance**

VCC_DivaRemoteInternalException


---
