

**Inheritance**

[VCC_ApiProxy](../Miscellaneous/VCC_ApiProxy.md)
 &gt; 
VCC_VdifProxy


**Group** API - VDIF

## Properties

### `protected client` → `VCC_BaseClient`

*Inherited*

### `private vdifClient` → `VCC_VdifClient`


---
## Methods
### `public VCC_VdifGetAdditionalSignersRS getAdditionalSigners(VCC_VdifGetAdditionalSignersRQ getAdditionalSignersRQ)`

Proxy method for routing to the getAdditionalSigners method on VCC_VdifClient

#### Parameters

|Param|Description|
|---|---|
|`getAdditionalSignersRQ`|The request object for the VDIF getAdditionalSigners callout|

#### Returns

|Type|Description|
|---|---|
|`VCC_VdifGetAdditionalSignersRS`|Returns an instance of VCC_VdifGetAddtionalSignersRS|

### `public VCC_VdifCreateAddendumRS createAddendum(VCC_VdifCreateAddendumRQ createAddendumRQ)`

Proxy method for routing to the createAddendum method on VCC_VdifClient

#### Parameters

|Param|Description|
|---|---|
|`createAddendumRQ`|The request object for the VDIF createAddendum callout|

#### Returns

|Type|Description|
|---|---|
|`VCC_VdifCreateAddendumRS`|Returns an instance of VCC_VdifCreateAddendumRQ|

### `public VCC_VdifIsValidEsigRS isValidEsig(VCC_VdifIsValidEsigRQ isValidEsigRQ)`

Proxy method for routing to the isValidEsig method on VCC_VdifClient

#### Parameters

|Param|Description|
|---|---|
|`isValidEsigRQ`|The request object for the VDIF isValidEsig callout|

#### Returns

|Type|Description|
|---|---|
|`VCC_VdifIsValidEsigRS`|Returns an instance of VCC_VdifIsValidEsigRQ|

### `public VCC_VdifSaveNoteAndEncounterRS saveNoteAndEncounter(VCC_VdifSaveNoteAndEncounterRQ saveNoteAndEncounterRQ)`

Proxy method for routing to the saveNoteAndEncounter method on VCC_VdifClient

#### Parameters

|Param|Description|
|---|---|
|`saveNoteAndEncounterRQ`|The request object for the VDIF save note and encounter callout|

#### Returns

|Type|Description|
|---|---|
|`VCC_VdifSaveNoteAndEncounterRS`|Returns an instance of VCC_VdifSaveNoteAndEncounterRS|

### `public VCC_VdifSignNoteRS signNote(VCC_VdifSignNoteRQ signNoteRQ)`

Proxy method for routhing to the signNote method on VCC_VdifClient

#### Parameters

|Param|Description|
|---|---|
|`signNoteRQ`|The request object for the VDIF sign note callout|

#### Returns

|Type|Description|
|---|---|
|`VCC_VdifSignNoteRS`|Returns an instance of VCC_VdifSignNoteRS|

### `public VCC_VdifWriteNoteRS writeNote(VCC_VdifWriteNoteRQ writeNoteRQ)`

Proxy method for routing to the writeNote method on VCC_VdifClient

#### Parameters

|Param|Description|
|---|---|
|`writeNoteRQ`|The request object for writing a progress note to VDIF|

#### Returns

|Type|Description|
|---|---|
|`VCC_VdifWriteNoteRS`|Returns an instance of VCC_VdifWriteNoteRQ object|

### `public VCC_VdifSelectPatientRS selectPatient(VCC_VdifSelectPatientRQ selectPatientRQ)`

Proxy method for routing to the selectPatient method on VCC_VdifClient

#### Parameters

|Param|Description|
|---|---|
|`selectPatientRQ`|The request object for VDIF select patient callout|

#### Returns

|Type|Description|
|---|---|
|`VCC_VdifSelectPatientRS`|Returns an instance of VCC_VdifSelectPatientRQ object|

### `public VCC_VdifGetProvidersBySiteRS getProvidersBySite(VCC_VdifGetProvidersBySiteRQ getProvidersBySiteRQ)`

Proxy method for routing to the getProvidersBySite method on VCC_VdifClient

#### Parameters

|Param|Description|
|---|---|
|`getProvidersBySiteRQ`|The request object for VDIF getProvidersBySite callout|

#### Returns

|Type|Description|
|---|---|
|`VCC_VdifGetProvidersBySiteRS`|Returns an instance of VCC_VdifGetProvidersBySiteRQ object|

### `protected override System getClientType()`

Method for returning the VCC_VdifClient type

#### Returns

|Type|Description|
|---|---|
|`System`|Returns an instance of System.Type for VCC_VdifClient.class|

### `public Boolean isTrainingModeEnabled()`

*Inherited*

### `public Boolean isDebugModeEnabled()`

*Inherited*

### `public void debugMode(Boolean isDebug)`

*Inherited*

### `public void trainingMode(Boolean isTraining)`

*Inherited*

---
