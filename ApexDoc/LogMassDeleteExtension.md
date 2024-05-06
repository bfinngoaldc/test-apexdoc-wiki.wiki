

**Group** Log Management

## Constructors
### `public LogMassDeleteExtension(ApexPages controller)`

Constructor for Visual Force list page / StandardSetController.

#### Parameters

|Param|Description|
|---|---|
|`controller`|The standard set controller (passed in automatically via VF page)|

---
## Fields

### `private controller` → `ApexPages`


---
## Methods
### `public List<Logger__c> getDeletableLogs()`

`SUPPRESSWARNINGS`

Filters the list of selected `Logger__c` records to only include records that the current user can delete (based on object-level access)

#### Returns

|Type|Description|
|---|---|
|`List<Logger__c>`|The matching `Logger__c` records that the current user has access to delete|

### `public PageReference deleteSelectedLogs()`

Deletes the list of selected `Logger__c` records (if the current user has delete access for the `Logger__c` object)

#### Returns

|Type|Description|
|---|---|
|`PageReference`|The PageReference of the previous page (based on `controller.cancel()`)|

---
