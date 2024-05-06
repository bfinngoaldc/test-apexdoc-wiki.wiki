

**Author** barne


**Version** 1.0.0

## Methods
### `public List<ImportUser> createUsers(String jsonString, String environment)`

method that generates users from a static resource

#### Parameters

|Param|Description|
|---|---|
|`jsonString`||
|`environment`||

#### Returns

|Type|Description|
|---|---|
|`List<ImportUser>`|List<ImportUser>|

### `public static void processEnvironment(List<ImportUser> userList, String environment)`

Method to Process environment/team to remove unnecessary users from import into a sandbox

#### Parameters

|Param|Description|
|---|---|
|`userList`||
|`environment`||

---
## Classes
### ImportUser

Inner Classes

#### Constructors
##### `public ImportUser(String fname, String lname, String ali, String emailKey, String fedId, String languageKey, String LocaleKey, String p, String timezoneKey, String uName, Boolean IsDev, Boolean IsTUser, String gName, String perm, String teamName, String iEmail)`
---
#### Fields

##### `public Email` → `String`


##### `public FederationIdentifier` → `String`


##### `public GroupName` → `String`


##### `public IsDeveloper` → `Boolean`


##### `public IsTestUser` → `Boolean`


##### `public LanguageLocaleKey` → `String`


##### `public LocaleSidKey` → `String`


##### `public Permissions` → `String`


##### `public Profile` → `String`


##### `public Team` → `String`


##### `public TimeZoneSidKey` → `String`


##### `public alias` → `String`


##### `public emailEncodingKey` → `String`


##### `public firstName` → `String`


##### `public lastName` → `String`


##### `public username` → `String`


---

---
