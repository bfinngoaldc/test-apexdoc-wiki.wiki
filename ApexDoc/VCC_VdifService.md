

**Author** Patrick Skamarak


**Since** 8/4/2021


**Group** API - VDIF


**See** [VCC_ProgressNoteController](../Object---VCC_Progress_Note__c/VCC_ProgressNoteController.md)

## Fields

### `private REQUIRED_FIELDS_MAP` → `Map<String,Set<String>>`

`TESTVISIBLE` 

### `private VDIF_MISSING_OR_INVALID_FIELD_MESSAGE` → `String`

`TESTVISIBLE` 

### `private VDIF_SERVICE_EXCEPTION_MESSAGE` → `String`


---
## Methods
### `public static VCC_VDIFResponseParser callService(String serviceName, Map<String,Object> body)`
#### Parameters

|Param|Description|
|---|---|
|`serviceName`||
|`body`||

#### Returns

|Type|Description|
|---|---|
|`VCC_VDIFResponseParser`|VCC_VDIFResponseParser|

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

Constructor

###### Parameters

|Param|Description|
|---|---|
|`serviceName`||

---
#### Fields

##### `private body` → `String`


##### `private req` → `HttpRequest`


##### `private requiredFields` → `Set&lt;String&gt;`


---
#### Methods
##### `public void setBody(Map&lt;String,Object&gt; body)`

Sets the body of the request

###### Parameters

|Param|Description|
|---|---|
|`body`||

##### `private Boolean validateRequestBody(Map&lt;String,Object&gt; body)`
##### `public HttpResponse send()`
---

---
