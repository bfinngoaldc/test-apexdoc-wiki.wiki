
Client for


**Inheritance**

[VCC_BaseClient](../Miscellaneous/VCC_BaseClient.md)
 &gt; 
VCC_VdifClient


**Author** Liberty


**Since** 01/08/2024


**Group** VAHC

## Constructors
### `public VCC_VdifClient()`

default constructor method

### `public VCC_VdifClient(Set<VCC_BaseClient.ClientOption> options)`

constructor with options param

#### Parameters

|Param|Description|
|---|---|
|`options`||

---
## Fields

### `public CLIENT_OPTIONS` → `Set<ClientOption>`

*Inherited*

### `private INVALID_REQUEST_MSG` → `String`


### `private VDIF_TRANSACTION_ID_KEY` → `String`

`TESTVISIBLE` 

---
## Properties

### `public appName` → `String`

*Inherited*

### `public callback` → `Callable`

*Inherited*

### `public serviceName` → `String`

*Inherited*

---
## Methods
### `protected override HTTPRequest createHttpRequest(String httpRequestMethod, Object requestBody)`

`TESTVISIBLE`
### `public VCC_BaseClient getAdditionalSignersBase(VCC_VdifGetAdditionalSignersRQ getAdditionalSignersRQ)`
### `public VCC_VdifGetAdditionalSignersRS getAdditionalSigners(VCC_VdifGetAdditionalSignersRQ getAdditionalSignersRQ)`

retrieves additional signers with error handling and logging

#### Parameters

|Param|Description|
|---|---|
|`getAdditionalSignersRQ`||

#### Returns

|Type|Description|
|---|---|
|`VCC_VdifGetAdditionalSignersRS`|`VCC_VdifGetAdditionalSignersRS`|

### `public VCC_BaseClient createAddendumBase(VCC_VdifCreateAddendumRQ createAddendumRQ)`
### `public VCC_VdifCreateAddendumRS createAddendum(VCC_VdifCreateAddendumRQ createAddendumRQ)`

creates addendum with error handling and logging

#### Parameters

|Param|Description|
|---|---|
|`createAddendumRQ`||

#### Returns

|Type|Description|
|---|---|
|`VCC_VdifCreateAddendumRS`|`VCC_VdifCreateAddendumRS`|

### `public VCC_BaseClient isValidEsigBase(VCC_VdifIsValidEsigRQ isValidEsigRQ)`
### `public VCC_VdifIsValidEsigRS isValidEsig(VCC_VdifIsValidEsigRQ isValidEsigRQ)`

checks if valid Esig with error handling and logging

#### Parameters

|Param|Description|
|---|---|
|`isValidEsigRQ`||

#### Returns

|Type|Description|
|---|---|
|`VCC_VdifIsValidEsigRS`|`VCC_VdifIsValidEsigRS`|

### `public VCC_BaseClient saveNoteAndEncounterBase(VCC_VdifSaveNoteAndEncounterRQ saveNoteAndEncounterRQ)`
### `public VCC_VdifSaveNoteAndEncounterRS saveNoteAndEncounter(VCC_VdifSaveNoteAndEncounterRQ saveNoteAndEncounterRQ)`

saves not and enounter with error handling and logging

#### Parameters

|Param|Description|
|---|---|
|`saveNoteAndEncounterRQ`||

#### Returns

|Type|Description|
|---|---|
|`VCC_VdifSaveNoteAndEncounterRS`|`VCC_VdifSaveNoteAndEncounterRS`|

### `public VCC_BaseClient signNoteBase(VCC_VdifSignNoteRQ signNoteRQ)`
### `public VCC_VdifSignNoteRS signNote(VCC_VdifSignNoteRQ signNoteRQ)`

signs a note with error handling and logging

#### Parameters

|Param|Description|
|---|---|
|`signNoteRQ`||

#### Returns

|Type|Description|
|---|---|
|`VCC_VdifSignNoteRS`|`VCC_VdifSignNoteRS`|

### `public VCC_BaseClient writeNoteBase(VCC_VdifWriteNoteRQ writeNoteRQ)`
### `public VCC_VdifWriteNoteRS writeNote(VCC_VdifWriteNoteRQ writeNoteRQ)`

writes a note with error handling and logging

#### Parameters

|Param|Description|
|---|---|
|`writeNoteRQ`||

#### Returns

|Type|Description|
|---|---|
|`VCC_VdifWriteNoteRS`|`VCC_VdifWriteNoteRS`|

### `public VCC_BaseClient selectPatientBase(VCC_VdifSelectPatientRQ selectPatientRQ)`
### `public VCC_VdifSelectPatientRS selectPatient(VCC_VdifSelectPatientRQ selectPatientRQ)`

selects a patient with error handling and logging

#### Parameters

|Param|Description|
|---|---|
|`selectPatientRQ`||

#### Returns

|Type|Description|
|---|---|
|`VCC_VdifSelectPatientRS`|`VCC_VdifSelectPatientRS`|

### `public VCC_BaseClient getProvidersBySiteBase(VCC_VdifGetProvidersBySiteRQ getProvidersBySiteRQ)`
### `public VCC_VdifGetProvidersBySiteRS getProvidersBySite(VCC_VdifGetProvidersBySiteRQ getProvidersBySiteRQ)`

gets the providers by site

#### Parameters

|Param|Description|
|---|---|
|`getProvidersBySiteRQ`||

#### Returns

|Type|Description|
|---|---|
|`VCC_VdifGetProvidersBySiteRS`|`VCC_VdifGetProvidersBySiteRS`|

### `protected void setAppName(String appName)`

*Inherited*

### `protected void setServiceName(String serviceName)`

*Inherited*

### `protected BaseResponse send(HttpRequest req)`

*Inherited*

### `protected void handleStatusCode(BaseResponse baseResponse)`

*Inherited*

---
## Classes
### InvalidRequestException

Invalid request exception


**Inheritance**

InvalidRequestException


### VdifClientException

Vdif Client Exception


**Inheritance**

VdifClientException


---
