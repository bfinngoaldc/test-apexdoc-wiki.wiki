
Get Providerrs By Site RS object definitions


**Inheritance**

VCC_VdifGetProvidersBySiteRS


**Author** Libety


**Since** 01/07/2024

## Constructors
### `public VCC_VdifGetProvidersBySiteRS()`

default constructor

### `public VCC_VdifGetProvidersBySiteRS(VCC_BaseClient baseResponse)`

Constructory with baseResponse as argument

#### Parameters

|Param|Description|
|---|---|
|`baseResponse`||

---
## Fields

### `public taggedProviderArray` → `TaggedProviderArray`


---
## Classes
### ArrayOfProviderTO

Provider Array object

#### Constructors
##### `public ArrayOfProviderTO()`

default constructor

---
#### Fields

##### `public providerTO` → `List&lt;ProviderTO&gt;`


---

### ProviderTO

ProviderTO object

#### Constructors
##### `public ProviderTO()`

default constructor

---
#### Fields

##### `public duz` → `String`


##### `public fault` → `VCC_VdifRSCommon`


##### `public loginSiteCode` → `String`


##### `public providername` → `String`


##### `public providertitle` → `String`


---

### TaggedProviderArray

Tagged Provider Array object definition

#### Constructors
##### `public TaggedProviderArray()`

default constructor

---
#### Fields

##### `public count` → `Long`


##### `public fault` → `VCC_VdifRSCommon`


##### `public providers` → `ArrayOfProviderTO`


##### `public tag` → `String`


---

---
