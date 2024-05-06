

**Author** Patrick Skamarak


**Since** 9/20/2021


**Group** Helpers/Utilities

## Methods
### `public static List<String> flowUtility(List<ActionParams> params)`

`INVOCABLEMETHOD`

General category Invocable method which takes list of ActionParams as input and returns List of strings.

#### Parameters

|Param|Description|
|---|---|
|`params`|List of ActionParams objects|

#### Returns

|Type|Description|
|---|---|
|`List<String>`|List<String> List of strings as per the actionName provided in each ActionParams object.|


**InvocableMethod** (Category = 'General')

---
## Classes
### ActionParams

Class representing parameters for Actions.
An object of this class can be used to pack the parameters for an Action, which can be processed by flowUtility method.

#### Fields

##### `public actionName` → `String`

`INVOCABLEVARIABLE` 

The name of the action to be performed. The flowUtility method behaviour depends upon this value.

##### `public recordId` → `String`

`INVOCABLEVARIABLE` 

The Id of the record on which the action will be performed. Currently, it is used by flowUtility method when actionName is 'GetSObjectTypeForId'.

---

---
