
## Methods
### `public VCC_DAS_GetAdditionalSignersRS getAdditionalSigners(VCC_DAS_GetAdditionalSignersRQ getAdditionalSignersRq, Id recordId)`

calls DAS createAddendum

#### Parameters

|Param|Description|
|---|---|
|`createAddendumRq`|A `VCC_DAS_GetAdditionalSignersRQ` which is serialized into the HttpRequest body.|

#### Returns

|Type|Description|
|---|---|
|`VCC_DAS_GetAdditionalSignersRS`|A `VCC_DAS_GetAdditionalSignersRS` which is the HttpResponse body through JSON.deserialize|

### `public VCC_DAS_CreateAddendumRS createAddendum(VCC_DAS_CreateAddendumRQ createAddendumRq, Id recordId)`

calls DAS createAddendum

#### Parameters

|Param|Description|
|---|---|
|`createAddendumRq`|A `VCC_DAS_CreateAddendumRQ` which is serialized into the HttpRequest body.|

#### Returns

|Type|Description|
|---|---|
|`VCC_DAS_CreateAddendumRS`|A `VCC_DAS_CreateAddendumRS` which is the HttpResponse body through JSON.deserialize|

### `public VCC_DAS_IsValidEsigRS isValidEsig(VCC_DAS_IsValidEsigRQ isValidEsigRq, Id recordId)`

calls DAS isValidEsig

#### Parameters

|Param|Description|
|---|---|
|`isValidEsigRq`|A `VCC_DAS_IsValidEsigRQ` which is then serialized into the HttpRequest body.|

#### Returns

|Type|Description|
|---|---|
|`VCC_DAS_IsValidEsigRS`|A `VCC_DAS_IsValidEsigRS` which is the HttpResponse body through JSON.deserialize|

### `public VCC_DAS_SaveNoteAndEncounterRS saveNoteAndEncounter(VCC_DAS_SaveNoteAndEncounterRQ saveNoteAndEncounterRq, Id recordId)`

calls DAS saveNoteAndEncounterRq

#### Parameters

|Param|Description|
|---|---|
|`saveNoteAndEncounterRq`|A `VCC_DAS_SaveNoteAndEncounterRQ` which is then serialized into the HttpRequest body.|

#### Returns

|Type|Description|
|---|---|
|`VCC_DAS_SaveNoteAndEncounterRS`|A `VCC_DAS_SaveNoteAndEncounterRS` which is the HttpResponse body through JSON.deserialize|

### `public VCC_DAS_SignNoteRS signNote(VCC_DAS_SignNoteRQ signNoteRq, Id recordId)`

calls DAS signNote

#### Parameters

|Param|Description|
|---|---|
|`signNoteRq`|A `VCC_DAS_SignNoteRQ` which is then serialized into the HttpRequest body.|

#### Returns

|Type|Description|
|---|---|
|`VCC_DAS_SignNoteRS`|A `VCC_DAS_SignNoteRS` which is the HttpResponse body through JSON.deserialize|

### `public VCC_DAS_WriteNoteRS writeNote(VCC_DAS_WriteNoteRQ writeNoteRq, Id recordId)`

calls DAS writeNote

#### Parameters

|Param|Description|
|---|---|
|`isValidEsig`|A `VCC_DAS_WriteNoteRQ` which is then serialized into the HttpRequest body.|

#### Returns

|Type|Description|
|---|---|
|`VCC_DAS_WriteNoteRS`|A `VCC_DAS_WriteNoteRS` which is the HttpResponse body through JSON.deserialize|

### `public List<VCC_DAS_SelectPatientRS> selectPatient(VCC_DAS_SelectPatientRQ selectPatientRq, Id recordId)`

calls DAS selectPatient

#### Parameters

|Param|Description|
|---|---|
|`isValidEsig`|A `VCC_DAS_SelectPatientRQ` which is then serialized into the HttpRequest body.|

#### Returns

|Type|Description|
|---|---|
|`List<VCC_DAS_SelectPatientRS>`|A `VCC_DAS_SelectPatientRS` which is the HttpResponse body through JSON.deserialize|

---
## Classes
### ApiServiceException

**Inheritance**

[VCC_DAS_Exception](./VCC_DAS_Exception.md)
 &gt; 
ApiServiceException


---
