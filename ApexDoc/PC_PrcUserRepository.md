

**Inheritance**

PC_PrcUserRepository


**Author** Booz Allen


**Since** 

## Constructors
### `public PC_PrcUserRepository()`

Constructor function for PC_PrcUserRepository. Calls super constructor which sets this.sObjectType to 'PC_User__c'

---
## Methods
### `public List<PC_User__c> fetchPrcUserByUserId(Id userId)`

Retrieves the PC_User__c record related the the current running user

#### Parameters

|Param|Description|
|---|---|
|`userId`|the salesforce user Id of the current running user|

#### Returns

|Type|Description|
|---|---|
|`List<PC_User__c>`|`List<PC_User__c>` List of PrC User records returned by the query (Will only be one or zero records)|

### `public PC_User__c upsertPrcUser(PC_User__c prcUser)`

Upserts the PC_User__c record, but checks for a pre-existing PC_User__c for the same sf User Id prior to upsert to help prevent duplicates

#### Parameters

|Param|Description|
|---|---|
|`prcUser`|PC_User__c to be upserted (generally the running user's respective PC_User__c record)|

#### Returns

|Type|Description|
|---|---|
|`PC_User__c`|`PC_User__c` PC_User record post-upsert|

---
