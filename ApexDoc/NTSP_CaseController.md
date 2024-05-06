Uses without sharing to ensure users are aware this case has already been peer reviewed.


**Author** : George Elias


**Group** : Liberty IT Solutions


**Last** modified on  : 02-16-2022


**Last** modified by  : George Elias Modifications Log Ver   Date         Author                               Modification 1.0   02-16-2022   George Elias                          Initial Version

## Methods
### `public static Map<String,List<ComboBoxWrapper>> fetchComboboxOptions()`

`AURAENABLED`

Method to return all search filter options

#### Returns

|Type|Description|
|---|---|
|`Map<String,List<ComboBoxWrapper>>`|Map<String, List<ComboBoxWrapper>> - A map containing the combobox options labelled by the map key|


**Author** George Elias | 02-16-2022

### `public static List<CaseRowWrapper> searchCases(Map<String,String> searchCriteria, String refreshApex)`

`AURAENABLED`

Method to search and return all results based on the search criteria

#### Parameters

|Param|Description|
|---|---|
|`searchCriteria`|- Map containing the search critieria|
|`refreshApex`|- Used as a work around to refresh impertively called apex in lwc, should be a value that is different every call. ex: current datetime|

#### Returns

|Type|Description|
|---|---|
|`List<CaseRowWrapper>`|List<ComboBoxWrapper> - A map containing the combobox options labelled by the map key|


**Author** George Elias | 02-16-2022

### `private static String buildQuery(Map<String,String> searchCriteria)`
### `private static List<CaseRowWrapper> assembleResults(List<NTSP_Case__c> caseList)`
### `private static void buildPRLink(CaseRowWrapper clrw, NTSP_Case__c log, Boolean isConsultant, Boolean isManager)`
### `private static string formatDate(Date dateField)`
---
## Classes
### CaseRowWrapper

: Class used as the wrapper to return rows to be
displayed in the search results datatable


**Author** : George Elias


**Group** : Liberty IT Solutions


**Last** modified on  : 02-16-2022


**Last** modified by  : George Elias Modifications Log Ver   Date         Author                               Modification 1.0   02-16-2022   George Elias                          Initial Version

#### Fields

##### `public caseCreator` → `string`

`AURAENABLED` 

Created by name

##### `public caseLink` → `string`

`AURAENABLED` 

Url that points to the case record page

##### `public caseName` → `string`

`AURAENABLED` 

Case Name (Autonumber)

##### `public caseTooltip` → `string`

`AURAENABLED` 

Tooltip for case url

##### `public consultDate` → `string`

`AURAENABLED` 

Consult date as string

##### `public consultant` → `string`

`AURAENABLED` 

Telestroke Consultant name

##### `public facility` → `string`

`AURAENABLED` 

Facility name

##### `public last4` → `string`

`AURAENABLED` 

Patient last 4 of ssn

##### `public lastName` → `string`

`AURAENABLED` 

Patient last name

##### `public peerReview` → `string`

`AURAENABLED` 

Label for the url anchor

##### `public peerReviewLink` → `string`

`AURAENABLED` 

Url that points to either the peer review record page, peer review create page, or back to the case if own case

##### `public peerReviewTooltip` → `string`

`AURAENABLED` 

Tooltip for peer review url

---

### ComboBoxWrapper

: Class used as the wrapper to return combobox options
to the LWC to be used as the options for lightning comboboxes


**Author** : George Elias


**Group** : Liberty IT Solutions


**Last** modified on  : 02-16-2022


**Last** modified by  : George Elias Modifications Log Ver   Date         Author                               Modification 1.0   02-16-2022   George Elias                          Initial Version

#### Constructors
##### `public ComboBoxWrapper(String label, String value)`

Constructor to add a label and value


**Author** George Elias | 02-16-2022

---
#### Fields

##### `public label` → `string`

`AURAENABLED` 

String visible to the user

##### `public value` → `string`

`AURAENABLED` 

Actual value of the selection

---

---
