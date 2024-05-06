
## Methods
### `public String createProcedureString(CodeSet procedureCode, String providerDuz)`

Create procedure string for DAS saveNoteAndEncounter

#### Parameters

|Param|Description|
|---|---|
|`procedureCode`||
|`providerDuz`||

#### Returns

|Type|Description|
|---|---|
|`String`|`String`|

### `public String getEncounterServiceCategory()`
### `public String createDiagnosisString(CodeSet primaryCode, CodeSet secondaryCode)`

Create diagnosis string for DAS saveNoteAndEncounter

#### Parameters

|Param|Description|
|---|---|
|`primaryCode`||
|`secondaryCode`||

#### Returns

|Type|Description|
|---|---|
|`String`|`String`|

### `public String getAndReturnEncounterStringOrReturnErrorMessage(String text)`

find the encounter string in the response or an error message

#### Parameters

|Param|Description|
|---|---|
|`text`|text that might contain the encounter string|

#### Returns

|Type|Description|
|---|---|
|`String`|`String` encounter string|

### `public String generateEncounterString(VCC_DAS_FlowGenerateEncounterString generateEncounterStringRequest)`

Generates an encounter string for writing a note to VistA that is not encounterable.

#### Parameters

|Param|Description|
|---|---|
|`generateEncounterStringRequest`|the request from `VCC_DAS_FlowGenerateEncounterString`|

#### Returns

|Type|Description|
|---|---|
|`String`|`String` the encounter string|

---
## Classes
### GenerateEncounterStringException

Exception for generateEncounterString


**Inheritance**

[VCC_DAS_Exception](./VCC_DAS_Exception.md)
 &gt; 
GenerateEncounterStringException


### GetRecordTypeApiNameException

Exception for getRecordTypeApiName


**Inheritance**

[VCC_DAS_Exception](./VCC_DAS_Exception.md)
 &gt; 
GetRecordTypeApiNameException


---
