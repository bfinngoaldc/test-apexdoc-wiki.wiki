Created Date 05/13/2022
Purpose: This class is to update ip login range to 0.0.0.0 - 255.255.255.255
that have been white listed.
Without sharing is used because this needs to run in a system context.


**Implemented types**

[Database.Batchable&lt;String&gt;](Database.Batchable&lt;String&gt;)
, 
[Database.AllowsCallouts](Database.AllowsCallouts)

## Methods
### `public Iterable<String> start(Database context)`
### `public void execute(Database context, List<String> objList)`
### `public void finish(Database context)`
### `public static String run()`

Easy way to run this batch job

#### Returns

|Type|Description|
|---|---|
|`String`|Job Id|

---
