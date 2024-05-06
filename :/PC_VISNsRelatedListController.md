
: Controller class for the visnsRelatedList LWC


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
### `public static PC_RelatedListHelper getVISNs(Id territoryId, Boolean includeIndirectVISNs)`

`AURAENABLED`

gets a list of all VISNs that are directly (and possible indirectly) related to the supplied territory Indirect VISNs are defined as VISNs that are related to the territory through a directly related Consortium

#### Parameters

|Param|Description|
|---|---|
|`territoryId`||
|`includeIndirectVISNs`||

#### Returns

|Type|Description|
|---|---|
|`PC_RelatedListHelper`|PC_RelatedListHelper.RelatedListResults|


**Author** WagnerJ


**BAH** | 03-20-2023

### `public static String saveRecords(Id territoryId, String originalSelectedRecordIds, String selectedRecordIds)`

`AURAENABLED`

After submit button press, creates and deletes VISN Territory junctions based on the users selections/deselections on the related list components table of VISNs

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
