Created Date 05/04/2022
Purpose: This class is to remove .invalid from the email field for users
that have been white listed.
Without sharing is used because this needs to run in a system context.


**Implemented types**

[Database.Batchable&lt;SObject&gt;](Database.Batchable&lt;SObject&gt;)

## Constructors
### `public RevertInvalidEmailsBatch()`
---
## Fields

### `private userIds` → `Set<Id>`


---
## Methods
### `public Database start(Database context)`
### `public void execute(Database context, List<User> users)`
### `public void finish(Database context)`
### `public static String run()`

Easy way to run this batch job

#### Returns

|Type|Description|
|---|---|
|`String`|Job Id|

---
