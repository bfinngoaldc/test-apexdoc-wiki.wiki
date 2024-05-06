
: controller for pcLocationsRelatedList LWC component


**Author** : WagnerJ


**BAH** 


**Group** :


**Last** modified on  : 01-12-2023


**Last** modified by  : WagnerJ


**BAH** 

## Fields

### `private throwException` → `Boolean`

`TESTVISIBLE` 

---
## Methods
### `public static PC_RelatedListHelper getLocations(Id territoryId, Boolean includeDirectVISNs, Boolean includeIndirectVISNs)`

`AURAENABLED`

Get list of locations for table display. Locations are directly related to the Territory through TerritoryLocation junction and indirectly related to the territory through the Locations' child VISNs via VISNTerritory junctions and the ConsortiumTerritory-Consortium-ConsortiumVISN object schema. View these four objects (Territory, Location, VISN, Consortium) and their junctions in the schema builder for a better understanding of the relationships. Note: If FSL is enabled in an org, the standard Location object must use "Schema.Location" in all references. There is a System type called Location, and also a Schema type called Location. The latter is what you query for, but the former is the default assumed by the compiler, and it is currently unable to disambiguate.

#### Parameters

|Param|Description|
|---|---|
|`territoryId`|- the context territory's Salesforce ID|
|`includeDirectVISNs`|- include locations related to VISNs directly related to the territory|
|`includeIndirectVISNs`|- include locations related to VISNs indirectly related to the territory through Consortiums|

#### Returns

|Type|Description|
|---|---|
|`PC_RelatedListHelper`|PC_RelatedListHelper.RelatedListResults|


**Author** WagnerJ


**BAH** | 01-12-2023

### `public static String saveRecords(Id territoryId, String originalSelectedRecordIds, String selectedRecordIds)`

`AURAENABLED`

After submit button press, creates and deletes Territory Location junctions based on the users selections/deselections on the related list components table of Locations

#### Parameters

|Param|Description|
|---|---|
|`territoryId`|context territory|
|`originalSelectedRecordIds`|Locations originally related to the territory on LWC load|
|`selectedRecordIds`|Locations currently selected on the LWC table upon submit button press|

#### Returns

|Type|Description|
|---|---|
|`String`|String|


**Author** WagnerJ


**BAH** | 01-20-2023

---
