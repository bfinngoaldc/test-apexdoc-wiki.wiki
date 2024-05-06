Created Date 05/20/2022
Purpose: Controller class for FailureTable component

## Fields

### `private queryResults` → `List<Test_Run_Method_Result__c>`


---
## Properties

### `public testRunId` → `Id`


---
## Methods
### `public String getbaseURL()`

Gets the base url

#### Returns

|Type|Description|
|---|---|
|`String`|url|

### `public Map<String,List<Test_Run_Method_Result__c>> getFailureMap()`

Gets the failure record

#### Returns

|Type|Description|
|---|---|
|`Map<String,List<Test_Run_Method_Result__c>>`||

### `private void queryTestRun()`
---
