
Selector for Announcements.


**Inheritance**

VCC_AnnouncementSelector


**Author** VAHC Liberty IT


**Since** 8/5/2023

## Fields

### `private sObjectFields` → `List<Schema.SObjectField>`


---
## Methods
### `public Schema getSObjectType()`

return SObject

#### Returns

|Type|Description|
|---|---|
|`Schema`|Schema.SObjectType|

### `public List<Schema.SObjectField> getSObjectFieldList()`

return the SObjectField

#### Returns

|Type|Description|
|---|---|
|`List<Schema.SObjectField>`|List<Schema.SObjectField>|

### `public void addSObjectFields(List<Schema.SObjectField> sObjectFields)`

add SObjectFields to query

#### Parameters

|Param|Description|
|---|---|
|`List`|<Schema.SObjectField> sObjectFields|

### `public override String getOrderBy()`

set the order

#### Returns

|Type|Description|
|---|---|
|`String`|String|

### `public List<Announcement__c> selectActiveAnnouncement()`

to get active announcements

#### Returns

|Type|Description|
|---|---|
|`List<Announcement__c>`|List<Announcement__c>|

---
