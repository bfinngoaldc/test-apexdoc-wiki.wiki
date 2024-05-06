classes that extend this will define a static final header name (bonus if its a custom label) to pass into super().
Either way, unit tests of extending classes should show that the header name is valid. Header
field-value string permits any valid String, at least, that's how I understand it. Hopefully unit
tests will adequately show that to be true.


**Author** Patrick Skamarak


**Since** 02/22/2024

## Constructors
### `protected VCC_HttpHeaderField(String name, String value)`

protected constructor for use in extended classes that validates and sets header name and value properties.

#### Parameters

|Param|Description|
|---|---|
|`name`|header field-name|
|`value`|header field-value|

#### Throws

|Exception|Description|
|---|---|
|``InvalidHeaderNameException``|is thrown if header name contains invalid characters|
|``NullHeaderValueException``|is thrown if value arg is null|


**See** [`VCC_HttpHeaderField.validateHeaderName`](`VCC_HttpHeaderField.validateHeaderName`)

---
## Fields

### `private INVALID_HEADER_NAME_EXCEPTION_MESSAGE` → `String`

`TESTVISIBLE` 

### `private NULL_HEADER_VALUE_EXCEPTION_MESSAGE` → `String`

`TESTVISIBLE` 

### `private name` → `String`

`TESTVISIBLE` 

### `private value` → `String`

`TESTVISIBLE` 

---
## Methods
### `private static void validateHeaderName(String name)`

`TESTVISIBLE`
### `public void addTo(HttpRequest httpRequest)`

Adds this header to the given HttpRequest

#### Parameters

|Param|Description|
|---|---|
|`httpRequest`|`HttpRequest` to add this header to|

### `private static void raiseInvalidHttpHeaderNameException(String name)`

`TESTVISIBLE`

formats and throws `InvalidHeaderNameException`

#### Parameters

|Param|Description|
|---|---|
|`name`|`String` name of http header field-name to place into the exception message|

#### Throws

|Exception|Description|
|---|---|
|`throws`|`InvalidHeaderNameException`|

---
## Classes
### InvalidHeaderNameException

`SUPPRESSWARNINGS`

Exception thrown in raiseInvalidHttpHeaderNameException


**Inheritance**

InvalidHeaderNameException


### NullHeaderValueException

`SUPPRESSWARNINGS`

Exception thrown when null is provided as a header field-value


**Inheritance**

NullHeaderValueException


---
