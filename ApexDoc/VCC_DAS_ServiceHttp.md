

**Author** Booz Allen Hamilton

## Fields

### `private BAD_STATUS_CODE_TEMPLATE` → `String`

`TESTVISIBLE` 

### `private INVALID_REQUEST_MESSAGE` → `String`

`TESTVISIBLE` 

### `private TRANSACTION_ID_HEADER_KEY` → `String`

`TESTVISIBLE` 

### `private http` → `Http`


---
## Methods
### `public HttpRequest createPostRequest(VCC_DAS endpoint, VCC_DAS_BaseRQ requestBody, Id recordId)`

Creates an `HttpRequest` post request with the endpoint and body provided.

#### Parameters

|Param|Description|
|---|---|
|`endpoint`|A `VCC_DAS_Endpoint` that directs the method to construct the proper request endpoint.|
|`requestBody`|A `VCC_DAS_BaseRQ` to become the request body.|

#### Returns

|Type|Description|
|---|---|
|`HttpRequest`|An `HttpRequest` POST request.|

### `public String send(HttpRequest httpRequest)`

Sends an HttpRequest

#### Parameters

|Param|Description|
|---|---|
|`request`|the `HttpRequest`|

#### Returns

|Type|Description|
|---|---|
|`String`|the `HttpResponse`|

### `public void validateResponse(HttpResponse httpResponse)`
### `public void validateBody(VCC_DAS_BaseRQ baseRq)`

Validates a `VCC_DAS_BaseRQ` by calling its overloaded isValid mehod

#### Parameters

|Param|Description|
|---|---|
|`baseRq`|the `VCC_DAS_BaseRQ`|

### `private void raiseStatusCodeException(HttpResponse httpResponse)`

`TESTVISIBLE`

throws a StatusCodeException with info from the HttpResponse

#### Parameters

|Param|Description|
|---|---|
|`httpResponse`|The `HttpResponse` that has a bad status code. In this case status code != 200|

---
## Classes
### CreateRequestException

**Inheritance**

[VCC_DAS_Exception](./VCC_DAS_Exception.md)
 &gt; 
CreateRequestException


### InvalidRequestException

**Inheritance**

[VCC_DAS_Exception](./VCC_DAS_Exception.md)
 &gt; 
InvalidRequestException


### RemoteServiceException

**Inheritance**

[VCC_DAS_Exception](./VCC_DAS_Exception.md)
 &gt; 
RemoteServiceException


### StatusCodeException

**Inheritance**

[VCC_DAS_Exception](./VCC_DAS_Exception.md)
 &gt; 
StatusCodeException

#### Fields

##### `private responseBody` → `String`


##### `private status` → `String`


##### `private statusCode` → `Integer`


---

---
