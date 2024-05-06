

**Inheritance**

VCC_UserSelector


**Author** Liberty


**Date** 12/15/2021 updated 01/07/2024 by Lung Joe - corrections to satisfy PMD warnings

## Fields

### `private sObjectFields` → `List<Schema.SObjectField>`


---
## Methods
### `public Schema getSObjectType()`

Returns the sobject type of a user

#### Returns

|Type|Description|
|---|---|
|`Schema`|`Schema.SObjectType`|

### `public List<Schema.SObjectField> getSObjectFieldList()`

Returns the list of fields of the sobjecet type

#### Returns

|Type|Description|
|---|---|
|`List<Schema.SObjectField>`|`List<Schema.SObjectField>`|

### `public void addSObjectFields(List<Schema.SObjectField> sObjectFields)`

Adds fields to the sObjectFields variable if they aren't already in the list

#### Parameters

|Param|Description|
|---|---|
|`sObjectFields`||

### `public List<User> selectById(Set<Id> ids)`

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
