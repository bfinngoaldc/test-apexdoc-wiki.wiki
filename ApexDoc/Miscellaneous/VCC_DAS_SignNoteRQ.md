

**Inheritance**

[VCC_DAS_BaseRQ](./VCC_DAS_BaseRQ.md)
 &gt; 
VCC_DAS_SignNoteRQ

## Constructors
### `public VCC_DAS_SignNoteRQ()`
---
## Properties

### `public esig` → `String`


### `public noteIEN` → `String`


### `public providerLoginSiteCode` → `String`


### `public providerName` → `String`


### `public providerUserId` → `String`


---
## Methods
### `public override Boolean isValid()`

Determines if the request is valid for callout

#### Returns

|Type|Description|
|---|---|
|`Boolean`|`Boolean`|

### `protected String propertyGetter(String value)`

*Inherited*


DAS does not like null values and always expects a string of some kind. This method is used in the setters of all RQ class properties

---
