

**Author** Booz Allen Hamilton

## Methods
### `public static List<Result> writeNote(List<Request> flowWriteNoteRequestList)`

`INVOCABLEMETHOD`

Flow-exposed method to write a note to VistA

#### Parameters

|Param|Description|
|---|---|
|`flowWriteNoteRequestList`||

#### Returns

|Type|Description|
|---|---|
|`List<Result>`|`List<WriteNoteResult>`|

---
## Classes
### FlowWriteNoteException

Exception class


**Inheritance**

[VCC_DAS_Exception](./VCC_DAS_Exception.md)
 &gt; 
FlowWriteNoteException


### Request

Flow-exposed class for writeNote

#### Fields

##### `public encounterString` → `String`

`INVOCABLEVARIABLE` 

##### `public patientLocalPid` → `String`

`INVOCABLEVARIABLE` 

##### `public patientLocalSiteId` → `String`

`INVOCABLEVARIABLE` 

##### `public patientName` → `String`

`INVOCABLEVARIABLE` 

##### `public progressNote` → `VCC_Progress_Note__c`

`INVOCABLEVARIABLE` 

##### `public providerUserId` → `String`

`INVOCABLEVARIABLE` 

##### `public recordId` → `Id`

`INVOCABLEVARIABLE` 

##### `public titleIEN` → `String`

`INVOCABLEVARIABLE` 

---

### Result

flow exposed class for writeNote

#### Constructors
##### `public Result(VCC_DAS_WriteNoteRS writeNoteRs)`
---
#### Fields

##### `public explanation` → `String`

`INVOCABLEVARIABLE` 

##### `public faultMessage` → `String`

`INVOCABLEVARIABLE` 

##### `public id` → `String`

`INVOCABLEVARIABLE` 

##### `public lastPageRecd` → `Long`

`INVOCABLEVARIABLE` 

##### `public totalPages` → `Long`

`INVOCABLEVARIABLE` 

---

---
