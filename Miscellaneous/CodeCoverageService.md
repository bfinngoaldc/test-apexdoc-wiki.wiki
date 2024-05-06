Created Date 05/27/2022
Purpose: Service Class for CodeCoverage related processes

## Methods
### `public List<CodeCoverage__c> getCodeCoverageForUnmanagedItems()`

Gets code coverage from the tooling api and wraps the results into CodeCoverage__c records

#### Returns

|Type|Description|
|---|---|
|`List<CodeCoverage__c>`|List<CodeCoverage__c>|

### `public static String getOrgCodeCoverage()`

Builds the query to get the org wide code coverage and calls tooling api

#### Returns

|Type|Description|
|---|---|
|`String`|- json response|

### `public static String getClassCodeCoverageFromToolingAPI()`

Builds the query to get the code coverage for each class/trigger and calls tooling api

#### Returns

|Type|Description|
|---|---|
|`String`|- json response|

### `public static List<CodeCoverage__c> getCoverageUnderSeventyFiveForRun(Id testRunId)`

Gets CodeCoverage__c under 75% coverage for a test run

#### Parameters

|Param|Description|
|---|---|
|`testRunId`|- test run record id|

#### Returns

|Type|Description|
|---|---|
|`List<CodeCoverage__c>`|List<CodeCoverage__c>|

---
