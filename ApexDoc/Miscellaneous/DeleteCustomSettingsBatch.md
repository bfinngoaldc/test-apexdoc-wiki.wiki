Created Date 05/09/2022
Purpose: This class is used to delete custom setting records
in a sandbox to prevent production values from being used
Without sharing is used because this needs to run in a system context.


**Implemented types**

[Database.Batchable&lt;String&gt;](Database.Batchable&lt;String&gt;)

## Methods
### `public Iterable<String> start(Database context)`
### `public void execute(Database context, List<String> objList)`
### `public void finish(Database context)`
### `public static String run()`

Easy way to run this batch job

---
