
Author:Jaren Yach
Created Date 05/13/2022
Purpose: This class is used for mocking multiple http callouts


**Implemented types**

[HttpCalloutMock](HttpCalloutMock)

## Constructors
### `public MultiCalloutRequestMock(Map<String,HttpCalloutMock> requests)`
---
## Fields

### `private calloutIndex` → `Integer`


### `private requests` → `Map<String,HttpCalloutMock>`


### `private requestsByIndex` → `Map<Integer,HttpCalloutMock>`


---
## Methods
### `public HttpResponse respond(HttpRequest req)`
### `public void addRequestMock(String url, HttpCalloutMock mock)`
---
