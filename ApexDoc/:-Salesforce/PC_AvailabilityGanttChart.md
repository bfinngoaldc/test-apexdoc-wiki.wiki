

**Author** : Edwin Schaeffer


**Group** : Salesforce


**Last** modified on  : 09-11-2023


**Last** modified by  : Edwin Schaeffer Modifications Log Ver   Date         Author                               Modification 1.0   09-11-2023   Edwin Schaeffer                     Initial Version

## Methods
### `public static Map<String,Object> getChartData(String startDateStr)`

`AURAENABLED`

`SUPPRESSWARNINGS`

: Fetches shift data, aggregates shift times, and organizes data given a date. The main driver for the Gantt Chart

#### Parameters

|Param|Description|
|---|---|
|`:`|Date formatted string in MM/DD/YYYY form|

#### Returns

|Type|Description|
|---|---|
|`Map<String,Object>`|: returns a complex object shifts by Service Resources organized by Skill.|

### `public static List<Object> getResources()`

`AURAENABLED`

: Fetches Service Resource and Skills Data to be used on the Gantt Chart

#### Returns

|Type|Description|
|---|---|
|`List<Object>`|: Returns a list of Skills-By-Resource complex object|

### `private static Decimal getHours(String strTime)`
### `private static String getHoursRangeString(String startTime, String endTime)`
---
