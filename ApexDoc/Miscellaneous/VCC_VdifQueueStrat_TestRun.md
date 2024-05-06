Test Run functionality.Each of these methods are called based on the output of each call.


**Implemented types**

[VCC_VdifQueueableCallback.Strategy](VCC_VdifQueueableCallback.Strategy)

## Constructors
### `public VCC_VdifQueueStrat_TestRun(VCC_Test_Run__c testRun, VCC_Test_Configuration_Data__c testPatientMetadata)`

Based on the type of Test Run enqueued by the user, this constructor chooses the appropriate subStrategy to base the Strategy methods on

#### Parameters

|Param|Description|
|---|---|
|`testRun`||
|`testPatientMetadata`||

### `private VCC_VdifQueueStrat_TestRun()`

`TESTVISIBLE`
---
## Properties

### `private subStrategy` → `VCC_VdifQueueableCallback`

`TESTVISIBLE` 

### `private testRun` → `VCC_Test_Run__c`


---
## Methods
### `public void onQueueableStart(VCC_VdifQueueableCallback vdifQueueableCallback)`

When a queue job begins, this is called. It correlates a Nebula log to the test run, then calls onQueueableStart on either VCC_VdifTestRun_Encounter or VCC_VdifTestRun_Note to set parameters that will be used in each stage

#### Parameters

|Param|Description|
|---|---|
|`vdifQueueableCallback`||

### `public void onException(Exception e, VCC_VdifQueueableCallback vdifQueueableCallback)`

If an exception occurs, this method builds the exception within the VCC_Output__c field on the test run

#### Parameters

|Param|Description|
|---|---|
|`e`||
|`vdifQueueableCallback`||

### `public void onCalloutResponse(Object response, VCC_VdifQueueableCallback vdifQueueableCallback)`

When a response from a callout is received, validates that the isValidEsigTextTO property is true, then calls the onCalloutResponse method on the appropriate subStrategy

#### Parameters

|Param|Description|
|---|---|
|`response`||
|`vdifQueueableCallback`||

### `public void onQueueableEnd(VCC_VdifQueueableCallback vdifQueueableCallback)`

Checks what the current stage is. If it is the end of the workflow for Test Runs, then it sets the test run status to PASS and ends the queue chain. If it is not the end, it enqueues the next stage by calling onQueueableEnd on the associated subStrategy.

#### Parameters

|Param|Description|
|---|---|
|`vdifQueueableCallback`||

### `public void addCalloutData()`

Creates a record of VCC_Callout_Data__c based on the current in-memory state of VCC_HttpIntercept_Observer.HttpData by calling VCC_TestRunService.addCalloutData()

---
