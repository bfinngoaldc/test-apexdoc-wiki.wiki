

**Author** : WagnerJ


**BAH** 


**Group** :


**Last** modified on  : 07-25-2023


**Last** modified by  : WagnerJ


**BAH** 

## Methods
### `public static Boolean getIsSubmitted(Id recordId, String role)`

`AURAENABLED`

check if feedback has already submitted submitted on this case for the specified role

#### Parameters

|Param|Description|
|---|---|
|`Id`|recordId|
|`String`|role|

#### Returns

|Type|Description|
|---|---|
|`Boolean`|Boolean|


**Author** WagnerJ


**BAH** | 07-25-2023

### `public static List<PC_Case_Feedback_Answer__c> getFeedbackQuestions(Id recordId, String role)`

`AURAENABLED`

get a list of active case feedback questions for the specified role. The results are returned in pre-prepared feedback answer records for use on the front end.

#### Parameters

|Param|Description|
|---|---|
|`Id`|recordId|
|`String`|role|

#### Returns

|Type|Description|
|---|---|
|`List<PC_Case_Feedback_Answer__c>`|List<PC_Case_Feedback_Answer__c>|


**Author** WagnerJ


**BAH** | 07-25-2023

### `public static void submitFeedback(String feedbackAnswersJSON)`

`AURAENABLED`

submit the feedback answers filled out by the user on the front end for insertion

#### Parameters

|Param|Description|
|---|---|
|`String`|feedbackAnswersJSON|


**Author** WagnerJ


**BAH** | 07-25-2023

### `public static Map<Id,PC_Case__c> getCasesNeedingFeedback()`

`AURAENABLED`

Get cases needing feedback for a specified individual (last 60 days)

#### Returns

|Type|Description|
|---|---|
|`Map<Id,PC_Case__c>`|Map<Id, PC_Case__c>|


**Author** Edwin Schaeffer | 07-27-2023

---
