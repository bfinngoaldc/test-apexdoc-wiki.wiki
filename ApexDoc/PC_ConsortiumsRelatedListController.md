
: Controller class for the consortiumsRelatedList LWC


**Author** : WagnerJ


**BAH** 


**Group** :


**Last** modified on  : 01-20-2023


**Last** modified by  : WagnerJ


**BAH** 

## Fields

### `private throwException` → `Boolean`

`TESTVISIBLE` 

---
## Methods
### `public static PC_RelatedListHelper getConsortiums(Id territoryId)`

`AURAENABLED`

gets a list of all Consortiums that are directly related to the supplied territory in correct format for display in related list table on the LWC

#### Parameters

|Param|Description|
|---|---|
|`territoryId`||

#### Returns

|Type|Description|
|---|---|
|`PC_RelatedListHelper`|PC_RelatedListHelper.RelatedListResults|


**Author** WagnerJ


**BAH** | 03-20-2023

### `public static String saveRecords(Id territoryId, String originalSelectedRecordIds, String selectedRecordIds)`

`AURAENABLED`

After submit button press, creates and deletes Consortium  Territory junctions based on the users selections/deselections on the related list components table of Consortiums

#### Parameters

|Param|Description|
|---|---|
|`territoryId`||
|`originalSelectedRecordIds`||
|`selectedRecordIds`||

#### Returns

|Type|Description|
|---|---|
|`String`|String|


**Author** WagnerJ


**BAH** | 03-20-2023

---
