Created Date 05/13/2022
Purpose: This class is used to make callouts into the org using
the Salesforce Rest api.


**Inheritance**

[BaseSalesforceApi](./BaseSalesforceApi.md)
 &gt; 
SalesforceRestApi

## Constructors
### `public SalesforceRestApi()`

Constructor

### `public SalesforceRestApi(Boolean useVFPageForSession)`
---
## Fields

### `public API_VERSION` → `String`


### `private httpRequest` → `HttpRequest`


### `private restAPIURL` → `String`


### `protected sessionId` → `String`

*Inherited*

---
## Methods
### `public SalesforceRestApi setURL(String endpoint)`

Set the URL to call

#### Parameters

|Param|Description|
|---|---|
|`endpoint`|- Endpoint to call|

#### Returns

|Type|Description|
|---|---|
|`SalesforceRestApi`|SalesforceRestApi|

### `public SalesforceRestApi setHeader(String key, String value)`

Add headers

#### Parameters

|Param|Description|
|---|---|
|`key`|- key|
|`value`|- va;ie|

#### Returns

|Type|Description|
|---|---|
|`SalesforceRestApi`|SalesforceRestApi|

### `public SalesforceRestApi setBody(String body)`

Set the Request Body

#### Parameters

|Param|Description|
|---|---|
|`body`|-Request body|

#### Returns

|Type|Description|
|---|---|
|`SalesforceRestApi`|SalesforceRestApi|

### `public String doPost()`

Makes api callout with POST method

#### Returns

|Type|Description|
|---|---|
|`String`|- response body|

### `private String doCallOut()`

Does the API Call Out

#### Returns

|Type|Description|
|---|---|
|`String`|response|

---
