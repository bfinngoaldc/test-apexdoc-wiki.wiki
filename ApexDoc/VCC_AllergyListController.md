### `private APPNAME` → `String`

`TESTVISIBLE` 

Static instance of the APPNAME and test visible in case we want to test the name.              Fully expect the APPNAME could be normalized into some immutable class in the future.

---
## Properties

### `private allergyRepo` → `VCR_AllergyRepo`

`TESTVISIBLE` 

---
## Methods
### `public static VTC_DataModel getVTCDataModel(String icn)`

`AURAENABLED`

LWC method for getting the allergy data model via VTC

#### Parameters

|Param|Description|
|---|---|
|`icn`|- The ICN of the patient|

#### Returns

|Type|Description|
|---|---|
|`VTC_DataModel`|VTC_DataModel - The data model for the allergy list|

#### Throws

|Exception|Description|
|---|---|
|`AuraHandledException`|- If there is an error getting the data model|

### `public static Model getModel(Id recordId)`

`AURAENABLED`
### `public static String formatDate(String unformatted)`
### `public static DateTime formatDateTime(String unformatted)`
---
## Classes
### FormattedAllergy
#### Constructors
##### `public FormattedAllergy(VCC_PatientAllergy patientAllergy)`
##### `public FormattedAllergy(VCC_PatientAllergy patientAllergy, Integer key)`
---
#### Fields

##### `public fullData` → `VCC_PatientAllergy`


---
#### Properties

##### `public causitiveAgent` → `String`

`AURAENABLED` 

##### `public chartAddedDate` → `String`

`AURAENABLED` 

##### `public comments` → `List&lt;Map&lt;String,Object&gt;&gt;`

`AURAENABLED` 

##### `public dateOfAppearance` → `DateTime`

`AURAENABLED` 

##### `public drugClassVal` → `String`

`AURAENABLED` 

##### `public facilityIdentifier` → `String`

`AURAENABLED` 

##### `public key` → `Integer`

`AURAENABLED` 

##### `public natureOfReaction` → `String`

`AURAENABLED` 

##### `public observedAllergy` → `String`

`AURAENABLED` 

##### `public severity` → `String`

`AURAENABLED` 

##### `public signsAndSymptoms` → `String`

`AURAENABLED` 

---

### Model
#### Constructors
##### `public Model(List&lt;VCC_PatientAllergy&gt; allergyList)`
---
#### Properties

##### `public isMaxRecordsError` → `Boolean`

`AURAENABLED` 

##### `public patientAllergies` → `List&lt;FormattedAllergy&gt;`

`AURAENABLED` 

---

---
