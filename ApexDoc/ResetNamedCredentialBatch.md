Created Date 05/06/2022
Purpose: This class is used to clear out named credential values
in a sandbox to prevent production credential values from being used
Without sharing is used because this needs to run in a system context.


**Implemented types**

[Database.Batchable&lt;SObject&gt;](Database.Batchable&lt;SObject&gt;)
, 
[Database.AllowsCallouts](Database.AllowsCallouts)

## Methods
### `public Database start(Database context)`
### `public void execute(Database context, List<NamedCredential> nameCredentials)`
### `public void finish(Database context)`
### `private void resetNamedCredentialForSandbox(NamedCredential rec)`

`TESTVISIBLE`

Resets the NamedCredential

#### Parameters

|Param|Description|
|---|---|
|`rec`||

### `public static String run()`

Easy way to run this batch job

#### Returns

|Type|Description|
|---|---|
|`String`|Job Id|

---
