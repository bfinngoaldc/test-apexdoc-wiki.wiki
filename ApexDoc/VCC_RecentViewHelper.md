

**Author** VAHC Liberty IT


**Since** 08/2023


**Group** 

## Fields

### `public TYPE_FACILITY_ACCESS` → `string`


### `public TYPE_FLAGS` → `string`


### `public TYPE_IN_PATIENT` → `string`


### `public TYPE_SENSITIVE_PATIENT` → `string`


### `public TYPE_VERIFY_PATIENT` → `string`


---
## Methods
### `public static VCC_Recent_View__c getRecentView(string recordId)`

call to generate or get the latest recent view record for the current user.

#### Parameters

|Param|Description|
|---|---|
|`recordId`||

#### Returns

|Type|Description|
|---|---|
|`VCC_Recent_View__c`|VCC_Recent_View__c|

### `public static boolean acknowledge(string recordId, string vccType)`

call to acknowledge a recent view type.

#### Parameters

|Param|Description|
|---|---|
|`recordId`||
|`type`||

#### Returns

|Type|Description|
|---|---|
|`boolean`|Boolean|

### `public static List<VCC_Recent_View__c> getRecentView(List<String> recordIds)`

`INVOCABLEMETHOD`

call to generate or get the latest recent view record for the current user for use in Flow.

#### Parameters

|Param|Description|
|---|---|
|`recordId`||
|`type`||

#### Returns

|Type|Description|
|---|---|
|`List<VCC_Recent_View__c>`|VCC_Recent_View__c|

---
