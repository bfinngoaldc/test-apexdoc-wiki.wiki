

**Inheritance**

VCC_VdifGetAdditionalSignersRS


**Author** Liberty


**Since** 01/07/2024

## Constructors
### `public VCC_VdifGetAdditionalSignersRS()`

contructor method

### `public VCC_VdifGetAdditionalSignersRS(VCC_BaseClient baseResponse)`

constructor method with baseResponse argument passed in

#### Parameters

|Param|Description|
|---|---|
|`baseResponse`||

---
## Fields

### `public taggedTextArray` → `VCC_VdifRSCommon`


taggedTextArray.results.taggedText is a `List&lt;VCC_VdifRSCommon.TaggedText&gt;` containing info on the signers added. taggedText[i].text is the DUZ of the signer taggedText[i].tag is the Site Code See VCC_VdifCommon for more information.

---
