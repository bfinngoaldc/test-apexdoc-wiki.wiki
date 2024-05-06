
Modified From Salesforce Labs - Open Source Project - https://github.com/SalesforceLabs/Home-Child-Kanban/
SPDX-License-Identifier: BSD-3-Clause
For full license text, see the LICENSE file in the repo root or https://opensource.org/licenses/BSD-3-Clause


**Author** : Edwin Schaeffer


**Group** : Booz Allen


**Last** modified on  : 11-16-2023


**Last** modified by  : Blake Rowan Modifications Log Ver   Date         Author                               Modification 1.0   03-29-2023   Edwin Schaeffer                      Initial Version 1.1   06-07-2023   Blake Rowan                          Adding Sort Logic to the qry to sort by lastModifiedDate and some minor stylizing 1.2   10-16-2023   Blake Rowan                          Adding new Include values and shifting parameters around 1.3   11-10-2023   Blake Rowan                          Efficiency and readability updates to the main getKanban method 1.4   11-16-2023   Blake Rowan                          Added a new setPushTopic method to automaticaly add a push topic channel for the Kanban functionality

## Methods
### `public static TUC_HomeChildKanbanUtil getKanban(String objName, List<String> objFields, String kanbanField, List<string> IncVal, List<String> VISNfilterVal)`

`AURAENABLED`
### `public static string updateRec(string recId, string recField, string recVal)`

`AURAENABLED`
### `public static string deleteRec(sobject obj)`

`AURAENABLED`
### `public static Map<String,Object> getVISNFilter(String kanbanConfigId)`

`AURAENABLED`
### `public static void setPushTopic(String topicName)`
### `public static LinkDetails loadRecord(string recordId)`

`AURAENABLED`
### `public static Boolean checkCustomPermission(String permName)`

`AURAENABLED`
---
## Classes
### FieldAttribute
#### Fields

##### `public apiName` → `string`

`AURAENABLED` 

##### `public label` → `string`

`AURAENABLED` 

##### `public value` → `string`

`AURAENABLED` 

---

### LinkDetails
#### Fields

##### `public fields` → `List&lt;FieldAttribute&gt;`

`AURAENABLED` 

##### `public objectName` → `string`

`AURAENABLED` 

---

---
