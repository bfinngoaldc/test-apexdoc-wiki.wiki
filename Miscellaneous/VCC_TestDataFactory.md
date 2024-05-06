
Unit test helper methods.

## Methods
### `public static User insertUser(String profileName)`

Creates and inserts a random user with the provided profile.

#### Parameters

|Param|Description|
|---|---|
|`profileName`||

#### Returns

|Type|Description|
|---|---|
|`User`|User|

### `public static void assignPermissionSetByName(User user, String permissionSetName)`

Assigns a given user to the specified permission set.

#### Parameters

|Param|Description|
|---|---|
|`user`||
|`permissionSetName`||

### `public static Boolean hasPermissionSet(User user, String permissionSetName)`

Checks if a user has the given permission set assigned.

#### Parameters

|Param|Description|
|---|---|
|`user`||
|`permissionSetName`||

#### Returns

|Type|Description|
|---|---|
|`Boolean`||

### `public static List<PermissionSet> getPermissionSetsFromGroup(String permSetGroupAPIName)`

Retrieves the permission sets in a group given the API name.

#### Parameters

|Param|Description|
|---|---|
|`permSetGroupAPIName`|API name of the permission set group.|

#### Returns

|Type|Description|
|---|---|
|`List<PermissionSet>`|`List<PermissionSet>` list of permission sets in group.|

### `public static void addPermSetGroupToUser(String permSetGroupAPIName, User u)`

Adds permission sets in a permission set group to the specified user.

#### Parameters

|Param|Description|
|---|---|
|`permSetGroupAPIName`|API name of permission set group.|
|`u`|User to assign group to.|

### `public static VCC_ProblemLightningRequestWrp getProblemLightningRequestWrp()`

creates a Problems request

#### Returns

|Type|Description|
|---|---|
|`VCC_ProblemLightningRequestWrp`|VCC_ProblemLightningRequestWrp wrapper|

### `public static VCC_OrderLightningRequestWrp getOrderLightningRequest()`

creates a Orders request

#### Returns

|Type|Description|
|---|---|
|`VCC_OrderLightningRequestWrp`|VCC_OrderLightningRequestWrp wrapper|

### `public static VCC_RadiologyLightningRequestWrp getRadiologyLightningRequest()`

creates a Radiology request

#### Returns

|Type|Description|
|---|---|
|`VCC_RadiologyLightningRequestWrp`|VCC_RadiologyLightningRequestWrp wrapper|

### `public static VCC_LabLightningRequestWrp getLabLightningReqeust()`

Creates person account records

#### Returns

|Type|Description|
|---|---|
|`VCC_LabLightningRequestWrp`|List of person account records|

### `public static VCC_ConsultLightningRequestWrp getConsultLightningRequest()`

Creates person account records

#### Returns

|Type|Description|
|---|---|
|`VCC_ConsultLightningRequestWrp`|List of person account records|

### `public static VCC_ImmunizationLightningRequestWrp getImmunizationLightningRequest()`

Creates an immunization

#### Returns

|Type|Description|
|---|---|
|`VCC_ImmunizationLightningRequestWrp`|VCC_ImmunizationLightningRequestWrp|

### `public static VCC_AppointmentLightningRequestWrp getAppointmentLightningRequestWrp()`

Creates an appointment

#### Returns

|Type|Description|
|---|---|
|`VCC_AppointmentLightningRequestWrp`|VCC_AppointmentLightningRequestWrp|

### `public static VCC_DischargeSummaryLightningRequestWrp getDischargeSummaryLightiningRequest()`

Creates a Discharge Summary

#### Returns

|Type|Description|
|---|---|
|`VCC_DischargeSummaryLightningRequestWrp`|VCC_DischargeSummaryLightningRequestWrp|

### `public static List<Account> generateVccPersonAccounts(Integer count)`

Creates person account records

#### Parameters

|Param|Description|
|---|---|
|`count`||

#### Returns

|Type|Description|
|---|---|
|`List<Account>`|List of person account records|

### `public static StaticResourceCalloutMock generateCalloutMockForTest(String mock)`
### `public static RecordType getRecordType(String sObjectType, String developerName)`

Gets the record type but needs to be updated

#### Parameters

|Param|Description|
|---|---|
|`sObjectType`||
|`developerName`||

#### Returns

|Type|Description|
|---|---|
|`RecordType`|RecordType|

### `public static Case createCase(String subject, Id recordTypeId, Id accountId)`

Creates a Case

#### Parameters

|Param|Description|
|---|---|
|`Subject`||
|`recordTypeId`||
|`accountId`||

#### Returns

|Type|Description|
|---|---|
|`Case`|Case record|

### `public static void createCallTask(Account a, String callerName, String callerRelationType, Id ownerId)`
### `public static VCC_LabModal createLabModal()`

Creates a lab modal

#### Returns

|Type|Description|
|---|---|
|`VCC_LabModal`|VCC_LabModal record|

### `public static VCC_Progress_Note__c createProgressNote(Id caseId)`

Creates a progress note related to the case id param and returns it

#### Parameters

|Param|Description|
|---|---|
|`case`|id|

#### Returns

|Type|Description|
|---|---|
|`VCC_Progress_Note__c`|VCC_Progress_Note__c record|

---
