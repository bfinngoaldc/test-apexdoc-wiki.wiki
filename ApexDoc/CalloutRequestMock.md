
Author:Jaren Yach
Created Date 05/06/2022
Purpose: This class is used for mocking http callouts


**Implemented types**

[HttpCalloutMock](HttpCalloutMock)

## Constructors
### `public CalloutRequestMock(Integer code, String status, String body, Map<String,String> responseHeaders)`
### `public CalloutRequestMock(Integer code, String status, Blob body, Map<String,String> responseHeaders)`
---
## Fields

### `protected bodyAsBlob` → `Blob`


### `protected bodyAsString` → `String`


### `protected code` → `Integer`


### `protected responseHeaders` → `Map<String,String>`


### `protected status` → `String`


---
## Methods
### `public HttpResponse respond(HttpRequest req)`
---
