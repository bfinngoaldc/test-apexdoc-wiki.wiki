

**Author** 


**Group** 

## Fields

### `private accountModule` → `VCC_AccountModule`


### `private recentViewModule` → `VCC_RecentViewModule`


---
## Methods
### `public static Boolean showOwnAccountPopup(Id accountId)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`accountId`||

#### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean|

### `public static VCC_Recent_View__c getsertRecentView(Id accountId, String recentViewType)`

`AURAENABLED`

'get' the most recent view of the specified recentViewType if no record found, or record found does not match he accountId 'insert' a new recent view and return that 'getsert'

### `public static void acknowledgeRecentView(Id accountId, string recentViewType)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`accountId`||
|`recentViewType`||

#### Returns

|Type|Description|
|---|---|
|`void`||

---
## Classes
### AccountPopupException

Account Popup Exception


**Inheritance**

AccountPopupException


**Author** 


**Group** 


---
