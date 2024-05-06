

**Author** Booz Allen Hamilton

## Methods
### `public static List<Result> isValidEsig(List<Request> flowIsValidEsigRequestList)`

`INVOCABLEMETHOD`

The flow-exposed invocable method for validating an e-signature on VistA

#### Parameters

|Param|Description|
|---|---|
|`flowIsValidEsigRequestList`||

#### Returns

|Type|Description|
|---|---|
|`List<Result>`|`List<IsValidEsigResult>`|

---
## Classes
### FlowIsValidEsigException

**Inheritance**

[VCC_DAS_Exception](./VCC_DAS_Exception.md)
 &gt; 
FlowIsValidEsigException


### Request

flow-exposed apex type for isValidEsig

#### Fields

##### `public criteria` → `String`

`INVOCABLEVARIABLE` 

##### `public providerLoginSiteCode` → `String`

`INVOCABLEVARIABLE` 

##### `public providerName` → `String`

`INVOCABLEVARIABLE` 

##### `public providerUserId` → `String`

`INVOCABLEVARIABLE` 

##### `public recordId` → `Id`

`INVOCABLEVARIABLE` 

---

### Result

flow-exposed apex type for isValidEsig

#### Constructors
##### `public Result(VCC_DAS_IsValidEsigRS isValidEsigRs)`
---
#### Fields

##### `public isValid` → `Boolean`

`INVOCABLEVARIABLE` 

---

---
