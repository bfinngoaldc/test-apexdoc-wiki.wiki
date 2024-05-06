

**Author** : George Elias


**Group** : Booze Allen Hamilton


**Last** modified on  : 01-23-2022


**Last** modified by  : Edwin Schaeffer Modifications Log Ver   Date         Author                               Modification 1.0   07-06-2022   George Elias                          Initial Version 1.1   01-23-2023   Edwin Schaeffer                       Added streaming API support

## Methods
### `public static void clearChatSessionCacheInvocable(List<Id> chatSessionIds)`

`INVOCABLEMETHOD`

Allows clearSessionCacheData method to be invoked by a Flow (PrC Chat Session After Create Update)

#### Parameters

|Param|Description|
|---|---|
|`List`|<Id> chatSessionIds|


**Author** WagnerJ


**BAH** | 10-31-2023

### `public static void clearSessionCacheData(List<Id> chatSessionIds)`

overload method to accept list of chat session Ids

#### Parameters

|Param|Description|
|---|---|
|`List`|<Id> chatSessionIds|


**Author** WagnerJ


**BAH** | 10-31-2023

### `public static void clearSessionCacheData(List<PC_Chat_Session__c> lsSessions)`

Method to clear chat session data from cache and send pushtopic event

#### Parameters

|Param|Description|
|---|---|
|`lsSession`|- List of PC_Chat_Session__c records|

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 07-06-2022

---
## Classes
### DeletePTsAndEvts

Async process to delete all pushtopics and event notifications for any closed PC_Chat_Session__c
This cleans up unused records and deletes pushtopics which have a limit of 100 max records.


**Implemented types**

[Queueable](Queueable)


**Author** Edwin Schaeffer | 01-22-2023

#### Methods
##### `public void execute(QueueableContext context)`
---

---
