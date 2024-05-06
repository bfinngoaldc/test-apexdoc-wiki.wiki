
VCC_ExternalVaLinksController Class
This class is responsible for fetching External VA Links.
Implement selector pattern before introducing new Audiences
9/7/2023 - Added Limit 10 to query
9/7/2023 - Implemented Public method and constructor comments

## Methods
### `public static List<External_VA_Link__mdt> getLinks(Boolean isCRMUser)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`isCRMUser`|boolean - True if the user is a CRM user, false if the user is a TUC user|

#### Returns

|Type|Description|
|---|---|
|`List<External_VA_Link__mdt>`|List<External_VA_Link__mdt> - List of External VA Links|


**AuraEnabled** (cacheable=true) fetchExternalVALinks Fetches a list of External VA Links from the metadata.

### `public static String createUserUIe911Record(String objectAPI, Id recordClickedOn)`

`AURAENABLED`

This method is responsible for creating a user interface record (User_UI_Event__c) associated with a clicked link. The created record contains a timestamp, a user's VISN division, and details about the clicked-on object.

#### Parameters

|Param|Description|
|---|---|
|`objectAPI`|the API name of the object type associated with the clicked link (e.g., 'Case' or 'Account')|
|`recordClickedOn`|the Id of the clicked-on record|

#### Returns

|Type|Description|
|---|---|
|`String`|a string that indicates the operation's success or status|

#### Throws

|Exception|Description|
|---|---|
|`AuraHandledException`|if an exception occurs during execution For a 'Case' object, the method fetches the TUC_Assigned_Facility__c and ContactId from the relevant Case record, and sets these values into the UserUI_Patient_s_Facility__c and UserUI_Patient_s_Name__c fields, respectively, of the new User_UI_Event__c record For an 'Account' object, it fetches the Contact Id linked to the Account and sets it into the UserUI_Patient_s_Name__c of the User_UI_Event__c record If the passed API object name is anything other than 'Case' or 'Account', the function returns a status message stating it is not on a Case or Account Page. The newly created User_UI_Event__c record is then inserted into the database.|

### `public static String createTaske911(String objectAPI, Id recordClickedOn)`

`AURAENABLED`

This method creates a new Task Record when the e911 link is clicked on the externalVALinks LWC (Tele-EC Only atm).

#### Parameters

|Param|Description|
|---|---|
|`objectAPI`|The name of the Salesforce Object API.|
|`recordClickedOn`|The id of the Salesforce object that was clicked on.|

#### Returns

|Type|Description|
|---|---|
|`String`|A string message that indicates the status of the operation.     - If the operation was successful, 'Success' is returned.     - If the objectAPI is neither 'Case' nor 'Account', the method returns 'This component is not on a Case or Account Page'.|

#### Throws

|Exception|Description|
|---|---|
|`AuraHandledException`|Exception that are thrown are handled by AuraHandledException. When 'Case' is passed as the objectAPI:     - A Task is created with the Subject set as 'e911', Task Order Date as Today's date,       Activity Date as tomorrow's date, and Record Type ID as the ID for 'TED_Task'.     - The WhatId of the Task is set to the Id of the Case that was clicked on and the WhoId is set to the ContactId of that Case.     - If successful, 'Success' is returned. When 'Account' is passed as the objectAPI:     - A Task is created with the Subject set as 'e911', Task Order Date as Today's date,       Activity Date as tomorrow's date, and Record Type ID as the ID for 'TED_Task'.     - The WhoId of the Task is set to the Id of the Contact associated with the Account that was clicked on.     - If successful, 'Success' is returned.|

---
