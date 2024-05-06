
Additional Signers RQ object


**Inheritance**

[VCC_BaseRQ](./VCC_BaseRQ.md)
 &gt; 
VCC_VdifGetAdditionalSignersRQ


**Author** Liberty


**Since** 01/07/2024

## Constructors
### `public VCC_VdifGetAdditionalSignersRQ()`

constructor method

### `public VCC_VdifGetAdditionalSignersRQ(VCC_VdifParameters vdifParameters)`

Constructor with vdifParameters object argument

#### Parameters

|Param|Description|
|---|---|
|`vdifParameters`||

### `public VCC_VdifGetAdditionalSignersRQ(String providername, String providerUserId, String providerLoginSiteCode, String itemId, List<String> supplementalParameters)`

Constructor with arguments

#### Parameters

|Param|Description|
|---|---|
|`providername`||
|`providerUserId`||
|`providerLoginSiteCode`||
|`itemId`||
|`supplementalParameters`||

---
## Fields

### `public authToken` → `String`


### `public consumingAppPassword` → `String`


### `public consumingAppToken` → `String`


### `public itemId` → `String`


### `public providerLoginSiteCode` → `String`


### `public providerName` → `String`


### `public providerUserId` → `String`


### `public requestingApp` → `String`


### `public supplementalParameters` → `List<String>`


---
## Methods
### `public override Boolean isValid()`

Ensures validity by checking for any blank fields

#### Returns

|Type|Description|
|---|---|
|`Boolean`|`Boolean`|

---
