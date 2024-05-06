
Vdif Create Addendum RQ object


**Inheritance**

[VCC_BaseRQ](../Miscellaneous/VCC_BaseRQ.md)
 &gt; 
VCC_VdifCreateAddendumRQ


**Author** Liberty


**Since** 01/08/2024


**Group** VAHC

## Constructors
### `public VCC_VdifCreateAddendumRQ(VCC_VdifParameters vdifParameters)`

constructor with vdif parameters as arguement

#### Parameters

|Param|Description|
|---|---|
|`vdifParameters`||

### `public VCC_VdifCreateAddendumRQ(String itemId, String type, String criteria, String providerLoginSiteCode, String providerUserId)`

constructor with params as arguments

#### Parameters

|Param|Description|
|---|---|
|`itemId`||
|`type`||
|`criteria`||
|`providerLoginSiteCode`||
|`providerUserId`||

### `public VCC_VdifCreateAddendumRQ()`

default constructor

---
## Fields

### `public authToken` → `String`


### `public consumingAppPassword` → `String`


### `public consumingAppToken` → `String`


### `public criteria` → `String`


### `public itemId` → `String`


### `public providerLoginSiteCode` → `String`


### `public providerName` → `String`


### `public providerUserId` → `String`


### `public requestingApp` → `String`


### `public type` → `String`


---
## Methods
### `public override Boolean isValid()`

check if valid based on if fields are empty/blank

#### Returns

|Type|Description|
|---|---|
|`Boolean`|`Boolean`|

---
