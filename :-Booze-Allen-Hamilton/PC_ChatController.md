

**Author** : George Elias


**Group** : Booze Allen Hamilton


**Last** modified on  : 07-06-2022


**Last** modified by  : George Elias Modifications Log Ver   Date         Author                               Modification 1.0   07-06-2022   George Elias                          Initial Version 2.0   01-23-2023   Edwin Schaeffer                       Changed to accomodate Streaming API (push notifications)

## Fields

### `private MAX_BODY_MSG_LENGTH` → `Integer`


### `private forceThrowException` → `Boolean`

`TESTVISIBLE` 

---
## Methods
### `public static PC_Chat_Session__c getChatterMessages(String sessionId, String caseId, String lastMessageTime)`

`AURAENABLED`

Method to search for the chat session and chat messages

#### Parameters

|Param|Description|
|---|---|
|`sessionId`|- Id of the PC_Chat_Session__c record|
|`caseId`|- Id of the parent Case record that the PC_Chat_Session__c record is a child of|
|`lastMessageTime`|- String value of datetime used to retrieve messages after this time|

#### Returns

|Type|Description|
|---|---|
|`PC_Chat_Session__c`|PC_Chat_Session__c - The chat session record with related feed items|


**Author** George Elias | 07-06-2022

### `public static PC_CacheResults getChatterMessagesCache(String sessionId, String lastMessageTime)`

`AURAENABLED`

Method to search for the chat session and chat messages in cache

#### Parameters

|Param|Description|
|---|---|
|`sessionId`|- Id of the PC_Chat_Session__c record|
|`lastMessageTime`|- String value of datetime used to retrieve messages after this time|

#### Returns

|Type|Description|
|---|---|
|`PC_CacheResults`|PC_CacheResults - Chat session details and messages in a wrapper class|


**Author** George Elias | 07-06-2022

### `public static String saveChatterMessage(String sessionId, String message, String chatPushEventId)`

`AURAENABLED`

Method to a chat message to chatter

#### Parameters

|Param|Description|
|---|---|
|`sessionId`|- Id of the PC_Chat_Session__c record|
|`message`|- String value the chat message|
|`chatPushEventId`|- record to be updated.|

#### Returns

|Type|Description|
|---|---|
|`String`|Id of PC_Chat_Push_Event__c to re-use the record|


**Author** George Elias | 07-06-2022


**Last** modified on  : 01-23-2023


**Last** modified by  : Edwin Schaeffer

### `private static PC_Chat_Push_Event__c resetPushTopicMsg(PC_Chat_Push_Event__c pcpe)`
### `public static void saveChatterMessageList(Set<Id> sessionIdSet, String message)`
#### Parameters

|Param|Description|
|---|---|
|`sessionIdSet`||
|`message`||


**Author** 06-13-2023

### `public static void closeChatSession(String sessionId)`

`AURAENABLED`

Method to close the chat session

#### Parameters

|Param|Description|
|---|---|
|`sessionId`|- Id of the PC_Chat_Session__c record|

#### Returns

|Type|Description|
|---|---|
|`void`|PC_Chat_Session__c - The closed PC_Chat_Session__c record|


**Author** George Elias | 07-06-2022

### `public static PC_Chat_Session__c handleTeamsMeetingConversion(Id caseId)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`caseId`||

#### Returns

|Type|Description|
|---|---|
|`PC_Chat_Session__c`|PC_Chat_Session__c|


**Author** 06-13-2023

### `public static PC_Chat_Session__c getChatParticipantsEmail(Id caseId)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`caseId`||

#### Returns

|Type|Description|
|---|---|
|`PC_Chat_Session__c`|PC_Chat_Session__c|


**Author** 06-13-2023

### `public static String getFullMessageBody(Id relatedFeedItemId)`

`AURAENABLED`

retrieve the full message Body for a Chat Push Event from its related Chatter Feed Item

#### Parameters

|Param|Description|
|---|---|
|`Id`|relatedFeedItemId|

#### Returns

|Type|Description|
|---|---|
|`String`|String|


**Author** WagnerJ


**BAH** | 07-06-2023

---
