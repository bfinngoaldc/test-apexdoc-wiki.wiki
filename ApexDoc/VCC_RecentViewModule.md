
**Inheritance**

VCC_RecentViewModule


**Author** VAHC Liberty IT


**Since** 9/2/2021


**Group** 

## Fields

### `private INVALID_ID_MSG` → `String`

`TESTVISIBLE` 

### `private INVALID_VIEW_TYPE_MSG` → `String`

`TESTVISIBLE` 

### `public TYPE_FACILITY_ACCESS` → `String`


### `public TYPE_FLAGS` → `String`


### `public TYPE_IN_PATIENT` → `String`


### `public TYPE_SENSITIVE_PATIENT` → `String`


### `public TYPE_VERIFY_PATIENT` → `String`


### `private accountModule` → `VCC_AccountModule`


### `private idModule` → `VCC_IdModule`


---
## Methods
### `public Boolean isValidRecentViewType(String type)`
#### Parameters

|Param|Description|
|---|---|
|`type`||

#### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean|

### `public void validateRecentViewType(String type)`
#### Parameters

|Param|Description|
|---|---|
|`type`||

#### Returns

|Type|Description|
|---|---|
|`void`||

### `public void acknowledgeRecentView(string recordId, string vccType)`

call to acknowledge recent view record for a specified patien.

#### Parameters

|Param|Description|
|---|---|
|`recordId`||
|`type`||

#### Returns

|Type|Description|
|---|---|
|`void`||

### `public VCC_Recent_View__c insertNewRecentView(Object accountId, String type)`

call to generate or get the latest recent view record for the current user.

#### Parameters

|Param|Description|
|---|---|
|`recordId`||
|`type`||

#### Returns

|Type|Description|
|---|---|
|`VCC_Recent_View__c`|VCC_Recent_View__c|

---
## Classes
### RecentViewModuleException



**Inheritance**

RecentViewModuleException


**Author** VAHC Liberty IT


**Since** 9/2/2021


**Group** 


---
