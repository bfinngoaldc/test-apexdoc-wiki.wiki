  1.) Retrieve person information and <br> 2.) Create a correlation between a person in Salesforce and MPI.
  This batch class runs on the VA_Identity__c object. <br><br>
  After successful correlation, an account record is created with the data received from step 1. After successfull
  insert of the account the VA_Itentity record is updated to 'complete' and populated with the same info from step 1.
  <br><br>
  Instructions: 		This job should be scheduled to run nightly, after the Cerner data load completes.<br>
  Constraints: 		As of June 2021, the MPI Correlate services accepts only one record per request (no lists).<br>
  Testing:			To run this job on demand in a Sandbox, execute this code via Dev Console:
  Id batchJobId = Database.executeBatch(new VCC_BatchMPICorrelate(), 50);


**Implemented types**

[Database.Batchable&lt;SObject&gt;](Database.Batchable&lt;SObject&gt;)
, 
[Database.AllowsCallouts](Database.AllowsCallouts)


**Author** Marcus Dietz, Liberty IT Solutions


**Since** June 13, 2021


**Group** API - MPI

## Constructors
### `global VCC_BatchMPICorrelate()`

Default constructor

---
## Fields

### `private query` → `String`


---
## Methods
### `global Database start(Database BC)`

Batch start

#### Parameters

|Param|Description|
|---|---|
|`BC`||

#### Returns

|Type|Description|
|---|---|
|`Database`||

### `global void execute(Database BC, List<VA_Identity__c> scopeVAIdentity)`

Batch execute

#### Parameters

|Param|Description|
|---|---|
|`BC`||
|`scopeVAIdentity`||

### `global void finish(Database BC)`

Batch finish

#### Parameters

|Param|Description|
|---|---|
|`BC`||

---
