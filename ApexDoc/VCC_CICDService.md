

**Author** barne


**Version** 1.0.0

## Fields

### `private SOBJECTS` → `List<SObjectType>`


---
## Methods
### `public static List<ServiceResponse> executeAll(List<ServiceRequest> requests)`
### `public static ServiceResponse process(ServiceRequest request)`
### `public static ServiceResponse handleNewDevUser(ServiceRequest request)`

method that handles insert of new Users. Assigns Profile

#### Parameters

|Param|Description|
|---|---|
|`request`||

#### Returns

|Type|Description|
|---|---|
|`ServiceResponse`|ServiceResponse|


**RequestParams** List&lt;ImportUser&gt; newUsers


**RequestParams** String environment


**RequestParams** String password


**ResponseParams** RequestStatus


**ResponseParams** Data


**Data** List&lt;User&gt;

### `public static ServiceResponse handleGroupAssignment(ServiceRequest request)`

Handles public group assignment

#### Parameters

|Param|Description|
|---|---|
|`request`||

#### Returns

|Type|Description|
|---|---|
|`ServiceResponse`|ServiceResponse|


**RequestParams** List&lt;ImportUser&gt; importUsers


**RequestParams** List&lt;User&gt; userList


**ResponseParams** RequestStatus


**ResponseParams** Data


**Data** List&lt;GroupMembers&gt; groupMembers

### `public static ServiceResponse handlePermissionAssignment(ServiceRequest request)`

Handles permissions set assignment. if ImportUser.Permissions ==ALL assigns all PermissionSetGroups to users. if Else Assign Perm Set Group based on iUser.Permission string

#### Parameters

|Param|Description|
|---|---|
|`request`||

#### Returns

|Type|Description|
|---|---|
|`ServiceResponse`|ServiceResponse|


**RequestParams** List&lt;User&gt; userList


**RequestParams** List&lt;ImportUser&gt; importUsers


**ResponseParams** RequestStatus


**ResponseParams** Data


**Data** List&lt;PermissionSetAssignment&gt;

### `private static List<PermissionSetAssignment> addAll(User user, Map<String,PermissionSetGroup> permissionSetGroupMap, UnitOfWork uow)`
### `private static User createUser(CICD_Utils importUser, String environment)`
### `private static Set<String> PermSetGroupNames()`
### `private static Set<String> OtherPermSets()`
---
## Classes
### CICDFailDoingWork

**Implemented types**

[iWorker](./iWorker.md)

#### Methods
##### `public void doWork()`
---

### CICDFailWorkException

**Inheritance**

CICDFailWorkException


---
