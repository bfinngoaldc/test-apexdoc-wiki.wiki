Created Date 05/27/2022
Purpose: Wrapper class for Tooling Api Responses for ApexCodeCoverageAggregate object

## Properties

### `public records` → `List<Record>`


---
## Methods
### `public static CodeCoverageWrapper parse(String json)`

Easy way to deserialize json into object

#### Parameters

|Param|Description|
|---|---|
|`json`|- api response|

#### Returns

|Type|Description|
|---|---|
|`CodeCoverageWrapper`|CodeCoverageWrapper|

---
## Classes
### ApexClassOrTrigger
#### Properties

##### `public Name` → `String`


---

### Record
#### Properties

##### `public ApexClassOrTrigger` → `ApexClassOrTrigger`


##### `public ApexClassorTriggerId` → `String`


##### `public NumLinesCovered` → `Integer`


##### `public NumLinesUncovered` → `Integer`


---
#### Methods
##### `public CodeCoverage__c toCodeCoverageSobject()`

Overload method to convert class properties to CodeCoverage__c object

###### Returns

|Type|Description|
|---|---|
|`CodeCoverage__c`|CodeCoverage__c|

##### `public CodeCoverage__c toCodeCoverageSobject(Id testRunId)`

Convert class properties to CodeCoverage__c object

###### Parameters

|Param|Description|
|---|---|
|`testRunId`|- Test run Id|

###### Returns

|Type|Description|
|---|---|
|`CodeCoverage__c`|CodeCoverage__c|

---

---
