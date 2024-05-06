
Used to reset training data on trainee users


**Deprecated** VCC_TraineeListController is no longer maintained in va-teams.


**Author** Booz ALlen Hamilton


**Since** 2/13/2024

## Fields

### `private TRAINEE_USER_IDS` → `Set<Id>`


---
## Methods
### `public static List<User> searchUsers(String searchKey)`

`AURAENABLED`
### `public static List<User> searchByDivision(String divisionKey)`

`AURAENABLED`
### `public static List<User> searchByTitle(String titleKey)`

`AURAENABLED`
### `public static List<User> searchByRange(Integer startingNumber, Integer endingNumber)`

`AURAENABLED`
### `private static List<User> getActiveTrainees(List<User> users)`

`TESTVISIBLE`
### `public static String resetTrainingDataForUsers(List<String> userIds)`

`AURAENABLED`
### `public static AsyncApexJob checkJobStatus(String asyncApexJobId)`

`AURAENABLED`

Checks the status of an apex job

#### Parameters

|Param|Description|
|---|---|
|`asyncApexJobId`|id of apex job|

#### Returns

|Type|Description|
|---|---|
|`AsyncApexJob`|`AsyncApexJob` of the specified job id|

---
