

**Implemented types**

[iOrderBy](./iOrderBy.md)


**Author** barne


**Version** 1.0.0

## Constructors
### `private OrderBy(Schema field, String direction)`
---
## Fields

### `private ORDER_ASC` → `String`

`TESTVISIBLE` 

### `private ORDER_DESC` → `String`

`TESTVISIBLE` 

---
## Properties

### `private m_OrderBy` → `String`


---
## Methods
### `public String ForSoql()`

Execute generation of the ORDER BY statement as a String

#### Returns

|Type|Description|
|---|---|
|`String`|String|

### `public static OrderBy Ascending(Schema field)`

Generates ORDER BY ASC

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField   The field to sort by|

#### Returns

|Type|Description|
|---|---|
|`OrderBy`|A new instance of OrderBy|

### `public static OrderBy Descending(Schema field)`

Generates ORDER BY DESC

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField   The field to sort by|

#### Returns

|Type|Description|
|---|---|
|`OrderBy`|A new instance of OrderBy|

---
