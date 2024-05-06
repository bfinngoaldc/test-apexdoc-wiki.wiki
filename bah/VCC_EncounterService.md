
EncounterService for encounterString


**Author** unknown


**Group** bah


**Last** modified on 6/15/23


**Last** modified by Raj Hoare

## Fields

### `private DAS_PRIMARY_DIAGNOSIS_TEMPLATE` → `String`


### `private DAS_SECONDARY_DIAGNOSIS_TEMPLATE` → `String`


### `private PROCEDURE_TEMPLATE` → `String`


### `private SERVICE_CATEGORY` → `String`


### `private VDIF_DIAGNOSIS_TEMPLATE` → `String`


### `private VISTA_BASE_YEAR` → `Integer`


---
## Methods
### `public static String saveNoteAndEncounter(VCC_Vdif_NoteAndEncounterParams noteAndEncounterParams, VCC_Vdif_PatientAndProviderParams patientAndProviderParams)`

: This method saves a note and an encounter.

#### Parameters

|Param|Description|
|---|---|
|`noteAndEncounterParams`|VCC_Vdif_NoteAndEncounterParams object.|
|`patientAndProviderParams`|VCC_Vdif_PatientAndProviderParams object.|

#### Returns

|Type|Description|
|---|---|
|`String`|String the result of saved note and encounter.|

### `public static String getEncounterServiceCategory()`

: This method returns the service category.

#### Returns

|Type|Description|
|---|---|
|`String`|String the service category.|

### `public static String getAndReturnEncounterStringOrReturnErrorMessage(String text)`

Made this for DAS. It's called from VCC_DAS_EncounterService

#### Parameters

|Param|Description|
|---|---|
|`text`|saveNoteAndEncounterRS.saveNoteAndEncounterTextTO.text|

#### Returns

|Type|Description|
|---|---|
|`String`|`String` the encounterString or an error message|

### `public static String createProcedureString(CodeSet procedureCode, String providerDuz)`

: This method creates a procedure string.

#### Parameters

|Param|Description|
|---|---|
|`procedureCode`|CodeSet for the procedure.|
|`providerDuz`|String containing the provider Duz.|

#### Returns

|Type|Description|
|---|---|
|`String`|String the procedure string.|

### `public static String createDiagnosisString(CodeSet primaryCode, CodeSet secondaryCode)`

Create diagnosis String

#### Parameters

|Param|Description|
|---|---|
|`primaryCode`||
|`secondaryCode`||

#### Returns

|Type|Description|
|---|---|
|`String`|creates creatediagnosisString|

### `public static String createDiagnosisString(CodeSet primaryCode, CodeSet secondaryCode, DiagnosisTemplateType templateType)`

: This method creates a diagnosis string.

#### Parameters

|Param|Description|
|---|---|
|`primaryCode`|CodeSet for the primary diagnosis.|
|`secondaryCode`|CodeSet for the secondary diagnosis.|
|`templateType`|DiagnosisTemplateType for the template type.|

#### Returns

|Type|Description|
|---|---|
|`String`|String the created diagnosis string.|

### `public static String findEncounterString(String text)`

: This method is used to find an encounter string.

#### Parameters

|Param|Description|
|---|---|
|`text`|String containing the text to find in.|

#### Returns

|Type|Description|
|---|---|
|`String`|String the found encounter string.|

### `public static String generateEncounterString(Integer locationIEN)`

: This method generates an encounter string.

#### Parameters

|Param|Description|
|---|---|
|`locationIEN`|Integer for location IEN.|

#### Returns

|Type|Description|
|---|---|
|`String`|String the generated encounter string.|

---
## Enums
### DiagnosisTemplateType

---
## Classes
### Diagnosis

: This inner class is for diagnosis check.


**Author** : Unknown


**Last** modified: Unknown


**Last** modified by: Unknown


**Group** bah

#### Constructors
##### `public Diagnosis()`

Diagnosis

##### `public Diagnosis(CodeSet diagnosisCode, Boolean isPrimary)`

is the constructor for the Diagnosis class.

###### Parameters

|Param|Description|
|---|---|
|`diagnosisCode`|A CodeSet that represents the diagnosis code. This code identifies a specific medical condition.|
|`isPrimary`|A Boolean value that shows whether this diagnosis is the primary one. If true, this diagnosis is considered as the main diagnosis.|

##### `public Diagnosis(CodeSet diagnosisCode, Boolean isPrimary, DiagnosisTemplateType templateType)`

Constructor for Diagnosis Class with DiagnosisTemplateType Object. This constructor initialises the required properties of the Diagnosis object.

###### Parameters

|Param|Description|
|---|---|
|`diagnosisCode`|CodeSet - The diagnosis code identifier.|
|`isPrimary`|Boolean - Indicates whether the diagnosis is primary or not.|
|`templateType`|DiagnosisTemplateType - The type of template for diagnosis.|

---
#### Fields

##### `private templateType` → `DiagnosisTemplateType`


---
#### Properties

##### `public diagnosisCode` → `CodeSet`


##### `public isPrimary` → `Boolean`


---
#### Methods
##### `public Boolean isValid()`

: Validates the diagnosis code according to the business rules.

###### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean indicating if the diagnosis code is valid.|

##### `public override String toString()`

overrides toString

###### Returns

|Type|Description|
|---|---|
|`String`|toString|

---

### EncounterServiceException

EncounterServiceException error handling


**Inheritance**

EncounterServiceException


**Author** unknown


**Group** bah


**Last** modified on unknown


**Last** modified by unknown


### Procedure

Procedure Class


**Author** unknown


**Group** bah


**Last** modified on unknown


**Last** modified by unknown

#### Constructors
##### `public Procedure()`

Procedure nebula logger

##### `public Procedure(CodeSet procedureCode, String providerDuz)`

Constructor for the Procedure class

###### Parameters

|Param|Description|
|---|---|
|`procedureCode`|the procedure code for this procedure.|
|`providerDuz`|the unique identifier for the provider.|

---
#### Properties

##### `public procedureCode` → `CodeSet`


##### `public providerDuz` → `String`


---
#### Methods
##### `public Boolean isValid()`

Procedure Code validation

###### Returns

|Type|Description|
|---|---|
|`Boolean`|isValid|

##### `public override String toString()`

overrides toString

###### Returns

|Type|Description|
|---|---|
|`String`|toString|

---

---
