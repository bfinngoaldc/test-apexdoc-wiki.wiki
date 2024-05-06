
: Utility class used to assist with provider connect test data creation


**Author** : George Elias


**Group** : Booze Allen Hamilton


**Last** modified on  : 07-06-2022


**Last** modified by  : George Elias Modifications Log Ver   Date         Author                               Modification 1.0   07-06-2022   George Elias                          Initial Version

## Methods
### `public static User createSpecialist(String lastName)`

Method to create a specialist user

#### Parameters

|Param|Description|
|---|---|
|`lastName`|- Last name of new user|

#### Returns

|Type|Description|
|---|---|
|`User`|User - new user created|


**Author** George Elias | 07-06-2022

### `public static User createProvider(String lastName)`

Method to create a provider user

#### Parameters

|Param|Description|
|---|---|
|`lastName`|- Last name of new user|

#### Returns

|Type|Description|
|---|---|
|`User`|User - new user created|


**Author** George Elias | 07-06-2022

### `public static User createManager(String lastName)`

Method to create a manager user

#### Parameters

|Param|Description|
|---|---|
|`lastName`|- Last name of new user|

#### Returns

|Type|Description|
|---|---|
|`User`|User - new user created|


**Author** George Elias | 07-06-2022

### `public static ServiceResource createServiceResource(Id pcUserId, String name, String skillName)`

Method to create a service resource record and add skills

#### Parameters

|Param|Description|
|---|---|
|`pcUserId`|- Id of user|
|`name`|- Name of new ServiceResource record|
|`skillName`|- Name of Specialty to assign|

#### Returns

|Type|Description|
|---|---|
|`ServiceResource`|ServiceResource - new ServiceResource record created|


**Author** George Elias | 07-06-2022

### `public static ServiceResourceSkill createServiceResourceSkill(Id srId, Id skillId)`

Method to create a service resource skill record, used to create available channels

#### Parameters

|Param|Description|
|---|---|
|`srId`|- ServiceResource record Id|
|`skillId`|- Skill record Id|

#### Returns

|Type|Description|
|---|---|
|`ServiceResourceSkill`|ServiceResourceSkill - new ServiceResourceSkill created|


**Author** George Elias | 07-06-2022

### `public static void mockPermGroupAssignment(Id userId, Id psgId)`

Method to mimic permission set group assignments

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 07-06-2022

### `public static void mockCaseCriteriaSharing(List<Case> caseList, Id userId)`

Method to mimic criteria sharing for case

#### Parameters

|Param|Description|
|---|---|
|`caseList`|- List of cases to share|
|`userId`|- Id of the user to share records with|

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 07-06-2022

### `public static void mockResourceCriteriaSharing(List<ServiceResource> srList, Id userId)`

Method to mimic criteria sharing for ServiceResource

#### Parameters

|Param|Description|
|---|---|
|`srList`|- List of service resources to share|
|`userId`|- Id of the user to share records with|

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** George Elias | 07-06-2022

---
