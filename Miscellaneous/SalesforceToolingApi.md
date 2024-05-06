Created Date 05/06/2022
Purpose: This class is used to make callouts into the org using
the Salesforce Tooling api.


**Inheritance**

[BaseSalesforceApi](./BaseSalesforceApi.md)
 &gt; 
SalesforceToolingApi

## Constructors
### `public SalesforceToolingApi()`
### `public SalesforceToolingApi(Boolean useVFPageForSession)`
---
## Fields

### `public API_VERSION` → `String`


### `private baseUrl` → `String`


### `private calloutAttempt` → `Integer`


### `private endpoint` → `String`


### `private httpRequest` → `HttpRequest`


### `protected sessionId` → `String`

*Inherited*

---
## Methods
### `public SalesforceToolingApi setURL(String endpoint)`

Sets the endpoint to call.

#### Parameters

|Param|Description|
|---|---|
|`endpoint`||

#### Returns

|Type|Description|
|---|---|
|`SalesforceToolingApi`|SalesforceToolingApi|

### `public SalesforceToolingApi setRequestBody(Map<String,Object> reqObject)`

Builds the json body

#### Parameters

|Param|Description|
|---|---|
|`reqObject`|- generic object map|

#### Returns

|Type|Description|
|---|---|
|`SalesforceToolingApi`|SalesforceToolingApi|

### `public String doGET()`

Sets the http method to GET and does callout

#### Returns

|Type|Description|
|---|---|
|`String`|http response body|

### `public String doPatch()`

Sets the http method to Patch and does callout

#### Returns

|Type|Description|
|---|---|
|`String`|http response body|

### `public QueryResult getProfileByIds(Set<Id> profileIds)`

This method will call the Tooling api to get profile details based on a set of profile ids

#### Parameters

|Param|Description|
|---|---|
|`profileIds`|- The set of profile ids to query|

#### Returns

|Type|Description|
|---|---|
|`QueryResult`|QueryResult|

### `public QueryResult getUnmanagedClasses()`

Gets ApexClass records that are unmanaged

#### Returns

|Type|Description|
|---|---|
|`QueryResult`|QueryResult|

### `public QueryResult getUnmanagedTriggers()`

Gets ApexTrigger records that are unmanaged

#### Returns

|Type|Description|
|---|---|
|`QueryResult`|QueryResult|

### `public String doGetQuery(String query)`
### `private String doCallOut()`

Performs Callout using tooling api

#### Returns

|Type|Description|
|---|---|
|`String`|http response body|

### `private void setToolingAPIURL()`

Sets the base url for the tooling api.  Calling the api from a sandbox requires the instance name.

### `private Boolean canRetry()`

Determines if the api call can happen again or not.

#### Returns

|Type|Description|
|---|---|
|`Boolean`||

---
## Classes
### QueryResult
#### Fields

##### `public entityTypeName` → `String`


##### `public nextRecordsUrl` → `String`


##### `public queryLocator` → `String`


##### `public records` → `List&lt;Record&gt;`


##### `public size` → `Integer`


##### `public totalSize` → `Integer`


---

### Record

Base class for records

#### Fields

##### `public FullName` → `String`


##### `public Id` → `String`


##### `public Name` → `String`


---

---
