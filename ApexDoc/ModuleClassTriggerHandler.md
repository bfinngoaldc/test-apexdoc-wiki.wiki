Created Date 05/20/2022
Purpose: Trigger handler class for ModuleClass__c

## Methods
### `public static void afterInsert(List<ModuleClass__c> newList, Map<Id,ModuleClass__c> newMap)`

After Insert handler

#### Parameters

|Param|Description|
|---|---|
|`newList`|- List<ModuleClass__c|
|`newMap`|Map<Id, ModuleClass__c>|

### `public static void afterUpdate(List<ModuleClass__c> newList, List<ModuleClass__c> oldList, Map<Id,ModuleClass__c> newMap, Map<Id,ModuleClass__c> oldMap)`

After Update handler

#### Parameters

|Param|Description|
|---|---|
|`newList`|- List<ModuleClass__c|
|`oldList`|- List<ModuleClass__c|
|`newMap`|- Map<Id, ModuleClass__c>|
|`oldMap`|- Map<Id, ModuleClass__c>|

### `private static void assignModules(List<ModuleClass__c> newList)`

Assigns dtc module on Test_Run_Method_Result__c records that have the same apex class.

#### Parameters

|Param|Description|
|---|---|
|`newList`|- List<ModuleClass__c>|

---
