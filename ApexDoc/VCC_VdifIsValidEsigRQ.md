
VDif is Valid Esig RQ object definitions


**Inheritance**

[VCC_BaseRQ](./VCC_BaseRQ.md)
 &gt; 
VCC_VdifIsValidEsigRQ


**Author** Liberty


**Since** 01/07/2024

## Constructors
### `public VCC_VdifIsValidEsigRQ(VCC_VdifProvider vdifProvider)`

constructor mehod given vdifProvider object as argument

#### Parameters

|Param|Description|
|---|---|
|`vdifProvider`||

### `public VCC_VdifIsValidEsigRQ(VCC_VdifParameters vdifParameters)`

constructor mehod given vdifParameters object as argument

#### Parameters

|Param|Description|
|---|---|
|`vdifParameters`||

### `public VCC_VdifIsValidEsigRQ(String providerLoginSiteCode, String providerName, String providerUserId, String criteria)`

constructor mehod given arguments

#### Parameters

|Param|Description|
|---|---|
|`providerLoginSiteCode`||
|`providerName`||
|`providerUserId`||
|`criteria`||

### `public VCC_VdifIsValidEsigRQ()`

default constructor method

---
## Fields

### `public authToken` → `String`


### `public consumingAppPassword` → `String`


### `public consumingAppToken` → `String`


### `public criteria` → `String`


### `public providerLoginSiteCode` → `String`


### `public providerName` → `String`


### `public providerUserId` → `String`


### `public requestingApp` → `String`


---
## Methods
### `public override Boolean isValid()`

Checks for validity based on if fields are null/blank

#### Returns

|Type|Description|
|---|---|
|`Boolean`|`Boolean`|

---
