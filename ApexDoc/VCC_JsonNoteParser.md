
[VCC_NoteParser.Receiver](VCC_NoteParser.Receiver)

## Constructors
### `private VCC_JsonNoteParser()`

`TESTVISIBLE`
### `public VCC_JsonNoteParser(SObject noteSObject, VCC_Progress_Note_Configuration__mdt progressNoteConfig)`
---
## Fields

### `private jsonSectionList` → `List<VCC_ProgressNoteJsonModel.ProgressNoteSection>`

`TESTVISIBLE` 

---
## Properties

### `private currentJsonSection` → `VCC_ProgressNoteJsonModel`


### `private noteParser` → `VCC_NoteParser`

`TESTVISIBLE` 

### `private progressNoteConfig` → `VCC_Progress_Note_Configuration__mdt`

`TESTVISIBLE` 

---
## Methods
### `public String parse(List<Metadata.LayoutSection> layoutSectionList, List<VCC_Progress_Note_Custom_Section__mdt> customSectionList)`
#### Parameters

|Param|Description|
|---|---|
|`allFieldNames`||
|`sobjectType`||

#### Returns

|Type|Description|
|---|---|
|`String`|Map<String, String>|


**Author** Unknown

### `public void onSection(Object section)`
### `public void parseCustomSection(VCC_Progress_Note_Custom_Section__mdt customSection)`
### `public void onLayoutItem(Metadata layoutItem)`
### `public void onCharacter(VCC_NoteParser stringParsingContext)`
### `private VCC_ProgressNoteJsonModel filterSensitiveFields(VCC_ProgressNoteJsonModel jsonField)`
### `public VCC_ProgressNoteJsonModel createJsonField(DescribeFieldResult fieldDescribe)`
#### Parameters

|Param|Description|
|---|---|
|`allFieldNames`||
|`sobjectType`||

#### Returns

|Type|Description|
|---|---|
|`VCC_ProgressNoteJsonModel`|Map<String, String>|


**Author** Unknown

### `public VCC_ProgressNoteJsonModel initializeSection(VCC_Progress_Note_Custom_Section__mdt customSection)`
#### Parameters

|Param|Description|
|---|---|
|`allFieldNames`||
|`sobjectType`||

#### Returns

|Type|Description|
|---|---|
|`VCC_ProgressNoteJsonModel`|Map<String, String>|


**Author** Unknown

### `public VCC_ProgressNoteJsonModel initializeSection(Metadata section)`
#### Parameters

|Param|Description|
|---|---|
|`allFieldNames`||
|`sobjectType`||

#### Returns

|Type|Description|
|---|---|
|`VCC_ProgressNoteJsonModel`|Map<String, String>|


**Author** Unknown

---
