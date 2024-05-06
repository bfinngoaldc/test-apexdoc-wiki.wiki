
`INVOCABLEMETHOD`
#### Parameters

|Param|Description|
|---|---|
|`params`|an instance of `ActionParams` in this same parent class|

#### Returns

|Type|Description|
|---|---|
|`List<String>`|A `List<String>`|


**InvocableMethod** called from the flow 'VCC_DAS_Sign_Progress_Note_with_Callouts'

### `public static void createSigners(Id progressNoteOrAddendum, List<VCC_VDIFResponseParser.ProviderTO> providers)`
### `public static String validateEsig(ActionParams param)`
### `public static String createEncounter(ActionParams param)`
### `public static String addSigners(ActionParams param)`
### `public static String getEncounterString(ActionParams param)`
### `public static String signNote(ActionParams param)`
### `public static String selectPatient(ActionParams param)`
---
## Classes
### ActionParams

Input for the


**InvocableMethod** 'progressNoteAction' in this same parent class

#### Fields

##### `public actionName` → `String`

`INVOCABLEVARIABLE` 

##### `public addendumRecord` → `VCC_Addendum__c`

`INVOCABLEVARIABLE` 

##### `public noteAndEncounterParams` → `VCC_Vdif_NoteAndEncounterParams`

`INVOCABLEVARIABLE` 

##### `public patientAndProviderParams` → `VCC_Vdif_PatientAndProviderParams`

`INVOCABLEVARIABLE` 

##### `public pnRecord` → `VCC_Progress_Note__c`

`INVOCABLEVARIABLE` 

---

### ProgressNoteControllerException

**Inheritance**

[VCC_DAS_Exception](./VCC_DAS_Exception.md)
 &gt; 
ProgressNoteControllerException


---
