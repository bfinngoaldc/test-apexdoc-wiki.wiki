Created Date 05/20/2022
Purpose: Controller class for TestRun Admin tab

## Methods
### `public static List<Id> scheduleTestRuns()`

`AURAENABLED`

Schedule Test runs

#### Returns

|Type|Description|
|---|---|
|`List<Id>`|- Job ids|

### `public static Id runTests()`

`AURAENABLED`

Initiates test run

#### Returns

|Type|Description|
|---|---|
|`Id`|- Test_Run__c Id|

### `public static List<CronTrigger> getScheduledTestRuns()`

`AURAENABLED`

Gets the current CronTrigger records for automated test runs

#### Returns

|Type|Description|
|---|---|
|`List<CronTrigger>`|- List<CronTrigger>|

### `public static String getOrgWideCodeCoverage()`

`AURAENABLED`
---
