

**Inheritance**

[SObjectSelector](./SObjectSelector.md)
 &gt; 
VCC_CICD_PermSetGroupSelector


**Author** barne


**Version** 1.0.0

## Constructors
### `public VCC_CICD_PermSetGroupSelector()`
---
## Properties

### `public DefaultFields` → `Set<Schema.SObjectField>`

*Inherited*

The default SObjectFields.

### `public DefaultOrderBy` → `List<iOrderBy>`

*Inherited*

The OrderBy definitions used by default.

### `public QueryFactory` → `iQueryFactory`

*Inherited*

A new QueryFactory serving this Selector

### `public SObjectType` → `Schema`

*Inherited*

The SObjectType covered by the Selector. Value is set through the consuming class constructure by calling super(&lt;SObject&gt;.getSObjectType());

---
## Methods
### `public override Set<SObjectField> GetDefaultFields()`
### `public override List<iOrderBy> GetDefaultOrderBy()`
### `public List<PermissionSetGroup> GetById(Set<Id> idset)`
### `public List<PermissionSetGroup> GetAll()`
### `public PermissionSetGroup GetOneByName(String key)`
### `public List<PermissionSetGroup> GetAllGroupsWithNameLike(Set<String> keyset)`
### `public List<PermissionSetGroup> GetAllGroupWithNameStartWith(String key)`
### `public SObjectType GetSObjectType()`

*Inherited*


The SObjectType covered by the Selector. Value is set through the consuming class constructure by calling super(&lt;SObject&gt;.getSObjectType());

#### Returns

|Type|Description|
|---|---|
|`SObjectType`|SObjectType|

### `public iQueryFactory GetQueryFactory()`

*Inherited*


A new QueryFactory serving this Selector

#### Returns

|Type|Description|
|---|---|
|`iQueryFactory`|New instance of iQueryFactory|

### `public List<SObject> queryById(Set<Id> idSet)`

*Inherited*


Retrieves data by matching Id

#### Parameters

|Param|Description|
|---|---|
|`idSet`|The Id values to match|

#### Returns

|Type|Description|
|---|---|
|`List<SObject>`|List<SObject>|

### `public List<SObject> queryByName(String name)`

*Inherited*


Retrieves data by matching Name

#### Parameters

|Param|Description|
|---|---|
|`name`|The name value to match|

#### Returns

|Type|Description|
|---|---|
|`List<SObject>`|List<SObject>|

### `public List<SObject> queryAll()`

*Inherited*


Retrieves all records for the SObject

#### Returns

|Type|Description|
|---|---|
|`List<SObject>`|List<SObject>|

### `public List<SObject> querySome(Integer rowLimit)`

*Inherited*


Retrieves all records for the SObject limited to a specified number of rows

#### Parameters

|Param|Description|
|---|---|
|`rowLimit`|The number of rows to retrieve|

#### Returns

|Type|Description|
|---|---|
|`List<SObject>`|List<SObject>|

---
