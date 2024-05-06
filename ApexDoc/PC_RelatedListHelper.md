
: holds helper methods for the territory related list LWC components (Location/VISN/Consortium)


**Author** : WagnerJ


**BAH** 


**Group** :


**Last** modified on  : 02-17-2023


**Last** modified by  : WagnerJ


**BAH** 

## Classes
### RelatedListException

**Inheritance**

RelatedListException


### RelatedListObject
#### Constructors
##### `public RelatedListObject(SObject record)`
---
#### Fields

##### `public indirect` → `Boolean`

`AURAENABLED` 

##### `public record` → `SObject`

`AURAENABLED` 

##### `public selected` → `Boolean`

`AURAENABLED` 

---
#### Methods
##### `public void setRelatedProperties(Set&lt;Id&gt; currentRelatedObjIdSet, String idField, Boolean isIndirect)`

sets the wrapper properties for the record indicating relationship status to the territory 'selected' indicates that the record has a pre-existing relationship to the Territory so the respective row on the LWC table should be pre-checked 'indirect' indicates that the record has a pre-existing relationship to the Territory, but it is not direct through a single junction 'indirect' records will not be deselectable on the LWC table since requirements requested these relationships be undeletable due to their nature

###### Parameters

|Param|Description|
|---|---|
|`currentRelatedObjIdSet`||
|`idField`||
|`isIndirect`||


**Author** WagnerJ


**BAH** | 03-20-2023

---

### RelatedListResults
#### Constructors
##### `public RelatedListResults()`
---
#### Fields

##### `public records` → `List&lt;RelatedListObject&gt;`

`AURAENABLED` 

---
#### Methods
##### `public void addToList(RelatedListObject rlo)`

add to record list

###### Parameters

|Param|Description|
|---|---|
|`RelatedListObject`|rlo|


**Author** WagnerJ


**BAH** | 06-07-2023

---

---
