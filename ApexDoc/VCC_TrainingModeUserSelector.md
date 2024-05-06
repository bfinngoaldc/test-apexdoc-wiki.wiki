

**Inheritance**

[VCC_UserSelector](./VCC_UserSelector.md)
 &gt; 
VCC_TrainingModeUserSelector


**Author** Liberty


**Date** 1/16/2024

## Constructors
### `public VCC_TrainingModeUserSelector()`

constructor

---
## Methods
### `public List<User> selectByEmployeeNumber(Integer startingNumber, Integer endingNumber)`

method to select an Employee by number

#### Parameters

|Param|Description|
|---|---|
|`startingNumber`||
|`endingNumber`|returns a list of users|

### `public List<User> selectByDivision(String division)`

method to select an Employee by division

#### Parameters

|Param|Description|
|---|---|
|`division`|takes in a string of a division returns a list of users|

### `public List<User> selectByTitle(String title)`

method to select an Employee by Title

#### Parameters

|Param|Description|
|---|---|
|`division`|takes in a string of a Title returns a list of users|

### `public List<User> findBySearchString(String searchString)`

method to find an Employee by search string

#### Parameters

|Param|Description|
|---|---|
|`searchString`|takes in a string to search by returns null|

### `public Schema getSObjectType()`

*Inherited*


Returns the sobject type of a user

#### Returns

|Type|Description|
|---|---|
|`Schema`|`Schema.SObjectType`|

### `public List<Schema.SObjectField> getSObjectFieldList()`

*Inherited*


Returns the list of fields of the sobjecet type

#### Returns

|Type|Description|
|---|---|
|`List<Schema.SObjectField>`|`List<Schema.SObjectField>`|

### `public void addSObjectFields(List<Schema.SObjectField> sObjectFields)`

*Inherited*


Adds fields to the sObjectFields variable if they aren't already in the list

#### Parameters

|Param|Description|
|---|---|
|`sObjectFields`||

### `public List<User> selectById(Set<Id> ids)`

*Inherited*


Returns a list of users given the IDs as input

#### Parameters

|Param|Description|
|---|---|
|`ids`||

#### Returns

|Type|Description|
|---|---|
|`List<User>`|`List<User>`|

---
