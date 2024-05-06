

**Author** : Booz Allen

## Fields

### `private memoizedCaseRepo` → `VCR_CaseRepo`

`TESTVISIBLE` 

---
## Properties

### `private caseRepo` → `VCR_CaseRepo`

`TESTVISIBLE` 

---
## Methods
### `public static SObject getCaseData(String caseId)`

`AURAENABLED`

gets a Case record and checks that the list returned from the repo has value

#### Parameters

|Param|Description|
|---|---|
|`caseId`|id of the case to be retrieved|

#### Returns

|Type|Description|
|---|---|
|`SObject`|Case returns the case that was retrieved after pulling it from the repo list|

### `public static List<TUC_PathWrapper> getPickListLabels(List<String> providedValues)`

`AURAENABLED`

takes in a list of Case Statuses, checks if they are valid, and returns a wrapped list back for iteration purposes

#### Parameters

|Param|Description|
|---|---|
|`providedValues`|a list of strings which translates into a list of Case Statuses|

#### Returns

|Type|Description|
|---|---|
|`List<TUC_PathWrapper>`|List<TUC_PathWrapper> returns a list of TUC_PathWrapper|

### `public static String updateCaseWithJSONString(String recordId, String fieldsJSON)`

`AURAENABLED`

takes in a record Id and JSON string, deserializes the string, then returns a status string from the update method

#### Parameters

|Param|Description|
|---|---|
|`recordId`|id of the record to be updated|
|`fieldsJSON`|a JSON string that roughly translates into a map of Fields API names and values to set into them|

#### Returns

|Type|Description|
|---|---|
|`String`|String returns a result string|

### `private static String updateRecordWithJSONString(String recordId, String fieldsJSON)`

takes in a record Id and JSON string, deserializes the string, then returns a status string from the update method

#### Parameters

|Param|Description|
|---|---|
|`recordId`|id of the record to be updated|
|`fieldsJSON`|a JSON string that roughly translates into a map of Fields API names and values to set into them|

#### Returns

|Type|Description|
|---|---|
|`String`|String returns a result string|

### `private static Map<String,String> deserializeJSONIntoMap(String fieldsJSON)`

takes in a JSON string, deserializes the string, then returns the result map

#### Parameters

|Param|Description|
|---|---|
|`fieldsJSON`|a JSON string that roughly translates into a map of Fields API names and values to set into them|

#### Returns

|Type|Description|
|---|---|
|`Map<String,String>`|Map<String, String> A result map of Fields API names and values|

### `private static SObject parseMapIntoSObject(String recordId, Map<String,String> fieldsMap)`

takes in a Map of values, parses them into an SObject to update, then returns the SObject

#### Parameters

|Param|Description|
|---|---|
|`recordId`|id of the record to be updated|
|`fieldsMap`|a Map of field API to field Values for updating the record|

#### Returns

|Type|Description|
|---|---|
|`SObject`|SObject returns a result SObject containing updated values|

---
## Classes
### TUC_PathWrapper

A Wrapper class that holds the label and value of Statuses for the Path list

#### Properties

##### `public label` → `String`

`AURAENABLED` 

Label of the value

##### `public value` → `String`

`AURAENABLED` 

Value of the data entry

---

---
