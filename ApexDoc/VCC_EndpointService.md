This class contains methods to get status code metadata and endpoint

## Methods
### `public static List<StatusCodeMetadata> getStatusCodeMetadata(Integer statusCode, String endpointName, String appName)`

Method to get status code metadata

#### Parameters

|Param|Description|
|---|---|
|`statusCode`|- The status code for which metadata is to be retrieved|
|`endpointName`|- The name of the endpoint|
|`appName`|- The name of the application|

#### Returns

|Type|Description|
|---|---|
|`List<StatusCodeMetadata>`|List<StatusCodeMetadata> - Returns a list of StatusCodeMetadata|

### `public static String getEndpoint(String appName, String serviceName)`

Method to get the endpoint based on the application name and service name

#### Parameters

|Param|Description|
|---|---|
|`appName`|- The name of the application|
|`serviceName`|- The name of the service|

#### Returns

|Type|Description|
|---|---|
|`String`|Sting - Returns the endpoint corresponding to the application and service name.|

---
## Classes
### EndpointServiceException

EndpointServiceException class
Custom exception for endpoint service issues


**Inheritance**

EndpointServiceException


### EndpointStatusCodeException

class
Custom exception for endpoint status code issues


**Inheritance**

EndpointStatusCodeException


### StatusCodeMetadata

class
Class to store attributes related to status code metadata

#### Constructors
##### `public StatusCodeMetadata(VCC_Endpoint_Status_Code_Range__mdt range, Integer statusCode)`

Constructs a StatusCodeMetadata object with parameters for a Status Code and a Metadata driven range.

###### Parameters

|Param|Description|
|---|---|
|`range`|The `VCC_Endpoint_Status_Code_Range__mdt` metadata parameter specifying a range.|
|`statusCode`|An Integer parameter for specifying the status code.|

##### `public StatusCodeMetadata(VCC_Endpoint_Status_Code__mdt range, Integer statusCode)`

Constructor for StatusCodeMetadata class.

###### Parameters

|Param|Description|
|---|---|
|`range`|Input VCC_Endpoint_Status_Code__mdt object|
|`statusCode`|Input Integer as statusCode Using these parameters, a StatusCodeMetadata object will be instantiated. The values of 'range' and 'statusCode' will be used to set the appropriate attributes for the object. 'isRange' attribute would be set to false. This method does not return any value.|

##### `public StatusCodeMetadata()`

default empty constructor

---
#### Properties

##### `public illustrationVariant` → `String`


getter and setter for illustrationVariant

##### `public isRange` → `Boolean`


getter and setter for isRange

##### `public message` → `String`


getter and setter for message

##### `public statusCode` → `Integer`


getter and setter for statusCode

##### `public subMessage` → `String`


getter and setter for subMessage

##### `public type` → `String`


getter and setter for type

---
#### Methods
##### `public void setProps(VCC_Endpoint_Status_Code_Configuration__mdt config)`

Sets the properties of the instance with the values from the given custom metadata record.

###### Parameters

|Param|Description|
|---|---|
|`config`|The custom metadata record (of type VCC_Endpoint_Status_Code_Configuration__mdt)               used to set the instance properties|


**Property** message It is set to the value of VCC_Message__c field from the config parameter


**Property** subMessage It is set to the value of VCC_SubMessage__c field from the config parameter


**Property** type It is set to the value of VCC_Type__c field from the config parameter


**Property** illustrationVariant It is set to the value of VCC_Illustration_Variant__c field                               from the config parameter

---

---
