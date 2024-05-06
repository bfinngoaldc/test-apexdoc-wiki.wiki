

**Author** : jonathon.schleicher


**B3groupinc** .com


**Group** :


**Last** modified on  : 10-21-2021


**Last** modified by  : jonathon.schleicher


**B3groupinc** .com

## Methods
### `public void OnBeforeInsert(List<Functional_Queue_Member__c> newFunctionalQueueMembers)`
### `public void OnAfterInsert(List<Functional_Queue_Member__c> newFunctionalQueueMembers)`
### `public void OnBeforeDelete(List<Functional_Queue_Member__c> deletedFunctionalQueueMembers)`
### `private Set<Id> getRelatedFunctionalQueueIds(List<Functional_Queue_Member__c> functionalQueueMembers)`

Returns a set of any Functional Queue IDs related to the newly created functional queue members

### `private Map<Id,Set<Id>> getFunctionalQueueToContactsMap(Set<Id> functionalQueueIds)`

Returns a map that correlates functional queues to their respective existing member contact IDs in order to make it easy to check for dupes

### `private Boolean memberIsDuplicate(Map<Id,Set<Id>> functionalQueueToContactsMap, Functional_Queue_Member__c functionalQueueMember)`

Checks the functionalQueueToContactsMap if the new functional queue member contact matches an existing contact on the same functional queue

### `public static void addNewMembersToCorrespondingGroups(Set<Id> newFunctionalQueueMemberIds)`

`FUTURE`

Creates the corresponding group members for each of the new functional queue member IDs

### `private Set<Id> getGroupMemberIdsToDelete(List<Functional_Queue_Member__c> deletedFunctionalQueueMembers)`

Returns a set of IDs that represent the group members that correspond to deleted Functional Queue Members -  Query for functional queue member merge fields to get corresponding group and user IDs -  Query for group members that belong to the relevant public groups -  Loop through deleted functional queue members to match them to corresponding group members

### `public static void deleteFunctionalQueueGroupMembers(Set<Id> groupMemberIds)`

`FUTURE`
---
