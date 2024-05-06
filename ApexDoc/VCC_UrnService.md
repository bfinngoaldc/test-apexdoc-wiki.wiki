## Fields

### `public parseExceptionTemplate` → `String`


### `private privateInstance` → `VCC_UrnService`

`TESTVISIBLE` 

### `public urnPattern` → `String`


---
## Properties

### `public instance` → `VCC_UrnService`


boilerplate code start

---
## Methods
### `private static VCC_Stub stub()`

`TESTVISIBLE`
### `public void raiseParseException(String reason)`
### `public Urn parseUrn(String urnString)`

parses string into URN object

#### Parameters

|Param|Description|
|---|---|
|`urnString`||

#### Returns

|Type|Description|
|---|---|
|`Urn`|`Urn`|

### `public Boolean isValidUrn(String urnString)`

checks if valid if string argument matches regex

#### Parameters

|Param|Description|
|---|---|
|`urnString`||

#### Returns

|Type|Description|
|---|---|
|`Boolean`|`Boolean`|

### `public Boolean isValidUrn(Urn urn)`
#### Parameters

|Param|Description|
|---|---|
|`urn`||

#### Returns

|Type|Description|
|---|---|
|`Boolean`|`Boolean`|

---
## Classes
### VCC_UrnServiceException

custom UrnServiceException denoting parsing error during parseUrn method


**Inheritance**

VCC_UrnServiceException


---
