

**Author** VAHC Liberty IT


**Since** 9/2/2021


**Group** Helpers/Utilities


**Author** Patrick Skamarak


**Since** 02/08/2024 CCCM-29964

## Fields

### `public TYPE_FACILITY_ACCESS` → `String`


### `public TYPE_IN_PATIENT` → `String`


### `public TYPE_SENSITIVE_PATIENT` → `String`


### `public TYPE_VERIFY_PATIENT` → `String`


---
## Methods
### `private static String getStartDateBasedOnBridgService(String bridgService)`

`TESTVISIBLE`

Get start date based on bridg service

#### Parameters

|Param|Description|
|---|---|
|`bridgService`|- Set of recordids|

#### Returns

|Type|Description|
|---|---|
|`String`|string|

### `public static string retrieveHDR(String recordId, String bridgService, String clientObject, Boolean initialCallout)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`recordId`|Id of current record|
|`bridgService`|HDR service to call defaults to historical progress notes.|
|`clientObject`|Salesforce Object the user is in, used to know which object to query icn against.|
|`initialCallout`|Flag to determine if the request body generated is for an initial callout.|

#### Returns

|Type|Description|
|---|---|
|`string`|HDR response|

### `public static string retrieveHDRCallout(String recordId, String bridgService, String clientObject, Boolean initialCallout, String startDate, String stopDate)`

`AURAENABLED`

Retrieve HDR

#### Parameters

|Param|Description|
|---|---|
|`recordId`||
|`bridgService`||
|`clientObject`||
|`initialCallout`||
|`startDate`||
|`stopDate`||

#### Returns

|Type|Description|
|---|---|
|`string`|string|

### `public static String vaProfileWritePhone(Id recordId, Map<String,Object> phone, String type, Boolean create)`

`AURAENABLED`
### `public static String vaProfileWriteEmail(Id recordId, String email, Boolean create)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`recordId`||
|`email`||
|`create`||

#### Returns

|Type|Description|
|---|---|
|`String`||

### `public static string vaProfileWriteAddress(Id recordId, Map<String,Object> data, String type, String key, Boolean create)`

`AURAENABLED`

**AuraEnabled** public static String createVaProfile(Id recordId, String email) { try { HttpRequest request = new HttpRequest(); request.setEndpoint(VCC_EndpointUtility.getEndpoint('MPIe', 'vccMPIePostEmail')); request.setMethod('POST'); request.setHeader('Content-Type', 'application/json;charset=UTF-8'); request.setHeader('clientid', '{!$Credential.UserName}'); request.setHeader('clientSecret', '{!$Credential.Password}'); request.setTimeout(120000); HttpResponse resp; System.debug(LoggingLevel.INFO, 'record id' + recordId); List&lt;Account&gt; accts = [SELECT Id, Name, PersonContactId FROM Account WHERE Id = :recordId WITH SECURITY_ENFORCED LIMIT 1]; for (Account acct : accts) { System.debug(LoggingLevel.INFO, acct); } List&lt;VA_Identity__c&gt; vaids = [SELECT Id, Salesforce_Contact_Id__c FROM VA_Identity__c WHERE Salesforce_Contact_Id__c = :accts[0].PersonContactId WITH SECURITY_ENFORCED LIMIT 1]; Map&lt;Id, Map&lt;String, String&gt;&gt; patientIdMap = VCC_MPIHelper.getPatientParameters(recordId); if (vaids.size() &gt; 0) { request.setBody( JSON.serialize(new Map&lt;Object, Object&gt;{ 'effectiveDate' =&gt; Datetime.now(), 'emailAddressText' =&gt; email, 'id' =&gt; vaids[0].Id, 'idType' =&gt; 'salesforceId', 'userId' =&gt; 'VAHC CRM' }) ); } else { System.debug(LoggingLevel.INFO, 'no va identity records'); throw new VAHCException('No VA Identity record found for this patient'); } resp = (new Http()).send(request); if (resp.getStatusCode() != 200) { System.debug(LoggingLevel.INFO, resp.getBody()); throw new VAHCException(resp.getBody()); } else { System.debug(LoggingLevel.INFO, resp); return JSON.serialize(resp.getBody()); } } catch (Exception e) { throw new AuraHandledException(e.getMessage() + e.getLineNumber() + '::' + e.getStackTraceString()); } }

### `public static string validateAddress(Map<String,Object> data, String type)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`data`|consumed as an APEX base object|
|`type`|CORRESPONDENCE (mailing) or RESIDENTIAL/CHOICE (residential)|

#### Returns

|Type|Description|
|---|---|
|`string`|AVS JSON response|

### `public static String retrieveVetInfo(Id recordId)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`recordId`||

#### Returns

|Type|Description|
|---|---|
|`String`||

### `public static Map<String,String> getFacilityOverrideMCustomMetadata()`

description

#### Returns

|Type|Description|
|---|---|
|`Map<String,String>`|Map<String, String>|

### `public static VCC_BaseResponseWrp getHistoricalProgressNotes(String recordId)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`recordId`||

#### Returns

|Type|Description|
|---|---|
|`VCC_BaseResponseWrp`||

### `public static VCC_BaseResponseWrp callMpi(String recordId)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`recordId`||

#### Returns

|Type|Description|
|---|---|
|`VCC_BaseResponseWrp`||

### `public static List<String> userVistAs()`

`AURAENABLED`
#### Returns

|Type|Description|
|---|---|
|`List<String>`|List<String>|

### `public static String getObjectApiNameById(Id recordId)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`recordId`||

#### Returns

|Type|Description|
|---|---|
|`String`||

### `public static String acknowledgeSenstivePatient(String recordId)`

`AURAENABLED`

call to acknowledge recent view for Sensitive Patient type.

#### Parameters

|Param|Description|
|---|---|
|`recordId`||

#### Returns

|Type|Description|
|---|---|
|`String`|string|

### `public static string vaProfileUpsertAssociatedPersons(Id recordId, Map<String,Object> data, String type, String nextofkinoremergencyconobj)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`data`|callout parameters|

#### Returns

|Type|Description|
|---|---|
|`string`|`string` Response|

#### Throws

|Exception|Description|
|---|---|
|`Aura`||

### `public static String retrieveInPatientInfo(Id recordId)`

`AURAENABLED`
#### Parameters

|Param|Description|
|---|---|
|`recordId`||

#### Returns

|Type|Description|
|---|---|
|`String`||

### `public static String acknowledgeInPatient(String recordId)`

`AURAENABLED`

call to acknowledge recent view for In Patient type.

#### Parameters

|Param|Description|
|---|---|
|`recordId`||

#### Returns

|Type|Description|
|---|---|
|`String`|string|

### `public static String acknowledgeFacilityAccess(String recordId)`

`AURAENABLED`

call to acknowledge recent view for Facility Access type.

#### Parameters

|Param|Description|
|---|---|
|`recordId`||

#### Returns

|Type|Description|
|---|---|
|`String`|string|

### `public static String getICN(String recordId)`

`AURAENABLED`

Takes the ID of a record, checks for the sObjectType, and attempts to looks up the MPI/MVI ID via the VCC_MVI_External_Id__pc field depending on the sObjectType. Returns null if the record is not found, or the MVI field is blank.

#### Parameters

|Param|Description|
|---|---|
|`recordId`|A string containing the record ID for lookup|

#### Returns

|Type|Description|
|---|---|
|`String`|String      A string containing the MPI/MVI ID corresponding to the input recordId, or null if no corresponding MPI/MVI ID found|

---
## Classes
### MpiException

`TESTVISIBLE`

Exception placeholder


**Inheritance**

MpiException


**Author** VAHC Liberty IT


**Since** 9/2/2021


### VAHCException

`TESTVISIBLE`

Exception placeholder


**Inheritance**

VAHCException


**Author** VAHC Liberty IT


**Since** 9/2/2021


---
