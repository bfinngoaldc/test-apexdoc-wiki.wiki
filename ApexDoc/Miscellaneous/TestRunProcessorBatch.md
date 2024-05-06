Created Date 05/20/2022
Purpose: Processes Test_Run__c records.  Once all tests are completed Test_Run_Method_Result__c record are created.


**Implemented types**

[Database.Batchable&lt;SObject&gt;](Database.Batchable&lt;SObject&gt;)
, 
[Schedulable](Schedulable)
, 
[Database.AllowsCallouts](Database.AllowsCallouts)

## Methods
### `public Database start(Database context)`
### `public void execute(Database context, List<Test_Run__c> testRuns)`
### `public void finish(Database context)`
### `private Boolean allTestsComplete(String parentJobIds)`

Checks if all tests are completed

#### Parameters

|Param|Description|
|---|---|
|`parentJobIds`|-r ec ids|

#### Returns

|Type|Description|
|---|---|
|`Boolean`|true or false|

### `private List<ApexTestQueueItem> getClassTestStatuses(String parentJobIds)`

Gets the apex unt test statuses

#### Parameters

|Param|Description|
|---|---|
|`parentJobIds`||

#### Returns

|Type|Description|
|---|---|
|`List<ApexTestQueueItem>`|List<ApexTestQueueItem>|

### `private List<ApexTestResult> getTestResults(String parentJobIds)`

Gets the unt tests results.

#### Parameters

|Param|Description|
|---|---|
|`parentJobIds`||

#### Returns

|Type|Description|
|---|---|
|`List<ApexTestResult>`|List<ApexTestResult>|

### `private String buildClassToMethodHash(String className, String method)`
### `public static void run()`

Easy way to run batch job

### `public void execute(SchedulableContext SC)`

Implementation of Schedulable interface

#### Parameters

|Param|Description|
|---|---|
|`SC`||

---
