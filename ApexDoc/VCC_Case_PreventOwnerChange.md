
Trigger Handler for Before Update Trigger When Case OwnerId is changed


**Implemented types**

[TriggerAction.BeforeUpdate](TriggerAction.BeforeUpdate)


**Author** Raj Hoare


**Since** 10/31/2023


**Group** Object - Case updated 01/07/2024 by Lung Joe - PMD violdation corrections

## Fields

### `private newOwnerQueueIds` → `Set<Id>`


### `private newOwnerQueueLst` → `List<Case>`


### `private newOwnerUserIds` → `Set<Id>`


### `private newOwnerUserLst` → `List<Case>`


### `public queueErr` → `string`


### `public userErr` → `string`


### `private validRecordTypeIds` → `Set<Id>`


---
## Methods
### `public void beforeUpdate(List<Case> newCases, List<Case> oldCases)`

Validates the desired new owner of a case to meet permissions criteria before the update operation

#### Parameters

|Param|Description|
|---|---|
|`newCases`|- cases data with desired updated data|
|`oldCases`|- cases data with the previous data before the update|

---
