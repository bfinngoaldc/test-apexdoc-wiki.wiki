

**Inheritance**

VCC_EndpointStatusCodeConfigSelector

## Fields

### `private sObjectFields` → `List<Schema.SObjectField>`


---
## Methods
### `public Schema getSObjectType()`

Returns the SObjectType for the metadata configuration

#### Returns

|Type|Description|
|---|---|
|`Schema`|SObjectType|

### `public List<Schema.SObjectField> getSObjectFieldList()`

Returns the list of SObjectFields for the metadata configuration

#### Returns

|Type|Description|
|---|---|
|`List<Schema.SObjectField>`|List of SObjectFields|

### `public void addSObjectFields(List<Schema.SObjectField> sObjectFields)`

Add the given list of SObjectFields to the class field list if they are not already present

#### Parameters

|Param|Description|
|---|---|
|`sObjectFields`|List of SObjectFields to be added|

### `public List<VCC_Endpoint_Status_Code_Configuration__mdt> selectById(Set<Id> ids)`

Selects the list of VCC_Endpoint_Status_Code_Configuration__mdt records by their IDs

#### Parameters

|Param|Description|
|---|---|
|`ids`|Set of IDs for the records to be selected|

#### Returns

|Type|Description|
|---|---|
|`List<VCC_Endpoint_Status_Code_Configuration__mdt>`|List of VCC_Endpoint_Status_Code_Configuration__mdt records|

---
