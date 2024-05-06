

**Author** Booz Allen Hamilton

## Fields

### `private APP_NAME` → `String`

`TESTVISIBLE` 

### `private BAD_CONFIGURATION` → `String`

`TESTVISIBLE` 

### `private UNMAPPED_ENDPOINT` → `String`

`TESTVISIBLE` 

### `private endpointToServiceNameMap` → `Map<VCC_DAS.Endpoint,String>`


---
## Methods
### `public String getEndpoint(VCC_DAS endpoint)`

Gets the endpoint string for a callout.

#### Parameters

|Param|Description|
|---|---|
|`endpoint`|A `VCC_DAS_Endpoint` value.|

#### Returns

|Type|Description|
|---|---|
|`String`|A `String` named credential.|

---
## Classes
### BadConfigurationException

**Inheritance**

[VCC_DAS_Exception](./VCC_DAS_Exception.md)
 &gt; 
BadConfigurationException


### UnmappedEndpointException

**Inheritance**

[VCC_DAS_Exception](./VCC_DAS_Exception.md)
 &gt; 
UnmappedEndpointException


---
