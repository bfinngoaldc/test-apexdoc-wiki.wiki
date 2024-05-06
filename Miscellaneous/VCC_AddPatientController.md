
## Fields

### `private addPatientModule` → `VCC_AddPatientModule`

`TESTVISIBLE` 

---
## Methods
### `public static VCC_Result searchMpi(Map<String,Object> params)`

`AURAENABLED`

Called from vccAddPatientController to search MPI for a veteran record.

#### Parameters

|Param|Description|
|---|---|
|`params`|A JavaScript object.|

#### Returns

|Type|Description|
|---|---|
|`VCC_Result`|SearchMpiResponse|

### `public static VCC_Result searchCrm(Map<String,Object> params)`

`AURAENABLED`

Called from vccAddPatientController to search Salesforce for a veteran record.

#### Parameters

|Param|Description|
|---|---|
|`params`|A JavaScript object.|

#### Returns

|Type|Description|
|---|---|
|`VCC_Result`|SearchCrmResponse|

### `public static VCC_Result addVeteran(Map<String,Object> params)`

`AURAENABLED`

Called from vccAddPatientController to add a veteran to CRM

#### Parameters

|Param|Description|
|---|---|
|`params`|A JavaScript object.|

#### Returns

|Type|Description|
|---|---|
|`VCC_Result`|AddVeteranResponse|

---
## Classes
### AddVeteranResponse

This class is the response shape for it's associated AuraEnabled method.

#### Constructors
##### `public AddVeteranResponse(VCC_AddPatientModule addVeteranResult)`
---
#### Fields

##### `public accountId` → `Id`

`AURAENABLED` 

##### `public patientExists` → `Boolean`

`AURAENABLED` 

---

### ControllerError
#### Constructors
##### `public ControllerError(Exception e)`
---
#### Properties

##### `public message` → `String`

`AURAENABLED` 

##### `public type` → `String`

`AURAENABLED` 

---

### SearchCrmResponse

This class is the response shape for it's associated AuraEnabled method.

#### Constructors
##### `public SearchCrmResponse(VCC_AddPatientModule searchCrmResult)`
---
#### Fields

##### `public accountList` → `List&lt;Account&gt;`

`AURAENABLED` 

---

### SearchMpiResponse

This class is the response shape for it's associated AuraEnabled method.

#### Constructors
##### `public SearchMpiResponse(MPIDynamicPersonSearchController responseWrap)`
---
#### Fields

##### `public allData` → `List&lt;Object&gt;`

`AURAENABLED` 

---
#### Methods
##### `private void filterAndConsume(List&lt;Object&gt; allData)`

Loops through responseWrap.allData and filters it. Only those who don't meet filter critera are added to this.allData.

###### Parameters

|Param|Description|
|---|---|
|`allData`|responseWrap.allData|

##### `private Boolean meetsFilterCriteria(Map&lt;String,Object&gt; searchResult)`

Determines if a MPI search result meets the filter criteria

###### Parameters

|Param|Description|
|---|---|
|`searchResult`|The MPI search result|

###### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean true if the searchResult meets the criteria (and should be filtered out), false otherwise.|

---

---
