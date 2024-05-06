

**Author** : Booz Allen Hamilton


**Date** : 03-26-2024

## Fields

### `private FALSE_LITERAL` → `String`


### `private HUSBAND_LITERAL` → `String`


### `private NULL_LITERAL` → `STRING`


### `private TRUE_LITERAL` → `String`


### `private WIFE_LITERAL` → `String`


### `private response` → `String`

`TESTVISIBLE` 

---
## Methods
### `public static List<FlowOutput> calloutToMPI(List<FlowInput> flowInputs)`

`INVOCABLEMETHOD`

This invocable method gets called in a flow to take input and give outputs

#### Parameters

|Param|Description|
|---|---|
|`flowInputs`|Inputs from the flow|

#### Returns

|Type|Description|
|---|---|
|`List<FlowOutput>`|List<FlowOutput> Returns the results of the callout|

### `private static String getSpouseName(List<VCC_MPIParser.EEAssociation> associations)`

This will parse the MPI Callout response for the Spouse Name

#### Parameters

|Param|Description|
|---|---|
|`associations`|Getting name of spouse when the association relationship is husband or wife|

#### Returns

|Type|Description|
|---|---|
|`String`|String Returns the spouse's name|

### `private static ServiceDate getLatestServiceDate(List<VCC_MPIParser.EEServiceBranch> branches)`

This method will parse the MPI Callout response for the Service Dates Information

#### Parameters

|Param|Description|
|---|---|
|`branches`|Service Branches|

#### Returns

|Type|Description|
|---|---|
|`ServiceDate`|ServiceDate Returns the Service Dates|

### `private static String formatDate(String serviceDate)`

This formates the date to be {2 month}/{2 day}/{4 year}. This method was added to reduce the cognitive complexity in code scan.

#### Parameters

|Param|Description|
|---|---|
|`serviceDate`|Service Dates|

#### Returns

|Type|Description|
|---|---|
|`String`|String Returns the dates in proper format|

### `private static ServiceDate loopServiceDatesBranches(List<VCC_MPIParser.EEServiceBranch> branches)`

This loops through service branches and gets the latest service branch date. This method was added to reduce the cognitive complexity in code scan.

#### Parameters

|Param|Description|
|---|---|
|`branches`|Service branches|

#### Returns

|Type|Description|
|---|---|
|`ServiceDate`|ServiceDate Returns the Service Dates|

---
## Classes
### FlowInput

This inner class will handle the flow inputs

#### Fields

##### `public recordId` → `String`

`INVOCABLEVARIABLE` 

---

### FlowOutput

This inner class will handle the flow outputs

#### Fields

##### `public branchOfService` → `String`

`INVOCABLEVARIABLE` 

##### `public militaryServiceNumber` → `String`

`INVOCABLEVARIABLE` 

##### `public serviceDates` → `String`

`INVOCABLEVARIABLE` 

##### `public spouseName` → `String`

`INVOCABLEVARIABLE` 

---

### ServiceDate

This inner class will store the data coming from EEServiceBranch object

#### Fields

##### `public serviceBranch` → `String`


##### `public serviceEntryDate` → `String`


##### `public serviceExitDate` → `String`


##### `public serviceNumber` → `String`


---

---
