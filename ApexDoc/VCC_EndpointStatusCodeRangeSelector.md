This class extends fflib_SObjectSelector and includes functionality for querying and
manipulating VCC_Endpoint_Status_Code_Range__mdt records.


**Inheritance**

VCC_EndpointStatusCodeRangeSelector

## Fields

### `private sObjectFields` → `List<Schema.SObjectField>`


---
## Methods
### `public Schema getSObjectType()`

Returns a new instance of the selector for VCC_Endpoint_Status_Code_Range__mdt Return the SObjectType for the selector.

#### Returns

|Type|Description|
|---|---|
|`Schema`|Schema.SObjectType of VCC_Endpoint_Status_Code_Range__mdt|

### `public List<Schema.SObjectField> getSObjectFieldList()`

Returns a list of VCC_Endpoint_Status_Code_Range__mdt records. Return the list of fields to be selected.

#### Returns

|Type|Description|
|---|---|
|`List<Schema.SObjectField>`|List of Schema.SObjectField.|

### `public void addSObjectFields(List<Schema.SObjectField> sObjectFields)`
### `public List<VCC_Endpoint_Status_Code_Range__mdt> selectById(Set<Id> ids)`

VCC_Endpoint_Status_Code_Range__mdt records by Ids.

#### Parameters

|Param|Description|
|---|---|
|`ids`|Set of Id representing VCC_Endpoint_Status_Code_Range__mdt record ids.|

#### Returns

|Type|Description|
|---|---|
|`List<VCC_Endpoint_Status_Code_Range__mdt>`|List of VCC_Endpoint_Status_Code_Range__mdt objects|

### `public List<VCC_Endpoint_Status_Code_Range__mdt> selectByEndpointName(String endpointName)`

VCC_Endpoint_Status_Code_Range__mdt by Endpoint Name.

#### Parameters

|Param|Description|
|---|---|
|`endpointName`|Name of the endpoint.|

#### Returns

|Type|Description|
|---|---|
|`List<VCC_Endpoint_Status_Code_Range__mdt>`|List of VCC_Endpoint_Status_Code_Range__mdt objects.|

### `public List<VCC_Endpoint_Status_Code_Range__mdt> selectByCodeAndEndpoint(Integer statusCode, String endpointName)`

VCC_Endpoint_Status_Code_Range__mdt by Code and Endpoint.

#### Parameters

|Param|Description|
|---|---|
|`statusCode`|Integer representing status code.|
|`endpointName`|Name of the endpoint.|

#### Returns

|Type|Description|
|---|---|
|`List<VCC_Endpoint_Status_Code_Range__mdt>`|List of VCC_Endpoint_Status_Code_Range__mdt objects.|

### `public List<VCC_Endpoint_Status_Code_Range__mdt> selectByCodeAndApp(Integer statusCode, String appName)`

Select VCC_Endpoint_Status_Code_Range__mdt by Code and App.

#### Parameters

|Param|Description|
|---|---|
|`statusCode`|Integer representing status code.|
|`appName`|Name of the app.|

#### Returns

|Type|Description|
|---|---|
|`List<VCC_Endpoint_Status_Code_Range__mdt>`|List of VCC_Endpoint_Status_Code_Range__mdt objects.|

### `public List<VCC_Endpoint_Status_Code_Range__mdt> selectGlobalByCode(Integer statusCode)`

Global VCC_Endpoint_Status_Code_Range__mdt by Code.

#### Parameters

|Param|Description|
|---|---|
|`statusCode`|Integer representing status code.|

#### Returns

|Type|Description|
|---|---|
|`List<VCC_Endpoint_Status_Code_Range__mdt>`|List of VCC_Endpoint_Status_Code_Range__mdt objects.|

---
