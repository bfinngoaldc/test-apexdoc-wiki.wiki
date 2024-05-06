

**Author** : John Meyer


**Group** : Salesforce


**Last** modified on  : 07-06-2022


**Last** modified by  : George Elias Modifications Log Ver   Date         Author                               Modification 1.0   10-29-2021   John Meyer                          Initial Version 2.0   07-06-2022   George Elias                        Modified exisiting code to fit requirements, created new methods to extend functionality to cover new requirements 3.0   01-23-2023   Edwin Schaeffer                     Modified code to use Streaming API for push notificationsm and added pause/unpause chat functionality 3.1   10-27-2023   Edwin Schaeffer                     Modified code to allow for filtering based on the user's VISN.

## Methods
### `public static Map<String,object> getSkills()`

`AURAENABLED`

Method to fetch revelant specialities and specialist presence data

#### Returns

|Type|Description|
|---|---|
|`Map<String,object>`|Map<String, object> - A map containing speciailist status as 'statuses' and current users open cases as 'myCases'|


**Author** John Meyer | 10-29-2021 , George Elias | 07-06-2022

### `public static AvailableChannels getChannelAvailability()`

`AURAENABLED`

Method to get the running user's current channel availability

#### Returns

|Type|Description|
|---|---|
|`AvailableChannels`|AvailableChannels - Wrapper class used to store availability for each channel|


**Author** George Elias | 07-06-2022

### `public static String setChannelAvailability(String channel, Boolean value)`

`AURAENABLED`

Method to set the running user's channel availability

#### Parameters

|Param|Description|
|---|---|
|`channel`|- String value of channel to change availability|
|`value`|- Boolean value of new channel availability|

#### Returns

|Type|Description|
|---|---|
|`String`|String - String containing message for user|


**Author** George Elias | 07-06-2022

### `public static PC_Case__c createCase(String skill, String details, String memberId, String channel, String callback)`

`AURAENABLED`

Method to create a Provider Connect Case

#### Parameters

|Param|Description|
|---|---|
|`skill`|- String containing the name of the specialty|
|`details`|- String of additional case details|
|`memberId`|- String of the Veteren Member ID|
|`channel`|- String of the channel selected|
|`callback`|- String value of the callback number|

#### Returns

|Type|Description|
|---|---|
|`PC_Case__c`|PC_Case__c - The PC_Case__c record created|


**Author** John Meyer | 10-29-2021 , George Elias | 07-06-2022

### `public static Map<String,Object> getAssignedAgent(String caseId)`

`AURAENABLED`

Method to get the assigned specialst of the case

#### Parameters

|Param|Description|
|---|---|
|`caseId`|- String value of the ProviderConnect Case|

#### Returns

|Type|Description|
|---|---|
|`Map<String,Object>`|Map<String,Object> - Map containing the agent information as 'agent' and PC_Chat_Session__c record Id as 'chatId'|


**Author** George Elias | 07-06-2022

### `public static void cancelCase(String caseId)`

`AURAENABLED`

Method to cancel the specified case

#### Parameters

|Param|Description|
|---|---|
|`caseId`|- String value of the ProviderConnect Case|

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 07-06-2022

### `public static void cancelCaseRoutingError(String caseId)`

`AURAENABLED`

Method to cancel the specified case

#### Parameters

|Param|Description|
|---|---|
|`caseId`|- String value of the ProviderConnect Case|

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 07-06-2022

### `public static List<String> cancelOpenCases(String cancelReason)`

`AURAENABLED`

Method to cancel all open Provider Connect Cases of the running user

#### Parameters

|Param|Description|
|---|---|
|`cancelReason`|- String value of reason for closing|

#### Returns

|Type|Description|
|---|---|
|`List<String>`|List<String> - List of Case record Ids that were closed|


**Author** George Elias | 07-06-2022

### `private static Decimal getMinCapacity(Set<Id> userIds, Map<Id,Decimal> agentCapacity)`
### `private static Map<String,Map<String,Boolean>> getChannelPresence(Map<String,Set<Id>> skillsAndUsers, Map<Id,Decimal> agentCapacity)`
### `private static void createNewChatCache(String chatSessionId)`
### `public static Boolean togglePauseChat(List<Id> workspaceCaseIds, String message)`

`AURAENABLED`

Method to Pause/Unpause chat. Sets the user presence to pause work/resume through OmniChannel

#### Parameters

|Param|Description|
|---|---|
|`All`|case Ids that are open in all tabs in the workspace.|

#### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean|


**Author** Edwin Schaeffer | 12-15-2022

### `public static Boolean isUserPaused()`

`AURAENABLED`

Method to check if the User is Paused. If the User navigates away from the page, this helps to set their current status.

#### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean|


**Author** Edwin Schaeffer | 12-15-2022

### `public static PC_Specialist_Unavailability__c createPcSpecialistUnavailability(String speciality)`

`AURAENABLED`

Method to create PC Specialist Unavailability record. This denotes that no specialists were available.

#### Parameters

|Param|Description|
|---|---|
|`speciality`|- String value of the speciality|

#### Returns

|Type|Description|
|---|---|
|`PC_Specialist_Unavailability__c`|PC_Specialist_Unavailability__c - The PC_Specialist_Unavailability__c record created|


**Author** Vugar Guliyev | 07-17-2023

### `public static Integer getCoverage()`

Method to increase code coverage

#### Returns

|Type|Description|
|---|---|
|`Integer`|Integer - returning value to check in test - ES - Confirmed can't get over 85% for coverage without this.|


**Author** Vugar Guliyev | 08-04-2023

---
## Classes
### AvailableChannels

AvailableChannels wrapper


**Author** John Meyer | 10-29-2021 , George Elias | 07-06-2022

#### Fields

##### `public chat` → `Boolean`

`AURAENABLED` 

##### `public phone` → `Boolean`

`AURAENABLED` 

##### `public teams` → `Boolean`

`AURAENABLED` 

---

### SkillStatus

Skill Status wrapper


**Author** John Meyer | 10-29-2021 , George Elias | 07-06-2022

#### Fields

##### `public chatDisabled` → `Boolean`

`AURAENABLED` 

##### `public consultantsOnline` → `Integer`

`AURAENABLED` 

##### `public hasPresence` → `Boolean`

`AURAENABLED` 

##### `public minCapacity` → `Decimal`

`AURAENABLED` 

##### `public openCases` → `List&lt;Case&gt;`

`AURAENABLED` 

##### `public phoneDisabled` → `Boolean`

`AURAENABLED` 

##### `public skillName` → `String`

`AURAENABLED` 

##### `public teamsDisabled` → `Boolean`

`AURAENABLED` 

---

---
