

**Author** VAHC CRM Development Team


**Since** 10/28/2022

## Constructors
### `public VCC_SudService(List<VCC_LabModal.Lab> flattenedLabs)`
---
## Fields

### `private indexMap` → `Map<Integer,String>`


### `private loincCodes` → `List<String>`


### `private suds` → `List<VCC_Lab>`


---
## Methods
### `private VCC_SudService extractSudsFromLabList(List<VCC_LabModal.Lab> flattenedLabs)`

Static method that returns the sud panel of a list of formatted labs

#### Parameters

|Param|Description|
|---|---|
|`flattenedLabs`||

#### Returns

|Type|Description|
|---|---|
|`VCC_SudService`|`List<VCC_Lab>`|

### `private Boolean validate(List<VCC_LabModal.Lab> flattenedLabs)`

Validates that the constructor is built from a valid list of labs

#### Parameters

|Param|Description|
|---|---|
|`flattenedLabs`||

#### Returns

|Type|Description|
|---|---|
|`Boolean`|`Boolean`|

#### Throws

|Exception|Description|
|---|---|
|`VCC_InternalException`||

### `public String toSudString()`

Stringifies the sud panel so it can be saved to a long text area field on a record

#### Returns

|Type|Description|
|---|---|
|`String`|`String` Stringifed SUD Panel|

### `private static List<String> getLoincCodes()`
---
