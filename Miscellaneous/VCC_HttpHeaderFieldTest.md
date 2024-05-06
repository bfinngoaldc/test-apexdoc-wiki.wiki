## Fields

### `private HTTP_DELIMITER_CHARS` → `Set<String>`


---
## Properties

### `private allVChar` → `Set<String>`


---
## Methods
### `private static void unitTwoArgConstructorPositive()`

`ISTEST`
### `private static void unitTwoArgConstructorBadNameNegative()`

`ISTEST`
### `private static void unitTwoArgConstructorNullValueNegative()`

`ISTEST`
### `private static void unitValidateHeaderNamePositive()`

`ISTEST`
### `private static void unitValidateHeaderNameDelimitersNegative()`

`ISTEST`
### `private static void unitValidateHeaderNameNullNegative()`

`ISTEST`
### `private static void unitRaiseInvalidHeaderNameExceptionPositive()`

`ISTEST`
### `private static void unitAddToPositive()`

`ISTEST`
### `private static void unitHeaderValuePermissibleTestPositive()`

`ISTEST`

Pretty sure any valid Apex String is permissible as a header value... The only thing Salesforce docs say is "Limit 100 KB" but that doesn't seem to be enforced https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_classes_restful_http_httprequest.htm#apex_System_HttpRequest_setHeader

---
## Classes
### TestHeader

`SUPPRESSWARNINGS`

test header for testing


**Inheritance**

[VCC_HttpHeaderField](./VCC_HttpHeaderField.md)
 &gt; 
TestHeader

#### Constructors
##### `private TestHeader(String name, String value)`

`TESTVISIBLE`

two-arg constructor for testing

###### Parameters

|Param|Description|
|---|---|
|`name`||
|`value`||

---

---
