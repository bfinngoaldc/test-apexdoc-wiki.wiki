

**Implemented types**

[iSObjectSelector](./iSObjectSelector.md)


**Author** barne


**Version** 1.0.0

## Constructors
### `public SObjectSelector(Schema coveredSObject)`

Constructor

#### Parameters

|Param|Description|
|---|---|
|`coveredSObject`|Schema.SObjectType  SObject the Selector covers|

---
## Fields

### `private LOG_PREFIX` → `String`


---
## Properties

### `public DefaultFields` → `Set<Schema.SObjectField>`


The default SObjectFields.

### `public DefaultOrderBy` → `List<iOrderBy>`


The OrderBy definitions used by default.

### `public QueryFactory` → `iQueryFactory`


A new QueryFactory serving this Selector

### `public SObjectType` → `Schema`


The SObjectType covered by the Selector. Value is set through the consuming class constructure by calling super(&lt;SObject&gt;.getSObjectType());

### `private fieldMap` → `Map<String,Schema.SObjectField>`


### `private m_SObjectType` → `Schema`


### `private m_fieldMap` → `Map<String,Schema.SObjectField>`


---
## Methods
### `public SObjectType GetSObjectType()`

The SObjectType covered by the Selector. Value is set through the consuming class constructure by calling super(&lt;SObject&gt;.getSObjectType());

#### Returns

|Type|Description|
|---|---|
|`SObjectType`|SObjectType|

### `public iQueryFactory GetQueryFactory()`

A new QueryFactory serving this Selector

#### Returns

|Type|Description|
|---|---|
|`iQueryFactory`|New instance of iQueryFactory|

### `public Set<Schema.SObjectField> GetDefaultFields()`

The default SObjectFields. Must be implemented by the extending class.

#### Returns

|Type|Description|
|---|---|
|`Set<Schema.SObjectField>`|Set<Schema.SObjectField>|

### `public virtual List<iOrderBy> GetDefaultOrderBy()`

The OrderBy definitions used by default. Can be overridden by the extending class... implementation can return null.

#### Returns

|Type|Description|
|---|---|
|`List<iOrderBy>`|List<iOrderBy>|

### `public List<SObject> queryById(Set<Id> idSet)`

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

Retrieves all records for the SObject

#### Returns

|Type|Description|
|---|---|
|`List<SObject>`|List<SObject>|

### `public List<SObject> querySome(Integer rowLimit)`

Retrieves all records for the SObject limited to a specified number of rows

#### Parameters

|Param|Description|
|---|---|
|`rowLimit`|The number of rows to retrieve|

#### Returns

|Type|Description|
|---|---|
|`List<SObject>`|List<SObject>|

### `private Schema getFieldFromMap(String fieldName)`
---
