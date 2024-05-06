

**Author** : Edwin Schaeffer


**Group** : Booz Allen Hamilton


**Last** modified on  : 08-17-2023


**Last** modified by  : Edwin Schaeffer / Justin Wagner Modifications Log Ver   Date         Author                               Modification 1.0   08-16-2023   Edwin Schaeffer                      Initial Version 2.0   08-17-2023   Justin Wagner                        Fixed Map/Keys appeared on the record in method: checkIfTeamMembersExist

## Fields

### `private errorMessage` → `String`


### `private replaceText` → `String`


---
## Methods
### `public void checkIfTeamMembersExist(List<PC_Service_Team_Member__c> pcTeamListNew, Map<Id,PC_Service_Team_Member__c> pcTeamListOldMap)`

Method to search for duplicate team members and provide error messages.

#### Parameters

|Param|Description|
|---|---|
|`pcTeamListNew`|- List of new records from before Trigger (update and insert)|
|`pcTeamListOldMap`|- Map of existing records (in the case of update)|

#### Returns

|Type|Description|
|---|---|
|`void`|void|


**Author** Edwin Schaeffer | 08-16-2023

---
