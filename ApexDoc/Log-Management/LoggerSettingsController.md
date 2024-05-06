
Controller class for lwc `loggerSettings`, used to manage records in `LoggerSettings__c`


**Group** Log Management

## Methods
### `public static Boolean canUserModifyLoggerSettings()`

`AURAENABLED`

Indicates if the current user has access to modify `LoggerSettings__c` records,              based on either object-level access on `LoggerSettings__c`, or access to the custom permission `CanModifyLoggerSettings`

#### Returns

|Type|Description|
|---|---|
|`Boolean`|return description|

### `public static LoggerSettingsPicklistOptions getPicklistOptions()`

`AURAENABLED`

Returns all of the `List&lt;PicklistOption&gt;` used in the frontend for displaying certain text fields as picklist fields

#### Returns

|Type|Description|
|---|---|
|`LoggerSettingsPicklistOptions`|The instance of `LoggerSettingsPicklistOptions`, containing all picklist options for any fields treated as picklists|

### `public static List<SettingsRecordResult> getRecords()`

`AURAENABLED`

Returns all existing `LoggerSettings__c` records as instances of `SettingsRecordResult`

#### Returns

|Type|Description|
|---|---|
|`List<SettingsRecordResult>`|The list of existing records|

### `public static LoggerSettings__c createRecord()`

`AURAENABLED`

Creates a new, unsaved `LoggerSettings__c` record

#### Returns

|Type|Description|
|---|---|
|`LoggerSettings__c`|A new `LoggerSettings__c` record, with all fields populated with default values|

### `public static void saveRecord(LoggerSettings__c settingsRecord)`

`AURAENABLED`

Upserts the specified `LoggerSettings__c` record

#### Parameters

|Param|Description|
|---|---|
|`settingsRecord`|The record to save|

### `public static void deleteRecord(LoggerSettings__c settingsRecord)`

`AURAENABLED`

Deletes the specified `LoggerSettings__c` record

#### Parameters

|Param|Description|
|---|---|
|`settingsRecord`|The record to delete|

### `public static Organization getOrganization()`

`AURAENABLED`

Returns the `Organization` record for the current environment

#### Returns

|Type|Description|
|---|---|
|`Organization`|The current environment's `Organization` record|

### `public static List<SetupOwnerSearchResult> searchForSetupOwner(String setupOwnerType, String searchTerm)`

`AURAENABLED`

searchForSetupOwner description

#### Parameters

|Param|Description|
|---|---|
|`setupOwnerType`|The object to search (`Profile` or `User`)|
|`searchTerm`|The search term to use when searching records|

#### Returns

|Type|Description|
|---|---|
|`List<SetupOwnerSearchResult>`|The list of `SetupOwnerSearchResult`, based on any matching SObject records|

### `private static AuraHandledException createAuraHandledException(Exception ex)`
### `private static List<PicklistOption> getLoggingLevelOptions()`
### `private static List<PicklistOption> getSaveMethodOptions()`
### `private static List<PicklistOption> getSetupOwnerTypeOptions()`
### `private static List<PicklistOption> getShareAccessLevelOptions()`
### `private static List<PicklistOption> initializePicklistOptions()`
### `private static String getSetupOwnerType(LoggerSettings__c settingsRecord)`
### `private static List<LoggerSettings__c> queryLoggerSettings()`
### `private static Map<Id,String> querySetupOwnerNames(List<Id> setupOwnerIds)`
---
## Classes
### LoggerSettingsPicklistOptions

Inner class for returning all custom `List&lt;PicklistOption&gt;` in a single Apex method call

#### Fields

##### `public loggingLevelOptions` → `List&lt;PicklistOption&gt;`

`AURAENABLED` 

##### `public saveMethodOptions` → `List&lt;PicklistOption&gt;`

`AURAENABLED` 

##### `public setupOwnerTypeOptions` → `List&lt;PicklistOption&gt;`

`AURAENABLED` 

##### `public shareAccessLevelOptions` → `List&lt;PicklistOption&gt;`

`AURAENABLED` 

---

### PicklistOption

Inner DTO class for picklist options since Schema.PicklistEntry isn't supported for aura-enabled methods

#### Fields

##### `public label` → `String`

`AURAENABLED` 

##### `public value` → `String`

`AURAENABLED` 

---

### SettingsRecordResult

Inner class used for sorting LoggerSettings__c, used for 3 reasons:
     1. Trying to sort in SOQL on SetupOwner.Type, SetupOwner.Name results in only user-specific records being returned (no idea why - seems like a bug)
     2. Records tied to profiles do not return the actual profile name in SetupOwner.Name - example: System Admin returns as 'PT1' in query results
     3. Records tied to the org or profiles return unhelpful values in SetupOwner.Type - org returns '00D', profiles return '00e'


**Implemented types**

[Comparable](Comparable)

#### Fields

##### `public createdByUsername` → `String`

`AURAENABLED` 

##### `public lastModifiedByUsername` → `String`

`AURAENABLED` 

##### `public record` → `LoggerSettings__c`

`AURAENABLED` 

##### `public setupOwnerName` → `String`

`AURAENABLED` 

##### `public setupOwnerType` → `String`

`AURAENABLED` 

---
#### Methods
##### `public Integer compareTo(Object compareTo)`

Implements sorting logic for the `Comparable` interface

###### Parameters

|Param|Description|
|---|---|
|`compareTo`|The object to compare to when sorting the current item|

###### Returns

|Type|Description|
|---|---|
|`Integer`|The sorting result|

##### `private String getCompositeName()`
---

### SetupOwnerSearchResult

Inner class used for returning search results for `Profile` and `User` records

#### Fields

##### `public icon` → `String`

`AURAENABLED` 

##### `public image` → `String`

`AURAENABLED` 

##### `public label` → `String`

`AURAENABLED` 

##### `public recordId` → `Id`

`AURAENABLED` 

##### `public secondaryLabel` → `String`

`AURAENABLED` 

---

---
