
VCC_ProgressNoteDomain

## Constructors
### `public VCC_ProgressNoteDomain()`
### `public VCC_ProgressNoteDomain(List<VCC_Progress_Note__c> records)`
---
## Methods
### `public override void onBeforeUpdate(Map<Id,SObject> existingRecords)`

fflib trigger on before updates

#### Parameters

|Param|Description|
|---|---|
|`existingRecords`|trigger new map of records|

### `public override void onValidate(Map<Id,SObject> previousMap)`
### `public void charLimitError(List<VCC_Progress_Note__c> recs, Map<Id,SObject> previousMap)`

throw custom validation rule when text or text area fields character limit is maxed out, to prevent accidental truncation of field value risk.

#### Parameters

|Param|Description|
|---|---|
|`recs`|new list of Progress Note records from trigger|
|`previousMap`|old list of Progress Note records from trigger|

### `public VCC_Progress_Note__c newProgressNote(String pnString, Boolean controlled, Boolean nonControlled, Case cse, Id pnRecTypeId, String facilityName)`

`SUPPRESSWARNINGS`

instantiate Progress Note, assign field values, and return it. Need to address excessive params warning in future.

#### Parameters

|Param|Description|
|---|---|
|`pnString`|assign value to requested medication field|
|`controlled`|assign value to controlled medication field|
|`nonControlled`|assign value to non controlled medication field|
|`cse`|assign value to case field|
|`pnRecTypeId`|assign value to record type field|
|`facilityName`|assign value to facility field|

#### Returns

|Type|Description|
|---|---|
|`VCC_Progress_Note__c`|`VCC_Progress_Note__c`|

---
## Classes
### Constructor

**Implemented types**

[fflib_SObjectDomain.IConstructable](fflib_SObjectDomain.IConstructable)

#### Methods
##### `public fflib_SObjectDomain construct(List&lt;SObject&gt; records)`
---

---
