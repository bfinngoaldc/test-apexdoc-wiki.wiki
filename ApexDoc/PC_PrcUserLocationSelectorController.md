

**Author** Booz Allen


**Since** 2024

## Fields

### `private visiblePrcUserRepo` → `PC_PrcUserRepository`

`TESTVISIBLE` 

---
## Properties

### `private prcUserRepo` → `PC_PrcUserRepository`


---
## Methods
### `public static PC_User__c getPrcUser(Id userId)`

`AURAENABLED`

fetches PC_User__c based on the supplied userId

#### Parameters

|Param|Description|
|---|---|
|`userId`|the running user's Id|

#### Returns

|Type|Description|
|---|---|
|`PC_User__c`|`PC_User__c` running user's respective PC_User record|

#### Throws

|Exception|Description|
|---|---|
|`QueryException`||

### `public static PC_User__c savePrcUser(PC_User__c prcUser)`

`AURAENABLED`

upserts the PC_User__c record (currently, only net new or update with changes to the Current_Location__c field)

#### Parameters

|Param|Description|
|---|---|
|`prcUser`|current running user's PC_User__c record (matched via User_ID__c field)|

#### Returns

|Type|Description|
|---|---|
|`PC_User__c`|`PC_User__c` upserted record|

#### Throws

|Exception|Description|
|---|---|
|`DmlException`||

---
