

**Author** : George Elias


**Group** : Liberty IT Solutions


**Last** modified on  : 03-22-2022


**Last** modified by  : George Elias Modifications Log Ver   Date         Author                               Modification 1.0   03-22-2022   George Elias                          Initial Version

## Methods
### `public static List<Map<String,String>> fetchPicklistOptions(String searchFieldName, String relatedWhereClause)`

`AURAENABLED`

Method to dynamically compile combobox options based on a look up field and where clause

#### Parameters

|Param|Description|
|---|---|
|`searchFieldName`|- API Name of the look up field to use to build combobox options|
|`relatedWhereClause`|- SOQL Where clause used as a look up filter|

#### Returns

|Type|Description|
|---|---|
|`List<Map<String,String>>`|List of maps that hold the combobox options|


**Author** George Elias | 03-22-2022

### `public static Map<String,List<sObject>> fetchCustomReportData(String whereClause, String searchId, String searchFieldName, String daySubField, String quarterSubClause)`

`AURAENABLED`

Method to dynamically compile SOQL queries used to cuild the report on the front end

#### Parameters

|Param|Description|
|---|---|
|`whereClause`|- SOQL Where clause used as the report filter|
|`searchId`|- related record Id used to filter the report data|
|`searchFieldName`|- Lookup API Name of the searchId parameter|
|`daySubField`|- API Name of the field used to build the sub count of the daily report|
|`quarterSubClause`|- SOQL Where clause used as a report filter for the sub quarterly report|

#### Returns

|Type|Description|
|---|---|
|`Map<String,List<sObject>>`|Map containing lists of report data|


**Author** George Elias | 03-22-2022

---
