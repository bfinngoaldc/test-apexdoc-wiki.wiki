

**Author** : jonathon.schleicher


**B3groupinc** .com


**Group** :


**Last** modified on  : 10-25-2021


**Last** modified by  : jonathon.schleicher


**B3groupinc** .com

## Fields

### `private functionalQueueIdToSubFunctionalQueueIdsMap` → `Map<Id,Set<Id>>`


### `private parentFunctionalQueueIds` → `Set<Id>`


### `private parentSubFunctionalQueuesSetMap` → `Map<Id,Set<Id>>`


### `private relatedGroupMemberIdsToDelete` → `Set<Id>`


### `private subFunctionalCorrespondingGroupIds` → `Set<Id>`


### `private subFunctionalQueueIds` → `Set<Id>`


### `private subFunctionalQueueIdsToDelete` → `Set<Id>`


---
## Methods
### `public void OnBeforeInsert(List<Sub_Functional_Queue__c> subFunctionalQueues)`
### `public void OnAfterInsert(List<Sub_Functional_Queue__c> subFunctionalQueues)`
### `public void OnBeforeDelete(List<Sub_Functional_Queue__c> deletedSubFunctionalQueues)`
### `private void stageRelatedPropertiesAndDataForBeforeInsert(List<Sub_Functional_Queue__c> subFunctionalQueues)`
### `private void stageRelatedPropertiesAndDataForAfterInsert(List<Sub_Functional_Queue__c> subFunctionalQueues)`
### `private void stageRelatedPropertiesForBeforeDelete(List<Sub_Functional_Queue__c> deletedSubFunctionalQueues)`
### `private void stagingIterationForBeforeInsert(List<Sub_Functional_Queue__c> subFunctionalQueues)`
### `private void stagingIterationForAfterInsert(List<Sub_Functional_Queue__c> subFunctionalQueues)`
### `private void stagingIterationForBeforeDelete(List<Sub_Functional_Queue__c> deletedSubFunctionalQueues)`
### `private void stageCorrespondingGroupMembersToDelete()`
### `private void applyBeforeInsertLogic(Sub_Functional_Queue__c subFunctionalQueue)`
### `private void appendSubFunctionalQueueSet(Id subFunctionalQueueId)`
### `private void appendParentFunctionalQueueSet(Id parentFunctionalQueueId)`
### `private void appendDeletedSubFunctionalQueueSet(Sub_Functional_Queue__c deletedSubFunctionalQueue)`
### `private void createAssociatedGroupIfNonExistent()`
### `private void buildFunctionalQueueIdToSubFunctionalQueueIdsMap()`

Returns a map that correlates functional queues to their respective existing member contact IDs in order to make it easy to check for dupes

### `private void stageParentFunctionalQueuesOfNewSubFunctionalQueuesWithFieldValues()`
### `private void addErrorIfSubFunctionalQueueExistsOnFunctionalQueue(Sub_Functional_Queue__c subFunctionalQueue)`
### `private void addErrorIfCircularReferenceAttempt(Sub_Functional_Queue__c subFunctionalQueue)`
### `private void addErrorIfAttemptingToAddFunctionalQueueToItself(Sub_Functional_Queue__c subFunctionalQueue)`
### `private Boolean isDuplicateSubQueueOfFunctionalQueue(Sub_Functional_Queue__c subFunctionalQueue)`
### `private void setSubFunctionalQueueIds(List<Sub_Functional_Queue__c> subFunctionalQueues)`
### `private void performDMLOperationsForAfterInsert()`
### `private void performDMLOperationsForBeforeDelete()`
### `private static void insertCorrespondingGroupMembersWithFutureCall(Set<Id> subFunctionalQueueIds)`

`FUTURE`
### `private static GroupMember createCorrespondingGroupBySubFunctionalQueue(Sub_Functional_Queue__c subFunctionalQueue)`
### `private static void deleteCorrespondingGroupMembersBySubFunctionalQueueIdsWithFutureCall(Set<Id> groupMemberIdsToDelete)`

`FUTURE`
---
