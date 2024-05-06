

**Author** Kumar Balan


**Group** API - Bridg - Flags

## Fields

### `public FLAG_NAME_HIGH_RISK_FOR_SUICIDE` → `String`


### `public TYPE_FLAG` → `String`


### `public enviornment` → `String`


---
## Methods
### `public static VCC_FlagResponseWrp getFlags(VCC_FlagLightningRequestWrp flagReqWrp)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`flagReqWrp`||

#### Returns

|Type|Description|
|---|---|
|`VCC_FlagResponseWrp`|VCC_FlagResponseWrp|

### `public static String acknowledgeFlag(String recordId)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`recordId`||

#### Returns

|Type|Description|
|---|---|
|`String`|String|

### `public static List<FlagStatusResult> getFlagStatus(List<String> recordIds)`

`INVOCABLEMETHOD`
#### Parameters

|Param|Description|
|---|---|
|`recordIds`||

#### Returns

|Type|Description|
|---|---|
|`List<FlagStatusResult>`|List<FlagStatusResult>|

---
## Classes
### FlagStatusResult

invocable variable used in flows


**Author** Allan Flores


**Group** BAH

#### Fields

##### `public isHighRiskForSuicide` → `Boolean`

`INVOCABLEVARIABLE` 

---

---
