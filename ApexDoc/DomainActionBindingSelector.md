

**Inheritance**

[SObjectSelector](./SObjectSelector.md)
 &gt; 
DomainActionBindingSelector


**Author** barne


**Version** 1.0.0

## Constructors
### `public DomainActionBindingSelector()`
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
### `public override Set<Schema.SObjectField> GetDefaultFields()`
### `public override List<iOrderBy> GetDefaultOrderBy()`
### `public List<Domain_Action_Binding__mdt> GetForTrigger(String targetSObject, String process, String action)`

Query for retrieving Trigger-specific DomainAction bindings

#### Parameters

|Param|Description|
|---|---|
|`targetSObject`|String     The SObject the Trigger is executing on|
|`process`|process    Before/After|
|`action`|action     Insert/Update/Delete|

#### Returns

|Type|Description|
|---|---|
|`List<Domain_Action_Binding__mdt>`|List of Domain_Action_Binding__mdt entries|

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
