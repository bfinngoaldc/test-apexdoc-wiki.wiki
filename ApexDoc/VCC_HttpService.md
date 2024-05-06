### `private http` → `Http`


### `public persistIntercept` → `Boolean`


### `public persistOverride` → `Boolean`


### `private serviceController` → `Controller`


---
## Methods
### `public static HttpResponse send(HttpRequest request)`
### `private static void resetServiceController()`
### `public static void setIntercept(Intercept intercept)`
### `public static void setOverride(SendOverride sendOverride)`
---
## Classes
### Controller
#### Properties

##### `public intercept` → `Intercept`


##### `public sendOverride` → `SendOverride`


---
#### Methods
##### `public HttpRequest interceptRequest(HttpRequest request)`
##### `public HttpResponse interceptResponse(HttpResponse response)`
##### `public HttpResponse send(HttpRequest request)`
---

---
## Interfaces
### Intercept
#### Methods
##### `public HttpResponse interceptHttpResponse(HttpResponse response)`
##### `public HttpRequest interceptHttpRequest(HttpRequest request)`
---

### SendOverride
#### Methods
##### `public HttpResponse sendHttpRequest(HttpRequest request)`
---

