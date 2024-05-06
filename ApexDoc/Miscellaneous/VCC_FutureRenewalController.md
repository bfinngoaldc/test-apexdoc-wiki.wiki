             for future renewal cases in relation to a specific Case record.
             It leverages the VCC_FutureRenewalService for the task creation process.

## Methods
### `public static List<Task> handleFutureRenewalTaskCreation(Id recordId, Map<String,String> medicationRenewalsByFacilityMap, Date renewalDate)`

`AURAENABLED`

This method leverages the VCC_FutureRenewalService to create tasks              associated with the provided Case record and the array of medication renewals by facility map.

#### Parameters

|Param|Description|
|---|---|
|`recordId`|The ID of the related Case record.|
|`medicationRenewalsByFacilityMap`|This map holds the Medication Renewals details mapped by Facility.|
|`renewalDate`|The date on which the medication renewal will take place.|

#### Returns

|Type|Description|
|---|---|
|`List<Task>`|List<Task> Returns a list of Task records that were created.|

#### Throws

|Exception|Description|
|---|---|
|`AuraHandledException`|Throws an exception if there was an error during the execution of the task creation process.|

---
