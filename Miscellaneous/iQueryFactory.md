

**Author** barne


**Version** 1.0.0

## Methods
### `public Schema GetUnderlyingType()`

Retrieves the SObjectType that this QueryFactory is generating SOQL on behalf of

#### Returns

|Type|Description|
|---|---|
|`Schema`|Schema.SObjectType|

### `public iQueryFactory WithField(Schema field)`

Fluently adds a field to the SELECT portion of the Query

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The SObjectField to include in the Query|

#### Returns

|Type|Description|
|---|---|
|`iQueryFactory`|The current instance of this QueryFactory|

### `public iQueryFactory WithFields(List<Schema.SObjectField> fields)`

Fluently adds a field to the SELECT portion of the Query

#### Parameters

|Param|Description|
|---|---|
|`fields`|List<Schema.SObjectField>   The SObjectFields to include in the Query|

#### Returns

|Type|Description|
|---|---|
|`iQueryFactory`|The current instance of this QueryFactory|

### `public iQueryFactory WithRelatedField(Schema relatedField, Schema fieldOnRelation)`

Fluently applies a field from a related SObject to include in the query

#### Parameters

|Param|Description|
|---|---|
|`relatedField`|Schema.SObjectField SObjectField on local SObject that holds the relationship|
|`fieldOnRelation`|Schema.SObjectField SObjectField on a related SObject to include in the query|

#### Returns

|Type|Description|
|---|---|
|`iQueryFactory`|The current instance of this QueryFactory|

### `public iQueryFactory WithRelatedField(Schema relatedField, Schema relatedField2, Schema fieldOnRelation)`

Fluently applies a field from a related SObject to include in the query

#### Parameters

|Param|Description|
|---|---|
|`relatedField`|Schema.SObjectField SObjectField on local SObject that holds the relationship|
|`relatedField2`|Schema.SObjectField SObjectField on local SObject that holds the relationship|
|`fieldOnRelation`|Schema.SObjectField SObjectField on a related SObject to include in the query|

#### Returns

|Type|Description|
|---|---|
|`iQueryFactory`|The current instance of this QueryFactory|

### `public iQueryFactory WithRelatedField(Schema relatedField, Schema relatedField2, Schema relatedField3, Schema fieldOnRelation)`

Fluently applies a field from a related SObject to include in the query

#### Parameters

|Param|Description|
|---|---|
|`relatedField`|Schema.SObjectField SObjectField on local SObject that holds the relationship|
|`relatedField2`|Schema.SObjectField SObjectField on local SObject that holds the relationship|
|`relatedField3`|Schema.SObjectField SObjectField on local SObject that holds the relationship|
|`fieldOnRelation`|Schema.SObjectField SObjectField on a related SObject to include in the query|

#### Returns

|Type|Description|
|---|---|
|`iQueryFactory`|The current instance of this QueryFactory|

### `public iQueryFactory WithChildQuery(iQueryFactory child)`

Fluently applies a Child query to include in the results

#### Parameters

|Param|Description|
|---|---|
|`child`|QueryFactory A Child query to include in the results|

#### Returns

|Type|Description|
|---|---|
|`iQueryFactory`|The current instance of this QueryFactory|

### `public iQueryFactory WithCriteria(iCriteria conditions)`

Fluently applies the Criteria used for the Query

#### Parameters

|Param|Description|
|---|---|
|`conditions`|Criteria   The Criteria to use to filter the Query|

#### Returns

|Type|Description|
|---|---|
|`iQueryFactory`|The current instance of this QueryFactory|

### `public iQueryFactory ClearExistingOrder()`

Fluently clears the existing sort order, if any

#### Returns

|Type|Description|
|---|---|
|`iQueryFactory`|The current instance of this QueryFactory|

### `public iQueryFactory WithOrderBy(iOrderBy orderBy)`

Fluently applies the sort order for the Query

#### Parameters

|Param|Description|
|---|---|
|`orderBy`|OrderBy    Sort order for the resulting Query|

#### Returns

|Type|Description|
|---|---|
|`iQueryFactory`|The current instance of this QueryFactory|

### `public iQueryFactory WithOrderBys(List<iOrderBy> orderBys)`

Fluently applies the sort order for the Query

#### Parameters

|Param|Description|
|---|---|
|`orderBys`|List<OrderBy>  Sort order for the resulting Query|

#### Returns

|Type|Description|
|---|---|
|`iQueryFactory`|The current instance of this QueryFactory|

### `public iQueryFactory OrderAscending(Schema field)`

Fluently adds a field to the sorting of the Query

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The SObjectField to sort by Ascending|

#### Returns

|Type|Description|
|---|---|
|`iQueryFactory`|The current instance of this QueryFactory|

### `public iQueryFactory OrderDescending(Schema field)`

Fluently adds a field to the sorting of the Query

#### Parameters

|Param|Description|
|---|---|
|`field`|Schema.SObjectField The SObjectField to sort by Descending|

#### Returns

|Type|Description|
|---|---|
|`iQueryFactory`|The current instance of this QueryFactory|

### `public iQueryFactory WithRowLimit(Integer rowLimit)`

Fluently applies a Row Limit to the Query results

#### Parameters

|Param|Description|
|---|---|
|`rowLimit`|Integer The number of rows to retrieve|

#### Returns

|Type|Description|
|---|---|
|`iQueryFactory`|The current instance of this QueryFactory|

### `public String GenerateSoql()`

Generates the SOQL statement used to perform the Query

#### Returns

|Type|Description|
|---|---|
|`String`|String|

### `public String GenerateSoqlNested(String relateOn)`

Generates the SOQL for nesting inside another query

#### Parameters

|Param|Description|
|---|---|
|`relateOn`|String  relationship name to use instead of SObjectName|

#### Returns

|Type|Description|
|---|---|
|`String`|String|

### `public List<SObject> Execute()`

Executes the query produced by GenerateSoql() method

#### Returns

|Type|Description|
|---|---|
|`List<SObject>`|List<SObject>|

---
