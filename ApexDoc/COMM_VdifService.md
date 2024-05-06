### `private REQUIRED_FIELDS_MAP` → `Map<String,Set<String>>`

`TESTVISIBLE` 

### `private VDIF_MISSING_OR_INVALID_FIELD_MESSAGE` → `String`

`TESTVISIBLE` 

### `private VDIF_SERVICE_EXCEPTION_MESSAGE` → `String`


---
## Methods
### `public static COMM_VdifResponseParser callService(String serviceName, Map<String,Object> body)`
---
## Classes
### MissingOrInvalidParameterException

`TESTVISIBLE`

**Inheritance**

MissingOrInvalidParameterException


### ServiceNotConfiguredException

`TESTVISIBLE`

**Inheritance**

ServiceNotConfiguredException


### VdifException

`TESTVISIBLE`

**Inheritance**

VdifException


### VdifHttpRequest

`TESTVISIBLE`
#### Constructors
##### `public VdifHttpRequest(String serviceName)`
---
#### Fields

##### `private body` → `String`


##### `private req` → `HttpRequest`


##### `private requiredFields` → `Set&lt;String&gt;`


---
#### Methods
##### `public void setBody(Map&lt;String,Object&gt; body)`
##### `private Boolean validateRequestBody(Map&lt;String,Object&gt; body)`
##### `public HttpResponse send()`
---

---
