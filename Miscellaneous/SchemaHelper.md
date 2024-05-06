

**Author** barne


**Version** 1.0.0

## Fields

### `private COMMA_SPACE` → `String`


### `private DOT` → `String`


### `private SETUP_OBJECTS` → `Set<String>`


### `private idsGenerated` → `Map<Schema.SObjectType,Integer>`


### `private m_fieldDescribes` → `Map<Integer,DescribeFieldResult>`


### `private m_fieldHashes` → `Map<Schema.SObjectField,Integer>`


### `private m_fieldsByHash` → `Map<Integer,Schema.SObjectField>`


### `private m_objectsByFieldHash` → `Map<Integer,Schema.SObjectType>`


### `private m_sobjectDescribes` → `Map<Schema.SObjectType,DescribeSObjectResult>`


### `private m_sobjectFieldHashes` → `Map<Schema.SObjectType,List<Integer>>`


### `private m_sobjectFields` → `Map<Schema.SObjectType,List<Schema.SObjectField>>`


### `private m_testDataCache` → `Map<Schema.SObjectType,Map<String,SObject>>`


---
## Methods
### `public static Integer GetFieldHash(Schema forField)`

Gets, and caches, the HASH representative of a SObjectField's uniqueness

#### Parameters

|Param|Description|
|---|---|
|`forField`|Schema.SObjectField The field|

#### Returns

|Type|Description|
|---|---|
|`Integer`|Integer|

### `public static DescribeSObjectResult GetDescribe(Schema forType)`

Gets, and caches, the DescribeSObjectResult for a given SObjectType

#### Parameters

|Param|Description|
|---|---|
|`forType`|Schema.SObjectType  The object to get describe details for|

#### Returns

|Type|Description|
|---|---|
|`DescribeSObjectResult`|DescribeSObjectResult|

### `public static DescribeFieldResult GetDescribe(Schema forField)`

Gets, and caches, the DescribeFieldResult for a given SObjectField

#### Parameters

|Param|Description|
|---|---|
|`forField`|Schema.SObjectField The Field to get describe details for|

#### Returns

|Type|Description|
|---|---|
|`DescribeFieldResult`|DescribeFieldResult|

### `public static List<Schema.SObjectField> GetFields(Schema forType)`

Gets, and caches, the SObjectFields on a given SObjectType

#### Parameters

|Param|Description|
|---|---|
|`forType`|Schema.SObjectType  The object to get fields of|

#### Returns

|Type|Description|
|---|---|
|`List<Schema.SObjectField>`|List<Schema.SObjectField>|

### `public static List<Integer> GetFieldHashes(Schema forType)`

Gets, and caches, the HASH uniqueness values for all FIELDS on an SObject

#### Parameters

|Param|Description|
|---|---|
|`forType`|Schema.SObjectType  The object to get field hash coces for|

#### Returns

|Type|Description|
|---|---|
|`List<Integer>`|List<Integer>|

### `public static Id GenerateIdFor(Schema target)`

Generates a functional Id value for a given SObjectType

#### Parameters

|Param|Description|
|---|---|
|`target`|Schema.SObjectType|

#### Returns

|Type|Description|
|---|---|
|`Id`|Id|

### `private static void initializeFields(Schema forType)`
### `public static Boolean IsSetupSObject(Schema objectType)`
### `public static SObject GetSObjectFor(String name)`
### `public static String DetermineSObjectType(String name)`
### `public static String DetermineFieldByLabel(String sObjectName, String fieldLabel)`
### `public static Schema DetermineSObjectFieldByLabel(String sObjectName, String fieldLabel)`
### `public static SObject InjectFieldValues(SObject record, Map<String,Object> values)`
### `public static List<String> GetPicklistValues(Schema field)`
---
