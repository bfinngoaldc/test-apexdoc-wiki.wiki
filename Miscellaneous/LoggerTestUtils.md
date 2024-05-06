
`ISTEST`
## Fields

### `private SOBJECT_TYPE_TO_MOCK_ID_COUNT` → `Map<Schema.SObjectType,Integer>`


---
## Properties

### `private LOGGER_ADMIN_PERMISSION_SET` → `PermissionSet`


### `private LOGGER_END_USER_PERMISSION_SET` → `PermissionSet`


### `private LOGGER_LOG_CREATOR_PERMISSION_SET` → `PermissionSet`


### `private LOGGER_LOG_VIEWER_PERMISSION_SET` → `PermissionSet`


### `private PERMISSION_SETS_BY_NAME` → `Map<String,PermissionSet>`


---
## Methods
### `public static void assignAdminPermissionSet(Id userId)`

Assigns the permission set `LoggerAdmin` to the specified user ID

#### Parameters

|Param|Description|
|---|---|
|`userId`|The ID of the user that should be assigned the permission set|

### `public static void assignLogViewerPermissionSet(Id userId)`

Assigns the permission set `LoggerLogViewer` to the specified user ID

#### Parameters

|Param|Description|
|---|---|
|`userId`|The ID of the user that should be assigned the permission set|

### `public static void assignEndUserPermissionSet(Id userId)`

Assigns the permission set `LoggerEndUser` to the specified user ID

#### Parameters

|Param|Description|
|---|---|
|`userId`|The ID of the user that should be assigned the permission set|

### `public static void assignLogCreatorPermissionSet(Id userId)`

Assigns the permission set `LoggerLogCreator` to the specified user ID

#### Parameters

|Param|Description|
|---|---|
|`userId`|The ID of the user that should be assigned the permission set|

### `public static AggregateResult createMockAggregateResult()`

Instances of `AggregateResult` can not be created directly in Apex.              This method uses a workaround to generate a mock.

#### Returns

|Type|Description|
|---|---|
|`AggregateResult`|The mock instance of `AggregateResult`|

### `public static AggregateResult createMockAggregateResult(Map<String,Object> mockAggregateKeyValues)`

Instances of `AggregateResult` can not be created directly in Apex.              This method uses a workaround to generate a mock, using the provided map of aliases & aggregate values

#### Parameters

|Param|Description|
|---|---|
|`mockAggregateKeyValues`|A map of aliases & aggregate values to use when creating the mock `AggregateResult`|

#### Returns

|Type|Description|
|---|---|
|`AggregateResult`|The mock instance of `AggregateResult`|

### `public static String createMockId(Schema sobjectType)`

Generates a mock record ID for the provided SObject Type

#### Parameters

|Param|Description|
|---|---|
|`sobjectType`|The SObject Type for the generated mock record ID|

#### Returns

|Type|Description|
|---|---|
|`String`|The mock record ID for the specified SObject Type|

### `public static User createUser()`

Creates a `User` record for testing purposes, using the current user's profile

#### Returns

|Type|Description|
|---|---|
|`User`|The generated `User` record - it is not automatically inserted into the database.|

### `public static User createUser(Id profileId)`

Creates a `User` record for testing purposes, using the specified profile ID

#### Parameters

|Param|Description|
|---|---|
|`profileId`|The `Profile` ID to use for the created `User`|

#### Returns

|Type|Description|
|---|---|
|`User`|The generated `User` record - it is not automatically inserted into the database.|

### `public static Organization getOrganization()`

Queries for the `Organization` record for the current environment.

#### Returns

|Type|Description|
|---|---|
|`Organization`|The matching `Organization` record|

### `public static String getOrganizationEnvironmentType()`

Returns the current environment's type - Scratch Org, Sandbox, or Production.

#### Returns

|Type|Description|
|---|---|
|`String`|The environment type|

### `public static SObject getNetwork()`

Returns the current user's `Network` (Experience Cloud site)

#### Returns

|Type|Description|
|---|---|
|`SObject`|The matching `Network` record|

### `public static User getCurrentUser()`

Returns the current user

#### Returns

|Type|Description|
|---|---|
|`User`|The matching `User` record|

### `public static Group insertQueue(Schema sobjectType)`

Creates and inserts a `Group` record for testing queues, using the specified SObject Type

#### Parameters

|Param|Description|
|---|---|
|`sobjectType`|The SObjectType that the queue should be able to own (stored in `QueueSObject`)|

#### Returns

|Type|Description|
|---|---|
|`Group`|The inserted `Group` record - it is automatically inserted into the database, as well as 1 child `QueueSObject` record.|

### `private static void assignPermissionSet(Id userId, PermissionSet permissionSet)`
### `private static Map<String,PermissionSet> queryPermissionSets()`
---
