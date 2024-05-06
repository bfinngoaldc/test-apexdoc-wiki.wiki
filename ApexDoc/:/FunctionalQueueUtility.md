

**Author** : jonathon.schleicher


**B3groupinc** .com


**Group** :


**Last** modified on  : 11-09-2021


**Last** modified by  : jonathon.schleicher


**B3groupinc** .com

## Methods
### `public static void createQueueGroupIfAssociatedFunctionalQueueIsNonExistent(Set<Id> relatedFunctionalQueueIds)`

Creates the corresponding Queue and Public Group for the functional queue record when the first member of the functional queue is added and there are no existing corresponding groups associated

### `private static void createFunctionalQueueGroups(Functional_Queue__c functionalQueue)`

Creates the corresponding Queue and Public Group for the functional queue record

### `private static void addSupportedObjectsToQueueIfAssociatedApplicationGiven(String associatedApplicationName, String queueId)`
### `private static String getSerializedFunctionalQueueSupportedObjectNamesByApp(String associatedApplicationName, String queueId)`
### `private static Boolean functionalQueueOrGroupNonExistent(Functional_Queue__c functionalQueue)`
### `private static String formatGroupName(String functionalQueueName)`

Formats the functional queue name to pass Group.Name validations

### `public static Map<Id,Functional_Queue__c> getFunctionalQueuesMapByIds(Set<Id> functionalQueueIds)`

Returns Functional Queues specified in the set of IDs

### `public static List<Sub_Functional_Queue__c> getSubFunctionalQueuesByParentFunctionalQueueIds(Set<Id> functionalQueueIds)`
### `public static List<Functional_Queue__c> getFunctionalQueuesByIds(Set<Id> functionalQueueIds)`
### `private static List<QueueSobject> buildSupportedQueueSObjectsBySupportedObjectsAndQueueId(List<String> supportedObjects, Id queueId)`
### `public static void addSerializedSupportedObjectsToQueue(String serializedSupportedObjects)`

`FUTURE`

Adds the necessary supported objects to the queue

### `public static void deleteSerializedSupportedQueueObjects(String serializedSupportedObjects)`

`FUTURE`
### `private static void addPublicGroupToQueue(Id groupId, Id queueId)`

`FUTURE`

Adds corresponding public group as groupmember to the corresponding queue

### `public static QueueSobject buildQueueSobjectByQueueIdAndSupportedObjectName(String supportedObjectName, Id queueId)`
### `public static GroupMember createGroupMemberByGroupIdAndUserOrGroupId(Id groupId, Id userOrGroupId)`

Builds the GroupMember record for a given Functional Queue Member

### `public static List<GroupMember> getGroupMembersByGroupIds(Set<Id> groupIds)`
### `public static List<Sub_Functional_Queue__c> getSubFunctionalQueuesByIds(Set<Id> subFunctionalQueueIds)`
### `public static List<String> getFunctionalQueueSupportedObjectNamesByApp(String associatedApplication)`
### `public static List<FunctionalQueue_Supported_Objects_By_App__mdt> getFunctionalQueueSupportedObjectsCustomMetaDataByAppNames(Set<String> associatedApplications)`
### `public static List<QueueSobject> getQueueSObjectsByQueueIds(Set<Id> queueIds)`
### `public static List<Functional_Queue__c> getFunctionalQueuesByRecordTypeId(List<Functional_Queue__c> functionalQueues, Id recordTypeId)`
### `public static void deleteSharingRulesGivenFunctionalQueues(List<Functional_Queue__c> functionalQueues)`
### `public static Map<Id,Account> getRelatedOfficeMap(List<Functional_Queue__c> functionalQueues)`
---
