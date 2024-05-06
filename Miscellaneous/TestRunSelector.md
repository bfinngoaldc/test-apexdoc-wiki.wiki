Created Date 05/20/2022
Purpose: Selector Class for Test_Run__c

## Methods
### `public List<Test_Run__c> getRecordsToPrune(Integer days)`

Gets records that need to be cleaned up

#### Parameters

|Param|Description|
|---|---|
|`days`|- Number of days|

#### Returns

|Type|Description|
|---|---|
|`List<Test_Run__c>`|List<Test_Run__c>|

### `public Test_Run__c getByRecordId(Id recId)`

Gets the Test_Run__c record by Id

#### Parameters

|Param|Description|
|---|---|
|`recId`|- Test Run Id|

#### Returns

|Type|Description|
|---|---|
|`Test_Run__c`|Test_Run__c|

---
