

**Author** : jonathon.schleicher


**B3groupinc** .com


**Group** :


**Last** modified on  : 11-09-2021


**Last** modified by  : jonathon.schleicher


**B3groupinc** .com

## Fields

### `private functionalQueueSupportedObjectsSettings` → `List<FunctionalQueue_Supported_Objects_By_App__mdt>`


### `private queueSObjectsToDelete` → `List<QueueSobject>`


### `private queueSobjectsToSave` → `List<QueueSobject>`


### `private sharingRulesToSave` → `List<Functional_Queue__share>`


---
## Methods
### `public void onAfterInsert(List<Functional_Queue__c> insertedFunctionalQueues)`
### `public void onAfterDelete(List<Functional_Queue__c> deletedFunctionalQueues)`
### `public void deleteFunctionalQueueGroups(List<Functional_Queue__c> deletedFunctionalQueues)`
### `public void onAfterUpdate(List<Functional_Queue__c> updatedFunctionalQueues, List<Functional_Queue__c> oldFunctionalQueues)`
### `private void stageRelatedPropertiesForAfterUpdate(List<Functional_Queue__c> updatedFunctionalQueues, List<Functional_Queue__c> oldFunctionalQueues)`
### `private void applyAfterUpdateLogic(List<Functional_Queue__c> oldFunctionalQueues, Functional_Queue__c functionalQueue)`
### `private void performDMLOperationsForAfterUpdate()`
### `private void applyAfterInsertLogic(List<Functional_Queue__c> insertedFunctionalQueues)`
### `private void performDMLOperationsForAfterInsert()`
### `private void stageFunctionalQueueSupportedObjectsProperties(List<Functional_Queue__c> updatedFunctionalQueues, List<Functional_Queue__c> oldFunctionalQueues)`
### `private Boolean functionalQueueUpdateRequiresSupportedObjectsUpdate(Functional_Queue__c updatedFunctionalQueue, Functional_Queue__c oldFunctionalQueue)`
### `private Boolean functionalQueueAssociatedQueueIdIsUpdated(String updatedAssociatedQueueId, String oldAssociatedQueueId)`
### `private Boolean functionalQueueAssociatedApplicationIsUpdated(Functional_Queue__c updatedFunctionalQueue, String oldAssociatedApplicationName)`
### `private void updateFunctionalQueueWithUpdatedApplicationSupportedObjects(Functional_Queue__c functionalQueue)`
### `private void buildSharingRulesForFunctionalQueues(List<Functional_Queue__c> functionalQueues)`
---
