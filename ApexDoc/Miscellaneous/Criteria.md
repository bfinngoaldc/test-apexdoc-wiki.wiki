

**Implemented types**

[iCriteria](./iCriteria.md)


**Author** barne


**Version** 1.0.0

## Constructors
### `private Criteria(List<iCriteria> criterias, String typeOfList)`
### `private Criteria(Schema field, String compare, iQueryFactory subQuery)`
### `private Criteria(Schema field, String compare, Object value)`
### `private Criteria(Schema field, String compare, List<Object> values)`
### `private Criteria(Schema field, String compare, Object value, String pre, String post)`
---
## Fields

### `private AND_BLOCK` → `String`

`TESTVISIBLE` 

### `private EQUAL_TO` → `String`

`TESTVISIBLE` 

### `private GREATER_EQUAL` → `String`

`TESTVISIBLE` 

### `private GREATER_THAN` → `String`

`TESTVISIBLE` 

### `private LESS_EQUAL` → `String`

`TESTVISIBLE` 

### `private LESS_THAN` → `String`

`TESTVISIBLE` 

### `private LIKE_POST` → `String`

`TESTVISIBLE` 

### `private LIKE_PRE` → `String`

`TESTVISIBLE` 

### `private LIKE_TXT` → `String`

`TESTVISIBLE` 

### `private LOG_PREFIX` → `String`

`TESTVISIBLE` 

### `private NOT_EQUAL` → `String`

`TESTVISIBLE` 

### `private NOT_LIKE_TXT` → `String`

`TESTVISIBLE` 

### `private NULL_TXT` → `String`

`TESTVISIBLE` 

### `private OR_BLOCK` → `String`

`TESTVISIBLE` 

### `private VALUE_IN` → `String`

`TESTVISIBLE` 

### `private VALUE_NOT_IN` → `String`

`TESTVISIBLE` 

---
## Properties

### `private m_andCriteria` → `List<iCriteria>`


### `private m_manyValues` → `List<Object>`


### `private m_orCriteria` → `List<iCriteria>`


### `private m_singleCompare` → `String`


### `private m_singleField` → `Schema`


### `private m_singlePost` → `String`


### `private m_singlePre` → `String`


### `private m_singleValue` → `Object`


### `private m_subquery` → `iQueryFactory`


---
## Methods
### `public static iCriteria AndCriterias(List<iCriteria> criterias)`

A grouping of Criteria where all must be true

#### Parameters

|Param|Description|
|---|---|
|`criterias`|List<Criteria>   The list which must all be true|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria OrCriterias(List<iCriteria> criterias)`

A grouping of Criteria where just 1 must be true

#### Parameters

|Param|Description|
|---|---|
|`criterias`|List<Criteria>   The list where just 1 must be true|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria Equals(Schema field, Object value)`

Builds a Criteria where a given Schema.SObjectField must be Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Object              The value to be matched|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria Equals(Schema field, Id value)`

Builds a Criteria where a given Schema.SObjectField must be Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Id                  The value to be matched|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria Equals(Schema field, String value)`

Builds a Criteria where a given Schema.SObjectField must be Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|String              The value to be matched|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria Equals(Schema field, Date value)`

Builds a Criteria where a given Schema.SObjectField must be Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Date                The value to be matched|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria Equals(Schema field, DateTime value)`

Builds a Criteria where a given Schema.SObjectField must be Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|DateTime            The value to be matched|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria Equals(Schema field, Decimal value)`

Builds a Criteria where a given Schema.SObjectField must be Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Decimal             The value to be matched|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria Equals(Schema field, Integer value)`

Builds a Criteria where a given Schema.SObjectField must be Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Integer             The value to be matched|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria NotEquals(Schema field, Object value)`

Builds a Criteria where a given Schema.SObjectField must be Not Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Object              The value to be avoided|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria NotEquals(Schema field, Id value)`

Builds a Criteria where a given Schema.SObjectField must be Not Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Id                  The value to be avoided|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria NotEquals(Schema field, String value)`

Builds a Criteria where a given Schema.SObjectField must be Not Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|String              The value to be avoided|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria NotEquals(Schema field, Date value)`

Builds a Criteria where a given Schema.SObjectField must be Not Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Date                The value to be avoided|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria NotEquals(Schema field, DateTime value)`

Builds a Criteria where a given Schema.SObjectField must be Not Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|DateTime            The value to be avoided|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria NotEquals(Schema field, Decimal value)`

Builds a Criteria where a given Schema.SObjectField must be Not Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Decimal             The value to be avoided|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria NotEquals(Schema field, Integer value)`

Builds a Criteria where a given Schema.SObjectField must be Not Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Integer             The value to be avoided|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria GreaterThan(Schema field, Object value)`

Builds a Criteria where a given Schema.SObjectField must be Greater Than a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Object              The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria GreaterThan(Schema field, Date value)`

Builds a Criteria where a given Schema.SObjectField must be Greater Than a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Date                The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria GreaterThan(Schema field, DateTime value)`

Builds a Criteria where a given Schema.SObjectField must be Greater Than a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|DateTime             The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria GreaterThan(Schema field, Decimal value)`

Builds a Criteria where a given Schema.SObjectField must be Greater Than a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Decimal             The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria GreaterThan(Schema field, Integer value)`

Builds a Criteria where a given Schema.SObjectField must be Greater Than a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Integer             The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria LessThan(Schema field, Object value)`

Builds a Criteria where a given Schema.SObjectField must be Less Than a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Object              The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria LessThan(Schema field, Date value)`

Builds a Criteria where a given Schema.SObjectField must be Less Than a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Date                The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria LessThan(Schema field, DateTime value)`

Builds a Criteria where a given Schema.SObjectField must be Less Than a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|DateTime            The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria LessThan(Schema field, Decimal value)`

Builds a Criteria where a given Schema.SObjectField must be Less Than a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Decimal             The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria LessThan(Schema field, Integer value)`

Builds a Criteria where a given Schema.SObjectField must be Less Than a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Integer             The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria GreaterThanOrEquals(Schema field, Object value)`

Builds a Criteria where a given Schema.SObjectField must be Greater Than or Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Object              The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria GreaterThanOrEquals(Schema field, Date value)`

Builds a Criteria where a given Schema.SObjectField must be Greater Than or Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Date                The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria GreaterThanOrEquals(Schema field, DateTime value)`

Builds a Criteria where a given Schema.SObjectField must be Greater Than or Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|DateTime            The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria GreaterThanOrEquals(Schema field, Decimal value)`

Builds a Criteria where a given Schema.SObjectField must be Greater Than or Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Decimal             The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria GreaterThanOrEquals(Schema field, Integer value)`

Builds a Criteria where a given Schema.SObjectField must be Greater Than or Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Integer             The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria LessThanOrEquals(Schema field, Object value)`

Builds a Criteria where a given Schema.SObjectField must be Less Than or Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Object              The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria LessThanOrEquals(Schema field, Date value)`

Builds a Criteria where a given Schema.SObjectField must be Less Than or Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Date                The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria LessThanOrEquals(Schema field, DateTime value)`

Builds a Criteria where a given Schema.SObjectField must be Less Than or Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|DateTime            The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria LessThanOrEquals(Schema field, Decimal value)`

Builds a Criteria where a given Schema.SObjectField must be Less Than or Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Decimal             The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria LessThanOrEquals(Schema field, Integer value)`

Builds a Criteria where a given Schema.SObjectField must be Less Than or Equal To a specified value

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`value`|Integer             The value to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueIn(Schema field, Set<Object> values)`

Builds a Criteria where a given Schema.SObjectField's value must be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|Set<Object>         The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueIn(Schema field, Set<Id> values)`

Builds a Criteria where a given Schema.SObjectField's value must be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|Set<Id>             The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueIn(Schema field, Set<String> values)`

Builds a Criteria where a given Schema.SObjectField's value must be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|Set<String>         The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueIn(Schema field, Set<Date> values)`

Builds a Criteria where a given Schema.SObjectField's value must be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|Set<Date>           The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueIn(Schema field, Set<DateTime> values)`

Builds a Criteria where a given Schema.SObjectField's value must be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|Set<DateTime>       The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueIn(Schema field, Set<Decimal> values)`

Builds a Criteria where a given Schema.SObjectField's value must be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|Set<Decimal>        The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueIn(Schema field, Set<Integer> values)`

Builds a Criteria where a given Schema.SObjectField's value must be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|Set<Integer>        The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueIn(Schema field, List<Object> values)`

Builds a Criteria where a given Schema.SObjectField's value must be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|List<Object>        The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueIn(Schema field, List<Id> values)`

Builds a Criteria where a given Schema.SObjectField's value must be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|List<Id>            The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueIn(Schema field, List<String> values)`

Builds a Criteria where a given Schema.SObjectField's value must be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|List<String>        The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueIn(Schema field, List<Date> values)`

Builds a Criteria where a given Schema.SObjectField's value must be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|List<Date>          The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueIn(Schema field, List<DateTime> values)`

Builds a Criteria where a given Schema.SObjectField's value must be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|List<DateTime>      The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueIn(Schema field, List<Decimal> values)`

Builds a Criteria where a given Schema.SObjectField's value must be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|List<Decimal>       The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueIn(Schema field, List<Integer> values)`

Builds a Criteria where a given Schema.SObjectField's value must be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|List<Integer>       The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueIn(Schema field, iQueryFactory subQuery)`

Builds a Criteria where a given Schema.SObjectField's value must be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`subQuery`|iQueryFactory        A query to find the values in|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueNotIn(Schema field, Set<Object> values)`

Builds a Criteria where a given Schema.SObjectField's value must NOT be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|Set<Object>         The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueNotIn(Schema field, Set<Id> values)`

Builds a Criteria where a given Schema.SObjectField's value must NOT be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|Set<Id>             The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueNotIn(Schema field, Set<String> values)`

Builds a Criteria where a given Schema.SObjectField's value must NOT be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|Set<String>         The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueNotIn(Schema field, Set<Date> values)`

Builds a Criteria where a given Schema.SObjectField's value must NOT be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|Set<Date>           The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueNotIn(Schema field, Set<DateTime> values)`

Builds a Criteria where a given Schema.SObjectField's value must NOT be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|Set<DateTime>       The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueNotIn(Schema field, Set<Decimal> values)`

Builds a Criteria where a given Schema.SObjectField's value must NOT be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|Set<Decimal>        The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueNotIn(Schema field, Set<Integer> values)`

Builds a Criteria where a given Schema.SObjectField's value must NOT be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|Set<Integer>        The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueNotIn(Schema field, List<Object> values)`

Builds a Criteria where a given Schema.SObjectField's value must NOT be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|List<Object>        The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueNotIn(Schema field, List<Id> values)`

Builds a Criteria where a given Schema.SObjectField's value must NOT be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|List<Id>            The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueNotIn(Schema field, List<String> values)`

Builds a Criteria where a given Schema.SObjectField's value must NOT be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|List<String>        The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueNotIn(Schema field, List<Date> values)`

Builds a Criteria where a given Schema.SObjectField's value must NOT be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|List<Date>          The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueNotIn(Schema field, List<DateTime> values)`

Builds a Criteria where a given Schema.SObjectField's value must NOT be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|List<DateTime>      The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueNotIn(Schema field, List<Decimal> values)`

Builds a Criteria where a given Schema.SObjectField's value must NOT be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|List<Decimal>       The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueNotIn(Schema field, List<Integer> values)`

Builds a Criteria where a given Schema.SObjectField's value must NOT be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|List<Integer>       The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria ValueNotIn(Schema field, iQueryFactory subQuery)`

Builds a Criteria where a given Schema.SObjectField's value must NOT be in a list of values

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`subQuery`|iQueryFactory        A query to find the values in|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria BeginsWith(Schema field, String value)`

Builds a Criteria where a given Schema.SObjectField's value must begin with specified text

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|String              The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria Contains(Schema field, String value)`

Builds a Criteria where a given Schema.SObjectField's value must contain specified text

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|String              The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria EndsWith(Schema field, String value)`

Builds a Criteria where a given Schema.SObjectField's value must end with specified text

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|String              The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria DoesNotBeginWith(Schema field, String value)`

Builds a Criteria where a given Schema.SObjectField's value must NOT begin with specified text

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|String              The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria DoesNotContain(Schema field, String value)`

Builds a Criteria where a given Schema.SObjectField's value must NOT contain specified text

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|String              The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria DoesNotEndWith(Schema field, String value)`

Builds a Criteria where a given Schema.SObjectField's value must NOT end with specified text

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|
|`values`|String              The values to be compared|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria IsNull(Schema field)`

Builds a Criteria where a given Schema.SObjectField's value must be null

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public static iCriteria IsNotNull(Schema field)`

Builds a Criteria where a given Schema.SObjectField's value must NOT be null

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The field to compare|

#### Returns

|Type|Description|
|---|---|
|`iCriteria`|A new instance of Criteria|

### `public String ForSoql()`

Generates SOQL WHERE clause string representing this an all nested Criteria

#### Returns

|Type|Description|
|---|---|
|`String`|String, the SOQL WHERE clause to be executed|

### `private String generateBlock()`
---
