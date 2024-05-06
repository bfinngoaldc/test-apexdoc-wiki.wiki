## Methods
### `public static void responseInterceptTest()`

`ISTEST`
### `public static void sendOverrideTest()`

`ISTEST`
---
## Classes
### InterceptTestClass

**Implemented types**

[VCC_HttpService.Intercept](VCC_HttpService.Intercept)

#### Fields

##### `public interceptedRequest` → `HttpRequest`


##### `public interceptedResponse` → `HttpResponse`


---
#### Methods
##### `public HttpRequest interceptHttpRequest(HttpRequest request)`
##### `public HttpResponse interceptHttpResponse(HttpResponse response)`
---

### SendOverrideTestClass

**Implemented types**

[VCC_HttpService.SendOverride](VCC_HttpService.SendOverride)

#### Fields

##### `public overriden` → `Boolean`


---
#### Methods
##### `public HttpResponse sendHttpRequest(HttpRequest request)`
---

---
