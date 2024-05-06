'VCC_Endpoint_Status_Code__mdt' in different ways based on the use case.
Note: This class extends from the fflib_SObjectSelector which provides a base template for creating selector classes.


**Inheritance**

VCC_EndpointStatusCodeSelector

## Fields

### `private sObjectFields` → `List<Schema.SObjectField>`


---
## Methods
### `public Schema getSObjectType()`

the SObjectType of 'VCC_Endpoint_Status_Code__mdt' object

#### Returns

|Type|Description|
|---|---|
|`Schema`|Schema.SObjectType : the SObjectType of 'VCC_Endpoint_Status_Code__mdt'``|

### `public List<Schema.SObjectField> getSObjectFieldList()`

the list of fields that we want to select in the SOQL query.

#### Returns

|Type|Description|
|---|---|
|`List<Schema.SObjectField>`|List<Schema.SObjectField> : list of fields that we want to select in the SOQL query.|

### `public void addSObjectFields(List<Schema.SObjectField> sObjectFields)`

fields to current SObjectField list only if they are not already in the list.

#### Parameters

|Param|Description|
|---|---|
|`sObjectFields`|- list of fields to be added|

### `public List<VCC_Endpoint_Status_Code__mdt> selectById(Set<Id> ids)`

list of `VCC_Endpoint_Status_Code__mdt` records by given Ids.

#### Parameters

|Param|Description|
|---|---|
|`ids`|Set of record Ids|

#### Returns

|Type|Description|
|---|---|
|`List<VCC_Endpoint_Status_Code__mdt>`|List of `VCC_Endpoint_Status_Code__mdt` records|

### `public List<VCC_Endpoint_Status_Code__mdt> selectByEndpointName(String endpointName)`

`VCC_Endpoint_Status_Code__mdt` records by endpoint name.

#### Parameters

|Param|Description|
|---|---|
|`endpointName`|endpoint developer name|

#### Returns

|Type|Description|
|---|---|
|`List<VCC_Endpoint_Status_Code__mdt>`|List of `VCC_Endpoint_Status_Code__mdt` records|

### `public List<VCC_Endpoint_Status_Code__mdt> selectByCodeAndEndpoint(Integer statusCode, String endpointName)`

`VCC_Endpoint_Status_Code__mdt` records by endpoint name and status code.

#### Parameters

|Param|Description|
|---|---|
|`statusCode`|The status code|
|`endpointName`|endpoint developer name|

#### Returns

|Type|Description|
|---|---|
|`List<VCC_Endpoint_Status_Code__mdt>`|List of `VCC_Endpoint_Status_Code__mdt` records|

### `public List<VCC_Endpoint_Status_Code__mdt> selectByCodeAndApp(Integer statusCode, String appName)`

Retrieves `VCC_Endpoint_Status_Code__mdt` records by application name and status code.

#### Parameters

|Param|Description|
|---|---|
|`statusCode`|Application status code|
|`appName`|Application name|

#### Returns

|Type|Description|
|---|---|
|`List<VCC_Endpoint_Status_Code__mdt>`|List of `VCC_Endpoint_Status_Code__mdt` records|

### `public List<VCC_Endpoint_Status_Code__mdt> selectGlobalByCode(Integer statusCode)`

global `VCC_Endpoint_Status_Code__mdt` records by status code.

#### Parameters

|Param|Description|
|---|---|
|`statusCode`|The status code|

#### Returns

|Type|Description|
|---|---|
|`List<VCC_Endpoint_Status_Code__mdt>`|List of global `VCC_Endpoint_Status_Code__mdt` records|

---
