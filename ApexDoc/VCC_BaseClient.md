### `public VCC_BaseClient(Set<VCC_BaseClient.ClientOption> options)`
---
## Fields

### `public CLIENT_OPTIONS` → `Set<ClientOption>`


### `private EXCEPTION_TEMPLATE` → `String`


---
## Properties

### `public appName` → `String`


### `public callback` → `Callable`


### `public serviceName` → `String`


---
## Methods
### `protected HTTPRequest createHttpRequest(String httpRequestMethod, Object requestBody)`
### `protected void setAppName(String appName)`
### `protected void setServiceName(String serviceName)`
### `protected BaseResponse send(HttpRequest req)`
### `protected void handleStatusCode(BaseResponse baseResponse)`
---
## Enums
### ClientOption

### ResponseType

---
## Classes
### BaseResponse
#### Constructors
##### `public BaseResponse()`
##### `public BaseResponse(HttpResponse res, String serviceName, String appName)`
##### `public BaseResponse(BaseResponse res)`
---
#### Properties

##### `public exceptions` → `List&lt;Exception&gt;`

`AURAENABLED` 

##### `public httpResponse` → `HttpResponse`

`AURAENABLED` 

##### `public statusCode` → `Integer`

`AURAENABLED` 

##### `public statusCodeMetadata` → `List&lt;VCC_EndpointService.StatusCodeMetadata&gt;`

`AURAENABLED` 

##### `public type` → `VCC_BaseClient`

`AURAENABLED` 

---
#### Methods
##### `private VCC_BaseClient handleStatusCode(Integer code)`
---

### HttpStatusCodeException

**Inheritance**

HttpStatusCodeException


---
