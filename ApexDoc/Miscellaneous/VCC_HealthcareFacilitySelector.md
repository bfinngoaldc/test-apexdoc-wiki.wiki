
VCC_HealthcareFacilitySelector

## Fields

### `private sObjectFields` → `List<Schema.SObjectField>`


---
## Methods
### `public Schema getSObjectType()`
### `public List<Schema.SObjectField> getSObjectFieldList()`
### `public void addSObjectFields(List<Schema.SObjectField> sObjectFields)`
### `public List<HealthcareFacility> selectByIds(Set<Id> ids)`
### `public List<HealthcareFacility> selectBySiteIdAndPersona(Integer siteId, Set<String> personas)`
#### Parameters

|Param|Description|
|---|---|
|`siteId`|Three digit site ID.|
|`personas`|Set of personas to filter by.|

#### Returns

|Type|Description|
|---|---|
|`List<HealthcareFacility>`|`List<HealthcareFacility>` containing the results.|

---
