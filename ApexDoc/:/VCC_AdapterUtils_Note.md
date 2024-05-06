
: Utility methods for working with Progress Note object


**Author** : Unknown


**Group** :


**Last** modified on  : 05-10-2023


**Last** modified by  : WagnerJ


**BAH** 

## Fields

### `public booleanValueReplacements` → `Map<Object,Object>`


### `public relationshipFieldPath` → `Map<String,String>`


---
## Methods
### `public static SObject prepNote(SObject note, Set<String> requiredFields)`
#### Parameters

|Param|Description|
|---|---|
|`note`||
|`requiredFields`||

#### Returns

|Type|Description|
|---|---|
|`SObject`|SObject|


**Author** Unknown

### `public static string generateQueryString(SObject note, Set<String> requiredFields)`
#### Parameters

|Param|Description|
|---|---|
|`note`||
|`requiredFields`||

#### Returns

|Type|Description|
|---|---|
|`string`|string|


**Author** Unknown

### `public static SObject mergeNotes(SObject originalNote, SObject newNote, Set<String> requiredFields)`
#### Parameters

|Param|Description|
|---|---|
|`originalNote`||
|`newNote`||
|`requiredFields`||

#### Returns

|Type|Description|
|---|---|
|`SObject`|SObject|


**Author** Unknown

### `public static VCC_LayoutService getLayoutInfo(SObjectType noteSObjectType, VCC_Progress_Note_Configuration__mdt progressNoteConfig)`
#### Parameters

|Param|Description|
|---|---|
|`noteSObjectType`||
|`progressNoteConfig`||

#### Returns

|Type|Description|
|---|---|
|`VCC_LayoutService`|VCC_LayoutService.LayoutInfo|


**Author** Unknown

### `public static Set<String> getAllFieldNames(VCC_LayoutService layoutInfo, List<VCC_Progress_Note_Custom_Section__mdt> customSections)`
#### Parameters

|Param|Description|
|---|---|
|`layoutInfo`||
|`customSections`||

#### Returns

|Type|Description|
|---|---|
|`Set<String>`|Set<String>|


**Author** Unknown

### `public static Map<String,String> getRelationshipFieldNames(Set<String> allFieldNames, SObjectType sobjectType)`
#### Parameters

|Param|Description|
|---|---|
|`allFieldNames`||
|`sobjectType`||

#### Returns

|Type|Description|
|---|---|
|`Map<String,String>`|Map<String, String>|


**Author** Unknown

### `public static Set<String> getCustomSectionFieldNames(List<VCC_Progress_Note_Custom_Section__mdt> customSections)`
#### Parameters

|Param|Description|
|---|---|
|`customSections`||

#### Returns

|Type|Description|
|---|---|
|`Set<String>`|Set<String>|


**Author** Unknown

---
